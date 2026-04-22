# Part 10: Полірування (фініш проєкту)

> **Roadmap:** Модуль 8
> **Час:** 2–3 год
> **Prereq:** Part 9 пройдена

---

## 🎯 Мета частини

Останній модуль. Перетворюємо MVP-блог на проєкт, який не соромно показати.

Після Part 10:
- Список постів — з пагінацією
- Кнопки blокуються під час submit (на всіх формах)
- Confirm-модалка перед видаленням замість `confirm()`
- Empty states (порожні списки виглядають нормально)
- 403/404 кастомні сторінки
- Slug замість id у URL (опційно)
- Базовий SEO (title для кожної сторінки)

---

## 📚 Теорія (~10 хв)

### Pagination у Laravel

Замість `Post::all()` пишеш `Post::paginate(10)` — і Laravel поверне об'єкт з:
- даними поточної сторінки
- мета-інформацією (поточна сторінка, всього сторінок, посилання)

У контролері:
```php
$posts = Post::with('user')->latest()->paginate(10);
```

У Vue приходить:
```js
{
  data: [...],          // пости поточної сторінки
  current_page: 1,
  last_page: 5,
  per_page: 10,
  total: 47,
  links: [...]          // готові посилання для рендеру
}
```

### Slug замість id

Замість `/posts/5` — `/posts/my-first-post`. Краще для SEO і user-friendly.

Робиться через:
1. Поле `slug` у БД (унікальне)
2. `Route Model Binding` за полем slug

---

## 🛠️ Практика — крок за кроком

### Крок 1. Pagination для постів

У `PostController@index`:

```php
public function index()
{
    return Inertia::render('Posts/Index', [
        'posts' => Post::with('user')->latest()->paginate(10),
    ]);
}
```

> ⚠️ Тепер у Vue `props.posts` — це **не масив**, а об'єкт з `data` і мета-полями.

У `Pages/Posts/Index.vue` поправ:

```vue
<script setup>
import { Link } from '@inertiajs/vue3'
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'

defineProps({
  posts: Object, // тепер це об'єкт пагінації
})
</script>

<template>
  <AuthenticatedLayout>
    <div class="max-w-3xl mx-auto py-6 px-4">
      <!-- ... -->

      <ul class="space-y-3">
        <li v-for="post in posts.data" :key="post.id" class="...">
          <!-- як було -->
        </li>
      </ul>

      <!-- Pagination -->
      <div class="mt-6 flex gap-1">
        <Link
          v-for="link in posts.links"
          :key="link.label"
          :href="link.url || ''"
          v-html="link.label"
          class="px-3 py-1 border rounded"
          :class="{
            'bg-indigo-600 text-white': link.active,
            'opacity-50 pointer-events-none': !link.url,
          }"
          preserve-scroll
        />
      </div>
    </div>
  </AuthenticatedLayout>
</template>
```

> `preserve-scroll` — Inertia не скролить нагору при переході між сторінками.

**Перевір:** створи 25+ постів через Tinker:
```bash
php artisan tinker
>>> \App\Models\Post::factory()->count(25)->create(['user_id' => 1]);
>>> exit
```
На `/posts` має з'явитися пагінація на 3 сторінки.

---

### Крок 2. Винеси Pagination у компонент

Створи `resources/js/Components/Pagination.vue`:

```vue
<script setup>
import { Link } from '@inertiajs/vue3'

defineProps({
  links: Array,
})
</script>

<template>
  <div v-if="links.length > 3" class="flex flex-wrap gap-1">
    <Link
      v-for="link in links"
      :key="link.label"
      :href="link.url || ''"
      v-html="link.label"
      class="px-3 py-1 border rounded text-sm"
      :class="{
        'bg-indigo-600 text-white border-indigo-600': link.active,
        'opacity-50 pointer-events-none': !link.url,
        'hover:bg-gray-100': link.url && !link.active,
      }"
      preserve-scroll
    />
  </div>
</template>
```

Заміни в `Index.vue`:
```vue
<Pagination :links="posts.links" class="mt-6" />
```

І імпорт:
```vue
import Pagination from '@/Components/Pagination.vue'
```

---

### Крок 3. Confirm-модалка замість `confirm()`

Створи `resources/js/Components/ConfirmModal.vue`:

