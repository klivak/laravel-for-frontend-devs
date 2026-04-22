# Part 6: Auth через Breeze + Inertia + Vue

> **Roadmap:** Модуль 4
> **Час:** 1–2 год
> **Prereq:** Part 5 пройдена

---

## 🎯 Мета частини

Після Part 6 у тебе буде:
- Робоча реєстрація / логін / logout
- Захищені маршрути (тільки для залогінених)
- Vue + Inertia + Tailwind, налаштовані з коробки
- Dashboard-сторінка на Vue

> Це переломний момент. До цієї частини ти писав на Blade. Після — переходиш на Vue.

---

## 📚 Теорія (~15 хв)

### Як Laravel взагалі робить auth (важливо зрозуміти ПЕРЕД інсталяцією Breeze)

У SPA-світі (Vue + REST API) ти звикнув до **токенів**: логінишся → сервер повертає JWT → кладеш у `localStorage` → шлеш у заголовку `Authorization: Bearer ...`.

**У Laravel + Inertia інший підхід — сесії + кукі. І це нормально.**

Як це працює:

1. Юзер шле `POST /login` з email + паролем
2. Сервер перевіряє → створює **сесію** (рядок у БД у таблиці `sessions` із полем `user_id`)
3. У відповідь сервер ставить **кукі** `laravel_session=<session_id>` у браузер
4. На наступних запитах браузер **автоматично** шле цю кукі назад (так працюють усі браузери для того ж домену)
5. Laravel читає кукі → знаходить сесію в БД → дістає `user_id` → завантажує юзера
6. У контролері: `auth()->user()`. У Vue: `$page.props.auth.user`

**Чому НЕ JWT/токени:**
- Inertia працює як моноліт (Laravel + Vue), не як SPA + API
- Сесії з кукі — простіше і безпечніше (HttpOnly кукі недоступні JS → захист від XSS-крадіжки токена)
- Не треба думати про refresh-токени, exp, storage
- Logout = видалити сесію в БД + видалити кукі. Все.

**Коли треба токени:** мобільний застосунок або зовнішній SPA, який ходить у твій API. Тоді — Laravel Sanctum. Але це не наш кейс.

> 💡 **Mental shift:** забудь про "токен у localStorage". Тут стан auth живе **на сервері**, а браузер просто несе ідентифікатор у кукі. Простіше і надійніше.

### Що таке Laravel Breeze

Breeze — офіційний стартовий пакет від Laravel для базової auth. Він ставить:
- Сторінки реєстрації / логіну / forgot password / reset password
- Email verification
- Profile-сторінку (зміна імені, email, паролю)
- Layout з навігацією
- Tailwind CSS (utility-first CSS-фреймворк — той самий, що в Nuxt-стартерах. Класи типу `px-4 py-2 bg-indigo-600` = padding/колір без CSS-файлу)
- Auth middleware на захищені маршрути

Він має 4 пресети:
1. **Blade** (базовий)
2. **Vue + Inertia** ← наш вибір
3. **React + Inertia**
4. **API only** (для SPA з Sanctum)

### Як працює auth у Breeze

1. Юзер заповнює форму `/register` → POST `/register`
2. Контролер `RegisteredUserController@store` створює юзера + одразу логінить
3. Laravel створює сесію (рядок у БД таблиці `sessions`)
4. У браузер летить кукі `laravel_session=<id>`
5. На наступних запитах кукі автоматично йде назад → Laravel дістає юзера
6. У Vue: `usePage().props.auth.user` — поточний юзер

### Auth middleware

```php
Route::get('/dashboard', ...)->middleware('auth');
```

Або групою:
```php
Route::middleware('auth')->group(function () {
    Route::get('/dashboard', ...);
    Route::get('/profile', ...);
});
```

Якщо не залогінений → редірект на `/login`.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Встанови Breeze

```bash
composer require laravel/breeze --dev
```

---

### Крок 2. Запусти інсталятор з Vue-пресетом

> ⚠️ **ПОПЕРЕДЖЕННЯ перед запуском:** Breeze переписує деякі файли:
> - `routes/web.php` — додає auth-маршрути в кінець (твої posts-маршрути з Part 5 залишаться)
> - `resources/views/welcome.blade.php` — переписує
> - `resources/css/app.css`, `resources/js/app.js`, `resources/js/bootstrap.js` — переписує
> - `tailwind.config.js`, `postcss.config.js`, `vite.config.js` — створює/переписує
> - `package.json` — додає Vue/Inertia/Tailwind залежності
>
> **Що НЕ перепишеться:** твої `app/Http/Controllers/PostController.php`, Form Requests, моделі, міграції, `resources/views/posts/*.blade.php`. Усі твої posts-CRUD з Part 5 — залишаються.
>
> Якщо параноїш — зроби бекап (`git init && git add . && git commit -m "before breeze"` у корені проєкту). Потім зможеш порівняти зміни через `git diff`.

