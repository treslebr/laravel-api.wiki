# Comandos

## Migration

**Rodar migrate**

`php artisan migration`

**Rodar Migration desfazendo tabelas **

Exemplo: O usuário quer criar 3 tabelas, com isso ele executou `php artisan migrate` ocorreu algum erro e mesmo assim o laravel criou 2 tabelas. 
Depois que consertar o erro é interessante executar:

`php artisan migration:fresh`

Pois dessa forma ele desfaz as 2 tabelas e cria as 3 do zero.

**Criar migration**

`php artisan make:migration create_product_categories --path=tresle/Product/Migrations`


**Criar migration para atualizar tabela**

`php artisan make:migration add_image_table_users --table=users --path=tresle/Product/Migrations`