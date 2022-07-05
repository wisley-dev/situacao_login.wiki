Aqui estão descritas como as tabelas que deverão ser criadas com suas respectivas colunas no banco de dados.

## users
* **id**: Auto increment, NOT NULL, inteiro, Primary Key
* **login**: varchar(50), NOT NULL
* **password**: varchar(100), NOT NULL
* **nome**: varchar(100), NOT NULL
* **tipo**: inteiro, NOT NULL

## marcas

* **id**: Auto increment, NOT NULL, inteiro, Primary Key
* **nome**: varchar(50), NOT NULL

## carros

* **id**: chave primária, inteiro, AUTO_INCREMENT
* **nome**: varchar(50), NOT NULL
* **marcaId**: inteiro (Referente a tabela Marcas)
* **ano**: inteiro, NOT NULL
* **valor**: float, NOT NULL
* **vendido**: boolean, NOT NULL
