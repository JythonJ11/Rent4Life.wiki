# Diagrama de Componentes
![Diagrama em branco (1)](https://github.com/JythonJ11/Rent4Life/assets/126530288/e1b604e7-ed26-4bf3-b4d2-6c9a117d7bc4)

**SGBD -> Autenticador**: Os clientes e funcionários devem antes de realizar qualquer interação estar logados. Os dados referente a login estão armazenados no banco de dados e essa conexão existe porque os Autenticador se utiliza de informações do SGBD

** SGBD -> GeradorRelatorios**: A partir das informações do SGBD o sistema deve gerar relatórios gerenciais para administração da empresa. Esses relatórios contém informações referente a receitas e gastos, por serem dados que estão armazenados em banco de dados essa conexão deve existir.

**SGBD -> GerenciadorEstoque**: O banco de dados possibilitará o gerenciamento de estoque de forma que os funcionários sempre tenham a informação atualizada e total controle sobre as reservas realizadas e condição de cada console, por isso essa conexão é necessária.

**GerenciadorEstoque -> GerenciadorReserva**: O gerenciador reserva requer as informações do estoque para disponibilizar aos cliente que querem fazer uma reserva quais os produtos disponíveis. 

**Pagamento -> GerenciadorReserva**: A reserva só será efetuada após a confirmação do pagamento.

**GerenciadorReserva -> InterfaceSite**: O meio pelo qual os cliente terão acesso a todas as informações sobre reserva. 