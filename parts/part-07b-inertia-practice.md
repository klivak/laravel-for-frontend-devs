# Part 7b: Inertia на практиці — переносимо CRUD на Vue

> **Roadmap:** Модуль 5 (практична частина)
> **Час:** 3 год
> **Prereq:** **Part 7a пройдена** (концепти). Без неї практика буде магією.

---

## 🎯 Мета частини

Тут ти зрозумієш, як Laravel і Vue склеюються через Inertia, на власному коді.

Після Part 7b:
- Усі сторінки постів — Vue-компоненти, не Blade (але контролери з Part 5 — залишаються!)
- Контролер віддає `Inertia::render(...)` замість `view(...)`
- Форми — через `useForm`
- Навігація — через `<Link>` (без перезавантаження сторінки)
- Помилки валідації показуються миттєво
- Flash-повідомлення працюють як toast

---

## 🔁 Швидке нагадування з 7a (1 хв)

Якщо забув концепти — повернись до [Part 7a](part-07a-inertia-concepts.md). Коротко:

- Inertia — НЕ API. Контролер віддає не JSON, а пару `(VueComponent, props)`.
- Навігація через `<Link>` — XHR на сервер + swap сторінки без reload.
- Форми через `useForm` — серверна валідація автоматично кладеться в `form.errors`.
- CSRF + PUT/DELETE — Inertia все робить автоматично.

Якщо ці фрази звучать чужо — це **сигнал повернутись у 7a**.

> 💡 **Що зберігається з Part 5:** Form Request, Route Model Binding, контролер як такий, маршрути, валідація. Усе це переюзовуємо. Викидаємо тільки Blade-файли постів — їх замінять Vue-сторінки.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Перетвори `index()` на Inertia

Відкрий `app/Http/Controllers/PostController.php`. Заміни `index()`:

```php
use Inertia\Inertia;

public function index()
{
    return Inertia::render('Posts/Index', [
        'posts' => Post::latest()->get(),
    ]);
}
```

> Обов'язково додай `use Inertia\Inertia;` зверху.

---

### Крок 2. Створи Vue-сторінку для списку

Створи папку `resources/js/Pages/Posts/`. У ній — `Index.vue`:

```vue
<script setup>
import { Link } from '@inertiajs/vue3'
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'

defineProps({
  posts: Array,
})
</script>

<template>
  <AuthenticatedLayout>
    <div class="max-w-3xl mx-auto py-6 px-4">
      <div class="flex justify-between items-center mb-6">
        <h1 class="text-2xl font-bold">Усі пости</h1>
        <Link
          :href="route('posts.create')"
          class="bg-indigo-600 text-white px-4 py-2 rounded hover:bg-indigo-700"
        >
          + Новий пост
        </Link>
      </div>

      <div v-if="posts.length === 0" class="text-gray-500">
        Поки що немає постів.
      </div>

      <ul class="space-y-3">
        <li
          v-for="post in posts"
          :key="post.id"
          class="border rounded p-4 hover:shadow"
        >
          <Link
            :href="route('posts.show', post.id)"
            class="text-lg font-semibold text-indigo-600 hover:underline"
          >
            {{ post.title }}
          </Link>
          <p class="text-sm text-gray-500 mt-1">
            {{ new Date(post.created_at).toLocaleDateString() }}
          </p>
        </li>
      </ul>
    </div>
  </AuthenticatedLayout>
</template>
```

**Перевір:** відкрий `/posts`. Має показати твій список постів через Vue (а не Blade!). У Network → жодних full reloads між переходами.

---

### Крок 3. Видали старий Blade-файл

Тепер `resources/views/posts/index.blade.php` зайвий. Видали (або залиш як референс).

---

### Крок 4. Сторінка одного поста (`show`)

У контролері:

```php
public function show(Post $post)
{
    return Inertia::render('Posts/Show', [
        'post' => $post,
    ]);
}
```

Створи `resources/js/Pages/Posts/Show.vue`:

