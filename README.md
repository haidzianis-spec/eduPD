# Learning Platform

Обучающая платформа: курсы, уроки, тесты (с ветвлением, свободными ответами,
компетенциями), видео, ИИ-ассистент, роли доступа.

## Стек
Статический `index.html` (Vanilla JS) + Supabase (auth, БД, storage).
Деплой — Vercel.

## Локальный запуск
Просто открыть `index.html` в браузере, либо:
```
npx serve .
```

## Supabase
Все SQL-миграции — в `migrations/`. Применять по порядку через
Supabase → SQL Editor.

## Деплой на Vercel через GitHub
1. Запушить репозиторий на GitHub (см. ниже).
2. В Vercel: **Add New → Project → Import Git Repository** → выбрать этот репозиторий.
3. Framework Preset: **Other** (или Vercel определит как статику автоматически — конфиг не нужен).
4. Build Command / Output Directory — оставить пустыми (это чистый статический сайт).
5. Deploy. Дальше каждый `git push` в `main` будет разворачиваться автоматически.
