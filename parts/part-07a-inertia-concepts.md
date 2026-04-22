# Part 7a: Inertia — концепти і ментальна модель (без коду)

> **Roadmap:** Модуль 5 (концептуальна частина)
> **Час:** 1 год (читання + рефлексія)
> **Prereq:** Part 6 пройдена

---

## 🎯 Чому окрема концептуальна частина

Part 7 раніше була суцільною — теорія + 8 кроків практики на 3–4 год. Це виявилось забагато для одного підходу. Чому:

Перехід з Blade на Vue+Inertia — це не одна зміна, а **5 одночасних paradigm-shifts**:

1. Шаблон рендериться **на клієнті**, а не на сервері
2. Дані приходять **з пропсів** (Inertia), а не з view-функції
3. Форма — **`useForm`**, а не `<form action="">`
4. Помилки валідації — **з сервера через `form.errors`**, а не з `@error`
5. Навігація — **`<Link>` через XHR**, а не `<a href>` з повним перезавантаженням

Якщо плигнути одразу в код — мозок закипить. Тому спершу — концепти. Потім, у Part 7b — практика.

> 💡 **Не пропускай цю частину.** Це не "ще одна теорія". Це фундамент, без якого Part 7b буде магією на хвилях, які ти не контролюєш.

---

## 📚 Концепт 1: Що Inertia насправді

Найбільша помилка фронтендера — думати, що Inertia це "спрощений REST API". Це неправильно. **Inertia не API.**

Розглянемо три архітектури:

### Класичний MPA (Multi-Page App, як Blade у Parts 3-5)

```
[Browser] ──GET /posts──> [Laravel] ──HTML──> [Browser]
   ↓ user clicks link
[Browser] ──GET /posts/5──> [Laravel] ──HTML──> [Browser]   ← повне перезавантаження
```

Простота: один сервер, один HTML. Але кожен клік — повний reload. Жах для UX.

### Класичний SPA + REST API (типовий Vue/Nuxt-проєкт)

```
[Browser] ──GET /──> [Vue SPA] ──axios.get('/api/posts')──> [Laravel API] ──JSON──> [Vue SPA] ──render──> [Browser]
   ↓ user clicks link (Vue Router)
[Vue SPA] ──axios.get('/api/posts/5')──> [Laravel API] ──JSON──> [Vue SPA] ──render──> [Browser]
```

Гарний UX: переходи без reload. Але:
- Два проєкти (фронт + бекенд)
- Треба писати REST API (контролери для JSON)
- Auth ускладнюється (токени, refresh)
- Два деплої, дві кодові бази

### Inertia (наш підхід)

```
[Browser] ──GET /posts──> [Laravel] ──HTML+JSON-props──> [Vue page] ──> [Browser]
   ↓ user clicks <Link>
[Browser] ──XHR /posts/5──> [Laravel] ──JSON-props──> [Vue page swap] ──> [Browser]
```

**Ключова фішка:** контролер віддає **дані для конкретної Vue-сторінки**, не голий JSON. Vue заздалегідь знає, *яку* сторінку рендерити (бо контролер це сказав через `Inertia::render('Posts/Index', ...)`)

**Що це дає:**
- Один проєкт, одна кодова база
- Немає REST API — контролер просто віддає props
- Auth = звичайні Laravel-сесії (не треба JWT)
- UX як SPA — швидкі переходи без reload
- SEO як MPA — перший запит віддає повний HTML

**Аналогія, яка може допомогти:**
Уяви Nuxt у режимі SSR. Ти пишеш Vue-сторінку, але дані для неї приходять від серверного `asyncData`/`useAsyncData`. Inertia — приблизно те саме, тільки серверна частина — Laravel-контролер, не серверний JS.

---

## 🧠 Концепт 2: 5 paradigm-shifts (що тобі треба перевчити)

| # | З чого ти звик | На що в Inertia |
|---|---|---|
| 1 | `axios.get('/api/posts').then(r => posts = r.data)` | Контролер сам віддає `posts` як проп. Ти просто `defineProps({ posts })` |
| 2 | `<a href="/posts">` (full reload) | `<Link href="/posts">` (XHR + swap сторінки) |
| 3 | `ref({ title: '' })` + `axios.post(...)` + `try/catch` | `const form = useForm({ title: '' }); form.post('/posts')` |
| 4 | Клієнтська валідація через Zod/VeeValidate | Серверна валідація → автоматично кладеться в `form.errors.title` |
| 5 | Pinia/Vuex для глобального юзера | `usePage().props.auth.user` — без жодного store |

