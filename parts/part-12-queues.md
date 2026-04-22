# Part 12: Queues + Jobs (фонові задачі)

> **Roadmap:** Junior+ essential (обов'язкова частина)
> **Час:** 1–2 год
> **Prereq:** Part 11 пройдена (бажано — тести допоможуть тобі бачити, що Job спрацював)

> 🔥 **Це обов'язкова навичка.** Будь-який реальний проєкт відправляє email, генерує PDF, обробляє завантаження, кличе зовнішні API — усе це йде в чергу. Без queues пишеш або повільні застосунки, або зовсім нічого серйозного.

---

## 🎯 Мета частини

Після Part 12 ти будеш:
- Розуміти, що таке черга (queue) і коли вона потрібна
- Вміти створювати Jobs і запускати їх асинхронно
- Запускати worker (`php artisan queue:work`)
- Розуміти failed jobs і як їх ретраїти
- Реалізуєш реальний сценарій: "при додаванні коментаря — у фоні нотифікація автору поста"

---

## 📚 Теорія (~15 хв)

### Що таке черга і навіщо

Уяви, що при створенні поста твій код:
1. Зберігає пост у БД (50ms)
2. Відправляє email автору про модерацію (2000ms — повільно!)
3. Генерує превʼю-картинку (3000ms — ще повільніше!)
4. Викликає зовнішній API "post created" (1000ms)

**Без черги:** юзер чекає **6+ секунд** на response. Жах.

**З чергою:**
1. Зберігаєш пост (50ms)
2. **Кидаєш у чергу** "відправити email", "згенерувати превʼю", "викликати API" — це майже миттєво (5ms кожне)
3. Юзер отримує редірект через ~70ms

А **окремий процес (worker)** в фоні бере задачі з черги і виконує. Юзеру байдуже, скільки це триває — він уже бачить успіх.

**Аналогія JS/Vue:**
- Без черги ≈ `await fetch1(); await fetch2(); await fetch3();` (юзер чекає всю послідовність)
- З чергою ≈ кинув три `setTimeout(...)` і пішов далі. Тільки `setTimeout` працює на сервері в окремому процесі, а не в браузері.

### Типи задач, які КИДАЮТЬ у чергу

✅ **Кидай у чергу:**
- Відправка email/SMS/push-нотифікацій
- Генерація PDF/Excel/превʼю
- Імпорт/експорт великих файлів
- Виклики зовнішніх API (особливо повільних)
- Обчислення статистики

❌ **НЕ кидай у чергу:**
- Запис основних даних у БД (юзер має побачити результат одразу)
- Авторизація / валідація
- Отримання даних для рендеру сторінки

### Драйвери черг

Laravel підтримує кілька "сховищ" для задач:

| Драйвер | Коли | Setup |
|---|---|---|
| **`sync`** | За замовчуванням. Виконує одразу (синхронно) — **не справжня черга** | Нічого |
| **`database`** | Для навчання / маленьких проєктів | Одна міграція |
| **`redis`** | Прод. Швидко, надійно | Redis-сервер |
| **`sqs`** | AWS-проєкти | AWS-аккаунт |

Будемо вчити на `database` — найпростіше, без зовнішніх сервісів.

### Job — що це за клас

`Job` — це PHP-клас із одним методом `handle()`. Laravel:
1. Серіалізує Job (зберігає в БД)
2. Worker дістає його, десеріалізує, викликає `handle()`

**Аналогія Vue:** як composable-функція, тільки запускається в окремому процесі на сервері.

---

## 🛠️ Практика — крок за кроком

### Крок 1. Налаштуй драйвер `database`

Відкрий `.env`. Знайди:
```env
QUEUE_CONNECTION=sync
```

Заміни на:
```env
QUEUE_CONNECTION=database
```

> ⚠️ Потім очисти конфіг-кеш (про всяк випадок):
> ```bash
> php artisan config:clear
> ```

---

### Крок 2. Запусти міграції для черги

У Laravel 12 таблиця `jobs` уже створена в дефолтних міграціях (запущена в Part 1). Перевір:

```bash
php artisan tinker
>>> Schema::hasTable('jobs')
=> true
>>> Schema::hasTable('failed_jobs')
=> true
>>> exit
```

Якщо немає — додай:
```bash
php artisan queue:table
php artisan queue:failed-table
php artisan migrate
```

---

### Крок 3. Створи свій перший Job

```bash
php artisan make:job NotifyPostAuthorOfNewComment
```

Файл `app/Jobs/NotifyPostAuthorOfNewComment.php`:

```php
<?php

namespace App\Jobs;

use App\Models\Comment;
use Illuminate\Bus\Queueable;
use Illuminate\Contracts\Queue\ShouldQueue;
use Illuminate\Foundation\Bus\Dispatchable;
use Illuminate\Queue\InteractsWithQueue;
use Illuminate\Queue\SerializesModels;
use Illuminate\Support\Facades\Log;

class NotifyPostAuthorOfNewComment implements ShouldQueue
{
    use Dispatchable, InteractsWithQueue, Queueable, SerializesModels;

    public function __construct(public Comment $comment)
    {
    }

    public function handle(): void
    {
        $author = $this->comment->post->user;
        $commenter = $this->comment->user;

        // Імітуємо повільну операцію (наприклад, відправку email)
        sleep(3);

        Log::info("Нотифікація для {$author->name}: {$commenter->name} прокоментував твій пост #{$this->comment->post_id}");
    }
}
```

**Що тут важливого:**
- `implements ShouldQueue` — каже Laravel: "це асинхронна задача, кидай у чергу, не виконуй одразу"
- `public Comment $comment` — Job отримує модель у конструкторі (Laravel її серіалізує + дістає назад при виконанні)
- `handle()` — те, що буде виконано **в worker-процесі**
- `sleep(3)` — імітація повільної задачі. У реальному житті це був би `Mail::to(...)->send(...)` або виклик API.

> 💡 У реальному проєкті замість `Log::info` буде `Mail::to($author)->send(new CommentReceived(...))`. Email — Part 13 (якщо буде).

---

### Крок 4. Диспетчер у контролері

Відкрий `app/Http/Controllers/CommentController.php`. У методі `store`:

```php
use App\Jobs\NotifyPostAuthorOfNewComment;

public function store(Request $request, Post $post)
{
    $validated = $request->validate([
        'body' => ['required', 'string', 'min:1', 'max:1000'],
    ]);

    $comment = $post->comments()->create([
        'body' => $validated['body'],
        'user_id' => $request->user()->id,
    ]);

    // Не блокуємо response — кидаємо в чергу
    NotifyPostAuthorOfNewComment::dispatch($comment);

    return back()->with('success', 'Коментар додано');
}
```

`Job::dispatch(...)` — кладе задачу в БД (таблицю `jobs`). Контролер одразу повертає response юзеру. Worker візьме задачу пізніше.

---

### Крок 5. Запусти worker

Відкрий **окремий термінал** (не закриваючи поточний з `npm run dev`):

```bash
php artisan queue:work
```

Worker почне опитувати таблицю `jobs` кожну секунду.

> 💡 **Важливо:** worker — це окремий процес. Якщо ти його не запустиш — твої Jobs ніколи не виконаються. Вони просто будуть лежати в БД.

---

### Крок 6. Перевір роботу

1. У браузері відкрий пост, додай коментар
2. **Натисни Send** і одразу глянь у термінал з worker-ом

Має статись:
- Юзер бачить редірект миттєво (контролер не чекав)
- В терміналі worker-а через ~3 секунди з'явиться лог
- У `storage/logs/laravel.log` — рядок "Нотифікація для ..."

```bash
tail -f storage/logs/laravel.log
```

---

### Крок 7. Failed jobs (що, коли все ламається)

Симулюй помилку — у `handle()` додай:

```php
public function handle(): void
{
    throw new \Exception('Тестова помилка');
}
```

Додай коментар → worker спробує виконати → впаде → ретрайне ще 2 рази (за замовчуванням 3 спроби) → запише в `failed_jobs`.

Подивись:
```bash
php artisan queue:failed
```

Побачиш список упалих задач.

**Ретрай вручну:**
```bash
php artisan queue:retry all  # ретрайнути всі
# або конкретну за uuid:
php artisan queue:retry <uuid>
```

**Видалити failed:**
```bash
php artisan queue:flush
```

> Поверни `handle()` назад до робочого стану.

---

### Крок 8. Налаштуй retry-логіку

У Job додай властивості:

```php
class NotifyPostAuthorOfNewComment implements ShouldQueue
{
    // ...

    public int $tries = 3;          // максимум 3 спроби
    public int $backoff = 60;       // секунд між спробами
    public int $timeout = 30;       // вбити, якщо триває > 30 сек

    public function handle(): void { ... }
}
```

---

### Крок 9. Корисні команди queue

```bash
php artisan queue:work              # запустити worker (foreground)
php artisan queue:work --queue=default,emails  # кілька черг
php artisan queue:work --tries=3 --timeout=60   # параметри з CLI
php artisan queue:listen            # як work, але перезавантажується при змінах коду (повільніше, для dev)
php artisan queue:failed            # список failed
php artisan queue:retry <uuid>      # ретрай
php artisan queue:retry all         # ретрай всіх
php artisan queue:flush             # видалити failed
php artisan queue:clear             # видалити всі pending з черги (обережно!)
```

> ⚠️ **`queue:work` НЕ підхоплює зміни коду** — після правки Job треба зупинити (`Ctrl+C`) і знову запустити. Інакше worker крутить старий код.

---

### Крок 10. Тест Job через Pest

Створи `tests/Feature/CommentNotificationTest.php`:

```php
<?php

use App\Jobs\NotifyPostAuthorOfNewComment;
use App\Models\Post;
use App\Models\User;
use Illuminate\Foundation\Testing\RefreshDatabase;
use Illuminate\Support\Facades\Queue;
use function Pest\Laravel\actingAs;

uses(RefreshDatabase::class);

it('dispatches notification job when comment is created', function () {
    Queue::fake();

    $user = User::factory()->create();
    $post = Post::factory()->create();

    actingAs($user)
        ->post("/posts/{$post->slug}/comments", [
            'body' => 'Cool post!',
        ])
        ->assertRedirect();

    Queue::assertPushed(NotifyPostAuthorOfNewComment::class);
});
```

`Queue::fake()` — каже Laravel: "не виконуй Jobs насправді, просто запам'ятай, що їх диспетчили". Це робить тести швидкими і надійними.

Запусти:
```bash
php artisan test --filter CommentNotification
```

---

## 🧠 Аналогії для Vue-розробника

| Frontend / JS | Laravel Queues |
|---|---|
| `setTimeout(() => fetch(...), 0)` | `Job::dispatch()` (кинути у фон) |
| Web Worker для важких обчислень | Окремий queue worker процес |
| `Promise.all([...])` для паралелі | `Bus::batch([job1, job2])` (батчинг) |
| Sentry для упалих background задач | `failed_jobs` таблиця + Telescope |
| `setInterval(...)` для повторюваних | Laravel Scheduler (`app/Console/Kernel.php`) |
| Service Worker (Background Sync) | Queue + worker daemon |

---

## ✅ Самоперевірка

- [ ] Виставив `QUEUE_CONNECTION=database` в `.env`
- [ ] Створив Job, який реалізує `ShouldQueue`
- [ ] Диспетчер з контролера працює
- [ ] Запустив `queue:work`, бачив виконання
- [ ] Розумієш, чому `queue:work` треба перезапускати після змін коду
- [ ] Симулював помилку, бачив failed job, зробив `retry`
- [ ] Розумієш, що кидати в чергу, а що — ні
- [ ] Знаєш, що `Queue::fake()` робить у тестах
- [ ] Знаєш, чому драйвер `sync` (default) — НЕ справжня черга

---

## 🐛 Часті помилки в Part 12

| Помилка | Причина | Фікс |
|---|---|---|
| Job не виконується | Не запущений `queue:work` | Запусти в окремому терміналі |
| Зміни в Job не підхоплюються | `queue:work` крутить старий код | Зупини (Ctrl+C) і запусти знову |
| `Class App\Jobs\X not found` | Забув `use` у контролері | Додай `use App\Jobs\X;` |
| `Serialization of 'Closure' is not allowed` | Кинув у Job замикання (closure) | Передавай тільки моделі/прості дані |
| Job виконався синхронно | Не імплементує `ShouldQueue` | Додай `implements ShouldQueue` |
| `failed_jobs` порожній, але Job не виконався | `QUEUE_CONNECTION=sync` | Зміни на `database` + `php artisan config:clear` |
| Worker їсть багато пам'яті | Працює довго, не перезапускається | Use Supervisor у проді з `--max-time=3600` |

---

## 💬 Коли писати мені в чат

- **"Job не виконується, ось логи"** — кидай вивід `queue:work`
- **"Як кинути в чергу X?"** — наприклад, генерацію превʼю
- **"Хочу Redis замість database"** — окремий хід (потребує Redis локально)
- **"Як зробити cron-задачу (періодичну)?"** — Laravel Scheduler, окрема тема
- **"Готово, можу йти далі?"**

---

## 🗺️ Що ти побудував — велика картина

**Як черга працює — повний цикл:**

```
CommentController@store()
    │
    ├── Comment::create([...])              ← швидко (БД)
    │
    └── NotifyPostAuthorOfNewComment::dispatch($comment)
        │                                   ← миттєво (просто записує в таблицю jobs)
        ▼
        таблиця `jobs`:
        { id: 1, payload: { job: "Notify...", data: { comment_id: 5 } } }

Відповідь повернулась юзеру ← вже тут, не чекає email-а

        ▼  (окремий процес)
queue:work (worker)
    │
    └── Читає таблицю jobs → виконує NotifyPostAuthorOfNewComment::handle()
            └── Mail::to($author)->send(new CommentNotification($comment))
                                                ↑ це може зайняти 1-2 секунди
```

**Що кидати в чергу, що — ні:**

```
✅ У чергу:                        ❌ Синхронно (не в чергу):
Email / SMS-нотифікації            Запис у БД (це і є "швидко")
Генерація PDF / thumbnails         Читання даних для відповіді юзеру
Зовнішні API (повільні)            Redirect після store/update
Масовий import/export              Будь-що, що потрібне юзеру прямо зараз
```

**Три ключові команди:**

```bash
php artisan queue:work          # запускає worker (тримай у окремому терміналі)
php artisan queue:failed        # переглянути провалені задачі
php artisan queue:retry all     # повторити всі провалені
```

**У продакшені:** `queue:work` запускають через **Supervisor** (process manager) — він перезапускає worker якщо той впав. Без Supervisor черга "зупиняється" якщо сервер перезавантажується.

---

## ➡️ Далі: [Part NEXT — Що вчити після Part 12](part-NEXT.md)

Part 11 і Part 12 закрили **обов'язковий junior+ мінімум**. Тепер — фінальний файл з планом росту: Tier 1/2/3 топіків, кар'єра, як уникнути tutorial hell.

Короткий список того, що знайдеш у Part NEXT:

1. **Заглибитись у Mail** — реалізувати справжню email-нотифікацію в `NotifyPostAuthorOfNewComment` (через Mailtrap для dev)
2. **Real-time** — додати WebSocket-нотифікації автору, коли його пост коментують (Laravel Reverb)
3. **Деплой** — запустити свій блог у продакшен (Forge / VPS), не забувши Supervisor для worker-а
4. **Filament** — admin-панель для модерації постів і коментарів за 15 хвилин

Якщо хочеш — пиши **"роби Part 13 про Mail"** і продовжимо.