```vue
<script setup>
import { Link, router } from '@inertiajs/vue3'
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'

const props = defineProps({
  post: Object,
})

const destroy = () => {
  if (!confirm('Точно видалити?')) return
  router.delete(route('posts.destroy', props.post.id))
}
</script>

<template>
  <AuthenticatedLayout>
    <div class="max-w-3xl mx-auto py-6 px-4">
      <Link :href="route('posts.index')" class="text-sm text-indigo-600">
        ← Назад до списку
      </Link>

      <h1 class="text-3xl font-bold mt-4">{{ post.title }}</h1>
      <p class="text-sm text-gray-500 mt-2">
        Створено: {{ new Date(post.created_at).toLocaleString() }}
      </p>

      <div class="prose mt-6 whitespace-pre-wrap">{{ post.content }}</div>

      <div class="flex gap-3 mt-8">
        <Link
          :href="route('posts.edit', post.id)"
          class="bg-gray-200 px-4 py-2 rounded hover:bg-gray-300"
        >
          Редагувати
        </Link>
        <button
          @click="destroy"
          class="bg-red-600 text-white px-4 py-2 rounded hover:bg-red-700"
        >
          Видалити
        </button>
      </div>
    </div>
  </AuthenticatedLayout>
</template>
```

> Зверни увагу: видалення тепер через `router.delete(...)` — Inertia сама зробить DELETE-запит з CSRF-токеном.

---

### Крок 5. Форма створення (`create`) через `useForm`

У контролері:
```php
public function create()
{
    return Inertia::render('Posts/Create');
}
```

Створи `resources/js/Pages/Posts/Create.vue`:

```vue
<script setup>
import { useForm, Link } from '@inertiajs/vue3'
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'

const form = useForm({
  title: '',
  content: '',
})

const submit = () => {
  form.post(route('posts.store'), {
    onSuccess: () => form.reset(),
  })
}
</script>

<template>
  <AuthenticatedLayout>
    <div class="max-w-2xl mx-auto py-6 px-4">
      <Link :href="route('posts.index')" class="text-sm text-indigo-600">
        ← Назад
      </Link>
      <h1 class="text-2xl font-bold mt-4 mb-6">Новий пост</h1>

      <form @submit.prevent="submit" class="space-y-4">
        <div>
          <label class="block text-sm font-medium">Заголовок</label>
          <input
            v-model="form.title"
            type="text"
            class="mt-1 w-full border rounded px-3 py-2"
            :class="{ 'border-red-500': form.errors.title }"
          />
          <p v-if="form.errors.title" class="text-red-600 text-sm mt-1">
            {{ form.errors.title }}
          </p>
        </div>

        <div>
          <label class="block text-sm font-medium">Контент</label>
          <textarea
            v-model="form.content"
            rows="10"
            class="mt-1 w-full border rounded px-3 py-2"
            :class="{ 'border-red-500': form.errors.content }"
          />
          <p v-if="form.errors.content" class="text-red-600 text-sm mt-1">
            {{ form.errors.content }}
          </p>
        </div>

        <button
          type="submit"
          :disabled="form.processing"
          class="bg-indigo-600 text-white px-6 py-2 rounded hover:bg-indigo-700 disabled:opacity-50"
        >
          {{ form.processing ? 'Зберігаємо...' : 'Створити' }}
        </button>
      </form>
    </div>
  </AuthenticatedLayout>
</template>
```

**Перевір:**
1. Відкрий `/posts/create`
2. Submit з порожніми полями → червоні рамки + помилки
3. Заповни → пост створиться, редіректне на список
4. Кнопка "Створити" блокується під час відправки

---

### Крок 6. Форма редагування (`edit`)

У контролері:
```php
public function edit(Post $post)
{
    return Inertia::render('Posts/Edit', [
        'post' => $post,
    ]);
}
```

`resources/js/Pages/Posts/Edit.vue`:

