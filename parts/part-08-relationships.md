# Part 8: Зв'язки між моделями (User → Posts → Comments)

> **Roadmap:** Модуль 6
> **Час:** 2 год
> **Prereq:** Part 7b пройдена

---

## 🎯 Мета частини

Після Part 8:
- Кожен пост має автора (User)
- У поста є коментарі (Comments)
- Розумієш `hasMany`, `belongsTo`, eager loading
- Знаєш, що таке проблема N+1 і як її уникнути
- Маєш Laravel Debugbar для дебагу запитів

---

## 📚 Теорія (~20 хв)

### Типи зв'язків

| Тип | Приклад | У моделі |
|---|---|---|
| **One-to-Many** (1:N) | User має багато Posts | `User->hasMany(Post)` + `Post->belongsTo(User)` |
| **Many-to-Many** (N:N) | Post має багато Tags, Tag — багато Posts | `Post->belongsToMany(Tag)` + pivot-таблиця |
| **One-to-One** (1:1) | User має один Profile | `User->hasOne(Profile)` + `Profile->belongsTo(User)` |
| **Has-Many-Through** | Country → Posts (через User) | `Country->hasManyThrough(Post, User)` |

Нам у блозі потрібен тільки **One-to-Many**:
- `User hasMany Posts` (юзер написав багато постів)
- `Post hasMany Comments` (під постом багато коментарів)
- `User hasMany Comments` (юзер написав багато коментарів)
- І зворотні: `Post belongsTo User`, `Comment belongsTo Post`, `Comment belongsTo User`

### Foreign keys

`Post.user_id` → це **foreign key**. Він посилається на `users.id`.

У міграції:
```php
$table->foreignId('user_id')->constrained()->cascadeOnDelete();
```

Що це робить покроково:
- **`foreignId('user_id')`** — створює колонку `user_id` типу `BIGINT UNSIGNED` (стандартний тип для ID у Laravel)
- **`->constrained()`** — додає **FK constraint** на рівні БД. Це гарантія: у `posts.user_id` не може бути значення, якого немає в `users.id`. Якщо спробуєш записати `user_id=999`, а такого юзера немає — БД сама викине помилку. Це захист від "битих" даних. (Назва `constrained` Laravel виводить з імені колонки: `user_id` → шукає таблицю `users`.)
- **`->cascadeOnDelete()`** — каскадне видалення: якщо видаляють юзера → автоматично видаляються всі його пости. Альтернатива — `nullOnDelete()` (поставить NULL), `restrictOnDelete()` (заборонить видаляти юзера, якщо є пости).

> 💡 **Чому FK constraint важливі:** без них можна випадково створити пост із `user_id=999` (юзера немає), і потім `$post->user` поверне `null` — а Vue впаде з `Cannot read property 'name' of null`. Constraint не дає цьому статись.

### Проблема N+1 (must-know!)

Це **найчастіша помилка перформансу** в ORM. Назва буквальна: 1 запит за списком + N запитів за деталями = **N+1**.

**Аналогія в JS, яка миттєво зрозуміла:**

```js
// Поганий код у JS
const posts = await fetch('/api/posts').then(r => r.json()); // 1 запит
for (const post of posts) {
    post.author = await fetch(`/api/users/${post.user_id}`).then(r => r.json()); // ← N запитів
}
// 100 постів = 1 + 100 = 101 HTTP-запит
```

**Те саме в Laravel без eager loading:**

```php
$posts = Post::all(); // 1 запит: SELECT * FROM posts

@foreach ($posts as $post)
    {{ $post->user->name }} // ← +1 запит на кожен пост!
@endforeach
// 100 постів = 1 + 100 = 101 SQL-запит
```

Чому так? Eloquent "ледачий" — `$post->user` йде в БД тільки тоді, коли ти його просиш. У циклі це означає 100 окремих запитів.

**Фікс — eager loading через `with()`:**

```php
$posts = Post::with('user')->get();
// 2 запити загалом:
// 1) SELECT * FROM posts
// 2) SELECT * FROM users WHERE id IN (1, 5, 8, 12, ...)
```