```bash
php artisan breeze:install vue
```

Інсталятор запитає:
- Тести? → `0` (PHPUnit) або `1` (Pest) — обери `0` поки що
- Темна тема? → за бажанням
- TypeScript? → `no` поки що (можна додати пізніше)
- SSR? → `no`

Після цього Breeze:
- Створить купу Vue-файлів у `resources/js/`
- Додасть міграції (для password resets)
- Зареєструє auth-роути в `routes/web.php`

---

### Крок 3. Встанови npm-залежності і запусти Vite

```bash
npm install
npm run dev
```

---

### Крок 4. Запусти міграції

```bash
php artisan migrate
```

---

### Крок 5. Подивись, що створилось

Відкрий папку `resources/js/`:

```
resources/js/
├── Components/        ← переюзабельні компоненти (TextInput, Modal тощо)
├── Layouts/           ← обгортки сторінок
│   ├── AuthenticatedLayout.vue   ← для залогінених
│   └── GuestLayout.vue           ← для незалогінених
├── Pages/             ← Inertia-сторінки (один файл = одна сторінка)
│   ├── Auth/          ← Login, Register, ForgotPassword тощо
│   ├── Profile/
│   ├── Dashboard.vue
│   └── Welcome.vue
├── app.js             ← entry-point фронтенду
└── bootstrap.js
```

Відкрий `resources/js/app.js`. Подивись, як він підключає Inertia і реєструє Vue-сторінки.

---

### Крок 6. Перевір auth-флоу

Переконайся, що `npm run dev` запущений.

