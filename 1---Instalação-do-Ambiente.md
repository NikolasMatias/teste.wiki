## 1.1 - Apresentações Iniciais

Olá Prezados!

Para esse projeto foram usados as seguintes ferramentas e frameworks:

Ferramenta | Versão
---------- | ------------
Ubuntu | 16.04
php        | 7.1.18
Framework Laravel | 5.6
nginx  | 1.10.3
PostgreSQL | 9.5.13
node | v6.12.2
nvm | 0.33.8
npm | 3.10.10
Composer | 1.6.3

As dependências do Composer e do npm não serão citados aqui.

## 1.2 - Preparar o Ambiente

## 1.3 - Ambiente Preparado

Agora com o ambiente configurado e com o projeto já baixado pelo git execute os seguintes comandos na pasta do projeto:

```console
foo@bar:~$ cp .env.example .env
```
**Observação: Já preparei o .env.example para comportar um banco de dados postgreSQL. Caso queiram alterar durante a avaliação fiquem a vontade. As configurações são totalmente opcionais.**

Após copiado execute:

```console
foo@bar:~$ composer install
foo@bar:~$ composer update
foo@bar:~$ php artisan key:generate
foo@bar:~$ php artisan event:generate
```

O próximo passo é necessário estar conectado com o Banco de Dados e com as migrations e seeds já executadas

```console
foo@bar:~$ php artisan migrate --seed
foo@bar:~$ php artisan ide-helper:generate
foo@bar:~$ php artisan ide-helper:meta
foo@bar:~$ php artisan ide-helper:models -N
```

Após realizar as configurações voltadas para o Banco de Dados e as dependências do Composer vamos passar agora para as configurações da parte visual.

Nesse projeto usei o Laravel Mix para facilitar o desenvolvimento. Sendo assim, precisamos configurar o ambiente para que ele funcione corretamente:

```console
foo@bar:~$ npm install
foo@bar:~$ npm run dev
```

Desse modo já teremos o ambiente configurado para execução. Os e-mails que forem gerados durante os testes serão encontrados na pasta "Raiz do Projeto/storage/logs/laravel.log".

Caso estejam usando o nginx conforme citado a cima que usei apenas precisará executar os comandos:

```console
foo@bar:~$ service postgresql start
foo@bar:~$ service php7.1-fpm start
foo@bar:~$ service nginx start
```

Pronto, depois de tudo isso seu sistema estará configurado para uso. Apenas precisará acessar localhost no navegador para poder ter acesso às telas.