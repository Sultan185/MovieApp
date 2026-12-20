# Movie App

A Laravel app for browsing movies, TV shows and actors, powered by The Movie Database (TMDB) API.

## Features

- **Movies**: popular and now-playing lists, plus a detail page for each movie
- **TV shows**: browse shows and open their details
- **Actors**: browse actors and see their profiles
- Data fetched live from the TMDB API with Laravel's HTTP client
- Presentation logic kept in view models (spatie/laravel-view-models)

## Tech stack

- PHP, Laravel
- Livewire
- TMDB API
- spatie/laravel-view-models

## Getting started

```bash
git clone https://github.com/Sultan185/MovieApp.git
cd MovieApp
composer install
npm install
cp .env.example .env
php artisan key:generate
# add your TMDB read access token to .env as TMDB_TOKEN
npm run dev
php artisan serve
```

---

Built by [Mohamed Ashraf Sultan](https://sultan185.github.io/pro)
