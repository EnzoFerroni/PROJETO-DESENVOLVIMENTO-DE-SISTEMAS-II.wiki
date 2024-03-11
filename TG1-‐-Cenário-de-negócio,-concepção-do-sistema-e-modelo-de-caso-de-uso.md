# Cenário de negócio / Concepção

## O problema ou oportunidade percebida:

A criação de um sistema de ATM que ajudará um banco a facilitar as operações bancárias que serão realizadas em suas unidades. Tais operações como sacar e depositar poderão ser feitas em uma ATM nas localizações do banco para a automatização dessas operações e a redução do trabalho humano.	

## A razão ou justificativa para esta demanda:

A criação desse sistema irá possibilitar que diversas ATMs sejam implementadas nos bancos, deixando as operações bancárias mais rápidas e menos custosas.

## A descrição sucinta do produto de software que será produzido:

Este será um sistema que será implementado em ATMs que possibilitará a execução de operações bancárias como saques e depósitos. Também haverá a possibilidade de acessar alguns dados da conta do cliente.

## Identifique os clientes, usuários e demais envolvidos/impactados com o produto:

Este sistema será feito para bancos que desejam implementar ATMs em suas unidades. Todos os clientes dos bancos serão os usuários desse sistema que irão interagir diretamente com ele.

## Identifique os principais critérios de qualidade para o produto:

O sistema deverá ser capaz de autenticar e limitar o acesso às contas bancárias apenas aos donos;
Será necessário a integração com um mecanismo de retirada de dinheiro que faça perfeitamente a retirada da quantia certa de dinheiro, tanto da conta do usuário como do cofre dentro da ATM; 
Será necessário o acesso autorizado aos dados da conta do usuário que deseja acessá-los;

# Modelo de caso de uso

### Identificar casos de uso de negócio por ator (cumprir metas do usuário):

|Usuário|
|-|
|Sacar|
|Depositar|
|Acessar Dados da Conta|
|Verificar Saldo|
|Imprimir Extrato|
|Autentificar Usuário|

## Descrever os casos de uso de forma resumida;

### Sacar

Um usuário deseja sacar um valor de sua conta. Ele se dirige ao caixa eletrônico e insere seu cartão. Após a autenticação com a senha, ele seleciona a opção de saque no menu. O sistema solicita que ele digite o valor que ele gostaria de sacar. O sistema verifica se o valor inserido está disponível na conta do usuário e se há o valor em cédulas disponível no ATM. Após a verificação o valor desejado é subtraído da conta e liberado pelo terminal ATM. 

### Depositar

Um cliente deseja fazer um depósito em sua conta. Ele se dirige ao caixa eletrônico e insere seu cartão. Após a autenticação com a senha, ele seleciona a opção de depósito no menu. O sistema solicita que ele insira o envelope de depósito na abertura indicada. Uma vez inserido, o sistema pergunta o valor a ser depositado. O cliente digita o valor e confirma a operação. O sistema atualiza o saldo da conta do cliente no banco de dados, refletindo o novo depósito. O cliente recebe um recibo da transação impresso pelo sistema. O sistema registra a transação no histórico da conta e retorna ao menu principal para mais operações ou encerra a sessão.

### Acessar Dados da Conta

Um usuário deseja acessar os dados de sua conta bancária. Ele se aproxima de um caixa eletrônico e insere seu cartão. O sistema pede que ele digite sua senha para autenticação. Uma vez autenticado, o cliente seleciona a opção de acessar dados da conta no menu. O sistema acessa os dados da conta do cliente no banco de dados e mostra os dados da conta na tela. O cliente visualiza as informações.

### Verificar Saldo

Um cliente deseja verificar o saldo de sua conta bancária. Ele se aproxima de um caixa eletrônico e insere seu cartão. O sistema pede que ele digite sua senha para autenticação. Uma vez autenticado, o cliente seleciona a opção de consulta de saldo no menu. O sistema acessa os dados da conta do cliente no banco de dados e mostra o saldo atual na tela. O cliente visualiza as informações.

