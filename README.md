# Gestion d'articles — Symfony 4.4

> Application Symfony de gestion d'articles et de catégories (entités Doctrine `Article`/`Category`, formulaires, migrations).

## Technologies

- PHP 7.1+ / Symfony 4.4, Doctrine ORM, Twig
- MySQL

## Installation

```bash
composer install
cp .env.example .env        # renseigner DATABASE_URL et APP_SECRET
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate
symfony serve               # ou php -S localhost:8000 -t public
```

## Auteur

**Omar Kochtane** — ISET Kélibia
