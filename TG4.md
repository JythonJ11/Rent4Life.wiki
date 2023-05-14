# Modelos de interação com aplicação de padrões GRASP

![DiagramaReserva](https://github.com/JythonJ11/Rent4Life/assets/126530288/6ea9fe03-4e34-498c-8ac2-a24aaa5ee349)

**Especialista na Informação:** utilizamos a classe *Carrinho* como especialista da informação, pois a mesma possui a informação de quantos consoles foram alugados, e também a forma de pagamento para a criação de uma *Reserva*.

**Controlador:** utilizamos a classe *reservaController* como controladora, pois gerencia a criação de *Carrinho*, consulta de *Estoque*, criação de *Reserva* e outras operações do sistema.

**Criador:** utilizamos a Classe *reservaController* e *Carrinho* como criador, pois a *reservaController* tem a responsabilidade de criar *Carrinho* e *Reserva*, e a *Carrinho* cria *Console* e *Pagamento*.

**Coesão Alta:** utilizamos este principio com a classe *Carrinho*, uma vez que a mesma tem a responsabilidade exclusiva de criar *Console* e *Pagamento*.

**Acoplamento Baixo:** utilizamos acoplamento baixo no projeto uma vez que a *reservaController* passa a responsabilidade de criar *Console* e criar o *Pagamento* diretamente para a classe *Carrinho*.

**Polimorfismo:** utilizamos polimorfismo *Console*, uma vez que podemos ter vários tipos de consoles, que serão adicionados a classe *Carrinho*.

**Fabricação (Invenção Pura):** utilizamos esse padrão na classe *telaReserva*.