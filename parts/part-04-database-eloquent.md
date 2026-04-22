# Part 4: База даних, міграції, Eloquent

> **Roadmap:** Модуль 2
> **Час:** 2–3 год
> **Prereq:** Part 3 пройдена

---

## 🎯 Мета частини

Після Part 4 ти будеш:
- Створювати таблиці через міграції
- Створювати моделі і працювати з Eloquent ORM
- Робити CRUD-операції через Tinker
- Генерувати фейкові дані через factories
- Розуміти проблему N+1 (поверхнево, глибше — у Part 8)

---

## 📚 Теорія (~30 хв)

### Що таке міграція

Міграція — це **PHP-код, який створює/змінює таблицю в БД**.

Аналогія: як `package-lock.json` фіксує версії пакетів, так міграція фіксує структуру БД на момент часу.

**Чому не писати SQL вручну?**
- Версіонується разом з кодом (git)
- Працює на будь-якій БД (SQLite, MySQL, PostgreSQL)
- Можна відкотити (`migrate:rollback`)
- Тімейти можуть запустити твою міграцію і отримати ту саму схему

### Що таке Eloquent

**Eloquent** — це **ORM** (Object-Relational Mapping). Розшифровка проста: він "мапить" рядки з таблиці БД на PHP-об'єкти.

**Аналогія Vue/JS:**
- Уяви, що в JS у тебе масив об'єктів `posts.json`. Ти робиш `posts.find(p => p.id === 5)` — отримуєш об'єкт.
- Eloquent робить те саме, але джерело даних — БД, не файл.
- Замість `post.title` (JS) пишеш `$post->title` (PHP) — той самий доступ до поля.

**Чому ORM, а не голий SQL:**
1. **Безпека.** Eloquent автоматично використовує prepared statements → захищає від SQL injection. Сам напишеш SQL із user input — отримаєш дірку.
2. **Читабельність.** `Post::published()->latest()->limit(10)->get()` зрозуміло. SQL з тими ж умовами — кошмар.
3. **Портабельність.** Той самий код працює на SQLite, MySQL, PostgreSQL. SQL-діалекти різні.
4. **Зв'язки одним рядком.** `$post->user` дістає автора. На голому SQL — JOIN із 5 рядків.

**Замість цього (голий SQL):**
```sql
SELECT * FROM posts WHERE id = 5;
UPDATE posts SET title = 'New' WHERE id = 5;
DELETE FROM posts WHERE id = 5;
```

**Пишеш так (Eloquent):**
```php
$post = Post::find(5);
$post->update(['title' => 'New']);
$post->delete();
```

> 🧠 **Mental model:** Model (наприклад `Post`) — це клас, де **один екземпляр = один рядок з таблиці**. Викликаєш `Post::find(5)` → Laravel іде в БД → виймає рядок → загортає в об'єкт `Post` → повертає. У тебе на руках "живий" об'єкт із методами.

### Tinker — REPL для Laravel

`php artisan tinker` відкриває інтерактивний режим, де можна виконувати будь-який Laravel-код. Безцінно для дебагу і експериментів. Аналог `node` REPL у Node.js, або DevTools → Console у браузері.

### Factories vs Seeders — у чому різниця

Обидва "генерують дані", але задачі різні:

| | Factory | Seeder |
|---|---|---|
| **Що це** | Шаблон, який вміє створювати один об'єкт | Скрипт, який запускає масове заповнення |
| **Аналогія JS** | `faker.js` — функція генератора | npm-скрипт `npm run seed:db` |
| **Коли юзаєш** | У тестах, у Tinker, у seederах | Один раз: створити стартові дані для всього застосунку (категорії, ролі, демо-юзери) |
| **Команда** | `Post::factory()->count(10)->create()` | `php artisan db:seed` |
| **Файл** | `database/factories/PostFactory.php` | `database/seeders/DatabaseSeeder.php` |

**Простими словами:**
- **Factory** — "як зробити одного юзера/пост" → переюзовуєш скрізь
- **Seeder** — "запусти заповнення для свіжої БД" → дає реалістичні стартові дані

Часто Seeder викликає Factory:
```php
// DatabaseSeeder.php
public function run(): void
{
    User::factory()->count(5)->create();
    Post::factory()->count(50)->create();
}
```

Запуск: `php artisan db:seed` або разом із міграціями: `php artisan migrate:fresh --seed`.

### Mass assignment і `$fillable`

Eloquent за замовчуванням **не дозволяє** записувати поля масово, якщо вони не в `$fillable`.

**Чому це важливо (a не просто "так треба"):**

Уяви форму створення поста. У ній поля `title` і `content`. У контролері пишеш:
```php
Post::create($request->all()); // НЕБЕЗПЕЧНО без $fillable
```

Що зробить хакер? Відкриє DevTools, додасть у форму приховане поле `<input name="user_id" value="1">` і відправить. Якщо у моделі `Post` немає `$fillable`, Eloquent запише цей `user_id` → пост створиться від чужого імені.

**Аналогія Vue:** як `props validation` — ти декларуєш, які пропси приймає компонент. Усе, що не в списку, ігнорується.

