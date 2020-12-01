# Descrição do Ambiente

## Versões dos projetos

No website é usado a versão do Laravel 8.16.1, enquanto no serviço, a versão 8.11.2. Dessa forma, certifique-se que tenha a versão do PHP 7.3 ou superior para o uso das funcionalidades do laravel.

## Instalando o Laravel

Composer:  necessário para gerenciar as dependências do laravel, disponível em https://getcomposer.org/. Certifique-se de marcar a opção de adicionar a variável composer às variáveis de ambiente

Após instalar o composer, rode o comando composer global require laravel/installer no cmd ou terminal para baixar o instalador do laravel.

## Baixando o projeto

Para baixar o projeto iremos usar o Git bash. Ao abrir o bash clone o projeto. o comando clonar o projeto está disponível no botão Code do github.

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