Laravel "наперед" дістає всіх потрібних юзерів одним запитом і "припиняє" їх до постів. У циклі `$post->user` уже не йде в БД — бере з пам'яті.

**Аналогія в JS — як зробив би розумний розробник:**
```js
const posts = await fetch('/api/posts').then(r => r.json());
const userIds = [...new Set(posts.map(p => p.user_id))];
const users = await fetch(`/api/users?ids=${userIds.join(',')}`).then(r => r.json());
posts.forEach(p => p.author = users.find(u => u.id === p.user_id));
// 2 запити, не 101
```

`with('user')` робить це автоматично — тобі не треба писати цей код.

### Як побачити N+1 на власні очі — Laravel Debugbar

Поставимо пакет, який покаже всі SQL-запити внизу сторінки:

```bash
composer require barryvdh/laravel-debugbar --dev
```

Без жодних налаштувань — тепер у браузері внизу буде панель.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Додай Laravel Debugbar

```bash
composer require barryvdh/laravel-debugbar --dev
```

Перевір — на будь-якій сторінці внизу має з'явитися панель.

> Якщо не з'явилась — переконайся, що `APP_DEBUG=true` у `.env`.

---

### Крок 2. Додай `user_id` до постів

Створи нову міграцію:

```bash
php artisan make:migration add_user_id_to_posts_table --table=posts
```

Відкрий новостворений файл, у `up()`:

```php
Schema::table('posts', function (Blueprint $table) {
    $table->foreignId('user_id')->after('id')->constrained()->cascadeOnDelete();
});
```

У `down()`:

```php
Schema::table('posts', function (Blueprint $table) {
    $table->dropForeign(['user_id']);
    $table->dropColumn('user_id');
});
```

> ⚠️ **Якщо у тебе вже є пости в БД** — міграція впаде, бо в існуючих постів немає `user_id`, а `constrained()` цього не дозволяє.
>
> **Варіант А (швидкий, втрачаєш дані):**
> ```bash
> php artisan migrate:fresh
> ```
> Тепер потрібно знову зареєструватись і створити пости.
>
> **Варіант Б (без втрати даних — наближений до реального workflow):**
> 1. Зареєструйся через UI (якщо ще нема юзера) — отримаєш `user_id = 1`
> 2. У міграції тимчасово зроби колонку nullable + без constraint:
>    ```php
>    $table->foreignId('user_id')->nullable()->after('id');
>    ```
> 3. Запусти `php artisan migrate`
> 4. Через Tinker присвой існуючим постам цього юзера:
>    ```bash
>    php artisan tinker
>    >>> Post::query()->update(['user_id' => 1]);
>    ```
> 5. Створи **другу** міграцію, що додає constraint:
>    ```bash
>    php artisan make:migration make_user_id_required_on_posts --table=posts
>    ```
>    ```php
>    Schema::table('posts', function (Blueprint $table) {
>        $table->foreignId('user_id')->nullable(false)->change();
>        $table->foreign('user_id')->references('id')->on('users')->cascadeOnDelete();
>    });
>    ```
> 6. `php artisan migrate`
>
> Для навчання — **Варіант А ОК**. Це той самий патерн, який треба буде запам'ятати для продакшену (на проді ти ніколи не зробиш `migrate:fresh`).

### ⚠️ Оновлення factory (важливо!)

Після додавання `user_id` як required, твій `PostFactory` з Part 4 більше не працює — бо не задає `user_id`. Онови `database/factories/PostFactory.php`:

```php
public function definition(): array
{
    return [
        'title' => fake()->sentence(),
        'content' => fake()->paragraphs(3, true),
        'user_id' => \App\Models\User::factory(),  // ← ДОДАЙ цей рядок
    ];
}
```

Тепер `Post::factory()->create()` автоматично створить юзера для поста (якщо явно не передаси `user_id`).

Якщо хочеш створити пости для конкретного юзера:
```php
Post::factory()->count(10)->create(['user_id' => 1]);
```

