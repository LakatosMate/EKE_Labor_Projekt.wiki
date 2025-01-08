# Visual Studio Code

Source Control -> Clone Repository
1. Link: https://github.com/LakatosMate/EKE_Labor_Projekt

## Terminal:
Terminal-> New Terminal
1. cd .\LabProjekt\
1. composer install
1. php artisan config:clear

## Run:
1. php artisan serve

## Egyéb:

### **doctrine/dbal** csomag telepítése:

composer require doctrine/dbal

### Csomagok frissítése:

composer update

# Laravel

## Adatbázis:

### Oszlop nevének modósítása:

php artisan make:migration modify_column_in_users_table --table=users

### Users tábla admin létrehozása:

php artisan db:seed --class=UsersTableSeeder

## Route
**Route-ok listázása:**

php artisan route:list<br>

**Route Chache törlés:**

Amennyiben létrehoztad a új kontrollert és a web.php-ban is bele van írva viszont route hibát kapsz.<br>

php artisan route:clear<br>
php artisan route:cache



