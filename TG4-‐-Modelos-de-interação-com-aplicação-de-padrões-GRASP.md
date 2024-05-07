# Diagrama de sequência de projeto, caso de uso principal do sistema
![Diagrama de Sequência](https://github.com/EnzoFerroni/PROJETO-DESENVOLVIMENTO-DE-SISTEMAS-II/assets/125482399/f3aff659-6a75-4947-bf09-2e70ab9d185b)

### 1. Criador
O objeto ctlSaque é responsável pela criação do objeto Saque, que representa a transação de saque em si. Essa decisão promove a coesão, pois encapsula a lógica de criação de saques dentro da classe que gerencia as informações da conta.

### 2. Especialista na Informação
O objeto Conta é responsável por operações que envolvem informações sobre o saldo, como verificaSaldo e atualizaSaldo, enquanto o objeto CaixaForte é responsável pela disponibilidade de cédulas, como verificaCedulas e atualizaCedulas. Essa escolha se justifica por ser a classe que possui conhecimento profundo sobre o estado da conta do cliente e as transações realizadas.

### 3. Acoplamento Baixo
A comunicação entre os objetos é minimizada, com cada um se concentrando em suas responsabilidades específicas. Por exemplo, o objeto Conta não se preocupa com a interface gráfica do caixa eletrônico, delegando essa tarefa ao objeto TelaATM.

### 4. Controlador
A centralização da lógica de controle no ctlSaque promove coesão, facilita o entendimento do fluxo da transação e simplifica a manutenção do código. Ele orquestra o fluxo da transação de saque, delega as responsabilidades específicas para os objetos especialistas e gerencia a comunicação entre os objetos e a interface com o usuário

### 5. Coesão Alta
O objeto GerenciadorTransacao é responsável por registrar e salvar as transações de saque no banco de dados. Essa escolha se justifica por ser a classe que possui conhecimento sobre o mecanismo de persistência e garante a integridade das informações.

### 6. Polimorfismo
O uso de polimorfismo não é explicitamente demonstrado no diagrama, mas pode ser implementado para lidar com diferentes tipos de saques, como saques em conta corrente ou conta poupança.

### 7. Fabricação
O objeto GerenciadorTransacao é responsável por registrar e salvar as transações de saque no banco de dados. Essa escolha se justifica por ser a classe que possui conhecimento sobre o mecanismo de persistência e garante a integridade das informações.

### 8. Indireção
O uso de mensagens indiretas, como a invocação do método salvarTransacao() em ambos os objetos Conta e GerenciadorTransacao, permite maior flexibilidade no design. No futuro, caso seja necessário alterar o mecanismo de persistência, essa indireção facilitará a adaptação do código.

### 9. Variações Protegidas
O padrão Variações Protegidas não é explicitamente utilizado no diagrama, mas pode ser implementado para estender a funcionalidade de classes existentes sem modificar seu código original.
As variações protegidas promovem flexibilidade e reutilização de código, permitindo a adaptação de classes existentes sem afetar seu design original.

Exemplo: Uma classe Conta com um método sacar que pode ser especializado por subclasses (ContaCorrente e ContaPoupança) para implementar regras específicas de saque.