---

### Крок 3. Опиши зв'язок у моделях

`app/Models/Post.php`:

```php
use Illuminate\Database\Eloquent\Relations\BelongsTo;

class Post extends Model
{
    use HasFactory;

    protected $fillable = ['title', 'content', 'user_id'];

    public function user(): BelongsTo
    {
        return $this->belongsTo(User::class);
    }
}
```

`app/Models/User.php` (додай метод):

```php
use Illuminate\Database\Eloquent\Relations\HasMany;

public function posts(): HasMany
{
    return $this->hasMany(Post::class);
}
```

---

### Крок 4. Прив'язуй пост до юзера при створенні

У `PostController@store`:

```php
public function store(StorePostRequest $request)
{
    $request->user()->posts()->create($request->validated());
    return redirect()->route('posts.index')->with('success', 'Пост створено!');
}
```

> `$request->user()` — поточний залогінений юзер.
> `->posts()->create(...)` — створює пост і автоматично проставляє `user_id`.

---

### Крок 5. Передавай автора у Vue

У `PostController@index`:

```php
public function index()
{
    return Inertia::render('Posts/Index', [
        'posts' => Post::with('user')->latest()->get(),
    ]);
}
```

> `with('user')` — eager loading. Без нього буде N+1.

У `Pages/Posts/Index.vue` додай під заголовком поста:

```vue
<p class="text-sm text-gray-500 mt-1">
  Автор: {{ post.user.name }} · {{ new Date(post.created_at).toLocaleDateString() }}
</p>
```

---

### Крок 6. Потест на N+1

1. Створи кілька постів (бажано від різних юзерів — зареєструй 2-3 акаунти).
2. Відкрий `/posts`.
3. Глянь у Debugbar внизу → вкладка **Queries**.

**З `with('user')`:** ~2 запити (`select * from posts...` + `select * from users where id in (...)`)
**Без `with('user')`:** 1 + N запитів (де N — кількість постів).

Спробуй прибрати `with('user')` і подивись різницю.

---

### Крок 7. Створи модель + міграцію Comment

```bash
php artisan make:model Comment -mc
```

У міграції:

```php
Schema::create('comments', function (Blueprint $table) {
    $table->id();
    $table->foreignId('post_id')->constrained()->cascadeOnDelete();
    $table->foreignId('user_id')->constrained()->cascadeOnDelete();
    $table->text('body');
    $table->timestamps();
});
```

Запусти:
```bash
php artisan migrate
```

---

### Крок 8. Опиши зв'язки Comment

`app/Models/Comment.php`:

```php
class Comment extends Model
{
    protected $fillable = ['body', 'post_id', 'user_id'];

    public function post()
    {
        return $this->belongsTo(Post::class);
    }

    public function user()
    {
        return $this->belongsTo(User::class);
    }
}
```

У `Post.php` додай:

```php
use Illuminate\Database\Eloquent\Relations\HasMany;

public function comments(): HasMany
{
    return $this->hasMany(Comment::class)->latest();
}
```

> `->latest()` — коментарі будуть приходити відсортованими за датою.

---

### Крок 9. Покажи коментарі на сторінці поста

У `PostController@show`:

```php
public function show(Post $post)
{
    $post->load('user', 'comments.user');

    return Inertia::render('Posts/Show', [
        'post' => $post,
    ]);
}
```

> `load(...)` — eager load після того, як модель уже завантажена (на відміну від `with(...)` — до).
> `'comments.user'` — підвантажуємо ще й автора коментаря (вкладений relationship).

У `Pages/Posts/Show.vue` додай під контентом:

```vue
<hr class="my-8" />

<h2 class="text-xl font-bold mb-4">Коментарі ({{ post.comments.length }})</h2>

<div v-if="post.comments.length === 0" class="text-gray-500">
  Поки що немає коментарів.
</div>

<ul class="space-y-3">
  <li
    v-for="comment in post.comments"
    :key="comment.id"
    class="border rounded p-3 bg-gray-50"
  >
    <p class="text-sm">{{ comment.body }}</p>
    <p class="text-xs text-gray-500 mt-1">
      {{ comment.user.name }} · {{ new Date(comment.created_at).toLocaleString() }}
    </p>
  </li>
</ul>
```