1. Відкрий `https://blog-app.test`
2. Натисни **Register** (вгорі справа)
3. Заповни форму, зареєструйся
4. Тебе редіректне на `/dashboard` — тільки для залогінених
5. Подивись DevTools → Network: усі переходи — XHR (Inertia), без перезавантаження
6. Натисни **Log Out** (у dropdown під ім'ям)
7. Спробуй знову відкрити `/dashboard` — тебе викине на `/login`
8. Логінься знову

---

### Крок 7. Зроби пости тільки для залогінених

Відкрий `routes/web.php`. Заверни posts у middleware `auth`:

```php
Route::middleware('auth')->group(function () {
    Route::resource('posts', PostController::class);
});
```

> Поки що видали попередній `Route::resource('posts', ...)` без middleware.

**Перевір:**
- Незалогінений → `/posts` редіректить на `/login`
- Залогінений → `/posts` працює як раніше

---

### Крок 8. Додай посилання на Posts у навігацію

Відкрий `resources/js/Layouts/AuthenticatedLayout.vue`. Знайди секцію з `<NavLink>`:

```vue
<NavLink :href="route('dashboard')" :active="route().current('dashboard')">
    Dashboard
</NavLink>
```

Додай поряд:

```vue
<NavLink :href="route('posts.index')" :active="route().current('posts.*')">
    Posts
</NavLink>
```

> ⚠️ Помітив `route(...)` у Vue? Це Ziggy — пакет, який Breeze ставить, щоб у JS було те саме `route('posts.index')`, що і в PHP.

---

### Крок 9. Поглянь на shared data (важливо!)

Відкрий `app/Http/Middleware/HandleInertiaRequests.php`. Метод `share()` — це те, що Inertia передає у **кожну** Vue-сторінку як глобальні props:

```php
public function share(Request $request): array
{
    return [
        ...parent::share($request),
        'auth' => [
            'user' => $request->user(),
        ],
    ];
}
```

У Vue ти отримаєш доступ так:
```vue
<script setup>
import { usePage } from '@inertiajs/vue3'
const page = usePage()
console.log(page.props.auth.user) // або {} якщо не залогінений
</script>
```

---

### Крок 10. Спробуй вивести юзера в новому компоненті

Створи `resources/js/Components/UserBadge.vue`:

```vue
<script setup>
import { usePage } from '@inertiajs/vue3'
import { computed } from 'vue'

const user = computed(() => usePage().props.auth.user)
</script>

<template>
  <div v-if="user" class="text-sm">
    Залогінений як <strong>{{ user.name }}</strong> ({{ user.email }})
  </div>
</template>
```

Підключи його десь у `Dashboard.vue`:

```vue
<script setup>
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'
import UserBadge from '@/Components/UserBadge.vue'
</script>

<template>
  <AuthenticatedLayout>
    <UserBadge />
    <h1>Welcome to dashboard</h1>
  </AuthenticatedLayout>
</template>
```

**Перевір:** на Dashboard має з'явитись твоє ім'я і email.

---

## 🧠 Аналогії для Vue-розробника

| Vue світ | Breeze + Inertia |
|---|---|
| Vue Router з сторінками | `resources/js/Pages/*.vue` (один файл = маршрут) |
| Layout-компонент | `Layouts/AuthenticatedLayout.vue` |
| Pinia store з юзером | `usePage().props.auth.user` |
| `router.push('/login')` | `router.visit('/login')` (Inertia router) |
| Navigation guard для auth | Laravel middleware `auth` |
| `axios.post('/api/login')` | Просто submit форми → Breeze створює сесію |
| Logout API + clear localStorage | `<Link method="post" :href="route('logout')">` |

---

## ✅ Самоперевірка

- [ ] Можеш зареєструватися, залогінитися, вийти
- [ ] `/dashboard` доступний тільки після логіну
- [ ] `/posts` тепер захищений middleware `auth`
- [ ] У навігації є посилання на Posts
- [ ] Створив компонент `UserBadge` — він показує залогіненого юзера
- [ ] Розумієш, де в Vue побачити поточного юзера
- [ ] Знаєш, що таке shared data (`HandleInertiaRequests`)
- [ ] Розумієш, що `route()` у Vue — це Ziggy

---

## 🐛 Часті помилки в Part 6

| Помилка | Причина | Фікс |
|---|---|---|
| `Vite manifest not found` | `npm run dev` не запущений | Запусти |
| `Class 'Breeze' not found` | Breeze не встановлений | `composer require laravel/breeze --dev` |
| `route() is not defined` у Vue | Ziggy не підключений | Перевір `resources/js/app.js`, `npm install` |
| `/dashboard` редіректить на login навіть після логіну | Сесія не зберігається | Перевір `.env` і `APP_URL`, `SESSION_DRIVER=database` |
| Vue-зміни не підхоплюються | Vite в кеші | Зупини і перезапусти `npm run dev` |
| Помилка міграцій після breeze | Breeze додав нові міграції | `php artisan migrate` ще раз |

---

## 💬 Коли писати мені в чат

- **"Готово, перевір auth"** — після кроку 10
- **"Хочу додати X у форму реєстрації"** — допоможу
- **"Не розумію, як shared data працює"**
- **"Можу йти на Part 7?"**

---

## 🗺️ Що ти побудував — велика картина

**Auth-флоу через сесії (не токени):**

```
1. POST /login (email + password)
        │
        ▼
   Laravel перевіряє credentials у таблиці users
        │
        ▼
   Створює сесію в БД: { id: "abc123", user_id: 5 }
   Браузер отримує кукі: laravel_session=abc123

2. Наступний запит  GET /dashboard
   Cookie: laravel_session=abc123
        │
        ▼
   Laravel читає кукі → знаходить сесію → user_id=5
        │
        ▼
   auth()->user() = User #5
   Middleware 'auth' → пропускає ✅ (або redirect /login якщо сесії немає)
```

**Архітектура Breeze:**

```
resources/js/
├── Pages/Auth/          ← Login.vue, Register.vue, ForgotPassword.vue
├── Pages/Dashboard.vue
├── Layouts/
│   ├── AuthenticatedLayout.vue   ← для залогінених (навбар + slot)
│   └── GuestLayout.vue           ← для незалогінених (форми auth)
└── Components/          ← TextInput, InputLabel, PrimaryButton, NavLink...

app/Http/Middleware/HandleInertiaRequests.php   ← share() = shared data
```

**Що навіщо:**

- **Сесії замість JWT** — у моноліті (Laravel+Vue через Inertia) простіше і безпечніше: HttpOnly-кукі недоступні JS (XSS не краде токен), logout = видалити сесію в БД.
- **Middleware `auth`** — огортаєш маршрут/групу → незалогінений отримає редірект на `/login`. Аналог `router.beforeEach` у Vue.
- **Shared data** (`HandleInertiaRequests::share()`) — передається у **кожну** Vue-сторінку автоматично. Там живе `auth.user`. У Vue: `usePage().props.auth.user`.
- **Ziggy** — приносить `route('posts.index')` у Vue. Ті самі іменовані маршрути, що у PHP — не треба хардкодити URL.

---

## ➡️ Далі: [Part 7a — Inertia: концепти і ментальна модель](part-07a-inertia-concepts.md)

Найважливіший етап. Спочатку розберемо концепти Inertia (без коду), потім у Part 7b — практика: викинемо Blade для постів, перепишемо все на Vue.
