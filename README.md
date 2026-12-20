<img width="931" height="445" alt="image" src="https://github.com/user-attachments/assets/dffe81b1-a0f1-42a3-9bc1-a8ab746d73c6" />





# Velke — Games & Live Casino



Velke is a responsive gaming and casino-style website with a Laravel backend, MySQL storage, member accounts, and an admin workspace.

> **Demo:** [Open the live demo](https://velke.pp.ua)  
> **Contact:** [Contact ](https://t.me/nonstopapi)
>
> Replace the demo URL and Telegram username above with your own before publishing this README.

## Features

- Responsive homepage with game catalog, promotional banners, search, and mobile navigation
- Member login, account page, transaction history, and support tickets
- Role-aware admin and agent workspaces
- Admin tools for managing accounts, site settings, game visibility, banners, and support replies
- Demo sports markets with illustrative odds and selectable preview markets
- Laravel-backed API with MySQL database support

## Demo limitations

This project is a UI and management-system demo. Real game launches, payment processing, and live sports odds are not connected. Sports odds shown in the demo are illustrative only; selecting them does not place a bet or change an account balance. A provider integration and valid credentials are required before enabling those services.

## Technology

- PHP 8.2+
- Laravel 12
- MySQL / MariaDB
- React-based frontend build

## Run locally

1. Install PHP 8.2+, Composer, and MySQL or MariaDB.
2. Install PHP dependencies with `composer install`.
3. Copy `.env.example` to `.env`, configure the database, and create an application key:

   ```sh
   cp .env.example .env
   php artisan key:generate
   ```

4. Create the database tables:

   ```sh
   php artisan migrate
   ```

5. Start Laravel:

   ```sh
   php artisan serve
   ```

The Laravel project serves the prebuilt frontend included in `public/assets`. For cPanel upload instructions, see [CPANEL.md](./CPANEL.md).

## Demo administrator

The first API request creates the initial administrator account:

- Username: `admin`
- Password: `123456`

Change this password immediately after the first sign-in. Never use the demo password on a public production site.

## License and assets

Review the licenses and usage rights for all third-party code, artwork, and game-provider assets before redistributing or deploying this project.
