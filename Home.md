# Projeto Integrador referente ao 5º Período do curso de Análise e Desenvolvimento de Sistemas - IFRN Campus Pau dos Ferros

## Descrição

Projeto para busca e cadastro de reservas em hotéis e pousadas.

## Divisão do projeto

O projeto é dividido em 2 partes: 
* Web service REST;
* Plataforma web que consome esse serviço.

## Ambiente de desevolvimento

* Versão do PHP usada durante o desenvolvimento: PHP 7.4.2
* Website: Laravel Framework 8.16.1
* Serviço: Laravel Framework 8.11.2
* SGBD: PostgreSQL 12.2
* (+ Bootstrap 4.0.0, Jquery 3.5.1)

## Modelo Lógico do Banco de dados
![Modelo Lógico](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/modelo_logico.jpeg)

## Descrição dos Serviços

### Observações importantes

Todos os retornos seguem o padrão de um array com duas posições: “status” e “mensagem” / ”obj”. Em caso de insucesso na solicitação, a posição status recebe valor booleano false, e se a solicitação foi realizada com sucesso, status tem valor booleano false.

Em casos que a resposta venha com status true, uma segunda posição é retornada: **“obj”**. Essa é a variáveis ou posição do vetor responsável por conter os valores desejados pelo solicitante, sejam esses dados de reservas, estabelecimentos ou quartos. Já em casos de erro, a variável obj não é retornada, e sim uma variável chamada **“mensagem”**, essa contém a mensagem respectiva ao erro ocorrido.

**Fig 1:** Demonstração ilustrativa do retorno esperado pelos serviços

![retorno padrão dos serviços](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/retornoPadrao.png)



