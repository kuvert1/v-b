# SKYLOOT — магазин для Fortnite (Next.js + TypeScript + Tailwind + Supabase)

Независимый магазин. Не является официальным магазином Epic Games. Логотип, персонажи и обложки в `public/art` нарисованы с нуля (`scripts/art.py`), ассеты Epic не используются.

## Быстрый старт (демо-режим, без Supabase)
```bash
npm install
cp .env.example .env.local     # впишите ADMIN_PASSWORD (от 10 символов)
npm run dev                    # http://localhost:3000, админка: /admin
```
Без переменных Supabase данные лежат в `.data/store.json`, загрузки — в `.data/uploads`. Заказы и остатки работают по-настоящему, платежи и выдача не имитируются. В демо-режиме оформление заказа не требует входа.

## Подключение Supabase
1. Создайте проект. В **SQL Editor** выполните `supabase/schema.sql`, затем `supabase/seed.sql`.
2. В `.env.local` задайте `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY` (последний — только на сервере).
3. **Authentication → Users**: создайте пользователя-администратора и выполните
   `insert into admins (user_id) select id from auth.users where email = 'you@example.com';`
4. Вход в админку — `/admin/login` (email + пароль). Покупатели могут регистрироваться на `/account/login`.

## Что где
- `src/lib/server/store.ts` — единый интерфейс данных; реализации `demo-store.ts` и `supabase-store.ts`.
- `supabase/schema.sql` — таблицы, RLS и функция `place_order`: цены, остатки и промокод считает база в одной транзакции.
- Корзина и избранное — `localStorage`. Заказ без входа открывается по секретной ссылке (номер + токен).
- `src/lib/server/integrations.ts` — интерфейсы под платёжную систему и автовыдачу (пока не подключены).

## Безопасность
- Права админа проверяются на сервере в каждом действии и в layout; в Supabase дополнительно работает RLS.
- Пароль Epic Games не запрашивается нигде. Поля формы предупреждают об этом.
- Загрузка изображений: PNG/JPG/WebP до 3 МБ, тип проверяется по содержимому.
- Ограничение частоты попыток (вход, промокоды, заказы) хранится в памяти процесса — для нескольких серверов замените на общее хранилище.
- Демо-админка: ограничение попыток — тоже в памяти. В продакшене используйте Supabase-режим и HTTPS (`COOKIE_SECURE=true` для демо-куки).

## Перед запуском в продакшен
- Юристу: правила Epic Games запрещают перепродажу аккаунтов и ограничивают передачу игрового контента и валюты третьими лицами; оформите условия и описание способов получения с учётом этого. Отдельно проверьте требования Fan Content Policy к использованию материалов и названий.
- Уберите `robots: { index: false }` в `src/app/layout.tsx` и демо-плашку, замените тестовые товары и `supportTelegram`.
- Подключите платёж и выдачу через `integrations.ts`.

## Проверки
```bash
npm run build && npm start -p 3100
python3 tests/e2e.py   # Playwright, 40+ сценариев
```
