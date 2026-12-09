# 🧠 QuizLaravel

A Laravel application workspace associated with an academic lecture and quiz dashboard concept.

![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)

## Repository layout

- `Academic Lecture Management Dashboard.pdf` — project design/reference document
- `laravel-quiz/` — Laravel application source

## Technologies

The nested app is based on Laravel 12 and PHP 8.2+, with Vite and Tailwind CSS for the front-end build. The current source is an application scaffold; this README does not claim that quiz or lecture-management features are fully implemented.

## Run locally

```bash
cd laravel-quiz
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate
npm install
npm run dev
php artisan serve
```

Configure a database in `.env` before running migrations.
