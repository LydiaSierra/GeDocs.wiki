## 1. Clonar el repositorio
```
git clone https://github.com/LydiaSierra/GeDocs.git
cd GecDosc
```
## 2. Instalar dependencias backend

composer install

## 3. Instalar dependencias frontend

npm install

## 4. Instalar paquetes backend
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

# Configuración del entorno

## 1. Variables de entorno

cp .env.example .env

Cree el archivo .env en la raiz del proyecto.

Copie todo del .env.example y peguelo en el .env creado

## 2. Generar clave de la aplicación

php artisan key:generate

## 3. Migraciones y seeders
```
php artisan migrate
```
```
php artisan db:seed
```

## 4. Enlace de almacenamiento
```
php artisan storage:link
```

# Ejecución del proyecto

```
composer run dev
```
Aplicación disponible en:
http://localhost:8000