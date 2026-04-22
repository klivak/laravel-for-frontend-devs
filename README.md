> **Це roadmap для вивчення Laravel + Inertia + Vue** з нуля для фронтендера.
> GitHub: `laravel-for-frontend-devs`

# Roadmap: Laravel + Inertia + Vue для фронтендера

> Версія: Laravel 12 · Inertia.js v2 · Vue 3 (Composition API + `<script setup>`)
> Середовище: Windows + Laravel Herd
> Проєкт: блог із авторизацією, постами та коментарями

---

## 🚀 З чого починати (читай першим)

Перш ніж відкривати будь-який `part-*.md` — зроби два підготовчі кроки:

### Крок A. Створи новий проєкт у Herd

1. Відкрий Laravel Herd → переконайся, що він показує папку, де будуть твої проєкти (зазвичай `C:\Users\<твій_юзер>\Herd`).
2. Створи новий Laravel-проєкт усередині цієї папки:
   ```bash
   composer create-project laravel/laravel blog-app
   cd blog-app
   ```
3. Herd автоматично підхопить проєкт і зробить домен `blog-app.test`.
4. Відкрий `https://blog-app.test` у браузері — має відкритись стартова сторінка Laravel.

> Детальніше про підготовку середовища — у [`parts/part-01-setup.md`](parts/part-01-setup.md).

### Крок B. Поклади папку `docs` у свій проєкт

Скопіюй цю папку `docs` цілком у корінь свого щойно створеного `blog-app`. Після цього структура має виглядати так:

```
blog-app/
├── app/
├── docs/              ← ця папка тут
│   ├── README.md      ← ти зараз тут
│   └── parts/
│       ├── part-01-setup.md
│       ├── part-02-mindset.md
│       └── ...
├── routes/
└── ...
```

### Крок C. Вивчай по порядку

Відкрий [`parts/part-01-setup.md`](parts/part-01-setup.md) і йди по частинах **суворо по порядку** — кожна спирається на попередню.

| Файл | Тема |
|---|---|
| [`part-01-setup.md`](parts/part-01-setup.md) | Підготовка середовища (Herd, SQLite, Vite) |
| [`part-02-mindset.md`](parts/part-02-mindset.md) | Backend mindset для фронтендера |
| [`part-03-laravel-basics.md`](parts/part-03-laravel-basics.md) | Routes, controllers, Blade |
| [`part-04-database-eloquent.md`](parts/part-04-database-eloquent.md) | Міграції, Eloquent, Tinker |
| [`part-05-crud-blade.md`](parts/part-05-crud-blade.md) | Повний CRUD на Blade |
| [`part-06-auth-breeze.md`](parts/part-06-auth-breeze.md) | Auth через Breeze + Inertia + Vue |
| [`part-07a-inertia-concepts.md`](parts/part-07a-inertia-concepts.md) | Inertia — концепти і ментальна модель |
| [`part-07b-inertia-practice.md`](parts/part-07b-inertia-practice.md) | Inertia на практиці (CRUD на Vue) |
| [`part-08-relationships.md`](parts/part-08-relationships.md) | Зв'язки між моделями (User → Posts → Comments) |
| [`part-09-authorization.md`](parts/part-09-authorization.md) | Авторизація (хто що може робити) |
| [`part-10-polishing.md`](parts/part-10-polishing.md) | Полірування — фініш проєкту |
| [`part-11-testing.md`](parts/part-11-testing.md) | Тести (Pest + Feature tests) |
| [`part-12-queues.md`](parts/part-12-queues.md) | Queues + Jobs (фонові задачі) |
| [`part-NEXT.md`](parts/part-NEXT.md) | Що вчити після Part 12 |

---

## Як читати цей документ

- Документ розбитий на **8 частин (модулів)** + підготовка середовища.
- Кожен модуль = логічний крок. Не стрибай уперед, поки попередній не закрив.
- У кожному модулі є три секції:
  - **Що вивчиш** — концепти.
  - **Що зробиш руками** — задачі на проєкті.
  - **Самоперевірка** — питання, на які треба відповісти без гугла.
- Орієнтовний час: **~20–25 год чистого часу** на весь курс — це кілька вечорів після роботи, а не тижні.
- Якщо застряг більше 30 хв — пиши в чат, я допоможу.

---

## Стек, який будемо використовувати

| Шар | Технологія | Навіщо |
|---|---|---|
| HTTP / роутинг / контролери | Laravel 12 | бекенд логіка |
| ORM | Eloquent | робота з БД |
| База даних | SQLite (старт) → MySQL (пізніше) | зберігання |
| Auth | Laravel Breeze (Vue + Inertia preset) | реєстрація / логін / middleware |
| "Міст" фронт↔бек | Inertia.js v2 | дані з контролера прямо в Vue без REST API |
| Фронт | Vue 3 + `<script setup>` | компоненти / реактивність |
| Стилі | Tailwind CSS (іде в комплекті з Breeze) | швидко без CSS-болю |
| Білд | Vite | dev-сервер, HMR |

---

## Vue 2 → Vue 3: що буде по-іншому в цьому проєкті

У тебе досвід Vue 2 і Vue 3. У цьому roadmap **скрізь Vue 3 з Composition API і `<script setup>`**, бо це сучасний стандарт і так виглядає весь Breeze + Inertia v2.

