# Comandos

## Migration

**Rodar migrate**

`php artisan migration`

** Passport**

`php artisan passport:install`

**Rodar Migration desfazendo tabelas**

Apaga tudo que já foi feito nas outras tabelas e cria novamente.

`php artisan migrate:fresh`

Pois dessa forma ele desfaz as 2 tabelas e cria as 3 do zero.

**Criar migration**

`php artisan make:migration create_product_categories --path=tresle/Product/Migrations`


**Criar migration para atualizar tabela**

`php artisan make:migration add_image_table_users --table=users --path=tresle/Product/Migrations`

** Resetar o banco de dados **

`php artisan migrate:fresh && php artisan db:seed && php artisan passport:install`