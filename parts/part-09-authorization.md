# Part 9: Авторизація (хто що може робити)

> **Roadmap:** Модуль 7
> **Час:** 1–2 год
> **Prereq:** Part 8 пройдена

---

## 🎯 Мета частини

Після Part 9:
- Тільки автор може редагувати/видаляти свій пост
- Тільки автор коментаря може видалити коментар
- Кнопки "Edit/Delete" приховані для не-власників
- Чужий юзер отримує 403 при спробі обійти UI
- Маєш Policy для постів і коментарів

> ⚠️ **Authentication ≠ Authorization.**
> - Authentication ("автентифікація") = "хто ти?" (логін)
> - Authorization ("авторизація") = "що тобі дозволено?" (правила)

---

## 📚 Теорія (~15 хв)

### Policy vs Middleware — у чому різниця (часта плутанина)

| | Middleware (`auth`) | Policy |
|---|---|---|
| **Питання** | "Чи маєш ти право взагалі тут бути?" | "Чи маєш ти право робити це з ЦІЄЮ моделлю?" |
| **Приклад** | "Залогінений?" | "Це твій пост?" |
| **Де живе** | `app/Http/Middleware/` + бекенд `bootstrap/app.php` | `app/Policies/` |
| **Коли спрацьовує** | До контролера — як охоронець на вході | Усередині контролера або в Vue, для конкретного об'єкта |
| **Аналогія Vue** | `router.beforeEach` — пускати чи ні на маршрут | Computed `canEdit(item)` — для конкретного запису |

**Коротко:** middleware — про **маршрут**, Policy — про **конкретний об'єкт**.

### Чому Policy, а не `if` у контролері

Класична пастка фронтендера — пише так:
```php
public function update(...)
{
    if ($post->user_id !== auth()->id()) {
        abort(403);
    }
    // ...
}
```

Працює, але:
- Логіка прав розкидана по всіх контролерах
- Дублюється
- Немає одного місця, де подивитись "хто що може"
- Не масштабується (а якщо ще ролі додаси?)

**Правильний спосіб — Policy:**
- Один клас `PostPolicy`, де всі правила
- Виклик `$this->authorize('update', $post)` — Laravel сам перевірить
- Якщо немає прав — кидає 403 автоматично
- Працює як для Laravel-запитів, так і для Vue (`<button v-if="canEdit">`)

### Структура Policy

```php
class PostPolicy
{
    public function update(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }

    public function delete(User $user, Post $post): bool
    {
        return $user->id === $post->user_id;
    }
}
```

Метод `update` буде викликатись, коли робиш `$this->authorize('update', $post)`.

### Як показати/сховати кнопки у Vue

Підхід: контролер передає у props булеві значення "що може юзер":

```php
return Inertia::render('Posts/Show', [
    'post' => $post,
    'can' => [
        'update' => $request->user()?->can('update', $post) ?? false,
        'delete' => $request->user()?->can('delete', $post) ?? false,
    ],
]);
```

У Vue:
```vue
<button v-if="can.update" @click="...">Edit</button>
<button v-if="can.delete" @click="...">Delete</button>
```

> ⚠️ Сховати кнопку — це UX. Реальний захист — у контролері (`authorize`). UI можна обійти DevTools-ом.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Створи Policy для Post

```bash
php artisan make:policy PostPolicy --model=Post
```

Відкрий `app/Policies/PostPolicy.php`. Замініть методи `update` і `delete`:

```php
public function update(User $user, Post $post): bool
{
    return $user->id === $post->user_id;
}

public function delete(User $user, Post $post): bool
{
    return $user->id === $post->user_id;
}
```

> Інші методи (`viewAny`, `view`, `create`, `restore`, `forceDelete`) поки залиш — за замовчуванням повернуть `false`, але ми ними не користуємось.

---

### Крок 2. Додай `authorize` у PostController

```php
public function edit(Post $post)
{
    $this->authorize('update', $post);

    return Inertia::render('Posts/Edit', [
        'post' => $post,
    ]);
}

public function update(UpdatePostRequest $request, Post $post)
{
    $this->authorize('update', $post);

    $post->update($request->validated());
    return redirect()->route('posts.show', $post)->with('success', 'Оновлено!');
}

public function destroy(Post $post)
{
    $this->authorize('delete', $post);

    $post->delete();
    return redirect()->route('posts.index')->with('success', 'Видалено!');
}
```

> ⚠️ **Звідки взявся `$this->authorize(...)`?** Це метод з trait `AuthorizesRequests`. У Laravel 10 і раніше базовий `Controller` його підключав сам. У Laravel 12 — ні. Тому треба додати руками.
>
> Відкрий `app/Http/Controllers/Controller.php`. Якщо там голий клас — додай:
> ```php
> use Illuminate\Foundation\Auth\Access\AuthorizesRequests;
> abstract class Controller {
>     use AuthorizesRequests;
> }
> ```
>
> **Як `authorize('update', $post)` знає про `PostPolicy`?** Магія через convention: Laravel бачить, що `$post` — це `Post`, шукає клас `PostPolicy` в `app/Policies/` і викликає метод `update`. Це називається auto-discovery (нічого не треба реєструвати вручну).