**Mental flip 1: Контролер віддає дані Vue-сторінці, не JSON.**

Раніше:
```php
// Старий REST API підхід
public function index() {
    return response()->json(Post::all());  // лише дані, фронт сам рендерить
}
```

Тепер:
```php
// Inertia підхід
public function index() {
    return Inertia::render('Posts/Index', [   // ← Vue-сторінка + props
        'posts' => Post::all(),
    ]);
}
```

Контролер каже: "Рендер сторінку `Pages/Posts/Index.vue` із цими даними".

**Mental flip 2: Помилки валідації — це не throw, це props.**

Раніше:
```js
try {
    await axios.post('/api/posts', form);
} catch (e) {
    if (e.response.status === 422) {
        errors.value = e.response.data.errors;
    }
}
```

Тепер:
```js
form.post('/posts');
// якщо валідація провалилась — Laravel редіректить назад
// Inertia автоматично кладе помилки в form.errors.title, form.errors.content
// тобі робити нічого
```

**Mental flip 3: Навігація — серверна, але без reload.**

Звучить парадоксально. Як це можливо?

- Натискаєш `<Link href="/posts/5">`
- Inertia робить XHR (не повну навігацію), питає сервер: "що там для /posts/5?"
- Сервер виконує контролер `show()` — звичайний контролер, як у Blade
- Сервер повертає JSON: `{ component: 'Posts/Show', props: {post: {...}} }`
- Inertia "свопає" поточну Vue-сторінку на `Posts/Show.vue` з цими props
- URL оновлюється через `history.pushState`
- Тобі здається, що це SPA. Насправді — кожен перехід пройшов через сервер.

---

## 🔑 Концепт 3: Ключові штуки Inertia

| Концепт | Що це | Аналогія Vue |
|---|---|---|
| `Inertia::render('Page/Name', [props])` | Замість `view()`. Віддає Vue-сторінку з пропсами. | "Серверний компонент", який повертає `<Page :prop="..."/>` |
| `<Link href="/posts">` | Навігація без reload | `<router-link to="/posts">` |
| `useForm({...})` | Реактивна форма + valid + processing + errors | `ref({...})` + VeeValidate + axios — все разом |
| `usePage().props` | Глобальні props (auth, flash, ваші shared) | Глобальний Pinia store, який оновлюється на кожній навігації |
| `router.visit('/posts')` | Програмний перехід (як `router.push`) | `router.push()`, але з серверним fetch |
| Shared data (`HandleInertiaRequests`) | Дані, доступні на ВСІХ сторінках | Глобальний `provide` / Pinia getter |

---

## 🛡️ Концепт 4: CSRF + `_method` magic — як це працює "під капотом"

Ти у наступних кроках побачиш `form.delete(...)` або `form.put(...)`. Як вони стають справжнім DELETE/PUT?

**Проблема:** HTML-форми підтримують тільки GET і POST. Це обмеження браузерів з 90-х.

**Рішення Laravel:**
1. Inertia робить POST-запит з прихованим полем `_method=PUT` (або `DELETE`).
2. Сервер бачить `_method` → "вдає", що це PUT/DELETE.
3. Контролер `update()` чи `destroy()` спрацьовує як треба.

**CSRF-токен:**
- Laravel ставить кукі `XSRF-TOKEN` при першому візиті
- Inertia читає її і кладе у заголовок `X-XSRF-TOKEN`
- Сервер перевіряє: токен валідний → виконує запит; ні → 419 Page Expired

**Що тобі робити:** нічого. `useForm().delete(...)` усе вирішує.

> ⚠️ **Якщо побачиш `419 Page Expired`:**
> - Перевір, що `npm run dev` запущений
> - Зроби hard reload (Ctrl+Shift+R) — токен у кукі застарів
> - Перевір, що `APP_URL` у `.env` збігається з реальним URL
> - Перевір, чи на місці `meta name="csrf-token"` у `app.blade.php`

---

## 🆚 Концепт 5: `router.visit()` vs `router.push()` (Vue Router)

| | Inertia `router.visit('/posts')` | Vue Router `router.push('/posts')` |
|---|---|---|
| Куди шле запит | На сервер (XHR із заголовком `X-Inertia: true`) | Нікуди — клієнтська навігація |
| Що повертає | Нові props від контролера | Просто змінює URL |
| Аналогія | Як `<NuxtLink>` із SSR-фетчингом | Як `<router-link>` у класичному SPA |
| Коли використовувати | Завжди в Inertia | У Inertia-проєкті — ніколи (там немає Vue Router) |