---

### Крок 10. Форма додавання коментаря

Створи контролер:

```bash
php artisan make:controller CommentController
```

У `CommentController.php`:

```php
<?php

namespace App\Http\Controllers;

use App\Models\Post;
use Illuminate\Http\Request;

class CommentController extends Controller
{
    public function store(Request $request, Post $post)
    {
        $validated = $request->validate([
            'body' => ['required', 'string', 'min:1', 'max:1000'],
        ]);

        $post->comments()->create([
            'body' => $validated['body'],
            'user_id' => $request->user()->id,
        ]);

        return back()->with('success', 'Коментар додано');
    }
}
```

> `back()` — редірект назад (на ту саму сторінку поста).

У `routes/web.php` (всередині `auth` групи):

```php
use App\Http\Controllers\CommentController;

Route::post('/posts/{post}/comments', [CommentController::class, 'store'])
    ->name('comments.store');
```

У `Pages/Posts/Show.vue` додай форму над списком коментарів:

```vue
<script setup>
// ... попередні імпорти
import { useForm } from '@inertiajs/vue3'

const props = defineProps({ post: Object })

const commentForm = useForm({ body: '' })

const submitComment = () => {
  commentForm.post(route('comments.store', props.post.id), {
    onSuccess: () => commentForm.reset(),
  })
}
</script>
```

У `<template>` (перед списком коментарів):

```vue
<form @submit.prevent="submitComment" class="mb-6">
  <textarea
    v-model="commentForm.body"
    rows="3"
    placeholder="Напиши коментар..."
    class="w-full border rounded px-3 py-2"
  />
  <p v-if="commentForm.errors.body" class="text-red-600 text-sm mt-1">
    {{ commentForm.errors.body }}
  </p>
  <button
    type="submit"
    :disabled="commentForm.processing"
    class="mt-2 bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700 disabled:opacity-50"
  >
    Відправити
  </button>
</form>
```

**Перевір:** на сторінці поста можна додати коментар. Він з'явиться в списку.

---

## 🧠 Аналогії для Vue-розробника

| Vue / JS | Eloquent зв'язки |
|---|---|
| `posts.map(p => users.find(u => u.id === p.user_id))` | `Post::with('user')->get()` |
| Nested API call | `with('comments.user')` (вкладене) |
| `post.author` (property) | `$post->user` (через relationship) |
| Cascade delete у Pinia store | `cascadeOnDelete()` у міграції |

---

## ✅ Самоперевірка

- [ ] Кожен пост має автора (`user_id`)
- [ ] На списку постів видно ім'я автора
- [ ] У поста є коментарі
- [ ] Можна додати коментар через форму
- [ ] Розумієш проблему N+1 і вмієш її вирішити
- [ ] Поставив Laravel Debugbar і вмієш ним користуватись
- [ ] Можеш пояснити різницю `hasMany` ↔ `belongsTo`
- [ ] Розумієш, що робить `cascadeOnDelete()`
- [ ] Знаєш різницю між `with()` (заздалегідь) і `load()` (постфактум)

---

## 🐛 Часті помилки в Part 8

| Помилка | Причина | Фікс |
|---|---|---|
| `SQLSTATE: NOT NULL constraint failed: posts.user_id` | Створюєш пост без user_id | Використай `$request->user()->posts()->create(...)` |
| `Trying to get property 'name' of non-object` | Юзера не існує (видалили) | Eager-load + перевірка `v-if="post.user"` у Vue |
| Купа SQL-запитів у Debugbar | N+1 | Додай `with(...)` у контролер |
| Foreign key constraint failed | Намагаєшся записати неіснуючий `user_id` | Перевір, що юзер існує |
| Comments не показуються | Не зробив `load('comments')` | Додай у show |
| Migration падає при додаванні FK | Існуючі рядки без значення | `migrate:fresh` (втратиш дані) або UPDATE дефолтом перед constrained |