```vue
<script setup>
import { useForm, Link } from '@inertiajs/vue3'
import AuthenticatedLayout from '@/Layouts/AuthenticatedLayout.vue'

const props = defineProps({
  post: Object,
})

const form = useForm({
  title: props.post.title,
  content: props.post.content,
})

const submit = () => {
  form.put(route('posts.update', props.post.id))
}
</script>

<template>
  <AuthenticatedLayout>
    <div class="max-w-2xl mx-auto py-6 px-4">
      <Link :href="route('posts.show', post.id)" class="text-sm text-indigo-600">
        ← Назад до поста
      </Link>
      <h1 class="text-2xl font-bold mt-4 mb-6">Редагувати пост</h1>

      <form @submit.prevent="submit" class="space-y-4">
        <div>
          <label class="block text-sm font-medium">Заголовок</label>
          <input v-model="form.title" type="text" class="mt-1 w-full border rounded px-3 py-2" />
          <p v-if="form.errors.title" class="text-red-600 text-sm mt-1">
            {{ form.errors.title }}
          </p>
        </div>

        <div>
          <label class="block text-sm font-medium">Контент</label>
          <textarea v-model="form.content" rows="10" class="mt-1 w-full border rounded px-3 py-2" />
          <p v-if="form.errors.content" class="text-red-600 text-sm mt-1">
            {{ form.errors.content }}
          </p>
        </div>

        <button
          type="submit"
          :disabled="form.processing"
          class="bg-indigo-600 text-white px-6 py-2 rounded hover:bg-indigo-700 disabled:opacity-50"
        >
          {{ form.processing ? 'Зберігаємо...' : 'Зберегти' }}
        </button>
      </form>
    </div>
  </AuthenticatedLayout>
</template>
```

> `form.put(...)` — Inertia сама зробить POST з `_method=PUT` під капотом. Тобі робити нічого.

---

### Крок 7. Flash-повідомлення (toast)

Зараз `redirect()->route('posts.index')->with('success', 'Створено')` працює, але Vue про нього не знає.

Відкрий `app/Http/Middleware/HandleInertiaRequests.php`. У `share()` додай:

```php
public function share(Request $request): array
{
    return [
        ...parent::share($request),
        'auth' => [
            'user' => $request->user(),
        ],
        'flash' => [
            'success' => fn () => $request->session()->get('success'),
            'error' => fn () => $request->session()->get('error'),
        ],
    ];
}
```

Тепер `usePage().props.flash.success` доступний у Vue.

Створи `resources/js/Components/FlashMessage.vue`:

```vue
<script setup>
import { usePage } from '@inertiajs/vue3'
import { computed, ref, watch } from 'vue'

const flash = computed(() => usePage().props.flash)
const visible = ref(false)

watch(flash, (val) => {
  if (val?.success || val?.error) {
    visible.value = true
    setTimeout(() => (visible.value = false), 3000)
  }
}, { immediate: true })
</script>

<template>
  <div
    v-if="visible && (flash.success || flash.error)"
    class="fixed top-4 right-4 px-4 py-3 rounded shadow-lg"
    :class="flash.success ? 'bg-green-500 text-white' : 'bg-red-500 text-white'"
  >
    {{ flash.success || flash.error }}
  </div>
</template>
```

Підключи в `AuthenticatedLayout.vue` (десь у `<template>`):

```vue
<FlashMessage />
```

І не забудь:
```vue
import FlashMessage from '@/Components/FlashMessage.vue'
```

**Перевір:** після створення поста — у правому верхньому куті 3 секунди світиться "Пост створено!".

---

### Крок 8. Поглянь, що відбувається в Network

Відкрий DevTools → Network. Очисти. Клікай по постах, переходь між сторінками.

Що побачиш:
- Перший запит — повний HTML
- Усі наступні — XHR з JSON (заголовок `X-Inertia: true`)
- У JSON — об'єкт `{component, props, url, version}`
- Жодних повних перезавантажень

---

## 🧠 Аналогії для Vue-розробника

| Vue світ (звичайний SPA) | Inertia |
|---|---|
| `axios.get('/api/posts')` | Контролер віддає `Inertia::render(..., ['posts' => ...])` |
| Pinia store з юзером | `usePage().props.auth.user` (без жодного store) |
| `<router-link to="/posts">` | `<Link href="/posts">` (з `@inertiajs/vue3`) |
| `router.push('/posts')` | `router.visit('/posts')` |
| `axios.post('/api/posts', data)` | `useForm({...}).post('/posts')` |
| Помилки валідації від API → state | `form.errors.title` (автоматично) |
| `isLoading = true` на час запиту | `form.processing` (автоматично) |
| Toast після успіху | flash через shared data |
| FormData для файлів | `form.post(..., { forceFormData: true })` |
| Reset форми | `form.reset()` |