> ⚠️ В Inertia немає Vue Router. Не намагайся його встановити — поламаєш все. Інертія сама керує URL і компонентами.

---

## 🆕 Концепт 6: Бери актуальну версію Inertia

У Part 7b ми будемо використовувати **Inertia v2** (актуальна станом на квітень 2026).

Якщо гуглитимеш приклади, зустрінеш **Inertia v1** — старий API. Як відрізнити:

| v1 (старий, не використовуй) | v2 (наш) |
|---|---|
| `import { Inertia } from '@inertiajs/inertia'` | `import { router } from '@inertiajs/vue3'` |
| `import { InertiaLink } from '@inertiajs/inertia-vue3'` | `import { Link } from '@inertiajs/vue3'` |
| `Inertia.visit('/posts')` | `router.visit('/posts')` |
| `this.$inertia.visit(...)` (Options API) | `router.visit(...)` (composable) |
| `<inertia-link>` | `<Link>` |

**Правило:** імпорти з `@inertiajs/vue3` = v2, з `@inertiajs/inertia-*` = v1. Якщо туторіал показує v1 — закривай і шукай інший.

---

## ✅ Самоперевірка концептів (письмово, без гугла)

Дай відповідь на кожне питання. Якщо хоч на одне не можеш — переперечитуй розділ.

1. Чому Inertia — це **не API**?
2. Які 5 речей ти "перевчишся" з типового SPA-підходу?
3. Що каже контролер у `Inertia::render('Posts/Index', [...])` — на що це впливає?
4. Як Inertia робить DELETE-запит, якщо HTML підтримує тільки GET/POST?
5. Що означає 419 Page Expired і три способи його уникнути?
6. Чим відрізняється `router.visit()` (Inertia) від `router.push()` (Vue Router)?
7. Чому у Inertia не треба Pinia/Vuex для зберігання поточного юзера?
8. Як відрізнити Inertia v1 від v2 у чужому туторіалі?

Якщо відповів на всі — **готовий до Part 7b**. Якщо ні — повертайся до відповідного розділу.

---

## 💬 Коли писати мені в чат після Part 7a

- **"Прочитав 7a, поясни простіше пункт N"**
- **"Зробив самоперевірку, ось мої відповіді — постав ще 3 каверзних питання"**
- **"Готовий до Part 7b"** — і починаємо практику

---

## 🗺️ Що ти засвоїв — велика картина

**Три архітектури — одна порівняльна таблиця:**

| | Blade (Parts 3–5) | SPA + REST API (твій попередній досвід) | Inertia (Parts 6+) |
|---|---|---|---|
| Де рендер | Сервер | Браузер | Браузер (але дані — з сервера) |
| Навігація | Full reload | Vue Router (клієнт) | XHR через Inertia (сервер) |
| Дані | `view('X', ['data' => ...])` | `axios.get('/api/data')` | `Inertia::render('X', ['data' => ...])` |
| Auth | Сесії | JWT / токени | Сесії |
| Кількість проєктів | 1 | 2 (фронт + бекенд) | 1 |
| REST API | Не потрібен | Обов'язковий | Не потрібен |

**5 "перевчань" коротко:**

```
Звичний SPA                          Inertia
──────────────────────────────────────────────────────
axios.get('/api/posts')          →   defineProps({ posts })   // дані через props
<a href="/posts">                →   <Link href="/posts">      // без reload
ref({}) + axios.post + try/catch →   useForm({}).post(...)    // все разом
catch(422) → errors.value = ...  →   form.errors.title        // автоматично
Pinia store з юзером             →   usePage().props.auth.user // без store
```

**Ключове речення про Inertia:** контролер каже Vue, **яку сторінку рендерити і з якими даними** — без REST API, без JSON-ендпоінтів. `Inertia::render('Posts/Index', ['posts' => ...])` = "рендер цей компонент з цими пропсами".

---

## ➡️ Далі: [Part 7b — Inertia на практиці (переносимо CRUD на Vue)](part-07b-inertia-practice.md)

Тепер, коли концепти вкладаються в голові — переходимо до коду. У Part 7b замінимо всі Blade-файли на Vue-сторінки крок за кроком.