```vue
<script setup>
defineProps({
  show: Boolean,
  title: { type: String, default: 'Підтвердити дію' },
  message: { type: String, default: 'Ти впевнений?' },
  confirmText: { type: String, default: 'Так' },
  cancelText: { type: String, default: 'Скасувати' },
})

const emit = defineEmits(['confirm', 'cancel'])
</script>

<template>
  <Teleport to="body">
    <div
      v-if="show"
      class="fixed inset-0 bg-black/50 flex items-center justify-center z-50"
      @click.self="emit('cancel')"
    >
      <div class="bg-white rounded-lg p-6 max-w-md w-full mx-4">
        <h3 class="text-lg font-bold">{{ title }}</h3>
        <p class="mt-2 text-gray-700">{{ message }}</p>

        <div class="mt-6 flex justify-end gap-3">
          <button
            @click="emit('cancel')"
            class="px-4 py-2 border rounded hover:bg-gray-100"
          >
            {{ cancelText }}
          </button>
          <button
            @click="emit('confirm')"
            class="px-4 py-2 bg-red-600 text-white rounded hover:bg-red-700"
          >
            {{ confirmText }}
          </button>
        </div>
      </div>
    </div>
  </Teleport>
</template>
```

Використання у `Pages/Posts/Show.vue`:

```vue
<script setup>
import { ref } from 'vue'
import { router } from '@inertiajs/vue3'
import ConfirmModal from '@/Components/ConfirmModal.vue'

const showDeleteModal = ref(false)

const confirmDelete = () => {
  router.delete(route('posts.destroy', props.post.id))
  showDeleteModal.value = false
}
</script>

<template>
  <!-- ... -->
  <button @click="showDeleteModal = true" class="...">Видалити</button>

  <ConfirmModal
    :show="showDeleteModal"
    title="Видалити пост?"
    message="Цю дію не можна скасувати."
    confirm-text="Видалити"
    @confirm="confirmDelete"
    @cancel="showDeleteModal = false"
  />
</template>
```

---

### Крок 4. Додай slug

Спочатку постав пакет для генерації slug (потрібен для backfill):
```bash
composer require cviebrock/eloquent-sluggable
```

Створи міграцію:
```bash
php artisan make:migration add_slug_to_posts_table --table=posts
```

> ⚠️ **Чому НЕ `migrate:fresh`:** після Part 8 у тебе є створені пости і коментарі. `migrate:fresh` їх знищить. Зробимо акуратно: nullable → backfill → unique constraint. Це той самий патерн, що використовується на проді, де "знести базу" — не варіант.

**Файл міграції — додай у `up()`:**
```php
public function up(): void
{
    // Крок 1: додаємо колонку як nullable, без unique constraint
    Schema::table('posts', function (Blueprint $table) {
        $table->string('slug')->nullable()->after('title');
    });

    // Крок 2: backfill для існуючих рядків
    \App\Models\Post::query()->whereNull('slug')->get()->each(function ($post) {
        $post->slug = \Str::slug($post->title) . '-' . $post->id;
        $post->save();
    });

    // Крок 3: тепер коли всі рядки заповнені — додаємо unique constraint + nullable=false
    Schema::table('posts', function (Blueprint $table) {
        $table->string('slug')->nullable(false)->unique()->change();
    });
}

public function down(): void
{
    Schema::table('posts', function (Blueprint $table) {
        $table->dropUnique(['slug']);
        $table->dropColumn('slug');
    });
}
```

> 💡 **Що тут відбувається:**
> 1. Спочатку колонка nullable — бо існуючі пости ще без slug, treba дати їм значення
> 2. Backfill через Eloquent: для кожного існуючого поста генеруємо slug з title + id (унікальний)
> 3. Тепер усі рядки мають значення → можна додати NOT NULL + UNIQUE
>
> Це робота "з рукавами закатаними", але саме так пишуть міграції на проді.

> ⚠️ **`change()` потребує doctrine/dbal:** якщо при міграції побачиш помилку `Doctrine\DBAL\Driver\Exception` — встанови:
> ```bash
> composer require doctrine/dbal --dev
> ```
> (У Laravel 12 для деяких типів змін усе ще потрібен цей пакет.)

Запусти:
```bash
php artisan migrate
```

