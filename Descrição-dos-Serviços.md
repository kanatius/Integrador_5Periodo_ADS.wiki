
***
# Projeto Integrador referente ao 5º Período do curso de Análise e Desenvolvimento de Sistemas - IFRN Campus Pau dos Ferros
# Apresentação do projeto e seus serviços

## Descrição do projeto

Projeto para busca e cadastro de reservas em hotéis e pousadas.

## Divisão do Projeto

O projeto é dividido em 2 partes: 
* Web service REST
* Plataforma web que consome esse serviço

## Arquitetura do software

![Diagrama da arquitetura do sistema](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Diagrama%20de%20arquitetura%20do%20software.png)

## Ambiente de desevolvimento

* Versão do PHP usada durante o desenvolvimento: PHP 7.4.2
* Website: Laravel Framework 8.16.1
* Serviço: Laravel Framework 8.11.2
* SGBD: PostgreSQL 12.2
* (+ Bootstrap 4.0.0, Jquery 3.5.1)

## Modelo Lógico do Banco de dados
![Modelo Lógico](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/modelo_logico.jpeg)

## **Serviços**

### Observações importantes

Todos os retornos seguem o padrão de um array com duas posições: “status” e “mensagem” / ”obj”. Em caso de insucesso na solicitação, a posição status recebe valor booleano false, e se a solicitação foi realizada com sucesso, status tem valor booleano false.

Em casos que a resposta venha com status true, uma segunda posição é retornada: **“obj”**. Essa é a variáveis ou posição do vetor responsável por conter os valores desejados pelo solicitante, sejam esses dados de reservas, estabelecimentos ou quartos. Já em casos de erro, a variável obj não é retornada, e sim uma variável chamada **“mensagem”**, essa contém a mensagem respectiva ao erro ocorrido.

**Figura 1:** Demonstração ilustrativa do retorno esperado dos serviços

![retorno padrão dos serviços](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/retornoPadrao.png)

Exemplos de possíveis mensagens de erro: “Usuário não autenticado”; “Dados incompletos”; etc.

***
**Levando em conta as informações da seção de observações importantes, o retorno descrito nos serviços abaixo refere-se apenas à variável de retorno _obj_.**
***


### Solicitando todas as reservas de um usuário

#### Informaões Gerais

* Caminho: /api/reservas
* Funçao: Solicitar dados de todas as reservas de um usuário
* Requisição: Http
* Método: Post
* Formato de retorno: JSON

#### Parâmetros

* userId - integer - obrigatório - id do usuário
* userToken - string - obrigatório - token de autorização que pode ser obtido via login no serviço de pagamento

#### Retornos Possíveis

* Array vazio - Em casos que o usuário não tenha reservas cadastradas
* Array com reservas - Em casos que o usuário tenha reservas cadastradas

#### Estrutura de Retorno
**Figura 2:** Estrutura de retorno de reservas de usuário

![Estrutura de retorno de Reservas de Usuário](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/retornoReserva.png)

### Solicitando quantidade de reservas desejadas

#### Informaões Gerais

* Caminho: /api/reservasQtd
* Funçao: Solicitar dados de reserva de usuário definindo a quantidade
* Requisição: Http
* Método: Post
* Formato de retorno: JSON

#### Parâmetros

* userId - integer - obrigatório - id do usuário
* userToken - string - obrigatório - token de autorização que pode ser obtido via login no serviço de pagamento
* qtd - integer - obrigatório - Quantidade de reservas desejadas
* offset - integer - opcional - Posição inicial da contagem na seleção das reservas. Ex: se o offset for 1 e qtd 4, selecionará da segunda até a quinta reserva (reservas 1, 2, 3, 4). Caso não informado, é considerado como 0

#### Retornos Possíveis

* Array vazio - Em casos que o usuário não tenha reservas cadastradas ou offset ultrapassar a quantidade de reservas cadastradas
* Array com reservas - Em casos que o usuário tenha reservas cadastradas que estão dentro do range (offset-qtd) informado.

#### Estrutura de Retorno

A estrutura de retorno é a mesma da **Figura 2:**

### Solicitando dados de estabelecimentos disponíveis por cidade

#### Informaões Gerais

* Caminho: /api/buscarEstabelecimentosDisponiveis
* Funçao: Solicitar dados estabelecimentos disponíveis por nome da cidade e período de estadia
* Requisição: Http
* Método: Get
* Formato de retorno: JSON

#### Parâmetros

