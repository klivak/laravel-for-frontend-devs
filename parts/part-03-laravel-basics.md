# Part 3: Laravel базова механіка (routes, controllers, views)

> **Roadmap:** Модуль 1
> **Час:** 2–3 год
> **Prereq:** Part 1 + Part 2 пройдені

---

## 🎯 Мета частини

Після Part 3 ти будеш:
- Розуміти потік запиту в Laravel: Browser → Route → Controller → View → Browser
- Створювати маршрути (прості, з параметрами, named)
- Створювати контролери і їхні методи
- Передавати дані з контролера у view (поки що Blade)
- Користуватися Tinker для швидких експериментів

---

## 📚 Теорія (~30 хв)

### Структура папок Laravel 12

Відкрий проєкт у редакторі. Ось що тобі треба знати:

```
blog-app/
├── app/
│   ├── Http/
│   │   ├── Controllers/   ← тут живуть контролери
│   │   └── Middleware/    ← middleware
│   ├── Models/            ← Eloquent-моделі
│   └── Providers/
├── bootstrap/
│   └── app.php            ← конфіг middleware (заміна Kernel.php у Laravel 12)
├── config/                ← конфіги (app, database, mail тощо)
├── database/
│   ├── migrations/        ← схема БД
│   ├── factories/         ← фейкові дані
│   └── seeders/           ← заповнення БД
├── public/                ← entry-point: index.php + публічні файли
├── resources/
│   ├── css/
│   ├── js/                ← Vue-код (буде у Part 6+)
│   └── views/             ← Blade-шаблони
├── routes/
│   ├── web.php            ← основні маршрути (твій робочий файл)
│   ├── console.php        ← кастомні artisan-команди
│   └── (api.php з'явиться, якщо запустиш `php artisan install:api`)
├── storage/               ← логи, кеш, сесії, завантажені файли
└── tests/
```

> ⚠️ У Laravel 12 **немає** `app/Http/Kernel.php`. Усі middleware і exception handling — у `bootstrap/app.php`. Якщо побачиш туторіал, що каже "відкрий Kernel.php" — це Laravel 10 або старіше, ігноруй.

### Життєвий цикл запиту

```
1. Browser шле запит  → public/index.php
2. index.php стартує Laravel
3. Laravel дивиться у routes/web.php — який Route підходить?
4. Запускає Middleware (наприклад, перевіряє auth)
5. Викликає Controller-метод
6. Controller робить роботу: дістає дані з БД через Model
7. Controller повертає View (Blade-шаблон) із даними
8. Laravel рендерить Blade у HTML
9. HTML летить браузеру
```

### Routes (маршрути)

Файл: `routes/web.php`

**Базовий синтаксис:**
```php
use Illuminate\Support\Facades\Route;

Route::get('/hello', function () {
    return 'Привіт, бекенд!';
});
```

**З контролером:**
```php
use App\Http\Controllers\PostController;

Route::get('/posts', [PostController::class, 'index']);
```

**З параметром:**
```php
Route::get('/posts/{id}', [PostController::class, 'show']);
```

**Named route (рекомендую завжди):**
```php
Route::get('/posts', [PostController::class, 'index'])->name('posts.index');
```

Тоді в інших місцях замість строки `/posts` пишеш `route('posts.index')`. Якщо колись поміняєш URL — нічого ламати не треба.

**Аналогія Vue:** це як `name: 'PostsIndex'` у Vue Router — посилаєшся за іменем, не за URL.

### Sidebar: що таке `Route::` і чому через `::`

Помітив — пишемо `Route::get(...)`, а не `route.get(...)` чи `new Route()`? Це **Facade** — патерн Laravel.

Простими словами: `Route`, `DB`, `Log`, `Auth`, `Cache` — це "глобальні точки доступу" до сервісів Laravel. Пишеш `Route::get` — Laravel за лаштунками знаходить правильний об'єкт-роутер і викликає на ньому метод `get`.

**Аналогія Vue:** як `useRouter()` дає доступ до глобального router-а у Vue 3. Тільки тут не функція, а статичний "проксі-клас".

**Що тобі треба запам'ятати:**
- Усі `XXX::method(...)` — це Facade
- Список найчастіших: `Route`, `DB`, `Log`, `Auth`, `Cache`, `Storage`, `Mail`, `Schema`
- Не парся, *як саме* воно працює всередині — просто знай патерн

### Sidebar: що таке Middleware

**Middleware** — це "фільтр", через який проходить кожен запит ще до того, як потрапить у контролер.

Аналогії:
- **Vue Router navigation guard** (`router.beforeEach`) — найближча аналогія
- Express middleware
- Axios interceptors

Приклади middleware у Laravel:
- `auth` — перевіряє, чи юзер залогінений; якщо ні → редірект на `/login`
- `throttle:60,1` — обмежує: не більше 60 запитів за хвилину
- `verified` — юзер підтвердив email
- Кастомні (твої власні)

