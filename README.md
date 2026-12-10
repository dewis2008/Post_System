# Post System

Post System is a Laravel 11 web app for creating, viewing, editing, and deleting posts. Each post has a title and body. Account features include registration, sign-in, and profile management through Jetstream and Livewire.

## Local setup

You’ll need PHP 8.2 or newer with the `pdo_sqlite` extension, Composer, and Node.js 20 or newer with npm.

From the project directory, create a local `.env` from the example if you don't already have one, then install dependencies and run the migrations.

```bash
test -f .env || cp .env.example .env
composer install
npm ci
php artisan key:generate
php artisan migrate
```

The example configuration uses `database/database.sqlite`. Keep your local `.env` out of commits.

Start Laravel and Vite in separate terminals.

```bash
php artisan serve
```

```bash
npm run dev
```

Open [the posts list](http://127.0.0.1:8000/posts) to manage posts or [the home page](http://127.0.0.1:8000/) to register or sign in. The post routes are accessible without an account.

## Tests and asset build

With the local environment set up, run the Laravel test suite against an in-memory SQLite database.

```bash
DB_CONNECTION=sqlite DB_DATABASE=:memory: php artisan test
```

Build the frontend assets with Vite.

```bash
npm run build
```
