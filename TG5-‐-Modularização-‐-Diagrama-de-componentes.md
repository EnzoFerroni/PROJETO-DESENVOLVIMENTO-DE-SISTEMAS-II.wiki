# Uso do diagrama de componentes para representar módulos/componentes do sistema.

![Diagrma de Componentes](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/e47e090b-c197-4e21-8369-8791b672a989)

### 1. LeitorCartao - ATM:
O Leitor de Cartão é responsável por ler os dados do cartão do cliente inserido na máquina ATM.
O usuário insere o cartão no Leitor de Cartão.
O Leitor de Cartão lê os dados do chip do cartão, como número do cartão, nome do titular e data de validade.
O Leitor de Cartão envia os dados lidos para a ATM.
A ATM processa os dados do cartão, verificando sua autenticidade e validade.
A ATM armazena os dados do cartão em sua memória temporária para uso posterior nas transações do usuário.

### 2. ATM - InterfaceATM:
A Interface ATM é responsável por apresentar as informações na tela e receber as entradas do usuário.
A ATM envia os dados do cartão para a Interface ATM.
A Interface ATM exibe os dados do cartão na tela, como número do cartão, nome do titular e saldo da conta.
A Interface ATM aguarda a entrada do usuário, como seleção de transação ou digitação de senha.
A Interface ATM envia as entradas do usuário para a ATM.

### 3. LeitorDigital - ATM:
O Leitor Digital é responsável por capturar a impressão digital do cliente para autenticação.
O usuário toca o sensor do Leitor Digital com seu dedo.
O Leitor Digital captura a imagem da impressão digital do cliente.
O Leitor Digital envia a imagem da impressão digital para a ATM.
A ATM compara a imagem da impressão digital com a armazenada no banco de dados do cliente.
Se a impressão digital for válida, a ATM autoriza o acesso do cliente à sua conta.

### 4. CaixaForte - ATM:
A Caixa Forte armazena o dinheiro em espécie para dispensar nas transações.
A ATM envia um comando para a Caixa Forte, solicitando a quantia necessária em dinheiro para a transação do usuário.
A Caixa Forte libera a quantia solicitada em dinheiro.
A ATM recupera o dinheiro da Caixa Forte.
A ATM dispensa o dinheiro para o usuário através da bandeja de saída.

### 5. LeitorDinheiro - ATM:
O Leitor de Dinheiro conta as notas que serão dispensadas na transação.
A ATM envia o dinheiro para o Leitor de Dinheiro.
O Leitor de Dinheiro conta as notas de dinheiro.
O Leitor de Dinheiro envia o total em dinheiro contado para a ATM.
A ATM utiliza a informação do total em dinheiro para contabilizar a transação e registrar o saldo da conta do cliente.

### 6. Impressora - ATM:
A Impressora gera recibos das transações.
A ATM envia os dados da transação para a Impressora.
A Impressora imprime o recibo da transação, contendo informações como data, hora, valor da transação, saldo da conta e outras informações relevantes.
A Impressora libera o recibo impresso para o usuário.

### 7. Firewall - ATM:
O Firewall protege o sistema ATM contra acessos não autorizados e ataques cibernéticos.
Toda a comunicação entre a ATM e a rede externa passa pelo Firewall.
O Firewall filtra o tráfego de dados, permitindo apenas as conexões legítimas e bloqueando acessos suspeitos ou maliciosos.
O Firewall monitora constantemente a atividade da rede e protege o sistema contra intrusões e ataques cibernéticos.

### 8. GerenciadorContas - ATM:
O Gerenciador de Contas armazena e gerencia as informações das contas dos clientes.
A ATM envia uma requisição para o Gerenciador de Contas, solicitando informações sobre a conta do cliente, como saldo, extrato de transações e limites de saque.
O Gerenciador de Contas recupera as informações da conta do banco de dados e as envia para a ATM.
A ATM utiliza as informações da conta para apresentar ao usuário na Interface ATM, realizar transações como saques, depósitos e transferências, e atualizar o saldo da conta.
A ATM envia as informações atualizadas da conta para o Gerenciador de Contas, que as armazena no banco de dados.

### 9. Autenticador - ATM:
O Autenticador valida a identidade do cliente e autoriza as transações.
A ATM envia os dados de autenticação do cliente para o Autenticador, como número do cartão, senha e impressão digital.
O Autenticador verifica a autenticidade dos dados de acordo com as informações armazenadas no banco de dados.
Se os dados forem válidos, o Autenticador envia um sinal de autorização para a ATM.
Se os dados forem inválidos, o Autenticador envia um sinal de erro para a ATM, que notifica o usuário sobre a falha na autenticação.
A ATM utiliza a resposta do Autenticador para permitir ou negar o acesso do cliente à sua conta e realizar transações.

### 10. SGBD - Autenticador e GerenciadorContas:
O SGBD (Sistema Gerenciador de Banco de Dados) armazena os dados do sistema, como informações de contas, transações e clientes.
O Autenticador e o Gerenciador de Contas acessam o SGBD para recuperar ou armazenar informações relevantes para suas funções.
O Autenticador consulta o SGBD para verificar a senha do cliente e validar sua identidade.
O Gerenciador de Contas acessa o SGBD para obter informações sobre as contas dos clientes, como saldo, extrato de transações e limites de saque.
O Autenticador e o Gerenciador de Contas atualizam as informações das contas no SGBD após as transações serem realizadas.