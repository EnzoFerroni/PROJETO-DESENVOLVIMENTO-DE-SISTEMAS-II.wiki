# Especificação Suplementar

### Histórico de Revisões
|Versão|Data|Descrição|Autor|
|:-|:-|:-|:-|
|Minuta da concepção|26/03/2024|Primeira minuta. A ser refinada, principalmente durante a elaboração.|Pedro|

### Introdução

Este documento serve como repositório para todos os requisitos da ATM que não são cobertos pelos casos de uso. Ele é estruturado para garantir que todos os aspectos do sistema sejam considerados, desde a segurança até a usabilidade e o desempenho.

## Requisitos Funcionais

### Acessar Dados da Conta

* O sistema deve permitir que o cliente verifique o saldo da sua conta após a autenticação.

### Autenticar Usuário

* Autenticação deve ser feita por meio da leitura de digital e opcionalmente por PIN.

### Depositar

* Permitir depósitos através de envelopes, reconhecendo o valor inserido pelo cliente e atualizando o saldo da conta.

### Imprimir Extrato

* Fornecer um extrato impresso com detalhes de todas as transações recentes, saldo atual, entre outros.

## Requisitos Não Funcionais

### Segurança 

* Autenticação por biometria é obrigatória para todas as operações.
* Sistema deve oferecer autenticação de dois fatores para operações sensíveis.
* Alertas de segurança para transações que excedam um limite pré-definido.

### Usabilidade

* Interface deve ser clara e acessível, com opções de ajuste de texto para visibilidade.
* Sinalizações luminosas devem indicar a entrada de dinheiro, saída de dinheiro, e leitura de digital.
* Operações devem ser realizadas de forma rápida e intuitiva.

### Confiabilidade

* Em caso de falha de serviços externos, sistema deve oferecer soluções alternativas para não interromper a operação bancária.
* Assistência imediata deve ser disponibilizada para problemas com retirada de dinheiro ou saldo.

### Desempenho

* Todas as transações, especialmente retiradas de dinheiro, devem ser processadas em menos de um minuto.

### Regras de Negócio

|ID|Regra|Mutabilidade|Fonte|
|:-|:-|:-|:-|
|4|Cada usuário pode apenas retirar até R$5000 por dia de uma ATM|Baixa. Motivos de segurança que se aplicam para todos.|Política de Interação com Dinheiro|
|5|Cada usuário pode apenas depositar até R$5000 por dia em uma ATM|Baixa. Motivos de segurança que se aplicam para todos.|Política de Interação com Dinheiro|