Має пройти без помилок, існуючі пости — зі slug, нові посилання — `/posts/my-post-1`, `/posts/another-post-2`.

У `Post.php`:
```php
use Cviebrock\EloquentSluggable\Sluggable;

class Post extends Model
{
    use HasFactory, Sluggable;

    protected $fillable = ['title', 'content', 'user_id'];

    public function sluggable(): array
    {
        return [
            'slug' => ['source' => 'title'],
        ];
    }

    public function getRouteKeyName(): string
    {
        return 'slug';
    }
    // ...
}
```

`getRouteKeyName()` каже Laravel — для Route Model Binding шукати по slug, не по id.

Тепер усі URL посилання змініться автоматично:
- `/posts/my-first-post` замість `/posts/1`

> ⚠️ **Важливо: онови виклики `route()` у Vue-файлах.** Ziggy не знає про зміну route key — він продовжить брати `post.id`, і Laravel поверне 404, бо шукатиме пост зі `slug=1`. Пройдись по всіх `Pages/Posts/*.vue` і заміни `post.id` на `post.slug` у викликах `route(...)`:
>
> ```diff
> - :href="route('posts.show', post.id)"
> + :href="route('posts.show', post.slug)"
>
> - :href="route('posts.edit', post.id)"
> + :href="route('posts.edit', post.slug)"
>
> - form.put(route('posts.update', props.post.id))
> + form.put(route('posts.update', props.post.slug))
>
> - router.delete(route('posts.destroy', props.post.id))
> + router.delete(route('posts.destroy', props.post.slug))
>
> - commentForm.post(route('comments.store', props.post.id), {...})
> + commentForm.post(route('comments.store', props.post.slug), {...})
> ```
>
> `:key="post.id"` у `v-for` — **не чіпати**, це для Vue-реактивності, а не для URL.

---

### Крок 5. Оновлений Post factory зі slug

Існуючі пости вже мають slug (від backfill). Але factory все одно треба оновити, щоб **нові** пости (через тести/seeder) теж отримували slug автоматично.

`database/factories/PostFactory.php`:

```php
public function definition(): array
{
    $title = fake()->sentence();
    return [
        'title' => $title,
        'slug' => \Str::slug($title) . '-' . fake()->unique()->randomNumber(),
        'content' => fake()->paragraphs(3, true),
        'user_id' => \App\Models\User::factory(),
    ];
}
```

> 💡 Якщо у Part 4 ти вже додавав `'user_id' => User::factory()` (як у фіксі Part 8) — лиш додай `slug` рядок.

**Якщо хочеш ще більше тестових даних** (опційно — у тебе вже є свої з Part 8):
```bash
php artisan tinker
>>> Post::factory()->count(10)->create(['user_id' => 1]);
>>> exit
```

---

### Крок 6. Кастомна 403 сторінка

Створи `resources/js/Pages/Errors/403.vue`:

```vue
<script setup>
import { Link } from '@inertiajs/vue3'
</script>

<template>
  <div class="min-h-screen flex items-center justify-center">
    <div class="text-center">
      <h1 class="text-6xl font-bold text-gray-800">403</h1>
      <p class="mt-4 text-xl">Доступ заборонений</p>
      <Link href="/" class="mt-6 inline-block text-indigo-600 hover:underline">
        ← На головну
      </Link>
    </div>
  </div>
</template>
```

Аналогічно для `404.vue`, `500.vue`.

**Підключення — у `bootstrap/app.php`:**

Саме по собі створення файлів не спрацює. Треба сказати Laravel: "Коли стається 403/404/500 — рендер мою Vue-сторінку через Inertia". Онови секцію `withExceptions`:

```php
use Illuminate\Http\Request;
use Inertia\Inertia;
use Symfony\Component\HttpFoundation\Response;

// ...

->withExceptions(function (Exceptions $exceptions): void {
    $exceptions->respond(function (Response $response, Throwable $exception, Request $request) {
        if (! app()->environment('production')) {
            return $response;
        }

        if (in_array($response->getStatusCode(), [403, 404, 500, 503])) {
            return Inertia::render("Errors/{$response->getStatusCode()}")
                ->toResponse($request)
                ->setStatusCode($response->getStatusCode());
        }

        return $response;
    });
})->create();
```