### Imprimir Extrato

Um cliente quer obter um extrato de sua conta. Ele vai até um caixa eletrônico, insere seu cartão e passa pela autenticação digitando sua senha. Após entrar no sistema, ele seleciona a opção para imprimir extrato. O sistema acessa o histórico de transações da conta do cliente e gera um extrato. O caixa eletrônico imprime o extrato, que inclui detalhes como saldo atual, depósitos recentes, saques e outras transações. O cliente pega o extrato impresso, revisa suas transações e encerra a sessão. O sistema registra a emissão do extrato no histórico da conta

### Autenticar Usuário

Um usuário se aproxima do caixa eletrônico para realizar uma operação bancária. Ele insere seu cartão no leitor do caixa eletrônico. O sistema solicita que o usuário digite sua senha. O usuário insere a senha, e o sistema verifica as credenciais comparando-as com as informações armazenadas no banco de dados do banco. Se a senha estiver correta, o sistema autentica o usuário e apresenta o menu principal de operações disponíveis. Caso a senha esteja incorreta, o sistema pode bloquear a conta caso isso se repita algumas vezes. Após a autenticação bem-sucedida, o usuário pode proceder com as transações desejadas.

## Descrever 1 caso de uso crítico/mais importante do sistema de forma completa

### Especificação de caso de uso

|Identificador|UC01|
|:-|:-|
|Nome|Sacar|
|Atores|Usuário|
|Sumário|O usuário deseja sacar dinheiro do terminal ATM de modo rápido e seguro.|
|Pré-condição|O usuário recebeu o valor desejado em dinheiro e o saldo do usuário foi atualizado.|
|Pontos de Inclusão|UC00 (Autentificar Usuário)|
|Pontos de Extensão||

### Fluxo Principal

|Ações do Ator|Ações do Sistema|
|:-|:-|
|1. O Usuário seleciona a opção “Saque” no sistema.|
||2. O Sistema mostra um campo para inserir o valor desejado e duas opções: “Continuar” e “Cancelar”.|
|3. O Usuário insere o valor que pretende sacar e seleciona a opção “Continuar”.|
||4. O Sistema verifica se o valor inserido é menor/igual que o valor (saldo + limite).|
||5. O Sistema verifica se o terminal ATM possui a quantidade de cédulas necessárias.|
||6. O Terminal faz a contagem das cédulas.|
||7. O Sistema subtrai o valor sacado do saldo da conta do Usuário.|
||8. O Sistema atualiza a contagem de cédulas do terminal ATM.|
||9. O Terminal ATM libera as cédulas para o Usuário.|
|10. O Usuário retira as cédulas.|
||11. O Terminal libera o cartão do Usuário.|

### Fluxo Alternativo 1: O Usuário “Cancela” a operação

|Ações do Ator|Ações do Sistema|
|:-|:-|
|3.1 O Usuário seleciona a opção “Cancelar”.|
||3.2. O Sistema encerra a operação de saque.|
||3.3. O Sistema volta ao passo 11 do fluxo principal.|

### Fluxo Alternativo 2: O valor inserido é maior do que o saldo+limite

|Ações do Ator|Ações do Sistema|
|:-|:-|
||4.1 O Sistema verifica que o valor inserido é maior que o saldo + limite da conta do Usuário.|
||4.2. O Sistema exibe uma mensagem de saldo insuficiente.|
||4.3. O Sistema encerra a operação.|
||4.4. O Sistema volta ao passo 11 do fluxo principal.|

### Fluxo de Exceção 1: Valor de saque indisponível

|No passo 5, caso o valor inserido pelo Usuário for maior do que o valor disponível para saque , o sistema apresenta mensagem (‘Dinheiro insuficiente na máquina.'), a operação é cancelada e o Terminal libera o cartão do Usuário.|
|:-|

## Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.

![image](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/87c32303-a6bc-4f82-ab59-199c3da0f138)
