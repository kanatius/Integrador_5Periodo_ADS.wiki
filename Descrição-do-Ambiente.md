## Versões dos projetos

No website é usado a versão do Laravel 8.16.1, enquanto no serviço, a versão 8.11.2. Dessa forma, certifique-se que tenha a versão do PHP 7.3 ou superior para o uso das funcionalidades do laravel.

## Ambiente de desevolvimento

* Versão do PHP usada durante o desenvolvimento: PHP 7.4.2
* Website: Laravel Framework 8.16.1
* Serviço: Laravel Framework 8.11.2
* SGBD: PostgreSQL 12.2
* (+ Bootstrap 4.0.0, Jquery 3.5.1)

## Instalando o Laravel

Composer:  necessário para gerenciar as dependências do laravel, disponível em https://getcomposer.org/. Certifique-se de marcar a opção de adicionar a variável composer às variáveis de ambiente

Após instalar o composer, rode o comando composer global require laravel/installer no cmd ou terminal para baixar o instalador do laravel.

## Baixando o projeto

Para baixar o projeto iremos usar o Git bash. Ao abrir o bash, clone o projeto. O comando clonar o projeto está disponível no botão Code do github.


![onde achar o link para clonar o projeto](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/git%20clone%20onde%20achar.PNG)


Assim temos o comando:
 
**git clone https://github.com/kanatius/Integrador_5Periodo_ADS.git**


![projeto clonado](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/projeto%20clonado.png)


Para poder executar o projeto, devemos copiar o arquivo de configurações de cada projeto e renomeá-los para .env. O arquivo .env.example pode ser encontrado na pasta root de cada projeto.


![localização .env.example](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/local%20env%20example.png)


Após realizar a cópia e renomeá-la:


![arquivo .env](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/env.png)


Após isso, iremos executar o comando **composer update** nos 2 projetos para que ele atualize as dependências de cada projeto.


![composer update website](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/composer%20update.png)


![composer update service](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/composer%20update2.png)


Com as dependências atualizadas, podemos gerar as chaves das 2 aplicações com o comando **php artisan key:generate**. Execute este comando na pasta root de ambos os projetos.


![keygen website](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/keygen1.png)


![keygen service](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/keygen2.png)


## Base de dados

O SGBD (Sistema Gerenciador de Banco de Dados) escolhido foi o: PostgreSQL na sua versão 12.2. Para a criação do banco e inserção de dados iniciais, usando o PgAdmin 4, após criar um banco com o nome de sua preferência, clique com o botão direito no banco de dados e escolha a opção Restore.


![restore db](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/restore%20db.png)


Selecione o arquivo disponível em _/Documentation/banco/integrador_5_periodo.sql_, deixe as opções como a seguir e clique em **restore**.


![restore options](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/restore%20options.png)


Pronto! Já temos todas as tabelas criadas e dados iniciais inseridos!


![database criado e dados inseridos](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/banco%20criado%20e%20dados%20inseridos.PNG)


Agora vamos configurar o serviço para utilizar o banco criado:

Na pasta root do serviço (Pasta Service), encontre o arquivo .env e insira os dados do banco que acabamos de criar.

Antes:


![.env antes](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/.env%20antes.png)


Depois:


![.env depois](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/.env%20depois.png)


Agora para testarmos a aplicação, iremos executar os servidores do website e do serviço.

Use o comando **php artisan serve** na pasta WebSite para servir a plataforma na porta 8000.


![php artisan serve Website](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/artisan%20serve%20website.png)


Use o comando **php artisan serve --port=700** na pasta Service para servir o webservice na porta 7000. 

Obs: O website está fazendo as solicitações para a porta 7000, caso queira mudar, certifique-se de mudar a porta nas requisições feitas nos controladores da aplicação web.


![php artisan serve service](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/artisan%20serve%20service.png)


Pronto! Sua aplicação está pronta para o uso!


![Apicação em uso](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/Descri%C3%A7%C3%A3o%20ambiente%20integrador%205o%20periodo/aplicacao%20em%20uso.png)





