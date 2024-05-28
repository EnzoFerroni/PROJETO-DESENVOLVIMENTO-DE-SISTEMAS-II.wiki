# Diagrama de pacotes representando a arquitetura do sistema do projeto.

![image](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/9e2d55ee-6752-43ba-a31a-4707c64360a6)

# Descrição dos Pacotes
## Camada de Apresentação



* InterfaceATM: Responsável por exibir as informações e receber entradas do
usuário. Este componente interage diretamente com o usuário, fornecendo a
interface para a realização de transações bancárias.
Camada de Aplicação
* ATM: Contém a lógica de aplicação, gerenciando as transações e
comunicando-se com os demais componentes do sistema. A ATM é
responsável por coordenar todas as operações, desde a autenticação até a
dispensa de dinheiro.
Camada de Negócios
* GerenciadorContas: Gerencia as informações das contas dos clientes,
incluindo saldos e históricos de transações. Este componente é crucial para a
consulta e atualização das contas.
* Autenticador: Valida a identidade dos usuários através de métodos de
autenticação, como leitura de cartões e impressão digital.
Camada de Acesso a Dados
* SGBD: Sistema Gerenciador de Banco de Dados que armazena dados do
sistema, como informações de contas e transações. Este componente é
acessado tanto pelo Gerenciador de Contas quanto pelo Autenticador para
leitura e escrita de dados.
Camada de Infraestrutura
* Firewall: Protege o sistema contra acessos não autorizados, monitorando e
controlando o tráfego de dados.
* CaixaForte: Armazena e dispensa o dinheiro físico. Este componente é
acionado pela ATM para fornecer o dinheiro necessário para as transações.
* LeitorCartao: Lê os dados do cartão do cliente, como número do cartão e
dados do chip.
* LeitorDigital: Captura a impressão digital do cliente para autenticação
adicional.
* LeitorDinheiro: Conta as notas de dinheiro durante a dispensa e o depósito.
* Impressora: Imprime recibos das transações realizadas pelo usuário.
Interações entre os Pacotes
1. InterfaceATM e ATM:
* Descrição: A InterfaceATM envia as entradas do usuário para a ATM,
que processa e responde com as informações necessárias.
* Exemplo: O usuário seleciona "Sacar" na InterfaceATM, que envia esta
solicitação para a ATM processar.
2. ATM e GerenciadorContas:
* Descrição: A ATM solicita informações de contas e atualiza os dados
conforme necessário.
* Exemplo: A ATM consulta o saldo da conta do usuário antes de aprovar
uma transação de saque.
3. ATM e Autenticador:
* Descrição: A ATM verifica a identidade do usuário através do
Autenticador.
* Exemplo: Durante a inserção do cartão, a ATM utiliza o Autenticador
para validar a autenticidade do cartão e a impressão digital do usuário.
4. ATM e SGBD:
* Descrição: A ATM acessa o SGBD para armazenar e recuperar dados.
* Exemplo: Após a conclusão de uma transação, a ATM atualiza o saldo
da conta do usuário no SGBD.
5. ATM e Componentes de Infraestrutura:
* Descrição: A ATM se comunica com o LeitorCartao, LeitorDigital,
CaixaForte, LeitorDinheiro, Impressora e Firewall para realizar as
operações físicas e de segurança.
* Exemplo: Ao processar um saque, a ATM envia comandos para a
CaixaForte liberar a quantia solicitada e utiliza a Impressora para gerar
um recibo da transação.
