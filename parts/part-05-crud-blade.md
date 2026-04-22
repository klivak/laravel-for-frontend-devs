# Part 5: Повний CRUD на Blade

> **Roadmap:** Модуль 3
> **Час:** 2–3 год
> **Prereq:** Part 4 пройдена

---

## 🎯 Мета частини

Після Part 5 ти будеш:
- Робити повний CRUD: створення, читання, оновлення, видалення
- Використовувати resource controller і resource routes
- Валідувати дані через Form Request
- Користуватись Route Model Binding
- Розуміти CSRF, redirect, flash-повідомлення

---

## 🧠 Важливо! Що ти насправді вчиш у цій частині (а що — викинеш)

Тебе можуть здивувати: "ми робимо повний CRUD на Blade, а в Part 7b викидаємо це і переписуємо на Vue. Це що, марна робота?" — **ні, не марна.** Ось чому.

### ✅ Що **зберігається** після Part 7b (і з тобою назавжди)

Ці концепти переюзовуються ВСЮДИ в Laravel-проєктах:

| Концепт | Файл/місце | Чому важливо |
|---|---|---|
| **Resource Controller (7 методів)** | `PostController.php` | Конвенція: index/create/store/show/edit/update/destroy — стандарт Laravel. У 95% випадків ти будеш писати саме так. |
| **Resource Routes** | `Route::resource('posts', ...)` | Один рядок = 7 маршрутів. У Part 7b залишається без змін. |
| **Form Request** | `StorePostRequest`, `UpdatePostRequest` | Валідація окремо від контролера. У Vue-світі це теж буде працювати — тільки помилки прийдуть у `form.errors`. |
| **Route Model Binding** | `public function show(Post $post)` | Магія: Laravel сам знаходить пост по `{post}` з URL. Працює і з Blade, і з Vue. |
| **CSRF mindset** | `@csrf` директива | У Vue не пишеш руками — але треба знати, що воно існує. |
| **Redirect + flash messages** | `redirect()->with('success', ...)` | У Inertia це теж працює — flash приходить через shared data у Vue. |
| **Структура контролер-метода** | `validate → save → redirect` | Це паттерн на все життя. |

### ❌ Що **викидається** в Part 7b

| Викидається | Заміняється на |
|---|---|
| Файли `resources/views/posts/*.blade.php` | Vue-сторінки в `resources/js/Pages/Posts/*.vue` |
| `@csrf`, `@method('PUT')`, `@error('field')` директиви | Inertia робить це автоматично через `useForm` |
| `<form action="..." method="POST">` | `<form @submit.prevent="form.post(...)">` |

**Контролери — НЕ викидаються.** Тільки в `index()`, `show()` тощо змінюємо `view(...)` на `Inertia::render(...)`. Решта — та сама.

### 🎯 Mental shift при роботі з Part 5

- **Не вкладай душу в стилі Blade-форм.** UI з Part 5 ти все одно перепишеш. Зроби, щоб працювало — без перфекціонізму.
- **Вкладай душу в Form Request, контролери, валідацію.** Це залишиться з тобою.
- **Якщо нудно з Blade-синтаксисом** — це нормально. Потерпи 2–3 год. У Part 6+ повернешся в рідний Vue-світ.

> 💡 **TL;DR:** Part 5 = "відчути голий Laravel". Викидаємо тільки UI. Бекенд-логіка (контролери + Form Request + маршрути) — основа всього проєкту.

---

## 📚 Теорія (~30 хв)

### Resource controller — стандартні 7 методів

Коли робиш CRUD над якоюсь сутністю, у Laravel є конвенція — 7 стандартних методів:

| HTTP метод | URL | Controller-метод | Що робить |
|---|---|---|---|
| GET | `/posts` | `index` | список усіх |
| GET | `/posts/create` | `create` | форма створення |
| POST | `/posts` | `store` | зберегти новий |
| GET | `/posts/{post}` | `show` | один пост |
| GET | `/posts/{post}/edit` | `edit` | форма редагування |
| PUT/PATCH | `/posts/{post}` | `update` | оновити |
| DELETE | `/posts/{post}` | `destroy` | видалити |

### Resource routes

Замість писати 7 маршрутів вручну:
```php
Route::resource('posts', PostController::class);
```

Один рядок створює всі 7. Перевір через `php artisan route:list`.

### Form Request (must-have!)

**Чому окремий клас, а не валідація в контролері?**

Можна валідувати прямо в контролері: `$request->validate(['title' => 'required'])`. Працює. Але — погано масштабується. Ось чому виносять у Form Request:

