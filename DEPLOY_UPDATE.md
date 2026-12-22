# Обновление «База знаний — Сети и БД (PWA v6)» на GitHub Pages

В версии **v6**:
- **Уникальные имена в топе (без учёта регистра):** проверка `name=ilike.` перед отправкой, обработка `409` / PostgreSQL `23505`, валидация 2–24 символа, схлопывание пробелов. Чужую строку затереть нельзя; своё имя можно обновлять.
- **Аватарки в профиле и топе:** 16 готовых цветных аватарок + загрузка фото с телефона (авто-сжатие через `<canvas>` до `96×96` JPEG). Если колонки `avatar` ещё нет в Supabase, приложение мягко повторяет отправку без неё и подсказывает выполнить SQL-миграцию.
- **Критический CSS-фикс для телефонов (320/360/390px):** системные `overflow-x: hidden`, `box-sizing: border-box`, `min-width: 0`, `overflow-wrap: anywhere` и убранный `white-space: nowrap` с длинных кнопок/вариантов/ячеек — ни вопросы, ни формулы, ни варианты ответов больше не вылезают за границы экрана.
- **`sw.js` обновлён до `baza-znaniy-pwa-v6`** (`supabase.co` мимо кэша, `index.html` network-first, `skipWaiting()`, `clients.claim()`).

## Шаг 1. SQL-миграция в Supabase (SQL Editor)
Откройте **Supabase → SQL Editor → New query** и выполните этот скрипт один раз:

```sql
-- 1. Таблица (если ещё не создана)
create table if not exists public.leaderboard (
  player_id text primary key,
  name text not null,
  total integer not null default 0,
  correct integer not null default 0,
  streak integer not null default 0,
  best_streak integer not null default 0,
  score integer not null default 0,
  updated_at timestamptz not null default now()
);

-- 2. Добавляем колонку для аватарок (preset или data:image/jpeg;base64,...)
alter table public.leaderboard
  add column if not exists avatar text;

-- 2b. Переименовываем запрещённое дефолтное имя «Я» / «я»
update public.leaderboard
set name = 'Игрок_' || substr(md5(player_id), 1, 4)
where lower(trim(name)) = 'я';

-- 3. Безопасно переименовываем возможные существующие дубликаты имён (без учёта регистра)
with ranked as (
  select player_id, name,
         row_number() over (partition by lower(trim(name)) order by updated_at asc, player_id asc) as rn
  from public.leaderboard
)
update public.leaderboard l
set name = left(l.name, 20) || '_' || r.rn
from ranked r
where l.player_id = r.player_id and r.rn > 1;

-- 4. Уникальный индекс по имени без учёта регистра
create unique index if not exists leaderboard_name_lower_uidx
  on public.leaderboard (lower(name));

-- 5. Права и RLS-политики
grant usage on schema public to anon, authenticated;
grant select, insert, update on public.leaderboard to anon, authenticated;

alter table public.leaderboard enable row level security;

drop policy if exists "Public read leaderboard" on public.leaderboard;
create policy "Public read leaderboard"
  on public.leaderboard for select using (true);

drop policy if exists "Public insert leaderboard" on public.leaderboard;
create policy "Public insert leaderboard"
  on public.leaderboard for insert with check (true);

drop policy if exists "Public update leaderboard" on public.leaderboard;
create policy "Public update leaderboard"
  on public.leaderboard for update using (true) with check (true);

-- 6. Обновляем схему PostgREST
notify pgrst, 'reload schema';
```

## Шаг 2. Замена файлов в GitHub Pages
Перетащите из архива `baza-znaniy-pwa-github-pages-v6.zip` в корень репозитория:
- **`index.html`**
- **`sw.js`**
- **`README.md`**
- **`DEPLOY_UPDATE.md`**

После деплоя откройте сайт в инкогнито или перезапустите установленное PWA с интернетом.
