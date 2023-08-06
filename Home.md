**0: Symfony nuevo proyecto: **

composer create-project symfony/skeleton my-proyect 

composer create-project symfony/website-skeleton my-project

**0.1: Arrancar un proyecto:**

php -S 127.0.0.1:8000 -t public

bin/console server:run

**0.2: Instalar paquetes con flex:**

Recetas flex

**0.3: Configuracion base de datos: **

DATABASE_URL=mysql://db_user:db_password@127.0.0.1:3306/db_name

DATABASE_URL=mysql://root:root@127.0.0.1:3306/prueba

**0.4: Comandos base de datos:**

./bin/console doc:data:cre 

./bin/console doc:data:drop --force

./bin/console make:controller

./bin/console make:entity  

./bin/console doc:sch:update --force  

./bin/console make:migration  

./bin/console doctrine:migrations:migrate 

./bin/console doctrine:migrations:status

**0.5: Comandos Servicios:**

VER INFO servicio especifico:

./bin/console debug:container "App\Service\NombreServicio" 

VER LISTA de servicios registrados:

./bin/console debug:autowiring

0.6: Doctrine Fixtures:

**INSTALACION:**

composer require --dev doctrine/doctrine-fixtures-bundle

CARGAR FIXTURES:

php bin/console doctrine:fixtures:load
 

**Consultas desde doctrine: **

./bin/console doctrine:query:sql "SELECT * FROM article"

{ GENERATE GETTERS AND SETTERS }:

./bin/console make:entity --regenerate App
 

**1: Comands**

**Create controller:**

php bin/console make:controller Default

**Cache:**

./bin/console cache:clear

**Create twig extension: **

./bin/console make:twig-extension

**CREATE REGISTER USER IN SYMFONY WITH ALL**

 php bin/console make:registration-form