| Vue 2 (Options API) | Vue 3 (`<script setup>`, що ми пишемо) |
|---|---|
| `export default { data() { return { count: 0 } } }` | `const count = ref(0)` |
| `this.count++` у методі | `count.value++` у звичайній функції |
| `props: ['posts']` | `const props = defineProps({ posts: Array })` |
| `this.$emit('save')` | `const emit = defineEmits(['save']); emit('save')` |
| `computed: { full() { return ... } }` | `const full = computed(() => ...)` |
| `mounted() { ... }` | `onMounted(() => { ... })` |
| `this.$route` / `this.$router` | `useRoute()` / `useRouter()` |
| Vuex (`this.$store`) | Pinia (`useUserStore()`) — у нашому проєкті не знадобиться |
| `methods: { submit() {} }` | просто звичайна функція `const submit = () => {}` всередині `<script setup>` |
| `components: { MyBtn }` (треба реєструвати) | імпортував — і вже доступний у `<template>` |
| Inertia: `this.$inertia.visit(...)` | Inertia: `import { router } from '@inertiajs/vue3'; router.visit(...)` |
| Inertia форма: mixin / data | `useForm({...})` — composable |

**Головне правило в голову:** у Vue 3 з `<script setup>` немає `this`. Усе — звичайні JS-змінні, функції та хуки (`ref`, `computed`, `onMounted`, `useForm`).

Якщо побачиш `this.$something` — це Vue 2 / старий код, не копіюй.

---

## Принципи навчання (важливо!)

1. **Пиши код, не дивись курси.** Курс на 10 годин ≠ 10 годин навичок. 1 година коду > 3 години відео.
2. **Офіційна документація > YouTube-туторіали.** `laravel.com/docs/12.x`, `inertiajs.com`, `vuejs.org`.
3. **Не перфекціоніствуй.** Перша версія — крива. Це нормально.
4. **Не зубри синтаксис.** Розумій *flow*: що звідки куди йде.
5. **Кожен модуль закінчуй робочою фічею.** Не "напівпрацює, але я зрозумів" — а *працює*.
6. **Помилка ≠ поразка.** Читай stack trace повністю, не тільки перший рядок.

---

> ## 📍 Зупинись: далі — короткий overview курсу
>
> Все, що нижче (**Модуль 0 … Модуль 8** + cheatsheets) — це **стисла мапа** того, що буде в курсі: про що кожен модуль, які концепти, які задачі, самоперевірка. Корисно пробігти очима, щоб зрозуміти масштаб — але **повні покрокові інструкції з кодом** живуть у `parts/`.
>
> **Що робити далі:**
> - Якщо хочеш **почати вчитись** — переходь одразу до [`parts/part-01-setup.md`](parts/part-01-setup.md) і далі по порядку.
> - Якщо хочеш **побачити загальну картину** перед стартом — прогорни цей README до кінця, потім відкривай `parts/`.
> - Cheatsheet **Vue → Laravel** внизу (`#-vue-dev--laravel-translator-великий-cheatsheet`) — тримай під рукою впродовж усього курсу.
>
> Коротко: **цей README — карта, `parts/` — сам курс.**

---

# Модуль 0. Підготовка середовища

**Час:** 30 хв – 1 год.

## Що має бути встановлено

- Laravel Herd (вже є)
- Node.js LTS (≥ 22 — актуальні LTS: v22 "Jod", v24 "Krypton")
- Composer (іде з Herd)
- VS Code або PhpStorm
- Git

## Перевірка

```bash
php -v          # >= 8.3 (мінімум 8.2 для Laravel 12, рекомендується 8.3+)
composer -V     # >= 2.7
node -v         # >= 22 (LTS)
npm -v          # >= 10
```

## Створення проєкту

> ⚠️ Herd на Windows автоматично шукає Laravel-проєкти у визначеній папці (зазвичай `C:\Users\<твій_юзер>\Herd`). Подивись у налаштуваннях Herd → "Paths". Створюй проєкт **усередині** цієї папки, тоді Herd сам зробить тобі домен типу `blog-app.test`.

У терміналі (всередині папки Herd):

```bash
composer create-project laravel/laravel blog-app
cd blog-app
```

## База даних — SQLite (рекомендую для старту)

Laravel 12 за замовчуванням використовує SQLite. Перевір `.env`:

```env
DB_CONNECTION=sqlite
# DB_DATABASE можна не вказувати — буде database/database.sqlite
```

Якщо файлу `database/database.sqlite` нема — створи порожній:

**Git Bash (якщо запускаєш термінал у Herd / VS Code через bash):**
```bash
touch database/database.sqlite
```

**Windows PowerShell:**
```powershell
New-Item database/database.sqlite
```

**CMD (стара командна оболонка Windows):**
```cmd
type nul > database/database.sqlite
```

Запусти міграції:

```bash
php artisan migrate
```

Має створитися кілька системних таблиць (`users`, `cache`, `jobs`).

## Запуск

```bash
npm install
npm run dev
```

Відкрий браузер: `https://blog-app.test` (Herd зробив домен автоматично).
**`php artisan serve` тобі НЕ потрібен** — Herd працює як сервер.

## ✅ Самоперевірка модуля 0