> ⚠️ **Важливий нюанс: кастомні Error pages показуються тільки у production.**
>
> У dev-режимі (`APP_ENV=local`) ми спеціально пропускаємо обробку і віддаємо відповідь як є — тоді Laravel показує стандартний **Ignition** debug screen зі stack trace, файлом, рядком і можливістю відкрити в редакторі. Це те, що треба при розробці.
>
> **Щоб перевірити, що кастомна 404 реально працює:**
> 1. У `.env` постав `APP_ENV=production` і `APP_DEBUG=false`
> 2. `php artisan config:clear`
> 3. Перейди на неіснуючий URL — побачиш свою `404.vue`
> 4. Поверни `.env` назад (`APP_ENV=local`, `APP_DEBUG=true`)

---

### Крок 7. SEO — `<title>` для кожної сторінки

Inertia має для цього `<Head>` компонент.

У будь-якій сторінці:
```vue
<script setup>
import { Head } from '@inertiajs/vue3'
</script>

<template>
  <Head title="Усі пости" />
  <!-- решта -->
</template>
```

Для `Show.vue` динамічно:
```vue
<Head :title="post.title" />
```

---

### Крок 8. Loading states + processing

У `Index.vue` показуй "loading" індикатор під час навігації:

```vue
<script setup>
import { router } from '@inertiajs/vue3'
import { ref } from 'vue'

const isLoading = ref(false)

router.on('start', () => (isLoading.value = true))
router.on('finish', () => (isLoading.value = false))
</script>

<template>
  <div v-if="isLoading" class="fixed top-0 left-0 right-0 h-1 bg-indigo-600 animate-pulse z-50" />
  <!-- решта -->
</template>
```

Краще винести у `AuthenticatedLayout.vue` — тоді працює для всіх сторінок.

---

### Крок 9. Empty states

Скрізь, де є списки — додай приємний empty state.

Приклад для `Index.vue`:

```vue
<div v-if="posts.data.length === 0" class="text-center py-12">
  <p class="text-gray-500 text-lg">Поки що немає постів</p>
  <Link
    :href="route('posts.create')"
    class="mt-4 inline-block bg-indigo-600 text-white px-4 py-2 rounded"
  >
    Створити перший пост
  </Link>
</div>
```

---

### Крок 10. Фінальна перевірка

Пройди повний user-флоу як новий юзер:

1. Реєстрація → Dashboard
2. Перейди на Posts → empty state
3. Створи перший пост
4. Подивись список → 1 пост
5. Створи ще 15 постів через UI
6. Перевір пагінацію
7. Клікни на пост → побачиш SEO-title в табі браузера
8. Залиш коментар
9. Видали коментар через modal
10. Видали пост через modal
11. Logout
12. Спробуй `/posts` → редірект на login
13. Спробуй неіснуючий URL → 404 page

Якщо все працює — **ти зробив повноцінний fullstack-блог.**

---

## ✅ Самоперевірка

- [ ] Список постів пагінований (по 10)
- [ ] Замість `confirm()` — кастомна модалка
- [ ] Slug замість id у URL
- [ ] Кастомні 403 і 404 сторінки
- [ ] `<title>` змінюється для кожної сторінки
- [ ] Loading-індикатор при навігації
- [ ] Empty states скрізь, де є списки
- [ ] Можеш показати проєкт як pet-project не соромлячись
- [ ] Можеш сам додати нову сутність (наприклад, Categories) без підглядання

---

## 🐛 Часті помилки в Part 10

| Помилка | Причина | Фікс |
|---|---|---|
| Pagination links не клікаються | Не використав `<Link>` | Заміни `<a>` на `<Link>` |
| Скрол стрибає при пагінації | Немає `preserve-scroll` | Додай атрибут на `<Link>` |
| Slug не унікальний | Однакові заголовки | Додай суфікс через factory або перевірку |
| 404 не кастомна | Файл не там | `resources/js/Pages/Errors/404.vue` |
| `<Head>` не імпортований | — | `import { Head } from '@inertiajs/vue3'` |
| Loading bar блимає | Запит надто швидкий | Додай мінімальну затримку: `setTimeout` 100мс |

---

## 🎉 Готово — але це **не фініш**

Ти зробив робочий fullstack-блог. Це круто. **Але це ще не junior-рівень.** Junior — це той, у кого є фічі І тести І розуміння production-практик.

