## 1. Clone the Repository
```
git clone https://github.com/LydiaSierra/GeDocs.git
cd GecDocs
```
## 2. Install Backend Dependencies

composer install

## 3. Install Frontend Dependencies
npm install

## 4. Install Backend Packages
```
composer require spatie/laravel-permission
```
```
php artisan vendor:publish --
provider="Spatie\\Permission\\PermissionServiceProvider"
```
```
composer require barryvdh/laravel-dompdf
```
```
php artisan vendor:publish --provider="Barryvdh\DomPDF\ServiceProvider"
```

# Environment Configuration

## 1. Environment Variables

cp .env.example .env

Cree el archivo .env en la raiz del proyecto.

Copie todo del .env.example y peguelo en el .env creado

## 2. Generate Application Key

php artisan key:generate

## 3. Migrations and Seeders
```
php artisan migrate
```
```
php artisan db:seed
```

## 4. Storage Link
```
php artisan storage:link
```

# Project Execution

```
composer run dev
```
Application Available at:
http://localhost:8000