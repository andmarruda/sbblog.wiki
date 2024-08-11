After you clone the SBBlog repository to the folder of your server you must configurated .env with your server's informations and run the following command at terminal.

Clone this project to the folder of your server that will execute SBBlog.

> git clone https://github.com/andmarruda/sbblog.git

Installing composer dependencies from composer.json

> composer install

> php artisan vendor:publish --provider="Lunaweb\RecaptchaV3\Providers\RecaptchaV3ServiceProvider"

If you don't have composer installing following the steps at composer official site.

<a href="https://getcomposer.org/download/" target="_blank">Composer WebSite</a>

Remember to edit .env file adding the database like pgsql, mysql, and so on...
the DB_HOST, DB_PORT, DB_DATABASE, DB_USERNAME and DB_PASSWORD.

For more informations about .env file i recommend you to read the official documentation of laravel at:
[https://laravel.com/docs/11.x/configuration#accessing-configuration-values](https://laravel.com/docs/11.x/configuration#accessing-configuration-values)

SBBlog until now utilizes the database part and APP of laravel env file, the other configurations are not yet implemented.

Change the timezone configuration on the file config/app.php
	'timezone' => 'UTC'
Change UTC to your corresponding timezone, in my case was 'America/Sao_Paulo'

After it all done let's configurate the system's requirements:
> sudo php artisan storage:link

Make the storage accessible so the uploaded file will be available ate ./public.

> sudo php artisan migrate

Create database's structure

> sudo php artisan db:seed

Allowing API to VueJS you need to enable it on Laravel 11.

> php artisan install:api

Sbblog 2.0 now uses VueJS in his admin panel, need to install npm dependencies.

> npm install

We decide to utilize JWT for auth method in Sbblog, it's needed for VueJS

> php artisan jwt:secret

Generates the first user of the system, when you login at the system will be required that you creates another one for security reasons and after this the first are disable.

Username: admin@admin.com

Password: firstUser123

Soon i will post some tutorial at my Youtube channel to explain how to use and get datas from the system.