1. **Reusable** — ті самі правила для `store` і `update` без копіпасти
2. **Тонкий контролер** — контролер диригує, а не валідує. Легше читати.
3. **Авторизація поряд із валідацією** — `authorize()` метод вирішує "чи має право юзер відправити цей запит"
4. **Кастомні повідомлення в одному місці** — методи `messages()`, `attributes()`
5. **Тестується окремо** — можна юніт-тест на правила валідації

**Аналогія Vue:** як винести Zod / Yup схему в окремий файл `schemas/postSchema.ts`, замість inline-валідації в `<script setup>`. Той самий принцип "правила окремо від UI".

Створи окремий клас:

```bash
php artisan make:request StorePostRequest
```

```php
class StorePostRequest extends FormRequest
{
    public function authorize(): bool
    {
        return true; // потім тут будуть перевірки прав
    }

    public function rules(): array
    {
        return [
            'title' => ['required', 'string', 'max:255'],
            'content' => ['required', 'string', 'min:10'],
        ];
    }
}
```

У контролері:
```php
public function store(StorePostRequest $request)
{
    Post::create($request->validated());
    return redirect()->route('posts.index')->with('success', 'Post created');
}
```

**Якщо валідація провалилась** — Laravel автоматично:
- Поверне 422 (для AJAX)
- Або редіректне назад із помилками + старими значеннями (для звичайних форм)

### Route Model Binding

Замість писати:
```php
public function show($id)
{
    $post = Post::findOrFail($id);
    return view('posts.show', ['post' => $post]);
}
```

Можна так:
```php
public function show(Post $post)  // Laravel сам знайде Post по {post} з URL
{
    return view('posts.show', ['post' => $post]);
}
```

Працює, бо параметр у URL має таку саму назву (`{post}`), а в методі — type-hint `Post`.

### CSRF-токен

Кожна форма (POST/PUT/DELETE) у Laravel **має містити CSRF-токен**. У Blade — це `@csrf`:

```blade
<form method="POST" action="...">
    @csrf
    <!-- поля -->
</form>
```

Без токена → 419 Page Expired.

Для PUT/DELETE форми треба ще `@method`:

```blade
<form method="POST" action="{{ route('posts.update', $post) }}">
    @csrf
    @method('PUT')
    <!-- поля -->
</form>
```

(HTML-форми не підтримують PUT/DELETE — Laravel робить трюк з прихованим полем `_method`.)

### Flash messages

```php
return redirect()->route('posts.index')->with('success', 'Post created!');
```

У Blade:
```blade
@if (session('success'))
    <div class="alert">{{ session('success') }}</div>
@endif
```

`session('success')` доступний **один раз** після редіректа, потім зникає.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Заміни маршрут на resource route

У `routes/web.php`:

```php
use App\Http\Controllers\PostController;

Route::resource('posts', PostController::class);
```

Видали попередній `Route::get('/posts', ...)`.

**Перевір:** `php artisan route:list --except-vendor` → побачиш 7 маршрутів для posts.

---

### Крок 2. Створи Form Requests

```bash
php artisan make:request StorePostRequest
php artisan make:request UpdatePostRequest
```

`StorePostRequest.php`:
```php
public function authorize(): bool
{
    return true;
}

public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:255'],
        'content' => ['required', 'string', 'min:10'],
    ];
}
```

`UpdatePostRequest.php` — той самий код. (Поки що однакові, потім розійдуться.)

---

### Крок 3. Заповни всі 7 методів контролера

Відкрий `app/Http/Controllers/PostController.php`:

```php
<?php

namespace App\Http\Controllers;

use App\Http\Requests\StorePostRequest;
use App\Http\Requests\UpdatePostRequest;
use App\Models\Post;

class PostController extends Controller
{
    public function index()
    {
        return view('posts.index', [
            'posts' => Post::latest()->get(),
        ]);
    }

    public function create()
    {
        return view('posts.create');
    }

    public function store(StorePostRequest $request)
    {
        Post::create($request->validated());
        return redirect()->route('posts.index')->with('success', 'Пост створено!');
    }

    public function show(Post $post)
    {
        return view('posts.show', ['post' => $post]);
    }

    public function edit(Post $post)
    {
        return view('posts.edit', ['post' => $post]);
    }

    public function update(UpdatePostRequest $request, Post $post)
    {
        $post->update($request->validated());
        return redirect()->route('posts.show', $post)->with('success', 'Оновлено!');
    }

    public function destroy(Post $post)
    {
        $post->delete();
        return redirect()->route('posts.index')->with('success', 'Видалено!');
    }
}
```

---

### Крок 4. Зроби базовий лейаут

Створи `resources/views/layouts/app.blade.php`:

```blade
<!DOCTYPE html>
<html>
<head>
    <title>@yield('title', 'Blog')</title>
    <style>
        body { font-family: sans-serif; max-width: 800px; margin: 2rem auto; padding: 0 1rem; }
        .alert { background: #d1fae5; padding: 1rem; border-radius: 4px; margin-bottom: 1rem; }
        .error { color: red; font-size: 0.9rem; }
        input, textarea { display: block; width: 100%; padding: 0.5rem; margin: 0.5rem 0; }
        button { padding: 0.5rem 1rem; cursor: pointer; }
    </style>
</head>
<body>
    @if (session('success'))
        <div class="alert">{{ session('success') }}</div>
    @endif

    @yield('content')
</body>
</html>
```

---

### Крок 5. Список постів (index)

`resources/views/posts/index.blade.php`:

```blade
@extends('layouts.app')
@section('title', 'Пости')

@section('content')
    <h1>Усі пости</h1>
    <a href="{{ route('posts.create') }}">+ Новий пост</a>

    <ul>
        @forelse ($posts as $post)
            <li>
                <a href="{{ route('posts.show', $post) }}">{{ $post->title }}</a>
                <small>— {{ $post->created_at->diffForHumans() }}</small>
            </li>
        @empty
            <li>Поки що немає постів.</li>
        @endforelse
    </ul>
@endsection
```

---

### Крок 6. Сторінка одного поста (show)

`resources/views/posts/show.blade.php`:

```blade
@extends('layouts.app')
@section('title', $post->title)

@section('content')
    <a href="{{ route('posts.index') }}">← Назад</a>
    <h1>{{ $post->title }}</h1>
    <p>{{ $post->content }}</p>
    <small>Створено: {{ $post->created_at->format('d.m.Y H:i') }}</small>

    <hr>
    <a href="{{ route('posts.edit', $post) }}">Редагувати</a>

    <form method="POST" action="{{ route('posts.destroy', $post) }}" onsubmit="return confirm('Точно видалити?')">
        @csrf
        @method('DELETE')
        <button type="submit">Видалити</button>
    </form>
@endsection
```

---

### Крок 7. Форма створення (create)

`resources/views/posts/create.blade.php`:

```blade
@extends('layouts.app')
@section('title', 'Новий пост')

@section('content')
    <h1>Новий пост</h1>

    <form method="POST" action="{{ route('posts.store') }}">
        @csrf

        <label>Заголовок:</label>
        <input type="text" name="title" value="{{ old('title') }}">
        @error('title')
            <div class="error">{{ $message }}</div>
        @enderror

        <label>Контент:</label>
        <textarea name="content" rows="10">{{ old('content') }}</textarea>
        @error('content')
            <div class="error">{{ $message }}</div>
        @enderror

        <button type="submit">Створити</button>
    </form>
@endsection
```

**Що тут важливо:**
- `@csrf` — обов'язково
- `old('title')` — повертає старе значення, якщо валідація провалилась
- `@error('field') ... @enderror` — показує помилку валідації

---

### Крок 8. Форма редагування (edit)

`resources/views/posts/edit.blade.php`:

```blade
@extends('layouts.app')
@section('title', 'Редагування')

@section('content')
    <h1>Редагувати пост</h1>

    <form method="POST" action="{{ route('posts.update', $post) }}">
        @csrf
        @method('PUT')

        <label>Заголовок:</label>
        <input type="text" name="title" value="{{ old('title', $post->title) }}">
        @error('title')
            <div class="error">{{ $message }}</div>
        @enderror

        <label>Контент:</label>
        <textarea name="content" rows="10">{{ old('content', $post->content) }}</textarea>
        @error('content')
            <div class="error">{{ $message }}</div>
        @enderror

        <button type="submit">Зберегти</button>
    </form>
@endsection
```

> Зверни увагу: `old('title', $post->title)` — якщо є old (після failed validation), бере його, інакше — поточне значення поста.

---

### Крок 9. Перевір усе

1. `https://blog-app.test/posts` — список
2. Натисни "+ Новий пост" — форма створення
3. Спробуй submit з порожніми полями — мають з'явитися помилки
4. Запиши title і content (10+ символів) — пост створиться, ти побачиш зелене повідомлення
5. Клікни на пост — побачиш сторінку
6. Натисни "Редагувати" — змінюй
7. Натисни "Видалити" — підтверди — зникне

---

### Крок 10. Дебаг-інструменти

```php
// У контролері — подивись що приходить
public function store(StorePostRequest $request)
{
    dd($request->all()); // зупинить виконання і виведе всі поля
}

// Або без зупинки
public function store(StorePostRequest $request)
{
    dump($request->all());
    Post::create($request->validated());
    // ...
}

// У логи
use Illuminate\Support\Facades\Log;
Log::info('Створюємо пост', ['data' => $request->all()]);
// Лог у storage/logs/laravel.log
```