* cidade - obrigatório - string - nome completo ou parcial da cidade desejada
* dataEntrada - obrigatório - string no formato yyyy-mm-dd - data de check in desejada
* dataSaida - obrigatório - string no formato yyyy-mm-dd - data de check out desejada

#### Retornos Possíveis

* Array vazio - Em casos que não haja hoteis disponível na cidade desejada
* Array dados de estabelecimentos - Em casos que haja estabelecimentos disponíveis na cidade e no período inserido

#### Estrutura de Retorno
**Figura 3:** Estrutura de retorno de estabelecimentos disponíveis

![Estrutura de retorno dos estabelecimentos diponíveis](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/retorno%20estabelecimentos%20disponiveis.PNG)

### Solicitando quartos disponíveis de um estabelecimento em determinado período

#### Informaões Gerais

* Caminho: /api/quartosDisponiveis
* Funçao: Solicitar dados de todos os quartos disponíveis de um estabelecimento em determinado período
* Requisição: Http
* Método: Get
* Formato de retorno: JSON

#### Parâmetros

* idEstabelecimento - obrigatório - integer - id do estabelecimento
* dataEntrada - obrigatório - string no formato yyyy-mm-dd - data de check in desejada
* dataSaida - obrigatório - string no formato yyyy-mm-dd - data de check out desejada

#### Retornos Possíveis

* Array vazio - Em casos que não haja quartos disponíveis no período especificado
* Array dados de estabelecimentos - Em casos que haja quartos disponíveis no período especificado

#### Estrutura de Retorno
**Figura 4:** Estrutura de retorno de quartos disponíveis

![Estrutura de retorno de quartos disponíveis](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/retorno%20quartos%20diponiveis.PNG)

### Solicitando informações de um estabelecimento

#### Informaões Gerais

* Caminho: /api/getInfoEstabelecimento
* Funçao: Solicitar dados de um estabelecimento
* Requisição: Http
* Método: Get
* Formato de retorno: JSON

#### Parâmetros

* idEstabelecimento - obrigatório - integer - id do estabelecimento

#### Retornos Possíveis

* null - Em casos que não haja estabelecimento cadastrado com o idEstabelecimento especificado
* objeto - Em casos que haja estabelecimento cadastrado com o idEstabelecimento especificado

#### Estrutura de Retorno
**Figura 5:** Estrutura de retorno de dados de um estabelecimento

![Estrutura de retorno de dados de um estabelecimento](https://github.com/kanatius/Integrador_5Periodo_ADS/blob/master/Documentation/Imagens/Wiki/retorno%20infoEstabelecimento.png)

### Solicitando informações de vários estabelecimentos

#### Informaões Gerais

* Caminho: /api/getInfoEstabelecimentos
* Funçao: Solicitar dados de vários estabelecimentos estabelecimento
* Requisição: Http
* Método: Get
* Formato de retorno: JSON

#### Parâmetros

* idsEstabelecimentos - obrigatório - array[int] - vetor com ids dos estabelecimentos desejados

#### Retornos Possíveis

* vetor vazio - Em casos que não haja estabelecimento cadastrado com os idsEstabelecimentos especificados
* vetor de objetos - Em casos que haja estabelecimentos cadastrados com os idsEstabelecimentos especificados

#### Estrutura de Retorno
A estrutura de retorno é um array da estrutura ilustrada na **Figura 5**.

### Solicitando cadastro de reserva de quarto

#### Informaões Gerais

* Caminho: api/reservarQuarto
* Funçao: Solicitar cadastro de reserva em um quarto
* Requisição: Http
* Método: Post
* Formato de retorno: JSON

#### Parâmetros

* idQuarto - obrigatório - integer - id do quarto desejado
* dataEntrada - obrigatório - string no formato yyyy-mm-dd - data de check in
* dataSaida - obrigatório - string no formato yyyy-mm-dd - data de check out
* usuarioId - obrigatório - integer - id do usuário que pode ser adquirido via login no serviço de pagamento
* usuarioToken - obrigatório - string - token de autenticação que pode ser adquirido no serviço de pagamento

#### Retornos Possíveis

* mensagem de sucesso - “Reserva cadastrada com sucesso!”
* mensagem de erro - Mensagem descritiva do erro ocorrido

#### Estrutura de Retorno

***
A estrutura de retorno desse serviço é a estrutura de retorno dentro do _else_ na **Figura 1**, porém com status _true_ ou _false_, dependendo do resultado da solicitação.
***
## BestRoom, a melhor opção para encontrar um hotel ou pousada ideal para os seus planos! ;)