---

## 💬 Коли писати мені в чат

- **"Готово, є автори і коментарі"** — після кроку 10
- **"Бачу багато запитів у Debugbar"** — обговоримо, де N+1
- **"Як зробити many-to-many для тегів?"** — окрема сесія
- **"Можу йти на Part 9?"**

---

## 🗺️ Що ти побудував — велика картина

**Зв'язки між моделями — як вони виглядають у коді і БД:**

```
users                          posts                          comments
──────────────────             ──────────────────             ──────────────────
id  name  email                id  title  user_id            id  body  post_id  user_id
1   Влад  v@...                1   "..."  1          ←───    1   "..."  1        1
2   Іван  i@...                2   "..."  2                  2   "..."  1        2
                                                             3   "..."  2        1

User hasMany Post          Post belongsTo User
Post hasMany Comment       Comment belongsTo Post
                           Comment belongsTo User
```

**Проблема N+1 — конкретний приклад:**

```php
// ❌ N+1: 1 запит на список + N запитів на автора кожного поста
$posts = Post::all();            // SELECT * FROM posts   (1 запит)
foreach ($posts as $post) {
    echo $post->user->name;      // SELECT * FROM users WHERE id=? (N запитів)
}
// 100 постів = 101 запит до БД

// ✅ Eager loading: 2 запити незалежно від кількості
$posts = Post::with('user')->get();  // SELECT * FROM posts
                                     // SELECT * FROM users WHERE id IN (1,2,3...)
```

**`with()` vs `load()` — різниця:**

```php
Post::with('user')->get()        // eager: до отримання колекції
$post->load('comments.user')     // lazy eager: постфактум, після отримання $post
```

**Каскадне видалення (`cascadeOnDelete`):** якщо видалити пост — автоматично видаляються всі його коментарі. Без нього залишаться "orphan"-записи в БД.

**Вкладений eager loading (`comments.user`):**

```php
// Один виклик — три таблиці, три запити (замість 1 + N + M)
Post::with('user', 'comments.user')->findOrFail($id);
//   ↑ автор поста   ↑ коментарі + автор кожного коментаря
```

**Повний flow — від запиту до Vue:**

```
GET /posts/{post}
        │
        ▼
PostController@show
    Post::with('user', 'comments.user')->findOrFail($id)
        │
        ▼
Inertia::render('Posts/Show', [
    'post' => $post   // об'єкт із вкладеними user і comments[].user
])
        │
        ▼
Show.vue отримує prop `post`:
{
  id: 1,
  title: "...",
  user: { id: 1, name: "Влад" },          // ← belongsTo User
  comments: [
    { id: 1, body: "...", user: { name: "Іван" } },   // ← hasMany + belongsTo
    { id: 2, body: "...", user: { name: "Влад" } },
  ]
}
```

**Flow додавання коментаря:**

```
[Vue] commentForm.post('/posts/1/comments')
        │  POST /posts/{post}/comments
        ▼
CommentController@store
    Comment::create([
        'post_id' => $post->id,
        'user_id' => auth()->id(),
        'body'    => $request->validated()['body'],
    ])
    redirect back()
        │
        ▼
[Inertia] автоматично перезавантажує props поточної сторінки
[Vue] список коментарів оновився
```

**Що запам'ятати назавжди:**

| Ситуація | Код |
|---|---|
| Пост має багато коментарів | `Post::hasMany(Comment::class)` |
| Коментар належить посту | `Comment::belongsTo(Post::class)` |
| Уникнути N+1 | `Post::with('user', 'comments.user')->get()` |
| Прив'язати до поточного юзера | `'user_id' => auth()->id()` |
| Видалення поста → видалення коментарів | `cascadeOnDelete()` у міграції |

---

## ➡️ Далі: [Part 9 — Авторизація (хто що може)](part-09-authorization.md)

Зараз будь-хто може редагувати чужі пости. Це треба закрити через Policies.