`$fillable` = **whitelist** дозволених полів для `create(...)` і `update(...)`:

```php
// Модель Post
protected $fillable = ['title', 'content']; // тільки ці поля

// Тепер навіть якщо хакер шле user_id — він не запишеться
Post::create($request->all());
```

> ⚠️ **Правило:** ніколи не додавай у `$fillable` чутливі поля типу `is_admin`, `role`, `user_id` (для постів — `user_id` ставиш вручну в контролері). У `$fillable` — тільки те, що *юзер має право змінювати*.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Створи модель + міграцію + контролер одною командою

```bash
php artisan make:model Post -mcr
```

**Розшифровка:**
- `-m` = migration
- `-c` = controller
- `-r` = resource controller (із 7 готовими методами)

**Що створилося:**
- `app/Models/Post.php` — модель
- `database/migrations/2026_xx_xx_create_posts_table.php` — міграція
- `app/Http/Controllers/PostController.php` — контролер

---

### Крок 2. Опиши схему таблиці

Відкрий новостворену міграцію `database/migrations/...create_posts_table.php`. Знайди метод `up()`:

```php
public function up(): void
{
    Schema::create('posts', function (Blueprint $table) {
        $table->id();
        $table->string('title');
        $table->text('content');
        $table->timestamps();
    });
}
```

**Що означає:**
- `id()` — auto-increment primary key
- `string('title')` — VARCHAR (за замовчуванням 255)
- `text('content')` — TEXT (без обмеження)
- `timestamps()` — автоматичні `created_at` і `updated_at`

---

### Крок 3. Запусти міграцію

```bash
php artisan migrate
```

**Перевір:** у консолі побачиш `INFO  Running migrations` і `Migrating: ..._create_posts_table`.

**Перевір ще раз через Tinker:**
```bash
php artisan tinker
>>> Schema::hasTable('posts')
=> true
>>> exit
```

---

### Крок 4. Налаштуй модель

Відкрий `app/Models/Post.php`. Додай:

```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Factories\HasFactory;
use Illuminate\Database\Eloquent\Model;

class Post extends Model
{
    use HasFactory;

    protected $fillable = ['title', 'content'];
}
```

---

### Крок 5. Поексперементуй у Tinker

```bash
php artisan tinker
```

```php
>>> use App\Models\Post;

// Створити запис
>>> $post = Post::create(['title' => 'Перший пост', 'content' => 'Це контент']);

// Перевірити
>>> Post::all()
>>> Post::count()

// Знайти по id
>>> Post::find(1)

// Знайти і оновити
>>> $post = Post::find(1);
>>> $post->update(['title' => 'Оновлений заголовок']);

// Видалити
>>> Post::find(1)->delete();

// Створити ще
>>> Post::create(['title' => 'Другий', 'content' => '...']);

>>> exit
```

---

### Крок 6. Створи factory для генерації фейкових даних

```bash
php artisan make:factory PostFactory
```

Відкрий `database/factories/PostFactory.php`:

```php
public function definition(): array
{
    return [
        'title' => fake()->sentence(),
        'content' => fake()->paragraphs(3, true),
    ];
}
```

`fake()` — це Faker, генератор фейкових даних (як `faker.js`).

---

### Крок 7. Згенеруй 20 постів через Tinker

```bash
php artisan tinker
>>> use App\Models\Post;
>>> Post::factory()->count(20)->create();
>>> Post::count()
=> 20
>>> exit
```

---

### Крок 8. Покажи список постів через контролер + view

У `app/Http/Controllers/PostController.php` знайди метод `index()` і додай. На початку файлу переконайся, що є `use App\Models\Post;`:

```php
use App\Models\Post;

// ...

public function index()
{
    $posts = Post::latest()->get();

    return view('posts.index', [
        'posts' => $posts,
    ]);
}
```

Створи папку `resources/views/posts/` і файл `index.blade.php`:

```blade
<!DOCTYPE html>
<html>
<head>
    <title>Posts</title>
</head>
<body>
    <h1>Усі пости</h1>
    <ul>
        @foreach ($posts as $post)
            <li>
                <strong>{{ $post->title }}</strong>
                <p>{{ Str::limit($post->content, 100) }}</p>
                <small>{{ $post->created_at->diffForHumans() }}</small>
            </li>
        @endforeach
    </ul>
</body>
</html>
```

Зареєструй маршрут у `routes/web.php`:

```php
use App\Http\Controllers\PostController;

Route::get('/posts', [PostController::class, 'index'])->name('posts.index');
```

**Перевір:** `https://blog-app.test/posts` → бачиш список 20 постів.

---

### Крок 9. Базові методи Eloquent (поекспериментуй у Tinker)

```php
>>> use App\Models\Post;

// Усі пости
>>> Post::all()

// Найновіші перші
>>> Post::latest()->get()

// Найстаріші перші
>>> Post::oldest()->get()

// Перші 5
>>> Post::limit(5)->get()

// З умовою
>>> Post::where('id', '>', 10)->get()
>>> Post::where('title', 'like', '%test%')->get()

// Тільки заголовки
>>> Post::pluck('title')

// Кількість
>>> Post::count()

// Перший / останній
>>> Post::first()
>>> Post::latest()->first()

// Знайти або кинути 404
>>> Post::findOrFail(999) // ModelNotFoundException

// Order + limit + select
>>> Post::orderBy('title')->limit(3)->get(['id', 'title'])
```

