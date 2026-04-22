# Parts — покрокові інструкції

Кожен файл — окрема частина навчання. Йди по черзі, не стрибай уперед.

| # | Файл | Тема | Час | Roadmap |
|---|---|---|---|---|
| 1 | [part-01-setup.md](part-01-setup.md) | Підготовка середовища (Herd, SQLite) + **Як працювати з Клодом** | 1–2 год | Модуль 0 |
| 2 | [part-02-mindset.md](part-02-mindset.md) | Backend mindset (без коду — теорія для фронтендера) | 30–60 хв | Модуль 0.5 |
| 3 | [part-03-laravel-basics.md](part-03-laravel-basics.md) | Routes, controllers, views, Tinker | 2–3 год | Модуль 1 |
| 4 | [part-04-database-eloquent.md](part-04-database-eloquent.md) | БД, міграції, Eloquent, factories | 2–3 год | Модуль 2 |
| 5 | [part-05-crud-blade.md](part-05-crud-blade.md) | Повний CRUD на Blade + Form Request | 2–3 год | Модуль 3 |
| 6 | [part-06-auth-breeze.md](part-06-auth-breeze.md) | Auth через Breeze + Vue + Inertia | 1–2 год | Модуль 4 |
| **7a** | [part-07a-inertia-concepts.md](part-07a-inertia-concepts.md) | **Inertia: концепти і ментальна модель** (без коду) | 1 год | Модуль 5 (теорія) |
| **7b** | [part-07b-inertia-practice.md](part-07b-inertia-practice.md) | **Найважливіший!** Переносимо CRUD на Vue (практика) | 3 год | Модуль 5 (практика) |
| 8 | [part-08-relationships.md](part-08-relationships.md) | User → Posts → Comments + N+1 | 2 год | Модуль 6 |
| 9 | [part-09-authorization.md](part-09-authorization.md) | Policies, права на edit/delete | 1–2 год | Модуль 7 |
| 10 | [part-10-polishing.md](part-10-polishing.md) | Pagination, slugs, modals, фініш | 2–3 год | Модуль 8 |

**Всього:** ~20–25 год чистого часу (базовий трек).

> ⚠️ **Part 7 розбита на 7a + 7b** — спершу концепти, потім практика. Не пропускай 7a, без неї практика буде "магією".

---

## 🔥 Junior+ essentials (обов'язково для роботи)

Ці частини **не опційні**. Без них тебе не візьмуть на нормальну роботу і ти не зможеш підтримувати реальний проєкт. Робиш одразу після того, як блог із Part 10 готовий.

| # | Файл | Тема | Час | Чому критично |
|---|---|---|---|---|
| 11 | [part-11-testing.md](part-11-testing.md) | Тести (Pest + feature tests для блогу) | 2–3 год | Без тестів неможливо рефакторити, додавати фічі, працювати в команді |
| 12 | [part-12-queues.md](part-12-queues.md) | Queues + Jobs (фонові задачі) | 1–2 год | Email, нотифікації, генерація PDF — реальні проєкти без черг не існують |

---

## 🚀 Part NEXT — куди рухатись далі (фінал roadmap)

| # | Файл | Тема |
|---|---|---|
| **NEXT** | [part-NEXT.md](part-NEXT.md) | **Що вчити після Part 12** — план росту, Tier 1/2/3 топіків, кар'єра junior→senior, anti-tutorial-hell |

Прочитай після того, як закінчиш Part 12 — там розкладено по поличках, що вчити за пріоритетом, як уникнути "tutorial hell" і шлях до junior+.

---

## Як працювати

1. Відкрий `part-01-setup.md` — пройди до кінця
2. У кожній частині є секція **"💬 Коли писати мені в чат"** — пиши мені відповідно
3. Не пропускай **самоперевірку** — це твій єдиний індикатор, що дійсно зрозумів
4. Якщо застряг більше 30 хв — питай, не страждай

**Загальний overview** — у [`../laravel-roadmap.md`](../laravel-roadmap.md).