---

## ✅ Самоперевірка

- [ ] Усі 5 сторінок (index, show, create, edit + delete-action) — Vue
- [ ] Видалив старі Blade-файли (`resources/views/posts/`)
- [ ] Навігація між сторінками — без full reload (перевір у Network)
- [ ] Помилки валідації показуються під полями
- [ ] Кнопка submit блокується під час `form.processing`
- [ ] Flash-повідомлення з'являються після дії і зникають через 3 сек
- [ ] Розумієш, чому тут НЕ потрібен REST API
- [ ] Розумієш, що таке `useForm` і чим він кращий за ручний axios
- [ ] Знаєш, що `<Link>` і `router.visit()` — це Inertia-навігація
- [ ] Розумієш, що таке shared data і де її редагувати

---

## 🐛 Часті помилки в Part 7b

| Помилка | Причина | Фікс |
|---|---|---|
| Сторінка перезавантажується (full reload) | Використав `<a href>` замість `<Link>` | Заміни на `<Link>` |
| Кнопка delete не працює | `<button>` без обробника | Зроби `@click` + `router.delete(...)` |
| `form.errors.X` порожні | Контролер повертає JSON, не редірект | Поверни `redirect()->back()->withErrors(...)` (Form Request робить це сам) |
| `Component Posts/Index not found` | Назва файлу не співпадає з `render(...)` | Перевір регістр (`Index` vs `index`) |
| `usePage is not defined` | Забув імпорт | `import { usePage } from '@inertiajs/vue3'` |
| Vite не бачить новий .vue файл | Кеш | Перезапусти `npm run dev` |
| Flash messages не показуються | Не додав у `share()` | Перевір `HandleInertiaRequests` |
| Стрілки браузера (back/forward) ламаються | Старий кеш | Зробити `router.reload()` після проблеми |

---

## 💬 Коли писати мені в чат

- **"Готово, перевір Vue-сторінки"** — після кроку 7
- **"Як зробити X у Vue?"** — наприклад, autocomplete, modal, file upload
- **"Помилка Y"** — з повним текстом + скріном Network
- **"Чим Inertia v1 відрізняється від v2?"** — пояснимо
- **"Можу йти на Part 8?"**

---

## 🗺️ Що ти побудував — велика картина

**Як тепер виглядає один CRUD-маршрут від URL до екрана:**

```
Browser  GET /posts
    │
    ▼
PostController@index()
    └── return Inertia::render('Posts/Index', ['posts' => Post::latest()->get()])
    │
    ▼                         ← перший запит: повний HTML (SSR-like)
resources/js/Pages/Posts/Index.vue    ← Inertia свопає компонент без reload
    └── defineProps({ posts })         ← дані прийшли як пропси, не через axios

Browser  <Link href="/posts/create">   ← XHR, не перезавантаження
    │
    ▼
PostController@create()
    └── return Inertia::render('Posts/Create')

Browser  submit форми через useForm
    │
    ▼
PostController@store()   ← Form Request валідує
    ├── якщо помилки → redirect()->back()  → form.errors.title заповнюється
    └── якщо ок → redirect()->route('posts.index')->with('success', '...')
                             → flash-повідомлення через shared data
```

**`useForm` — чому він кращий за axios вручну:**

```
// Ручний axios (те, що ти робив раніше)
const isLoading = ref(false)
const errors = ref({})
const submit = async () => {
    isLoading.value = true
    try {
        await axios.post('/posts', form.value)
        router.push('/posts')
    } catch(e) {
        if (e.response.status === 422) errors.value = e.response.data.errors
    } finally { isLoading.value = false }
}

// useForm (Inertia)
const form = useForm({ title: '', content: '' })
const submit = () => form.post('/posts', { onSuccess: () => router.visit('/posts') })
// form.processing, form.errors.title — автоматично
```

**Що тепер залишилось від Blade:** тільки `resources/views/app.blade.php` — одна обгортка, всередині якої Inertia монтує Vue. Більше Blade не пишеш.

---

## ➡️ Далі: [Part 8 — Зв'язки між моделями](part-08-relationships.md)

Тепер кожен пост має автора, у поста — коментарі. Розберемо relationships і проблему N+1.
