## 1. Requisitos Funcionais e Não Funcionais 
## 1.1 Requisitos Funcionais
O sistema para a locação de consoles Rent 4 Life trata do gerenciamento dos aluguéis. Ele necessita dos seguintes requisitos:

* Cadastro de Clientes – Após a validação do CPF, a empresa deve cadastrar o usuário, guardando as informações: código, nome, sobrenome, data de nascimento, telefone para contato, CPF, e-mail, CEP, endereço completo e data de cadastro.

* Cadastro de Funcionários – Os colaboradores da empresa devem ser cadastrados, armazenando dados como: código, nome, sobrenome, data de nascimento, telefone para contato, CPF, e-mail, endereço completo, função e data de admissão.

* Cadastro de Fornecedores – Também devem ser cadastrados os fornecedores, armazenando dados como: código, nome da empresa, CNPJ, data, telefone para contato, e-mail, endereço completo e produto fornecido.

* O sistema deve permitir também a consulta, e a alteração de clientes, de funcionários e de fornecedores;

* Cadastro de Produtos – No sistema também devem ser cadastrados os produtos disponíveis para aluguel, armazenando dados como: código do produto, nome, modelo, status e descrição (opcional). 

* Essas informações podem ser alteradas, deletadas ou consultadas por um funcionário permitido;

* É responsabilidade da empresa manter os cadastros dos clientes e dos produtos atualizados;

* Controle de estoque – O sistema deve permitir o controle do estoque desde a chegada dos produtos quanto a saída e o retorno. No nosso site, ficarão expostos todos os nossos consoles e as datas disponíveis.

* Cadastro do Aluguel – No sistema deve ser cadastrado a locação, com os seguintes atributos: data inicial, data final, identificação do cliente previamente cadastrado, identificação do funcionário que realizou o aluguel, modelo do console escolhido, forma de pagamento e descrição (opcional). 

* O sistema deve permitir a consulta do aluguel, para verificar a disponibilidade de produtos da empresa. 

* Emissão da nota fiscal – Após o pagamento, a nota fiscal deve ser emitida contendo informações da empresa, cliente, destinatário, transportadora (opcional), produto, o valor do aluguel e a data. 

## 1.2 Requisitos Não Funcionais
**Segurança**
* Autenticação e autorização: Para garantir a segurança dos dados de locação, é necessário que cada funcionário possua credenciais seguras para acessar o sistema e suas informações. Além disso, a autenticação de dois fatores (2FA) deve ser implementada para adicionar uma camada extra de segurança.

* O sistema deverá ter também camadas de segurança para o acesso das informações com base na função de cada funcionário, garantindo que apenas usuários autorizados possam acessar determinados dados. 

* O sistema deve fazer o backup dos dados quinzenalmente para garantir a restauração dos dados em caso de perda ou corrupção dos mesmos.

* A empresa também deve manter uma política de segurança documentada e atualizada e essa política deve ser divulgada para todos os colaboradores.  

**Usabilidade**
* A plataforma deve ser responsiva e adaptável a diferentes dispositivos, como smartphones e tablets, para que os usuários possam acessá-la de onde estiverem.

* O tempo de carregamento da página deve ser rápido para evitar frustração dos usuários e desistências no processo de locação.

* A plataforma deve fornecer opções de suporte ao cliente, como chat online ou telefone, para que os usuários possam obter ajuda em caso de dúvidas ou problemas.

**Fatores Humanos**
* A interface do usuário deve ser intuitiva e fácil de usar, com menus organizados de forma lógica e instruções claras para cada etapa do processo de locação.

* O garantir uma boa navegabilidade por entre as camadas do sistema.

* O processo de locação deve ser simples e fácil de entender, com instruções claras e informações sobre disponibilidade, preços e condições de aluguel.

**Confiabilidade**
* O sistema de pagamento deve ser seguro e confiável, garantindo a privacidade e a proteção dos dados dos usuários.

* O sistema deve ser capaz de lidar com um grande volume de tráfego de usuários e transações simultâneas, sem afetar a sua estabilidade ou a velocidade de processamento.

* O sistema deve ser testado periodicamente para verificar sua confiabilidade, eficiência e segurança, com simulações de tráfego e testes de penetração.

* Controle de Versão: O site deve ser mantido atualizado para garantir que as vulnerabilidades sejam corrigidas e a segurança esteja sempre atualizada para que as informações do cliente sejam mantidas confidenciais. 

**Desempenho**
* O tempo de carregamento da página deve ser rápido, com um limite máximo de alguns segundos, para que os usuários não fiquem frustrados e desistam de utilizar a plataforma.

* O site deve responder rapidamente às solicitações dos usuários, incluindo a pesquisa de consoles disponíveis, os aluguéis e as reservas realizadas.

* O sistema deve ter um tempo de disponibilidade alto, com poucas interrupções e falhas, para que os usuários possam acessá-lo sempre que necessário.

* O sistema deve ser capaz de suportar um grande número de usuários simultaneamente. Importante durante períodos de alta demanda. 

* O sistema deve ser capaz de gerenciar grandes volumes de dados de maneira eficiente. Guardando os dados de clientes, funcionários, histórico de empréstimos, etc. 

### 2. Regras de Negócio 
* Somente usuários cadastrados podem alugar consoles. 
* Antes da locação o CPF do cliente deve ser consultado no SERASA, e o score deve estar acima de 500, o que significa um risco médio/baixo para a nossa empresa.
* O usuário deve concordar com os termos e condições do serviço de locação antes de efetuar o aluguel.
* O usuário deve fornecer informações de pagamento válidas antes de efetuar o aluguel. O pagamento deve ser confirmado antes do pedido ser encaminhado para o cliente.
* A empresa aceita como métodos de pagamento: Cartões de débito e crédito, boleto, Pix e transferência bancária. 
* O valor do aluguel do console varia e será cobrado uma taxa para o seguro do console, os quais podem ser retirados de forma presencial ou enviados para a casa dos clientes, que devem então arcar com os custos de frete.  
* A duração do aluguel deve ser definida pelo usuário, dentro das opções disponíveis.
* A devolução do console deve ser realizada dentro do prazo definido pelo usuário no momento do aluguel. Caso contrário haverá pagamento de multa.
* O usuário deve manter o console em bom estado de funcionamento e sem danos significativos, caso contrário, será cobrada uma taxa adicional.
* O sistema deve permitir que o usuário acompanhe o status do seu aluguel e visualizar o histórico de locações.
* O sistema deve ter um processo de avaliação e feedback de usuários, permitindo que os usuários classifiquem e comentem sobre os consoles e o serviço de locação.
* O sistema deve permitir que os administradores do sistema adicionem ou removam consoles disponíveis para locação.
* O sistema deve permitir que os funcionários gerenciem o estoque de consoles, monitorando a disponibilidade e locação de cada um.
* O sistema deverá possuir um sistema de alerta automático para notificar os usuários quando o prazo do aluguel estiver prestes a expirar ou quando a devolução estiver atrasada.
* O sistema deverá manter um registro detalhado de todas as transações de locação, incluindo datas, horários, usuários, consoles alugados e informações de pagamento.
* O sistema deve garantir a privacidade e segurança das informações dos usuários, armazenando dados sensíveis de forma criptografada e seguindo as leis de proteção de dados em vigor.
