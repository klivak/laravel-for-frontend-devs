# Part 11: Тести (Pest + Feature tests)

> **Roadmap:** Junior+ essential (обов'язкова частина)
> **Час:** 2–3 год
> **Prereq:** Part 10 пройдена, блог працює

> 🔥 **Це не "приємно мати". Це обов'язкова навичка.** Без тестів тебе не візьмуть на нормальну позицію — це базова вимога будь-якого реального Laravel-проєкту.

---

## 🎯 Мета частини

Після Part 11 ти будеш:
- Розуміти, навіщо тести (особливо у Laravel)
- Вміти ставити Pest і писати feature-тести
- Мати тести на ключові сценарії свого блогу: реєстрація, CRUD постів, права доступу
- Розуміти `RefreshDatabase`, `actingAs()`, основні assertions
- Запускати `php artisan test` і бачити зелені галочки

---

## 📚 Теорія (~15 хв)

### Навіщо тести (чесно)

Без тестів твій блог працює "поки ти не торкаєшся". Будь-яка зміна → "а раптом я щось зламав?". Чим більше коду — тим більший страх щось чіпати.

З тестами:
- Зробив зміну → запустив `php artisan test` → 30 секунд → знаєш точно, чи нічого не зламав
- Не треба клікати по UI вручну, перевіряючи 20 сценаріїв
- При підключенні нової фічі впевнено рефакториш — тести зловлять регресії
- На junior+/middle-співбесіді відсутність тестів — мінус

**Аналогія Vue:** як Vitest у Vue-проєкті. Той самий підхід "опиши очікувану поведінку → код виконає → перевірить".

### Типи тестів у Laravel

| Тип | Що тестує | Приклад |
|---|---|---|
| **Unit** | Один клас/метод ізольовано | "Метод `Post::isPublished()` повертає true, якщо `published_at < now()`" |
| **Feature** | Цілий сценарій через HTTP | "Юзер відкриває /posts, бачить список з 10 постами" |
| **Browser (Dusk)** | UI з реальним браузером | "Юзер натискає кнопку, бачить модалку" |

**Що писати:** для блогу — переважно **feature**. Це 80% реальної цінності за 20% зусиль.

### Pest vs PHPUnit

PHPUnit — стандарт у Laravel із коробки. Pest — обгортка над PHPUnit з більш чистим синтаксисом (як Vitest над Jest).

```php
// PHPUnit (старий)
public function test_user_can_view_posts(): void
{
    $response = $this->get('/posts');
    $response->assertOk();
}

// Pest (новий)
it('shows posts list', function () {
    $this->get('/posts')->assertOk();
});
```

Будемо вчити **Pest** — він читабельніший і це поточний стандарт спільноти.

### `RefreshDatabase` — твій best friend у тестах

Кожен тест має **починатись з чистої БД**. Інакше тести залежатимуть один від одного — кошмар.

`use RefreshDatabase;` у тесті каже: "перед кожним тестом — пересоздай БД з нуля, прогони міграції".

> 💡 **Важливо:** для тестів використовується окрема БД (зазвичай in-memory SQLite). Твоя реальна БД не чіпається.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Постав Pest

```bash
composer require pestphp/pest pestphp/pest-plugin-laravel --dev --with-all-dependencies
./vendor/bin/pest --init
```

Друга команда створить `tests/Pest.php` (конфіг) і перетворить існуючі PHPUnit-тести на Pest-стиль.

---

### Крок 2. Налаштуй тестову БД

Відкрий `phpunit.xml` у корені. Знайди `<php>` блок і переконайся, що там є:

```xml
<env name="DB_CONNECTION" value="sqlite"/>
<env name="DB_DATABASE" value=":memory:"/>
```

Це каже: "для тестів використовуй SQLite в пам'яті — швидко, не торкає твоєї реальної БД".

---

### Крок 3. Запусти існуючі тести

```bash
php artisan test
```

Має пройти 2 готові тести від Laravel (`tests/Feature/ExampleTest.php` тощо).

Якщо **зелено** — все ок. Якщо **червоно** — пиши мені.

---

### Крок 4. Перший feature-тест: гість бачить логін

Створи файл `tests/Feature/AuthTest.php`:

```php
<?php

use function Pest\Laravel\get;

it('redirects guest from dashboard to login', function () {
    get('/dashboard')->assertRedirect('/login');
});

it('allows guest to see login page', function () {
    get('/login')->assertOk();
});
```

Запусти:
```bash
php artisan test --filter AuthTest
```

Має бути 2 зелені.

> 💡 Команди в Pest (`get`, `post`, `put`, `delete`) шлють HTTP-запити до твого застосунку, як справжній браузер.

---

### Крок 5. Тест з юзером (`actingAs`)

Створи `tests/Feature/PostTest.php`:

```php
<?php

use App\Models\Post;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use function Pest\Laravel\{actingAs, get, post};

uses(RefreshDatabase::class);

it('shows posts list to authenticated user', function () {
    $user = User::factory()->create();
    Post::factory()->count(3)->create(['user_id' => $user->id]);

    actingAs($user)
        ->get('/posts')
        ->assertOk()
        ->assertInertia(fn ($page) =>
            $page->component('Posts/Index')
                 ->has('posts.data', 3)
        );
});
```

**Що тут відбувається:**
1. `uses(RefreshDatabase::class)` — перед кожним тестом БД ресетиться
2. Створюємо юзера через factory
3. Створюємо 3 пости
4. `actingAs($user)` — "я залогінений як цей юзер"
5. Шлемо GET на `/posts`
6. Перевіряємо: 200 OK + Inertia рендерить компонент `Posts/Index` + у пропсах `posts.data` містить 3 елементи

> ⚠️ Для `assertInertia` потрібен пакет `inertiajs/inertia-laravel` (вже встановлений через Breeze).

Запусти:
```bash
php artisan test --filter PostTest
```

---

### Крок 6. Тест створення поста

Додай до `PostTest.php`:

```php
it('allows user to create a post', function () {
    $user = User::factory()->create();

    actingAs($user)
        ->post('/posts', [
            'title' => 'My first post',
            'content' => 'Some long enough content for validation',
        ])
        ->assertRedirect('/posts');

    $this->assertDatabaseHas('posts', [
        'title' => 'My first post',
        'user_id' => $user->id,
    ]);
});
```

**Нові штуки:**
- `assertRedirect('/posts')` — перевіряє, що після store йде редірект
- `assertDatabaseHas('posts', [...])` — перевіряє, що в БД з'явився рядок з такими полями

---

### Крок 7. Тест валідації

```php
it('validates post title is required', function () {
    $user = User::factory()->create();

    actingAs($user)
        ->post('/posts', [
            'title' => '',
            'content' => 'Some content',
        ])
        ->assertSessionHasErrors('title');
});
```

`assertSessionHasErrors('title')` — перевіряє, що валідація провалилась і помилка для поля `title` присутня.

---

### Крок 8. Тест прав доступу (Policy)

Додай:

```php
it('forbids non-author from editing post', function () {
    $author = User::factory()->create();
    $stranger = User::factory()->create();
    $post = Post::factory()->create(['user_id' => $author->id]);

    actingAs($stranger)
        ->get("/posts/{$post->slug}/edit")
        ->assertForbidden(); // 403
});

it('allows author to edit own post', function () {
    $user = User::factory()->create();
    $post = Post::factory()->create(['user_id' => $user->id]);

    actingAs($user)
        ->get("/posts/{$post->slug}/edit")
        ->assertOk();
});
```

Це найважливіші тести — права доступу. Якщо щось у Policy зламається — ти одразу побачиш.

---

### Крок 9. Тест guest не може створити

```php
it('forbids guest from creating post', function () {
    post('/posts', [
        'title' => 'Hack',
        'content' => 'Hack content',
    ])->assertRedirect('/login');
});
```

---

### Крок 10. Запусти всі тести разом

```bash
php artisan test
```

Має бути ~7+ зелених тестів. Запам'ятай це відчуття 🟢🟢🟢 — це дофамін успішного інженера.

---

## 🧠 Аналогії для Vue-розробника

| Vitest / Vue Test Utils | Laravel + Pest |
|---|---|
| `it('does X', () => {...})` | `it('does X', function () {...})` |
| `mount(Component, { props })` | `get('/url')->assertOk()` (feature test) |
| `expect(wrapper.text()).toContain('hello')` | `$response->assertSee('hello')` |
| `vi.mock(...)` | `Http::fake(...)`, `Mail::fake()` |
| `beforeEach` | `beforeEach(fn () => ...)` (Pest) |
| Test fixtures / mock data | Factories (`User::factory()->create()`) |

---

## ✅ Самоперевірка

- [ ] Поставив Pest, `./vendor/bin/pest --init` пройшов
- [ ] `php artisan test` показує зелено
- [ ] Написав мінімум 5 feature-тестів для блогу
- [ ] Розумієш, навіщо `RefreshDatabase`
- [ ] Розумієш, що робить `actingAs($user)`
- [ ] Знаєш, як перевіряти валідацію (`assertSessionHasErrors`)
- [ ] Знаєш, як перевіряти права (`assertForbidden`)
- [ ] Знаєш, як перевіряти БД (`assertDatabaseHas`)
- [ ] Розумієш, чому feature-тести = 80% цінності

---

## 🐛 Часті помилки в Part 11

| Помилка | Причина | Фікс |
|---|---|---|
| `Database [testing] not configured` | Не виставив SQLite in-memory | Перевір `phpunit.xml` |
| Тест проходить локально, але "падає" коли запустиш все разом | Залежність між тестами (немає `RefreshDatabase`) | Додай `uses(RefreshDatabase::class);` |
| `Class 'Tests\TestCase' not found` | Зламана автозагрузка | `composer dump-autoload` |
| `assertInertia` not found | Стара версія Inertia adapter | `composer update inertiajs/inertia-laravel` |
| Factory не має `user_id` | Не оновив PostFactory у Part 8 | Додай `'user_id' => User::factory()` |
| `Call to undefined method Post::factory()` | Модель без `HasFactory` | Додай `use HasFactory;` у моделі |

---

## 💬 Коли писати мені в чат

- **"Поставив Pest, який тест писати першим?"**
- **"Тест червоний, ось вивід"** — кидай вивід `php artisan test`
- **"Як тестувати X?"** — наприклад, відправку коментаря, видалення з модалкою
- **"Хочу тести з coverage"** — окремий хід
- **"Тести проходять, можу йти на Part 12?"**

---

## 🗺️ Що ти побудував — велика картина

**Feature-тест — це симуляція реального HTTP-запиту:**

```php
it('forbids non-author from editing post', function () {
    // Arrange: підготовка даних
    $author   = User::factory()->create();   // свіжий юзер у чистій БД
    $stranger = User::factory()->create();
    $post     = Post::factory()->create(['user_id' => $author->id]);

    // Act: шлемо запит як stranger
    actingAs($stranger)
        ->get("/posts/{$post->slug}/edit")

    // Assert: очікуємо 403
        ->assertForbidden();
});
```

**Що перевіряти — ієрархія важливості:**

```
1. Права доступу          assertForbidden() / assertRedirect('/login')
   (найкритичніше — пропущена авторизація = дірка)

2. Happy path             assertOk() + assertInertia() + assertDatabaseHas()
   (основний сценарій працює)

3. Валідація              assertSessionHasErrors('field')
   (форма відхиляє невірні дані)

4. Редіректи              assertRedirect('/posts')
   (після store/update/destroy юзер іде куди треба)
```

**`RefreshDatabase` — чому обов'язковий:**
Без нього тест A залишає дані в БД → тест B знаходить "зайвий" запис → падає. `RefreshDatabase` = кожен тест починається з чистого аркуша.

**Що дає `php artisan test` практично:**
Зробив зміну → 30 секунд → знаєш точно, чи нічого не зламав. Замість "клікати по UI руками 15 разів".

---

## ➡️ Далі: [Part 12 — Queues + Jobs (фонові задачі)](part-12-queues.md)

Тепер навчимось виносити повільні задачі (наприклад, нотифікації) у фон, щоб юзер не чекав.