Приклад використання:
```php
Route::get('/dashboard', ...)->middleware('auth');
// або групою:
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', ...);
    Route::get('/profile', ...);
});
```

Ми будемо активно використовувати middleware у Part 6 (auth).

### Controllers

**Створи:**
```bash
php artisan make:controller PageController
```

З'явиться файл `app/Http/Controllers/PageController.php`:

```php
<?php

namespace App\Http\Controllers;

class PageController extends Controller
{
    public function about()
    {
        return view('about', [
            'name' => 'Влад',
        ]);
    }
}
```

Метод `about()` повертає Blade-шаблон `resources/views/about.blade.php`, передаючи туди змінну `$name`.

### Views (Blade)

**Що таке Blade:** це шаблонізатор Laravel — спосіб писати HTML із вкрапленнями PHP. Файли мають розширення `.blade.php`. Виконуються на **сервері**, у браузер летить готовий HTML.

**Аналогія Vue:** як `<template>` у Vue — суміш HTML і логіки. АЛЕ:
- Vue template рендериться **в браузері** (клієнт)
- Blade рендериться **на сервері** (далі тільки HTML летить)
- Тому Blade не має реактивності, refs, computed — це не "застосунок", а просто "виплюнути HTML"

> Ми використовуємо Blade тільки в Parts 3–5 — щоб зрозуміти базу. З Part 6 поставимо Vue + Inertia, і Blade зникне (залишиться один файл `app.blade.php` як обгортка).

Файл: `resources/views/about.blade.php`

```blade
<h1>About</h1>
<p>Привіт, {{ $name }}!</p>

@if ($name === 'Влад')
    <p>Це адмін!</p>
@endif

<ul>
    @foreach ($items as $item)
        <li>{{ $item }}</li>
    @endforeach
</ul>
```

**Ключове:**
- `{{ $var }}` — виводить змінну (автоматично екранує — захист від XSS)
- `@if`, `@foreach`, `@php` — Blade-директиви
- `{!! $var !!}` — НЕ екранує (НЕБЕЗПЕЧНО з user input)

> Blade — це **тимчасово**. Починаючи з Part 7, ми перейдемо на Vue. Але зараз треба зрозуміти базу.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Простий маршрут

Відкрий `routes/web.php`. Додай:

```php
Route::get('/hello', function () {
    return 'Привіт з Laravel!';
});
```

**Перевір:** відкрий `https://blog-app.test/hello`. Має показати "Привіт з Laravel!".

---

### Крок 2. Маршрут з параметром

```php
Route::get('/hello/{name}', function (string $name) {
    return "Привіт, {$name}!";
});
```

**Перевір:** `https://blog-app.test/hello/Влад` → "Привіт, Влад!"

---

### Крок 3. Створи контролер

```bash
php artisan make:controller PageController
```

Відкрий `app/Http/Controllers/PageController.php`. Додай метод:

```php
public function about()
{
    return view('about', [
        'name' => 'Влад',
        'skills' => ['Vue', 'TypeScript', 'Now learning Laravel'],
    ]);
}
```

---

### Крок 4. Створи Blade-шаблон

Створи файл `resources/views/about.blade.php`:

```blade
<!DOCTYPE html>
<html>
<head>
    <title>About me</title>
</head>
<body>
    <h1>About {{ $name }}</h1>

    <h2>Skills:</h2>
    <ul>
        @foreach ($skills as $skill)
            <li>{{ $skill }}</li>
        @endforeach
    </ul>
</body>
</html>
```

---

### Крок 5. Підв'яжи контролер до маршруту

У `routes/web.php`:

```php
use App\Http\Controllers\PageController;

Route::get('/about', [PageController::class, 'about'])->name('about');
```

**Перевір:** `https://blog-app.test/about` → бачиш заголовок і список скілів.

---

### Крок 6. Поглянь на всі маршрути

```bash
php artisan route:list --except-vendor
```

Побачиш таблицю з усіма твоїми маршрутами, методами, controller-actions і іменами.

> Додай до закладок цю команду — будеш користуватись постійно.

---

### Крок 7. Спробуй Tinker (REPL для Laravel)

> **Що таке REPL:** Read-Eval-Print Loop. Інтерактивна консоль, де пишеш код по одному рядку, і вона одразу його виконує. Якщо ти колись відкривав DevTools → Console у браузері і писав там JS — це він і є. У Node є `node` без аргументів. У Laravel — `php artisan tinker`.

```bash
php artisan tinker
```

Відкриється інтерактивний PHP-режим. Спробуй:

```php
>>> route('about')
>>> view('about', ['name' => 'Test', 'skills' => ['a', 'b']])->render()
>>> 1 + 1
>>> exit
```

Tinker — твій кращий друг для швидких експериментів.

---

### Крок 8. Групи маршрутів

Часто кілька маршрутів мають спільний префікс URL або префікс імені. Щоб не дублювати — об'єднуй у групу.

У `routes/web.php` додай:

```php
Route::prefix('blog')->name('blog.')->group(function () {
    Route::get('/about', [PageController::class, 'about'])->name('about');
});
```