- [ ] Стартова сторінка Laravel відкривається через `.test` домен
- [ ] Vite (`npm run dev`) запущений без помилок
- [ ] `php artisan migrate` пройшов успішно
- [ ] Розумієш, що таке `.env` і навіщо він

---

# Модуль 0.5. Frontend → Backend mindset (мастхев перед Модулем 1)

**Час:** 30–60 хв читання + рефлексія.
**Практика:** [`parts/part-02-mindset.md`](parts/part-02-mindset.md) — там повна теорія + 16 питань на самоперевірку.

> Це не про код. Це про те, як думає бекенд-розробник. Без цього модуля ти будеш писати Laravel-код "як фронтенд", а воно ламається інакше.

**Короткий огляд тем (деталі — у part-02):**

1. **Правило N°1 фулстека:** ніколи не довіряй клієнту. Бізнес-логіка, валідація, авторизація, секрети — тільки на сервері.
2. **HTTP-методи:** GET (читати), POST (створити), PUT/PATCH (оновити), DELETE (видалити). Resource controller у Laravel мапить їх автоматично.
3. **Статус-коди:** 200/201/204 (успіх), 302 (redirect після POST/PUT/DELETE — Post-Redirect-Get), 401 (не залогінений), 403 (прав нема), 404, 422 (валідація), 419 (CSRF), 500.
4. **Безпека — 4 must-know:** CSRF (токен у формах), XSS (екранування через `{{ }}`, не `v-html`), SQL Injection (Eloquent безпечний, raw SQL — ні), Mass Assignment (`$fillable` + `$request->validated()`).
5. **Де живе логіка:** Route → Form Request (валідація) → Controller (тонкий) → Model (scopes) / Policy (права) / Service (бізнес) / Job (фон).
6. **Auth через сесії + кукі:** Laravel створює рядок у `sessions`, ставить `laravel_session` кукі. Жодних JWT / localStorage — усе автоматично.
7. **Валідація:** серверна — обов'язкова (безпека), клієнтська — опційна (UX). Не дублюй правила.

---

## ✅ Самоперевірка модуля 0.5

Повна вправа (16 питань) + чеклист — у [`parts/part-02-mindset.md`](parts/part-02-mindset.md).

---

# Модуль 1. Laravel база — як влаштована framework

**Час:** 2–3 год.

## Що вивчиш

- **Структура папок Laravel 12** — що де лежить:
  - `routes/web.php` — маршрути
  - `app/Http/Controllers/` — контролери
  - `app/Models/` — моделі
  - `resources/views/` — Blade-шаблони (поки що, потім замінимо на Vue)
  - `database/migrations/` — схема БД
  - `bootstrap/app.php` — конфігурація додатку (middleware, exceptions). **У Laravel 12 немає `app/Http/Kernel.php`** — все тут.
- **Життєвий цикл запиту**: Browser → `public/index.php` → Router → Middleware → Controller → Response.
- **Routes**: `Route::get`, `Route::post`, route parameters (`/posts/{id}`), named routes (`->name('posts.show')`).
- **Controllers**: класи, які обробляють запити. Метод = action.
- **Views (Blade)**: серверні шаблони. Синтаксис `{{ $variable }}`, `@if`, `@foreach`.
- **Helper-функції**: `route()`, `view()`, `redirect()`, `request()`, `dd()`, `dump()`.

## Що зробиш руками

