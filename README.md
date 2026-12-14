# РЕЗЕРВ — магазин спасательного оборудования

Проект: Next.js 16, React 19, TypeScript, Drizzle ORM и PostgreSQL.

## Требования

- Node.js 22 или новее
- npm
- Docker Desktop (для локальной PostgreSQL) либо доступная PostgreSQL 16+

## Запуск локально

1. Распакуйте проект и откройте его папку в терминале.
2. Установите зависимости:

   ```bash
   npm install
   ```

3. Создайте локальный файл переменных окружения:

   **Windows PowerShell**
   ```powershell
   Copy-Item .env.example .env.local
   ```

   **macOS / Linux**
   ```bash
   cp .env.example .env.local
   ```

4. Сгенерируйте секрет администратора. Например:

   ```bash
   openssl rand -hex 32
   ```

   Вставьте результат вместо `replace_with_a_long_random_secret` в `.env.local`.
   Не публикуйте `.env.local` и не отправляйте его в GitHub.

5. Запустите PostgreSQL:

   ```bash
   docker compose up -d db
   ```

   Если PostgreSQL уже установлен, проверьте, что база `rezerv`, пользователь `postgres`
   и пароль совпадают с `DATABASE_URL` в `.env.local`.

6. Создайте таблицы и заполните демонстрационный каталог:

   ```bash
   npm run db:push
   npm run db:seed
   ```

   **Важно:** `db:seed` очищает и заново заполняет таблицы каталога, брендов,
   статей и промокодов демонстрационными данными. Не запускайте его на рабочей базе
   с вашими данными.

7. Запустите сайт:

   ```bash
   npm run dev
   ```

8. Откройте http://localhost:3000

## Проверка проекта

```bash
npm run typecheck
npm run lint
npm run build
```

## GitHub

Создайте пустой репозиторий на GitHub. Затем из папки проекта выполните:

```bash
git init
git add .
git commit -m "Initial rescue equipment store"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

Перед `git add` убедитесь, что `.env.local` не попал в репозиторий. Файл `.env.example`
без секретов можно хранить в GitHub.

В репозитории включён GitHub Actions workflow: он устанавливает зависимости и проверяет
TypeScript, ESLint и production build при push и pull request.

## Публикация в интернете

GitHub Pages не подходит для этого проекта в исходном виде: это Next.js-приложение
с серверными API-маршрутами, авторизацией и PostgreSQL. Статический GitHub Pages
не запускает сервер Next.js и базу данных.

Для публикации подключите GitHub-репозиторий к хостингу, который поддерживает Next.js
(например, Vercel), и создайте отдельную PostgreSQL-базу. В настройках хостинга задайте
`DATABASE_URL` и `ADMIN_KEY`, затем выполните `npm run db:push` и при необходимости
заполните каталог. Не используйте локальную базу Docker как production-базу.

## Важные замечания перед реальным запуском продаж

- Контакты, адрес, ИНН, цены, фотографии и юридические сведения в проекте демонстрационные.
  Замените их на подтверждённые данные компании.
- Проверьте тексты оферты, политики обработки персональных данных и согласия на обработку
  персональных данных с юристом до сбора заявок и заказов.
- Настройте резервное копирование PostgreSQL, мониторинг и HTTPS на production-хостинге.
- Административные API защищены переменной `ADMIN_KEY`; без неё запросы администратора
  отклоняются. Не вставляйте секрет в публичный клиентский код.
