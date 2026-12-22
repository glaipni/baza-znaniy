# Как обновить «База знаний — Сети и БД (PWA v5)» на GitHub Pages

В версии **v5** вкладка **«Топ»** получила **живую синхронизацию с Supabase** — все друзья автоматически видят актуальные результаты друг друга в одном общем рейтинге (с резервным офлайн-режимом на кодах `BZ1:`).

Все **419 вопросов** (`137` Из PDF + `100` Похожие + `182` Quizlet), фильтр «Quizlet», режим «Свой ответ (карточки)», стрик дней и миграция личных данных полностью сохранены.

## Шаг 1. Один раз создайте таблицу в Supabase (SQL Editor)
Если таблица `public.leaderboard` ещё не создана, откройте **Supabase → SQL Editor → New query** и выполните:

```sql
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

alter table public.leaderboard enable row level security;

create policy "Public read leaderboard"
  on public.leaderboard for select using (true);

create policy "Public insert leaderboard"
  on public.leaderboard for insert with check (true);

create policy "Public update leaderboard"
  on public.leaderboard for update using (true) with check (true);
```

## Шаг 2. Загрузите обновление v5 на GitHub Pages
### Способ А. Через веб-интерфейс GitHub
1. Откройте репозиторий → **Add file → Upload files**.
2. Распакуйте `baza-znaniy-pwa-github-pages-v5.zip` и перетащите файлы:
   - `index.html`
   - `sw.js` *(кэш поднят до `baza-znaniy-pwa-v5`, запросы к `supabase.co` идут строго мимо кэша)*
   - `README.md`
   - `DEPLOY_UPDATE.md`
3. Напишите сообщение коммита: `Update PWA to v5 (live Supabase leaderboard)`.
4. Нажмите **Commit changes**.

### Способ Б. Через Git
```bash
git add index.html sw.js README.md DEPLOY_UPDATE.md
git commit -m "Update PWA to v5 (live Supabase leaderboard)"
git push
```

## Шаг 3. Проверка и обновление у друзей
1. Дождитесь завершения деплоя в **Actions** / **Settings → Pages** (30–90 сек).
2. Откройте вкладку **«Топ»**: должен гореть статус **`Онлайн • Supabase`**, введите имя и нажмите **«Отправить и обновить»**.
3. Друзьям на Android/iPhone достаточно открыть PWA с интернетом (при появлении плашки **«Доступна новая версия»** нажать **«Обновить»**). Личные вопросы, прогресс, ошибки, избранное, стрик и имя сохранятся автоматически.
