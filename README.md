# API-laravel11

REST API built with Laravel 11.

## What it is

A study project: a REST API built with Laravel 11. The Laravel application lives in `API-laravel11-new/` and currently exposes a single endpoint:

| Method | Endpoint | Response |
| --- | --- | --- |
| GET | `/api/users` | JSON with `status` and `message` |

The repository also has a `README.md` inside `API-laravel11-new/` with the step-by-step notes used while building the project (in Portuguese).

## Stack

- PHP 8.2+, Laravel 11
- MySQL 8+
- Composer
- PHPUnit (tests)

## How to run

From the repository root:

```bash
cd API-laravel11-new
cp .env.example .env   # edit the database credentials in .env
composer install
php artisan key:generate
php artisan migrate
php artisan db:seed
php artisan serve
```

The API is available at <http://127.0.0.1:8000/api/users>.

## Tests

```bash
php artisan test
```

## Repository structure

```text
.
└── API-laravel11-new/   # Laravel 11 application
    ├── app/
    ├── routes/
    │   └── api.php      # API routes (GET /api/users)
    ├── tests/
    └── README.md        # build notes (Portuguese)
```