> 💡 **Альтернативи `$this->authorize(...)` у Laravel 11/12 (сучасні підходи):**
>
> 1. **`Gate::authorize(...)` фасад** — не треба trait на контролері, працює звідусіль:
>    ```php
>    use Illuminate\Support\Facades\Gate;
>    public function update(UpdatePostRequest $request, Post $post) {
>        Gate::authorize('update', $post);
>        // ...
>    }
>    ```
> 2. **Middleware у маршруті** — чистий контролер, правила в `routes/web.php`:
>    ```php
>    Route::put('/posts/{post}', [PostController::class, 'update'])
>        ->middleware('can:update,post');
>    ```
> 3. **Form Request `authorize()` метод** — переносиш перевірку туди, де вона природно живе (разом з валідацією):
>    ```php
>    // UpdatePostRequest.php
>    public function authorize(): bool {
>        return $this->user()->can('update', $this->route('post'));
>    }
>    ```
>
> Усі три варіанти — сучасні й живі в документації. `$this->authorize()` (з trait) теж працює і часто зустрічається в туторіалах — тому залишаємо його в роадмепі. Але знай, що є опції, і коли побачиш їх у чужому коді — не лякайся.

**Перевір:**
1. Залогінься як юзер A
2. Створи пост
3. Залогінься як юзер B (зареєструй другого)
4. Спробуй вручну зайти на `/posts/{slug}/edit` чужого поста → отримаєш 403

---

### Крок 3. Передавай `can` у props

У `PostController@show`:

```php
public function show(Post $post)
{
    $post->load('user', 'comments.user');

    return Inertia::render('Posts/Show', [
        'post' => $post,
        'can' => [
            'update' => request()->user()?->can('update', $post) ?? false,
            'delete' => request()->user()?->can('delete', $post) ?? false,
        ],
    ]);
}
```

У `PostController@index` поки що не треба — там немає кнопок edit/delete.

---

### Крок 4. Сховай кнопки у Vue

`Pages/Posts/Show.vue`:

```vue
<script setup>
// ...
const props = defineProps({
  post: Object,
  can: Object,
})
</script>

<template>
  <!-- ... -->

  <div class="flex gap-3 mt-8">
    <Link
      v-if="can.update"
      :href="route('posts.edit', post.id)"
      class="bg-gray-200 px-4 py-2 rounded hover:bg-gray-300"
    >
      Редагувати
    </Link>
    <button
      v-if="can.delete"
      @click="destroy"
      class="bg-red-600 text-white px-4 py-2 rounded hover:bg-red-700"
    >
      Видалити
    </button>
  </div>
</template>
```

**Перевір:** на чужому пості кнопки Edit/Delete не показуються.

---

### Крок 5. Те саме для коментарів

```bash
php artisan make:policy CommentPolicy --model=Comment
```

`app/Policies/CommentPolicy.php`:

```php
public function delete(User $user, Comment $comment): bool
{
    return $user->id === $comment->user_id;
}
```

У `CommentController` додай імпорт і метод destroy:

```php
use App\Models\Comment;  // ← додай нагорі файлу

public function destroy(Comment $comment)
{
    $this->authorize('delete', $comment);

    $comment->delete();
    return back()->with('success', 'Коментар видалено');
}
```

У `routes/web.php` (всередині auth-групи):

```php
Route::delete('/comments/{comment}', [CommentController::class, 'destroy'])
    ->name('comments.destroy');
```

У `Pages/Posts/Show.vue` біля кожного коментаря:

```vue
<script setup>
import { usePage, useForm, router } from '@inertiajs/vue3'
import { computed } from 'vue'

const currentUserId = computed(() => usePage().props.auth.user?.id)

const deleteComment = (id) => {
  if (!confirm('Видалити коментар?')) return
  router.delete(route('comments.destroy', id))
}
</script>
```

```vue
<li v-for="comment in post.comments" :key="comment.id" class="...">
  <p class="text-sm">{{ comment.body }}</p>
  <div class="flex justify-between items-center mt-1">
    <p class="text-xs text-gray-500">
      {{ comment.user.name }} · {{ new Date(comment.created_at).toLocaleString() }}
    </p>
    <button
      v-if="comment.user_id === currentUserId"
      @click="deleteComment(comment.id)"
      class="text-xs text-red-600 hover:underline"
    >
      Видалити
    </button>
  </div>
</li>
```

> Зверни увагу: для коментарів я перевіряю прямо у Vue (`comment.user_id === currentUserId`). Це швидше, ніж посилати `can` для кожного коментаря. Контролер усе одно перевіряє через Policy.

---

### Крок 6. Захисти створення коментарів