Що робить група:
- `prefix('blog')` → додає `/blog` до URL усіх маршрутів усередині
- `name('blog.')` → додає префікс `blog.` до імен

Тепер маршрут доступний як:
- URL: `https://blog-app.test/blog/about`
- Name: `route('blog.about')`

**Перевір:** `php artisan route:list --except-vendor` → побачиш `blog/about` з іменем `blog.about`.

> Пізніше (Part 5+) ми додамо сюди `/blog` (список постів через `PostController@index`), `/blog/{post}` (один пост) тощо — і всі вони автоматично отримають префікс `blog.`. Зараз метод `index` ще не потрібен — не додавай його у `PageController`, бо в нас ще немає, що там показувати.

---

## 🧠 Аналогії для Vue-розробника

| Vue | Laravel |
|---|---|
| `router/index.js` | `routes/web.php` |
| `{ path: '/about', component: About }` | `Route::get('/about', [PageController::class, 'about'])` |
| Vue компонент | Controller + View разом |
| `<template>` | Blade-файл (поки що) |
| `defineProps({ name })` | `view('about', ['name' => ...])` |
| `v-for="item in items"` | `@foreach ($items as $item)` |
| `v-if` | `@if` |
| `{{ var }}` (екранує) | `{{ $var }}` (екранує) |
| `v-html` (НЕ екранує) | `{!! $var !!}` (НЕ екранує) |

---

## ✅ Самоперевірка

- [ ] Можеш пояснити шлях запиту: route → controller → view
- [ ] Розумієш, що таке named route і навіщо
- [ ] Створив маршрут із параметром і він працює
- [ ] Створив контролер і викликаєш його з маршруту
- [ ] Передав дані з контролера у view і вивів їх
- [ ] Знаєш команду `php artisan route:list`
- [ ] Спробував Tinker
- [ ] Розумієш, чому в Laravel 12 немає `app/Http/Kernel.php`

---

## 🐛 Часті помилки в Part 3

| Помилка | Причина | Фікс |
|---|---|---|
| `Class 'App\Http\Controllers\PageController' not found` | Забув `use` | Додай `use App\Http\Controllers\PageController;` у routes |
| `View [about] not found` | Файл `about.blade.php` не існує | Перевір ім'я файлу + папку |
| `Undefined variable: name` | Не передав змінну в `view(...)` | Додай у масив другого аргументу |
| `Method index does not exist` | Метод у контролері відсутній | Створи метод |
| Сторінка 404 | Маршрут не зареєстрований | Перевір `php artisan route:list` |
| Зміни в routes не підхоплюються | Кеш | `php artisan route:clear` |

---

## 💬 Коли писати мені в чат

- **"Готово, перевір код"** — скинь скріни або код
- **"Не розумію Blade"** — пояснимо детальніше
- **"Помилка X"** — з повним текстом помилки
- **"Як зробити Y?"** — наприклад, "як зробити nested routes?"

---

## 🗺️ Що ти побудував — велика картина

Кожен HTTP-запит у Laravel проходить один і той самий шлях:

```
Browser  GET /about
    │
    ▼
routes/web.php               ← Route::get('/about', [PageController::class, 'about'])
    │                           "цей URL → цей контролер"
    ▼
Middleware                   ← перевірки до контролера: auth? throttle?
    │                           аналог router.beforeEach у Vue, але серверний
    ▼
PageController@about()       ← отримує запит, повертає відповідь
    │  return view('about', ['name' => 'Влад', 'skills' => [...]])
    ▼
Blade (about.blade.php)      ← HTML + PHP-змінні, рендер на сервері
    │                           браузер отримує готовий HTML — не JSON, не JS
    ▼
Browser                      ← показує сторінку
```

**Що навіщо:**

- **Named route** (`->name('about')`) — посилаєшся на URL через ім'я, а не рядок. URL зміниться — нічого переписувати.
- **Facades** (`Route::`, `DB::`, `Auth::`) — глобальні проксі до сервісів Laravel. Схожі на `useRouter()` у Vue, тільки статичні.
- **Blade** — тимчасово для Parts 3–5, щоб зрозуміти серверний рендеринг. З Part 7 замінимо на Vue-сторінки через Inertia.
- **`php artisan route:list`** — команда, яку будеш запускати постійно. Показує всі маршрути, методи і контролери.
- **Tinker** — REPL як DevTools Console, але для PHP. Незамінний для швидких дослідів без UI.

**Ключова різниця від Vue:** контролер не повертає JSON для фронту — він одразу рендерить готову HTML-сторінку через Blade. Вся логіка відбувається на сервері до того, як браузер щось отримав. Це зміниться в Part 7 (Inertia), але фундамент — той самий.

---

## ➡️ Далі: [Part 4 — База даних, міграції, Eloquent](part-04-database-eloquent.md)

Тепер навчимось працювати з базою даних: створювати таблиці, моделі, робити запити через Eloquent.
