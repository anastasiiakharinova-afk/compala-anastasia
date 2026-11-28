# Учебный проект Laravel

Харинова Анастасия Романовна, группа ИСП-039.

Практические работы 10–12: структура Laravel, маршрутизация и контроллеры.

## Отчёты

- [Работа 10 — структура проекта и Artisan](otchets/report-10.docx)
- [Работа 11 — маршрутизация](otchets/report-11.docx)
- [Работа 12 — контроллеры](otchets/report-12.docx)

## Запуск

Для зависимостей из composer.lock требуется PHP 8.4.1 или новее и Composer.

```sh
composer install
```

Скопируйте `.env.example` в `.env`, затем выполните:

```sh
php artisan key:generate
php artisan migrate
php artisan serve
```

При использовании SQLite создайте пустой файл `database/database.sqlite` перед миграцией.

## Проверяемые адреса

`/`, `/about`, `/user/7`, `/hello`, `/hello/Анастасия`, `/posts/5/comments/2`, `/posts/3`.

Последняя версия использует PageController для главной страницы, приветствия и пользователя. Снимки файлов маршрутов для этапов 10 и 11 находятся в папке `examples` и не подключаются автоматически.