Гість не повинен мати можливості коментувати. Перевір, що `comments.store` маршрут — у `auth` групі:

```php
Route::middleware('auth')->group(function () {
    Route::resource('posts', PostController::class);
    Route::post('/posts/{post}/comments', [CommentController::class, 'store'])
        ->name('comments.store');
    Route::delete('/comments/{comment}', [CommentController::class, 'destroy'])
        ->name('comments.destroy');
});
```

---

### Крок 7. Перевір усе

**Сценарій 1 — автор:**
1. Залогінься як юзер A
2. Створи пост
3. На сторінці поста → кнопки Edit і Delete видно
4. Створи коментар → кнопка "Видалити" біля свого коментаря

**Сценарій 2 — інший юзер:**
1. Logout, залогінься як B
2. Зайди на пост юзера A → кнопок Edit/Delete немає
3. Створи свій коментар → бачиш "Видалити" біля свого, не біля чужих
4. Спробуй вручну `/posts/<A's id>/edit` → 403 Forbidden

**Сценарій 3 — гість:**
1. Logout
2. Спробуй `/posts` → редірект на `/login`

---

## 🧠 Аналогії для Vue-розробника

| Vue світ | Laravel Authorization |
|---|---|
| Hide/show button через v-if | `v-if="can.update"` (з props) |
| Pinia getter `canEdit(post)` | Policy метод `update(User, Post)` |
| Перевірка ролей у navigation guard | `authorize` у контролері + middleware |
| Throw на API без прав | `$this->authorize(...)` → 403 |

---

## ✅ Самоперевірка

- [ ] Чужий юзер не може потрапити на `/posts/{slug}/edit` (отримує 403)
- [ ] Кнопки Edit/Delete не показуються чужим юзерам
- [ ] Тільки автор коментаря може його видалити
- [ ] Гість не може створювати коментарі
- [ ] Розумієш різницю Authentication vs Authorization
- [ ] Знаєш, чому Policy краща за `if` у контролері
- [ ] Розумієш, що сховати кнопку через `v-if` — це UX, реальний захист на сервері

---

## 🐛 Часті помилки в Part 9

| Помилка | Причина | Фікс |
|---|---|---|
| `Method authorize does not exist` | Базовий Controller без `AuthorizesRequests` | Додай trait у `app/Http/Controllers/Controller.php` |
| Policy не спрацьовує | Назва моделі в `--model=X` неправильна | Перевір `php artisan make:policy ...` |
| 403 для свого ж поста | Логіка в Policy неправильна | Перевір `$user->id === $post->user_id` |
| `can` завжди false у Vue | Юзер не залогінений (`?->can()`) | Перевір `auth()->user()` чи існує |
| Кнопка показується чужим | Не передав `can` у props | Додай у `Inertia::render(..., ['can' => ...])` |
| Будь-хто може видалити через DevTools | Думав, що сховати кнопку = захист | Додай `authorize` у контролер |

---

## 💬 Коли писати мені в чат

- **"Готово, перевір авторизацію"** — після кроку 7
- **"Хочу додати ролі (admin/user)"** — окрема велика тема, обговоримо
- **"Помилка 403 для свого ж поста"** — скинь Policy + контролер
- **"Можу йти на Part 10?"**

---

## 🗺️ Що ти побудував — велика картина

**Authentication vs Authorization — два рівні захисту:**

```
Рівень 1: Authentication (Middleware 'auth')
─────────────────────────────────────────────
"Хто ти?"
Незалогінений → redirect /login
Залогінений → пропускає далі

Рівень 2: Authorization (Policy)
─────────────────────────────────────────────
"Що тобі дозволено робити з ЦИМ об'єктом?"
Залогінений, але чужий пост → 403 Forbidden
Залогінений + свій пост → пропускає далі
```

**Захист — двошаровий (важливо!):**

```
Сервер                               Vue (UX)
──────────────────────────────────────────────────────
PostController@edit():               Posts/Show.vue:
  $this->authorize('update', $post)    <button v-if="can.update">Edit</button>
  → 403 якщо не власник                → кнопка прихована для чужих

Реальний захист                      Зручність для юзера
(навіть якщо обійти через DevTools)  (не показуємо те, чого не можна)
```

**Як `authorize('update', $post)` знає про `PostPolicy`:**
Laravel бачить, що `$post` — це `Post` → автоматично знаходить `PostPolicy` в `app/Policies/` → викликає метод `update(User $user, Post $post)`. Нічого реєструвати вручну не треба (auto-discovery).

**Передача `can` у Vue-пропси:**
```php
'can' => [
    'update' => request()->user()?->can('update', $post) ?? false,
]
```
Контролер передає булеві значення — Vue не знає про Policy, просто рендерить за умовою.

---

## ➡️ Далі: [Part 10 — Полірування (фініш проєкту)](part-10-polishing.md)

Останній модуль. Додамо pagination, кращий UX, empty/loading states. Доведемо блог до стану "не соромно показати".
