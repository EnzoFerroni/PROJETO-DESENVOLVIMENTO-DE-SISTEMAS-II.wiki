# Modelo de Domínio

## Modelagem de domínio do projeto:

![ModelagemDominioProjeto](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/69a17546-bc4b-47db-897b-9eb2a16c9e81)

## Descrição de como a modelagem foi realizada:

A modelagem das classes de domínio foram estabelecidas a partir da análise dos modelos de caso de uso e suas descrições resumidas, geradas durante a etapa do TG1.

# Prototipação

[Link interativo do protótipo](https://www.figma.com/proto/Op5ec4Eak6riG9uc9juJK8/Projeto-CiberBank---Desenvolvimento-de-Sistemas?type=design&node-id=79-4&t=2taNaPmAda2arZFT-0&scaling=contain&page-id=0%3A1&starting-point-node-id=79%3A4)

### Tela Inicial
Na "Tela Inicial" o "Terminal" passa a instrução para o usuário inserir o seu cartão.
![Tela Inicial](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/fc4ba63e-3bba-4453-a28a-6f6e7ebbcd6c)

### Tela de Validação de Senha
Após inserir o cartão o "Terminal" mostra a "Tela de Validação de Senha", onde o usuário precisa digitar a senha dele e apertar no botão "Confirmar" para continuar. O usuário também tem a opção de cancelar que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Validação de Senha](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/425a1a0f-837a-4f65-9b8f-c9b2299a4250)

### Tela Inicial da Conta
Após passar pela validação de senha o usuário tem as seguintes opções: "Saque", "Depósito", "Transferência", "Saque Rápido" (Opções de 20, 50, 100 e 200 reais. As opções de saque rápido servem para agilizar o processo e assim permitindo que o usuário não precise digitar um valor específico para sacar e indo direto para a "Tela de Extrato".) O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela Inicial da Conta](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/38429751-d8e6-49d3-ba5c-0a8f5789a111)

### Tela de Saque
Ao clicar na opção "Saque" na "Tela Inicial da Conta" o usuário tem novamente a opção de "Saque Rápido" (Opções de 20, 50, 100 e 200 reais. As opções de saque rápido servem para agilizar o processo e assim permitindo que o usuário não precise digitar um valor específico para sacar e indo direto para a "Tela de Extrato".) e a opção de digitar a quantia desejada para o saque, após digitar o valor basta clicar no botão "Confirmar" para continuar. O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Saque](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/9fd3f34b-6348-41a4-8b37-bb33169b0dab)

### Tela de Extrato 
Ao clicar em qualquer opção de saque rápido ou ao confirmar o valor desejado para o saque o usuário terá as seguintes opções: "Sem Extrato" (que não imprime extrato e nem manda o extrato por e-mail), "Extrato Digital" (que envia o extrato para o e-mail cadastrado na conta) e "Imprimir Extrato" (que imprime o extrato diretamente do "Terminal"). O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Extrato](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/d84e9aef-673b-4fc3-bfdb-3a8b8f85dc34)

### Tela de Depósito P1
Ao clicar na opção "Depósito" na "Tela Inicial da Conta" o "Terminal" apresenta uma tela onde tem uma rápida legenda sobre tipo de contas e um formulário que precisa ser preenchido com dados, sendo eles: Agência, Conta, DV, Tipo de Conta, Valor Total em Dinheiro e Telefone para contato com DDD, após todos os campos serem preenchidos basta clicar no botão "Confirmar" para continuar. O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Depósito P1](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/d15ead1d-0e94-400d-a6e3-a27c77fb7441)

### Tela de Depósito P2
Nessa tela é apresentado os dados inseridos anteriormente na "Tela de Depósito P1" e assim o usuário verifica se os dados estão corretos e confirma clicando no botão "Confirmar" para continuar. O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Depósito P2](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/6ed5bee7-7dc2-46bc-96ea-4a79e4cee45d)

### Tela de Depósito P3
Após confirmar os dados inseridos anteriormente para o depósito, o "Terminal" apresenta uma tela de instrução para o cliente colocar o envelope com os valores/documentos ou cheques no local indicado. O "Terminal" ficará nessa tela até o usuário completar a ação necessária ou caso o "Terminal" fique inativo por mais de 5 minutos ele interrompe o fluxo e volta para a Tela Inicial.
![Tela de Depósito P3](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/f6cf3f7b-cd21-48bd-b9c8-42cb66ade96f)

### Tela de Transferência P1
Ao clicar na opção "Transferência" na "Tela Inicial da Conta" o "Terminal" mostra duas opções: "Transferência entre contas do mesmo banco" e "Transferência para outro banco" o usuário seleciona uma dessas opções para continuar. O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a Tela Inicial.
![Tela de Transferência P1](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/2952c36e-7bec-463c-a798-d568f7b9b95e)

### Tela de Tranferência P2 1
Ao selecionar a opção "Transferência entre contas do mesmo banco" o Terminal mostra uma legenda falando dos tipos de conta e um formulário para preencher com Agência, Conta, Tipo de Conta e Valor. Para continuar basta preencher o formulário e clicar no botão "Confirmar". O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Tranferência P2 1](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/e9c7ff70-67d1-4948-a79c-6d4e06cfa979)

### Tela de Transferência P3 1
Nessa tela é apresentado os dados inseridos anteriormente na "Tela de Tranferência P2 1" e assim o usuário verifica se os dados estão corretos e confirma clicando no botão "Confirmar" para continuar. O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Transferência P3 1](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/06a932ae-3595-4e40-8c02-47422888897d)

### Tela de Tranferência P2 2
Ao selecionar a opção "Transferência para outro banco" o Terminal mostra um formulário para preencher com Agência, Conta, Tipo de Conta e Valor. Para continuar basta preencher o formulário e clicar no botão "Confirmar". O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Tranferência P2 2](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/a7267c96-f799-4390-a637-a3729a171e3e)

### Tela de Transferência P3 2
Nessa tela é apresentado os dados inseridos anteriormente na "Tela de Tranferência P2 2" e assim o usuário verifica se os dados estão corretos e confirma clicando no botão "Confirmar" para continuar. O usuário também tem a opção de cancelar, que ao apertar o botão "Cancelar" interrompe o fluxo do sistema voltando para a tela inicial.
![Tela de Transferência P3 2](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/581e73da-ea35-4654-8ffa-addba49ec16a)

### Tela Final
O "Terminal" mostra na tela a instrução de retirar o cartão sempre após finalizar qualquer uma das operações do sistema. Após remover o cartão o Terminal volta a mostrar a "Tela Inicial"
![Tela Final](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/6f92b81d-973a-495a-8997-5e7def4dbb4a)