---

## 🧠 Аналогії для Vue-розробника

| Vue світ | Laravel CRUD |
|---|---|
| `axios.get('/posts')` | `index()` метод контролера |
| `axios.post('/posts', data)` | `store()` + Form Request |
| Локальна валідація схемою | Form Request `rules()` |
| `errors.title` | `@error('title')` + `$errors->first('title')` |
| Toast-нотифікації | flash messages (`session('success')`) |
| `confirm()` перед видаленням | `onsubmit="return confirm(...)"` |
| Назад до списку після save | `redirect()->route(...)` |

---

## ✅ Самоперевірка

- [ ] Усі 7 CRUD-операцій працюють
- [ ] Створення без полів → показуються помилки під полями
- [ ] Після створення/оновлення є flash-повідомлення
- [ ] Видалення вимагає підтвердження
- [ ] Розумієш різницю `Route::get(...)` vs `Route::resource(...)`
- [ ] Розумієш Route Model Binding
- [ ] Знаєш, навіщо `@csrf` і `@method('PUT')`
- [ ] Розумієш, що робить `old(...)` у формі
- [ ] Можеш пояснити, чому валідація — окремий клас (Form Request)

---

## 🐛 Часті помилки в Part 5

| Помилка | Причина | Фікс |
|---|---|---|
| `419 Page Expired` | Немає `@csrf` у формі | Додай |
| `405 Method Not Allowed` | Немає `@method('PUT')` для оновлення | Додай |
| Валідація мовчки не працює | Не type-hinted FormRequest | Type-hint `StorePostRequest $request` |
| Помилки не показуються | Немає `@error('field')` у view | Додай |
| `MassAssignmentException` | Поле не в `$fillable` | Додай у модель |
| Старі значення зникають | Не використав `old('field')` | `value="{{ old('field') }}"` |
| `404 Not Found` для пости | Resource route не зареєстрований | `Route::resource(...)` |

---

## 💬 Коли писати мені в чат

- **"Готово, перевір CRUD"** — після кроку 9
- **"Як додати ще одне поле до поста?"** — нова міграція + оновити `$fillable` + view + Form Request
- **"Помилка X"** — з повним текстом

---

## 🗺️ Що ти щойно побудував — велика картина

Уяви HTTP-запит як посилку, яка проходить через конвеєр:

```
Браузер
  │
  ▼
routes/web.php          ← один рядок Route::resource() = 7 URL-маршрутів
  │
  ▼
PostController          ← диспетчер: який метод викликати?
  │
  ├── index()   GET /posts          → отримати всі → передати у view
  ├── create()  GET /posts/create   → просто показати форму
  ├── store()   POST /posts         → валідація → зберегти → redirect
  ├── show()    GET /posts/{post}   → знайти один → показати
  ├── edit()    GET /posts/{post}/edit → форма з даними
  ├── update()  PUT /posts/{post}   → валідація → оновити → redirect
  └── destroy() DELETE /posts/{post} → видалити → redirect
  │
  ▼
Form Request            ← окремий клас лише для валідації (StorePostRequest / UpdatePostRequest)
  │                        якщо не пройшла → автоматично redirect назад з $errors
  ▼
Eloquent Model          ← Post::create() / $post->update() / $post->delete()
  │                        $fillable захищає від масового призначення
  ▼
Blade view              ← @extends + @section = шаблонізація
                           old('field') = відновити значення після помилки
                           @error('field') = показати помилку під полем
                           @csrf / @method('PUT') = безпека форм
```

**Чому це так влаштовано?**

- **Route Model Binding** — Laravel сам робить `Post::findOrFail($id)` замість тебе, ти отримуєш готовий `$post`
- **Form Request** — валідація поза контролером, бо контролер повинен лише диспетчеризувати, а не перевіряти дані
- **`@csrf`** — прихований токен у формі, захист від підробки запитів з інших сайтів
- **`@method('PUT')`** — HTML-форми вміють лише GET/POST, Laravel читає прихований `_method` і маршрутизує як PUT/DELETE
- **Flash messages** — дані живуть рівно один запит, ідеально для "Пост збережено!"

**Що залишиться з тобою назавжди:** контролер, маршрути, Form Request, Eloquent, flash.
**Що зміниться в Part 7b:** Blade-в'юхи заміняться на Vue-компоненти через Inertia.

---

## ➡️ Далі: [Part 6 — Auth через Breeze](part-06-auth-breeze.md)

Тепер додамо реєстрацію, логін, захист сторінок. Заодно поставимо Vue + Inertia + Tailwind — і нарешті почнемо переходити в твій рідний фронтенд-світ.
