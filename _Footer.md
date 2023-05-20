![Diagrama em branco](https://github.com/JythonJ11/Rent4Life/assets/126530288/d22ac2fb-0336-42cf-abd7-ce5f1603a5d8)

SGBD -> Autenticador: Os clientes e funcionários devem antes de realizar qualquer interação estar logados. Os dados referente a login estão armazenados no banco de dados e essa conexão existe porque os Autenticador se utiliza de informações do SGBD

SGBD -> GeradorRelatorios: A partir das informações do SGBD o sistema deve gerar relatórios gerenciais para administração da empresa. Esses relatórios contém informações referente a receitas e gastos, por serem dados que estão armazenados em banco de dados essa conexão deve existir.

SGBD -> GerenciadorEstoque: O banco de dados possibilitará o gerenciamento de estoque de forma que os funcionários sempre tenham a informação atualizada e total controle sobre as reservas realizadas e condição de cada console, por isso essa conexão é necessária.