1. Відкрий `routes/web.php`, додай маршрут `/hello` що повертає рядок.
2. Створи контролер: `php artisan make:controller PageController`. Додай метод `about()`, поверни view.
3. Створи Blade-шаблон `resources/views/about.blade.php`.
4. Підв'яжи маршрут `/about` до контролера.
5. Передай зі контролера у view змінну (наприклад, своє ім'я) і виведи її.

## Аналогії для фронтендера (Vue)

- Route ≈ запис у `router/index.js` (`{ path: '/posts', component: ... }`), але живе на сервері
- Controller ≈ функція-обробник: приймає request, повертає response (як методи у Pinia/Vuex actions, але для HTTP)
- View (Blade) ≈ Vue `<template>`, але рендериться на сервері до того, як долетить до браузера
- Middleware ≈ navigation guard `router.beforeEach((to, from, next) => ...)` у Vue Router
- `dd($var)` ≈ `console.log(var)` + `throw` (одночасно виводить і зупиняє виконання)

## ✅ Самоперевірка модуля 1

- [ ] Можеш пояснити шлях запиту: route → controller → view
- [ ] Розумієш, що таке named route і навіщо
- [ ] Можеш створити маршрут і контролер без підглядання
- [ ] Знаєш, як передати дані з контролера у view
- [ ] Знаєш, де в Laravel 12 живе конфігурація middleware

---

# Модуль 2. База даних, міграції, Eloquent

**Час:** 2–3 год.

## Що вивчиш

- **Міграції** — версіонування схеми БД (як git, але для таблиць).
- **Eloquent** — ORM. Замість SQL пишеш `Post::all()`, `Post::find(1)`.
- **Model factories** і **seeders** — генерація тестових даних.
- **Tinker** — REPL для Laravel: `php artisan tinker`. Безцінно для дебагу.
- **Mass assignment** і `$fillable` — захист від записування зайвих полів.
- **Query Builder** — основні методи: `where`, `orderBy`, `limit`, `first`, `get`.

## Що зробиш руками

1. Створи модель + міграцію + контролер за один раз:
   ```bash
   php artisan make:model Post -mcr
   ```
   `-m` = migration, `-c` = controller, `-r` = resource controller (із 7 готовими методами).

2. У міграції додай поля:
   ```php
   $table->id();
   $table->string('title');
   $table->text('content');
   $table->timestamps();
   ```

3. Запусти `php artisan migrate`.

4. У моделі `Post` додай:
   ```php
   protected $fillable = ['title', 'content'];
   ```

5. Створи factory: `php artisan make:factory PostFactory`. Згенеруй 10 постів через tinker:
   ```bash
   php artisan tinker
   >>> Post::factory()->count(10)->create();
   ```

6. У контролері `PostController@index` поверни всі пости у view, виведи список.

## Корисні команди

```bash
php artisan migrate              # запустити нові міграції
php artisan migrate:rollback     # відкотити останню партію
php artisan migrate:fresh        # видалити все + з нуля
php artisan migrate:fresh --seed # + сидери
php artisan tinker               # REPL
```

## Аналогії (Vue / JS світ)

- Migration ≈ файл, що описує "як зробити структуру" (схожа ідея як `.d.ts` для типів — описує форму)
- Model ≈ клас із полями + методи; виклик `Post::find(1)` повертає об'єкт, у якого є реактивні-подібні дані
- Eloquent ≈ "axios для БД" + ORM: замість `axios.get('/api/posts')` пишеш `Post::all()`, об'єкти приходять одразу з методами
- Factory ≈ `faker.js` (генерація fake-даних для тестів)
- Tinker ≈ Node.js REPL, але для Laravel: відкрив консоль і смикаєш моделі

## ✅ Самоперевірка модуля 2

- [ ] Можеш створити нову таблицю з нуля (модель + міграція + поля)
- [ ] Розумієш, чим міграція відрізняється від моделі
- [ ] Можеш у tinker створити, прочитати, оновити, видалити запис
- [ ] Знаєш, навіщо `$fillable`
- [ ] Знаєш різницю між `migrate`, `migrate:fresh`, `migrate:rollback`

---

# Модуль 3. CRUD на чистому Laravel (Blade)

**Час:** 2–3 год.

> Тут ти ще НЕ підключаєш Inertia. Спершу зроби CRUD на Blade — щоб відчути голий Laravel. Потім перепишемо на Vue.

## Що вивчиш

- **Resource controller** — стандартні 7 методів (`index`, `create`, `store`, `show`, `edit`, `update`, `destroy`).
- **Resource routes**: `Route::resource('posts', PostController::class)`.
- **Form Request validation** — окремий клас для валідації (НЕ пиши валідацію прямо в контролері).
- **Route Model Binding** — Laravel сам знаходить модель за параметром: `public function show(Post $post)`.
- **Redirects + flash messages** — `redirect()->route('posts.index')->with('success', 'Created!')`.
- **CSRF protection** — токен у формах (`@csrf` у Blade).

## Що зробиш руками

Повний CRUD для постів:
- `GET /posts` — список (`index`)
- `GET /posts/create` — форма створення (`create`)
- `POST /posts` — збереження (`store`)
- `GET /posts/{post}` — деталі (`show`)
- `GET /posts/{post}/edit` — форма редагування (`edit`)
- `PUT /posts/{post}` — оновлення (`update`)
- `DELETE /posts/{post}` — видалення (`destroy`)

Створи Form Request:
```bash
php artisan make:request StorePostRequest
```

У ньому:
```php
public function authorize(): bool { return true; }

public function rules(): array
{
    return [
        'title' => ['required', 'string', 'max:255'],
        'content' => ['required', 'string'],
    ];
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

## Дебаг-інструменти, які тобі знадобляться

- `dd($var)` — dump and die
- `dump($var)` — dump без зупинки
- `Log::info('...')` — запис у `storage/logs/laravel.log`
- `php artisan route:list` — побачити всі маршрути
- `tail -f storage/logs/laravel.log` — слідкувати за логами в реальному часі

## ✅ Самоперевірка модуля 3

- [ ] Усі 7 CRUD-операцій працюють
- [ ] Валідація відображає помилки під полями
- [ ] Після створення/оновлення є redirect + flash-повідомлення
- [ ] Розумієш, як працює Route Model Binding
- [ ] Можеш пояснити, навіщо CSRF токен

---

# Модуль 4. Auth: Breeze + Inertia + Vue

**Час:** 1–2 год.

> Тут переходимо в твій рідний фронтенд-світ. Breeze поставить тобі готову auth-систему з Vue-компонентами.

## Що зробиш руками

```bash
composer require laravel/breeze --dev
php artisan breeze:install vue
npm install
npm run dev
php artisan migrate
```

Після цього у тебе з'являться:
- Сторінки `/login`, `/register`, `/forgot-password`, `/dashboard` — на Vue.
- Папка `resources/js/Pages/` — сторінки Inertia.
- Папка `resources/js/Components/` — переюзабельні компоненти.
- Папка `resources/js/Layouts/` — лейаути.
- Tailwind вже налаштований.

## Що вивчиш

- **Breeze structure** — як він організував файли.
- **Inertia Pages** — кожен Vue-файл у `Pages/` = сторінка.
- **Layouts** — обгортки (header, sidebar тощо).
- **Auth middleware** — `Route::middleware('auth')->group(...)`.
- **`auth()->user()`** — поточний юзер у Laravel.
- **`$page.props.auth.user`** — поточний юзер у Vue (через Inertia shared data).

## ✅ Самоперевірка модуля 4

- [ ] Можеш зареєструватися, залогінитися, вийти
- [ ] Сторінка `/dashboard` доступна тільки після логіну
- [ ] Розумієш, де у Vue побачити поточного юзера
- [ ] Знаєш, як захистити маршрут middleware-ом

---

# Модуль 5. Inertia глибше — переносимо CRUD на Vue

**Час:** 3–4 год. **Найважливіший модуль.**

## Концепція Inertia (важливо зрозуміти!)

- Inertia — це **НЕ API**. Це не SPA в класичному сенсі.
- Контролер замість `view()` повертає `Inertia::render('Posts/Index', ['posts' => $posts])`.
- Перший запит — повний HTML (SSR-like).
- Подальші переходи — JSON через XHR, Vue ререндерить сторінку без reload.
- **Немає REST API**, немає `axios`, немає окремого фронт-проєкту.

## Що вивчиш

- `Inertia::render('Page/Name', [...props])` — повертає Vue-сторінку з пропсами.
- `<Link href="/posts">` — навігація без перезавантаження.
- `useForm()` — реактивна форма з валідацією, помилками, станом submit.
- `usePage()` — доступ до глобальних props (auth, flash).
- **Shared data** — дані, які доступні на всіх сторінках (`HandleInertiaRequests` middleware).
- **Flash messages** через Inertia.
- **Partial reloads** — оновлення тільки потрібних props.

## Що зробиш руками

1. Створи папку `resources/js/Pages/Posts/`.
2. Створи там 4 файли: `Index.vue`, `Show.vue`, `Create.vue`, `Edit.vue`.
3. У `PostController` поміняй `view(...)` на `Inertia::render(...)`.

Приклад контролера:
```php
public function index()
{
    return Inertia::render('Posts/Index', [
        'posts' => Post::latest()->get(),
    ]);
}
```

Приклад `Index.vue`:
```vue
<script setup>
import { Link } from '@inertiajs/vue3'

defineProps({ posts: Array })
</script>

<template>
  <div>
    <Link href="/posts/create">Створити пост</Link>
    <ul>
      <li v-for="post in posts" :key="post.id">
        <Link :href="`/posts/${post.id}`">{{ post.title }}</Link>
      </li>
    </ul>
  </div>
</template>
```

Приклад форми у `Create.vue`:
```vue
<script setup>
import { useForm } from '@inertiajs/vue3'

const form = useForm({
  title: '',
  content: '',
})

const submit = () => form.post('/posts')
</script>

<template>
  <form @submit.prevent="submit">
    <input v-model="form.title" />
    <div v-if="form.errors.title">{{ form.errors.title }}</div>

    <textarea v-model="form.content" />
    <div v-if="form.errors.content">{{ form.errors.content }}</div>

    <button :disabled="form.processing">Зберегти</button>
  </form>
</template>
```

## Аналогії для фронтендера (Vue)

- `Inertia::render('Posts/Index', [...])` ≈ "віддати Vue-компонент `Posts/Index.vue` із готовими props" — як якби `<router-view>` не дивилася в локальні роути, а отримувала компонент і дані з сервера
- `<Link href="/posts">` ≈ `<router-link to="/posts">` у Vue Router (без перезавантаження сторінки)
- `useForm({...})` ≈ комбо `ref({...})` + VeeValidate/Vuelidate, але вже знає, як надсилати на Laravel і де брати помилки валідації
- Props з контролера ≈ звичайні `defineProps` у Vue, тільки приходять з сервера, а не від батьківського компонента
- `usePage().props` ≈ глобальний Pinia/Vuex-store, який оновлюється при кожній навігації (там сидять `auth.user`, flash-повідомлення тощо)
- Inertia взагалі ≈ Nuxt/Next-like досвід: "повертаєш дані з сервера, фронт сам рендерить" — але без потреби писати API

## ✅ Самоперевірка модуля 5

- [ ] Усі сторінки постів — Vue-компоненти
- [ ] Навігація працює без full reload (перевір у DevTools → Network)
- [ ] Форма створення працює, помилки валідації показуються під полями
- [ ] Розумієш, чому тут НЕ потрібен REST API
- [ ] Можеш пояснити різницю між Inertia і SPA + REST

---

# Модуль 6. Зв'язки між моделями

**Час:** 2 год.

## Що вивчиш

- **One-to-Many** (`hasMany` / `belongsTo`): User → Posts, Post → Comments.
- **Many-to-Many** (`belongsToMany`): Posts ↔ Tags (опційно).
- **Eager loading** через `with()` — щоб уникнути проблеми **N+1**.
- **`$post->user`** vs **`$post->user()`** — атрибут vs query builder.
- **Foreign keys** у міграціях: `$table->foreignId('user_id')->constrained()->cascadeOnDelete();`

## Що зробиш руками

1. Додай `user_id` до таблиці `posts` (нова міграція).
2. У `Post::class`:
   ```php
   public function user() { return $this->belongsTo(User::class); }
   public function comments() { return $this->hasMany(Comment::class); }
   ```
3. У `User::class`:
   ```php
   public function posts() { return $this->hasMany(Post::class); }
   ```
4. Створи модель + міграцію `Comment` з полями `post_id`, `user_id`, `body`.
5. У контролері постів використовуй eager loading:
   ```php
   $posts = Post::with('user', 'comments')->latest()->get();
   ```
6. На фронті виводь автора поста і кількість коментарів.

## Проблема N+1 (must-know)

Без `with()`:
```php
$posts = Post::all();           // 1 запит
foreach ($posts as $post) {
    echo $post->user->name;     // +1 запит на кожен пост
}
// Якщо 100 постів — 101 запит замість 2
```

З `with()`:
```php
$posts = Post::with('user')->get(); // 2 запити загалом
```

Постав пакет **Laravel Debugbar** для візуалізації:
```bash
composer require barryvdh/laravel-debugbar --dev
```

## ✅ Самоперевірка модуля 6

- [ ] Кожен пост має автора (`user_id`)
- [ ] У постів є коментарі
- [ ] Розумієш проблему N+1 і вмієш її вирішити
- [ ] Можеш пояснити різницю `hasMany` ↔ `belongsTo`
- [ ] Розумієш `cascadeOnDelete`

---

# Модуль 7. Авторизація (хто що може робити)

**Час:** 1–2 год.

> ❗ Не плутати з **Authentication** (логін). **Authorization** = "чи можеш ти це робити?".

## Що вивчиш

- **Policies** — клас, де описано правила: "хто може редагувати цей пост?".
- **`$this->authorize('update', $post)`** у контролері.
- **`v-if="$page.props.auth.user?.id === post.user_id"`** на фронті — приховування кнопок.
- **Middleware `auth`** — захист маршрутів.
- **Route groups** — групування маршрутів з одним middleware.

## Що зробиш руками

1. Створи Policy: `php artisan make:policy PostPolicy --model=Post`.
2. У ній:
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
3. У `PostController@update` і `@destroy`:
   ```php
   $this->authorize('update', $post);
   ```
4. На фронті — ховай кнопки "Edit" / "Delete", якщо це не твій пост.
5. Додай middleware на маршрути, які потребують логіну:
   ```php
   Route::resource('posts', PostController::class)
       ->only(['create', 'store', 'edit', 'update', 'destroy'])
       ->middleware('auth');
   ```

## ✅ Самоперевірка модуля 7

- [ ] Чужий юзер не може редагувати твій пост (отримує 403)
- [ ] Кнопки "Edit/Delete" не показуються чужим
- [ ] Гість не може потрапити на `/posts/create`
- [ ] Розумієш різницю Authentication vs Authorization

---

# Модуль 8. Полірування — доводимо до робочого стану

**Час:** 2–3 год.

## Що додамо

- **Pagination** — `Post::paginate(10)` + `<Pagination>` компонент на фронті.
- **Flash messages** — toast-повідомлення після створення/оновлення.
- **Loading states** — `form.processing`, спіннери на кнопках.
- **Empty states** — "Поки що немає постів" замість порожнього списку.
- **Confirm delete** — модалка перед видаленням.
- **Layout** — Header, Footer, навігація з лінком на профіль.
- **404 / 403 сторінки** — кастомні (`resources/js/Pages/Errors/`).
- **Slug замість id** — `/posts/my-first-post` замість `/posts/1` (опційно).

## ✅ Самоперевірка модуля 8

- [ ] Список постів пагіновано
- [ ] Після кожної дії показується toast
- [ ] Кнопки блокуються під час submit
- [ ] Є підтвердження перед видаленням
- [ ] Сайт виглядає завершеним, не "MVP заглушкою"

---

# Що далі (після цього roadmap)

Коли блог готовий, ти вже junior-рівень з Laravel. Наступні теми:

- **Тести**: `php artisan test`, Pest або PHPUnit, feature tests.
- **Queues + Jobs**: фонові задачі (наприклад, відправка email).
- **Mail**: `Mail::to($user)->send(new PostPublished($post))`.
- **Events + Listeners**: подієва архітектура.
- **API resources**: якщо коли-небудь треба буде окремий REST API.
- **Filament** або **Nova**: готова адмінка за 5 хвилин.
- **Telescope**: дебаг-панель для production.
- **Deploy**: Forge / Vapor / VPS + Nginx.

---

# Корисні команди (cheatsheet)

```bash
# Artisan
php artisan list                       # всі команди
php artisan make:model Post -mcr       # модель + міграція + контролер
php artisan make:controller XController -r
php artisan make:request StoreXRequest
php artisan make:policy XPolicy --model=X
php artisan migrate                    # запустити міграції
php artisan migrate:fresh --seed       # все зкинути + засіяти
php artisan tinker                     # REPL
php artisan route:list                 # всі маршрути
php artisan route:list --except-vendor # тільки твої маршрути
php artisan storage:link               # лінк storage → public

# Composer
composer require <package>             # додати пакет
composer require <package> --dev       # додати dev-залежність
composer update                        # оновити залежності
composer dump-autoload                 # перегенерувати autoload

# Frontend
npm run dev                            # dev-сервер (Vite)
npm run build                          # production build
```

---

# Типові пастки (де всі застрягають)

| Помилка | Причина | Як фіксити |
|---|---|---|
| `419 Page Expired` | немає CSRF-токена у формі | у Inertia useForm це автоматично; у Blade — `@csrf` |
| `MassAssignmentException` | поле не у `$fillable` | додати у `protected $fillable = [...]` |
| `SQLSTATE[HY000] no such table` | не запустив міграції | `php artisan migrate` |
| `Vite manifest not found` | не запустив `npm run dev` | запустити Vite |
| `403 Forbidden` після Policy | юзер не має прав | перевірити Policy логіку |
| Inertia не оновлює сторінку | повернув звичайний `view()` замість `Inertia::render()` | замінити |
| `Class "X" not found` | неправильний namespace / забув `use` | імпортувати клас |
| Зміни у `.env` не підхоплюються | кеш | `php artisan config:clear` |

---

# Ресурси (тільки актуальні)

## Офіційна документація (читай в першу чергу)
- Laravel: https://laravel.com/docs/12.x
- Inertia.js: https://inertiajs.com
- Vue 3: https://vuejs.org/guide
- Tailwind: https://tailwindcss.com/docs

## Варто подивитись (українською/російською мало нормального — англійська)
- Laracasts (Jeffrey Way) — золотий стандарт. "30 Days to Learn Laravel" безкоштовно.
- Laravel News (laravel-news.com) — свіжі статті.

## НЕ дивись
- Туторіали старші 2 років (Laravel 8 і нижче — зовсім інша структура).
- Перші відео в YouTube за запитом "Laravel tutorial" — там часто застаріле.

---

# 🔁 Vue dev → Laravel translator (великий cheatsheet)

Тримай у закладках. Коли застрягаєш — шукай тут аналог із світу Vue.

## Маршрутизація / навігація

| Vue світ | Laravel + Inertia |
|---|---|
| `router/index.js` з масивом routes | `routes/web.php` з `Route::get(...)` |
| `{ path: '/posts/:id', component: ShowPost }` | `Route::get('/posts/{post}', [PostController::class, 'show'])` |
| `<router-link to="/posts">` | `<Link href="/posts">` (з `@inertiajs/vue3`) |
| `router.push('/login')` | `router.visit('/login')` (Inertia router) або `redirect()->route('login')` (з контролера) |
| `router.beforeEach((to, from, next) => ...)` | Middleware (`auth`, `verified`, кастомний) |
| Named routes у Vue Router | Named routes у Laravel: `->name('posts.show')` + `route('posts.show', $post)` |
| Lazy-loaded route | Inertia вже робить це автоматично для кожної сторінки |
| 404 у Vue Router | Контролер кидає `abort(404)` або модель не знайдена → Laravel рендерить 404 page |

## Компоненти / сторінки

| Vue світ | Laravel + Inertia |
|---|---|
| `App.vue` | `app.blade.php` (один-єдиний HTML-файл) |
| Vue page-компонент | Файл у `resources/js/Pages/Posts/Index.vue` |
| `<MyLayout>` обгортка | `defineOptions({ layout: AppLayout })` або `Page.layout = AppLayout` |
| `defineProps({ posts: Array })` | Те саме — приходить з контролера через `Inertia::render('...', [...])` |
| Pinia / Vuex global store | `usePage().props` (shared data) — заповнюється у `HandleInertiaRequests` |
| `provide` / `inject` | Shared data + `usePage()` |
| Vue Devtools | Inertia Devtools + Laravel Debugbar |

## Дані / запити

| Vue світ | Laravel + Inertia |
|---|---|
| `axios.get('/api/posts')` | Контролер `index()` повертає `Inertia::render('Posts/Index', ['posts' => Post::all()])` |
| `axios.post('/api/posts', data)` | `useForm({...}).post('/posts')` → контролер `store()` |
| Окремий REST-API проєкт | Не існує. Контролер віддає одразу пропси для Vue. |
| Loading state (`isLoading = true`) | `form.processing` (булевий, готовий до `:disabled`) |
| `try/catch` навколо axios | Не треба. Inertia сам обробляє помилки і кладе у `form.errors` |
| Глобальний `axios.interceptor` для auth | Middleware `auth` на сервері + кукі-сесія |
| WebSocket / real-time | Laravel Echo + Reverb (на пізніше) |

## Форми

| Vue світ | Laravel + Inertia |
|---|---|
| `ref({ title: '', content: '' })` + `axios.post` вручну | `const form = useForm({ title: '', content: '' })` + `form.post('/posts')` |
| VeeValidate / Vuelidate схема | Form Request у Laravel (`StorePostRequest@rules()`) |
| `errors.title` (клієнтська валідація) | `form.errors.title` (приходить з сервера, код 422) |
| `axios.post(...).then(reset())` | `form.post('/posts', { onSuccess: () => form.reset() })` |
| FormData для файлів | `form.post(..., { forceFormData: true })` — Inertia сам розбереться |
| Кнопка `:disabled="isLoading"` | `:disabled="form.processing"` |
| Reset форми | `form.reset()` або `form.reset('title', 'content')` |

## Стан / реактивність

| Vue світ | Laravel еквівалент |
|---|---|
| `ref(0)` (локальний state) | Локальна змінна у контролері (живе тільки на час запиту!) |
| `Pinia store.user` (живе між сторінками) | Сесія (`session()->get('user_id')`) + `auth()->user()` |
| `localStorage.setItem(...)` | Сесія (на сервері) або кукі (на клієнті) |
| `computed(() => ...)` | Eloquent **Accessor**: `protected function fullName(): Attribute { ... }` |
| `watch(() => x, ...)` | Eloquent **Observer** або події моделі (`creating`, `updated`) |
| Глобальний event bus | Laravel Events + Listeners |

## Типи / структури даних

| Vue / TS світ | Laravel |
|---|---|
| TypeScript `interface User { ... }` | Eloquent Model `class User extends Model` (поля з міграції) |
| `type` / `interface` | Migration (опис форми таблиці) |
| `enum Status { Draft, Published }` | PHP `enum Status: string { case Draft = 'draft'; ... }` + `casts` у моделі |
| `array.map / filter / reduce` | Laravel Collection: `$posts->map(...)`, `->filter(...)`, `->reduce(...)` |
| `Promise.all([a, b])` | `Concurrency::run([fn() => ..., fn() => ...])` (Laravel 11+) |
| `JSON.stringify` | `json_encode($data)` або просто повернути масив із контролера (Laravel сам зробить JSON) |

## Бізнес-логіка / архітектура

| Vue світ | Laravel |
|---|---|
| Composable (`useUserActions()`) | **Service** клас (`UserService`) або **Action** (`CreateUserAction`) |
| Vue plugin (`app.use(MyPlugin)`) | **Service Provider** (`app/Providers/`) |
| `provide` / `inject` для DI | **Service Container**: type-hint у контролері → Laravel впорсне залежність |
| Helper-функції в `utils/` | Helper-функції у `app/Support/helpers.php` (підключається через composer.json) |
| Constants файл | Config (`config/app.php`) + `config('app.name')` |
| `.env.local` у Vite | `.env` у Laravel (доступ через `env('KEY')` тільки в config-файлах, далі `config('...')`) |

## Стилі / UI

| Vue світ | Laravel + Breeze |
|---|---|
| Tailwind config | `tailwind.config.js` — той самий, уже налаштований |
| Vite build | `npm run build` — той самий Vite |
| HMR | Працює "з коробки" |
| Глобальний CSS | `resources/css/app.css` |

## Дебаг

| Vue світ | Laravel |
|---|---|
| `console.log(x)` | `dump($x)` (показує і йде далі) або `Log::info($x)` |
| `console.log(x); return` | `dd($x)` ("dump and die" — показує і зупиняє) |
| Vue Devtools | Inertia Devtools (вкладка в Vue Devtools) + Laravel Debugbar (`composer require barryvdh/laravel-debugbar --dev`) |
| Network tab → response | Те саме: бачиш JSON-відповідь Inertia |
| Sentry (помилки на проді) | Laravel Telescope (dev) + Sentry/Bugsnag (prod) |

## База даних / запити

| Vue / JS світ | Eloquent |
|---|---|
| `array.find(p => p.id === 5)` | `Post::find(5)` |
| `array.filter(p => p.published)` | `Post::where('published', true)->get()` |
| `array.map(p => p.title)` | `Post::pluck('title')` |
| `array.length` | `Post::count()` |
| `array.sort(...)` | `Post::orderBy('created_at', 'desc')->get()` |
| `array.slice(0, 10)` | `Post::limit(10)->get()` або `Post::paginate(10)` |
| Об'єднати дві колекції | Eager load: `Post::with('comments')->get()` |
| Async/await + Promise.all | Eloquent — синхронний, але один запит з `with` робить це за тебе |

## Тестування (на майбутнє)

| Vue світ | Laravel |
|---|---|
| Vitest / Jest | PHPUnit / Pest |
| Vue Test Utils | Laravel Feature tests (`$this->get('/posts')->assertOk()`) |
| Cypress / Playwright | Laravel Dusk (Selenium-like) |
| Mock service worker | `Http::fake()` для зовнішніх API |

---

## Як цим cheatsheet користуватись

1. Бачиш у туторіалі незнайомий концепт Laravel → шукай у правому стовпці.
2. Не розумієш, як зробити X у Laravel → шукай свій звичний Vue-патерн у лівому.
3. Якщо чогось тут немає — питай мене, додам.

---

# Як ми будемо працювати разом

1. Ти проходиш модуль самостійно (читаєш + кодиш).
2. Якщо застряг — пишеш у чат, я допомагаю.
3. Коли модуль готовий — питаєш мене зробити **рев'ю коду** (я подивлюсь, що написав).
4. Я ставлю тобі питання із "Самоперевірки" — щоб переконатися, що ти не просто скопіював, а зрозумів.
5. Переходимо до наступного модуля.

**Старт:** прямо зараз — Модуль 0. Створи проєкт, скажи мені, коли буде готовий, і ми разом перевіримо, що все підхопилось.

---

## Ліцензія

Матеріали цього репозиторію поширюються за ліцензією [MIT](LICENSE) — вільно використовуй, копіюй, модифікуй і діли з іншими.
