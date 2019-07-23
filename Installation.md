# Setting Up
You can (and should) set this up in exactly the same way as laravel. The minimal installation steps for local development are outlined below, and you should consult the Laravel documentation for comprehensive Laravel configuration options.

Note that this boilerplate does not support Lumen.

When setting up the project for the first time, please execute the following commands:

```bash
composer install
composer run post-root-package-install
php artisan key:generate
php artisan jwt:secret
php artisan ide-helper:generate
```

Additionally, please carry out the following steps:

 * Remove the composer.lock from the .gitignore file

## Extra Configuration

This boilerplate adds several additional configuration files you should be aware of;
 
 * api.php - Dingo API Configuration
 * jwt.php - Tymon JWT Configuration
 * stubs.php  - This loads custom API stubs for certain artisan generators

It is not necessary to modify them during installation, but you should familiarise yourself with them - just in case you need to change some relevant configurations later.

# CORS
You have two options in terms of how to deal with CORS. You should choose one, depending on what you prefer.

## Add CORS headers to your web-server config
You can add the CORS header configuration to your apache/nginx config for this project. There are example apache and nginx vhost/site files in this project's docs directory which demonstrate how to do this.

## Add the CORS package for laravel
Add and install the following package once you are set up: 
 * https://github.com/barryvdh/laravel-cors

It will handle CORS for you.

# Docker Setup

The docker configuration which comes with this project is quite simple, and should be straightforward to set up; it is based on laradock. If you are running anything on port 80 locally, you will want to stop that first. Make sure you have copied the .env.example to .env

PostgreSQL is recommended due to several features which make it better for API development, such as a native binary-backed UUID type and native JSON type, but you can swap it out for a MySQL or other DB container if you wish.

 * It is recommended that you rename "**your_project**" to the name of your project, inside:
   * docker-compose.yml
   * .env
 * Inside of your .env
   * Set `NGINX_VIRTUAL_HOST` to the domain you wish to use (should be the same as your API_DOMAIN for example)
 * Inside `/env/docker/nginx/sites/laravel.conf`, set the `server_name` to the domain you wish to use
 * Add to your hosts file something like `127.0.0.1 domain` where "domain" is the domain you want to use (locally) - the same as specified in the above steps

## Misc
 * You can add ports to the PostgreSQL container if you wanted to access the DB from your computer
   ```
      ports:
        - ${POSTGRES_PORT}:5432
   ```