### 🔥 Обов'язкові наступні кроки (не "далі за бажанням")

Без цього на роботу не візьмуть і реальний проєкт не підтримаєш:

1. **[Part 11 — Тести (Pest + feature tests)](part-11-testing.md)** — 2–3 год. Пишемо тести для всього, що зробили в Parts 5-10.
2. **[Part 12 — Queues + Jobs](part-12-queues.md)** — 1–2 год. Учимось виносити повільні задачі у фон (email, нотифікації, генерація PDF).

> ⚠️ **Не пропускай їх.** Без тестів ти боїшся рефакторити. Без queues пишеш повільні застосунки. Це базові навички, не "advanced".

### 🎯 Що додаси за бажанням під свій проєкт

Це вже опційні топіки — їх вчиш, коли вони реально потрібні в твоєму проєкті:

3. **Mail** — `php artisan make:mail PostPublished`. SMTP через Mailtrap для тестів. Працює в парі з Part 12 (відправляєш email через queue).
4. **Real-time (WebSockets)** — Laravel Reverb для real-time нотифікацій (наприклад, "новий коментар без перезавантаження").
5. **Деплой** — Forge + DigitalOcean, Vapor (AWS), або просто VPS + Nginx. Окрема велика тема.
6. **TypeScript у Vue** — `php artisan breeze:install vue --typescript` (для нового проєкту) або міграція існуючого.
7. **Filament admin panel** — admin за 15 хвилин (для модерації постів і коментарів).
8. **API + Sanctum** — якщо знадобиться окремий клієнт (мобільний застосунок, зовнішній SPA).

---

## 💬 Коли писати мені в чат

- **"Готово, можеш зробити рев'ю Part 10?"** — я подивлюсь весь код
- **"Готовий до Part 11"** — стартуємо тести
- **"Що додати до резюме / GitHub?"** — допоможу описати
- **"Хочу зробити X наступне"** — обговоримо план

---

## 🗺️ Що ти побудував — велика картина

**Весь блог від першого запиту до останнього пікселя:**

```
Browser  GET /posts?page=2
    │
    ▼
PostController@index()
    └── Post::with('user')->latest()->paginate(10)
    │         ↑ eager loading     ↑ pagination object
    └── Inertia::render('Posts/Index', ['posts' => $posts])
    │
    ▼
Pages/Posts/Index.vue
    ├── posts.data → список постів
    ├── posts.links → масив посилань для Pagination.vue
    ├── <Head title="Усі пости" /> → <title> у браузері
    ├── <div v-if="isLoading" ...> → прогрес-бар під час навігації
    ├── <div v-if="posts.data.length === 0"> → empty state
    └── <Pagination :links="posts.links" /> → кнопки сторінок
```

**Що зробили в Part 10:**

| Фіча | Навіщо |
|---|---|
| Pagination | Не вантажити всі 1000 постів одразу |
| Slug замість id в URL | `/posts/my-first-post` читабельніше ніж `/posts/42` |
| `<Head>` компонент | SEO і tab-назва для кожної сторінки |
| Confirm-модалка | UX: краще ніж `window.confirm()` (некастомізований браузерний попап) |
| Empty state | Не показувати порожню сторінку без пояснення |
| Loading bar | Юзер бачить, що щось відбувається |
| 403-сторінка | Зрозуміла помилка замість технічного стеку |

**Стан проєкту після Part 10:**
- Auth (реєстрація, логін, logout)
- Пости (CRUD, автор, slug, pagination)
- Коментарі (CRUD з авторством)
- Авторизація (Policy, `can` у Vue)
- Vue + Inertia + Tailwind
- Полірований UX (flash, empty/loading states, модалки, SEO-title)

---

## 🏁 Підсумок Parts 1-10

Ти зробив повний fullstack-проєкт з нуля. Тепер у тебе є:
- Робочий блог з auth, постами, коментарями, правами
- Розуміння всього Laravel core + Inertia + Vue
- Pet-project для GitHub / резюме
- **Фундамент**, на який тепер кладемо production-практики (Parts 11-12)

**Не зупиняйся тут.** Це не "я навчився Laravel" — це "я зробив свій перший проєкт". Junior починається після Part 12. Йди далі.

---

## ➡️ Далі: [Part 11 — Тестування (Pest)](part-11-testing.md)