---

### Крок 10. Корисні artisan-команди для міграцій

```bash
php artisan migrate                 # запустити нові міграції
php artisan migrate:rollback        # відкотити останню "партію" міграцій
php artisan migrate:status          # подивитись, які запущені
php artisan migrate:fresh           # ВИДАЛИТИ всі таблиці і запустити з нуля
php artisan migrate:fresh --seed    # + запустити сидери

php artisan make:migration add_user_id_to_posts_table  # нова міграція
```

> ⚠️ `migrate:fresh` видаляє всі дані. Не запускай на продакшені.

---

## 🧠 Аналогії для Vue-розробника

| Vue / JS | Laravel / Eloquent |
|---|---|
| `array.find(p => p.id === 5)` | `Post::find(5)` |
| `array.filter(p => p.published)` | `Post::where('published', true)->get()` |
| `array.map(p => p.title)` | `Post::pluck('title')` |
| `array.length` | `Post::count()` |
| `array.sort(...)` | `Post::orderBy('field')->get()` |
| `array.slice(0, 10)` | `Post::limit(10)->get()` |
| Faker.js | Laravel Faker (`fake()`) |
| TypeScript `interface User` | Eloquent Model + міграція |
| Node.js REPL | `php artisan tinker` |

---

## ✅ Самоперевірка

- [ ] Створив модель + міграцію + контролер однією командою
- [ ] Запустив міграцію — таблиця `posts` існує
- [ ] У Tinker створив, прочитав, оновив, видалив запис
- [ ] Згенерував 20 постів через factory
- [ ] Список постів відображається на `/posts`
- [ ] Розумієш, чим міграція відрізняється від моделі
- [ ] Знаєш, навіщо `$fillable`
- [ ] Знаєш різницю між `migrate`, `migrate:rollback`, `migrate:fresh`
- [ ] Можеш у Tinker зробити `where`, `orderBy`, `limit`

---

## 🐛 Часті помилки в Part 4

| Помилка | Причина | Фікс |
|---|---|---|
| `MassAssignmentException` | Поле не в `$fillable` | Додай у `protected $fillable = [...]` |
| `SQLSTATE no such table: posts` | Не запустив міграції | `php artisan migrate` |
| `SQLSTATE no such column` | Стара структура | `php artisan migrate:fresh` (видалить дані) |
| `Class 'App\Models\Post' not found` | Забув `use` | Додай `use App\Models\Post;` |
| Tinker не бачить новий код | Кеш у відкритому Tinker | Вийди (`exit`) і відкрий заново |
| Зміни в міграції не підхоплюються | Міграція вже запущена | `migrate:rollback` потім `migrate` |

---

## 💬 Коли писати мені в чат

- **"Готово, перевір"** — після кроку 8
- **"Як додати поле X до існуючої таблиці?"** — нова міграція з `Schema::table` (`add_xxx_to_posts_table`)
- **"Помилка міграції"** — з повним текстом
- **"Можу йти на Part 5?"** — після самоперевірки

---

## 🗺️ Що ти побудував — велика картина

**Три окремі речі, які легко переплутати:**

```
Міграція                        Model                         Eloquent-запит
(схема таблиці)                 (PHP-клас)                    (операція з даними)

database/migrations/            app/Models/Post.php           PostController
create_posts_table.php                                        
                                                              
Schema::create('posts', fn =>   class Post extends Model      Post::latest()->get()
  $table->id()             →    {                        →    Post::create([...])
  $table->string('title')         protected $fillable =       Post::find(5)
  $table->text('content')           ['title', 'content'];     $post->update([...])
  $table->timestamps()          }                             $post->delete()
)

"Як виглядає таблиця"           "PHP-об'єкт = рядок БД"       "Запит до БД"
запускається один раз           існує завжди у коді           виконується при запиті
```

**$fillable — whitelist, а не формальність:**

```
$request->all()  →  ['title' => '...', 'content' => '...', 'is_admin' => true]
                                                              ↑ хакер додав
Post::create($request->all())

БЕЗ $fillable → всі поля запишуться ← НЕБЕЗПЕЧНО
З $fillable = ['title', 'content'] → is_adminігнорується ← БЕЗПЕЧНО
```

**Factory vs Seeder — одне речення:**
- **Factory** — "як зробити один об'єкт" (шаблон, юзаєш у тестах і Tinker)
- **Seeder** — "запусти заповнення для свіжої БД" (викликає factory масово)

**Tinker — твій найшвидший спосіб дебажити:**
Замість того щоб клікати по UI 5 разів — `php artisan tinker` → `Post::where(...)` → отримав відповідь за 3 секунди.

---

## ➡️ Далі: [Part 5 — Повний CRUD на Blade](part-05-crud-blade.md)

Тепер зробимо повний CRUD: створення, перегляд, редагування, видалення постів. Ще на Blade — щоб відчути голий Laravel перед переходом на Vue.
