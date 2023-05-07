# Modelos de interação com aplicação de padrões GRASP

![DiagramaReserva](https://user-images.githubusercontent.com/126530288/236693769-8575714f-a83f-4f56-a4b2-69ee66d9a2ad.jpg)

**Criador:** a classe reservaController cria objetos carrinho e reserva, pois possui as informações do cliente e do console. Também foi utilizado este principio na classe carrinho pois a mesma cria pagamento. 

**Especialista na Informação:** a classe reservaController é especialista da informação ao criar uma reserva, já que tem acesso às informações de estoque e de pagamento. Tal qual, console também pode ser especialista da informação pois possui as suas proprias informações como preço e disponibilidade.

**Acoplamento Baixo:** a classe reservaController tem baixo acoplamento com as classes carrinho e console, para que se necessário no futuro possam ser substituídas facilmente por outras classes.

**Controlador:** a classe reservaController é o controlador pois gerencia a criação de carrinho, consulta de estoque, criação de reserva e outras operações.

**Coesão Alta:** a classe carrinho tem a responsabilidade exclusiva de gerenciar os itens adicionados pelo cliente.

**Polimorfismo:** as classes carrinho e console foram projetadas para permitir a adição de novos tipos de consoles e itens adicionais.

**Fabricação:** a classe reservaController crias os objetos reserva e carrinho.

**Indireção:** a classe reservaController pode se comunicar com a classe estoque por meio de uma interface.

**Variações Protegidas:** a classe carrinho foi feita para permitir a adição de novos itens sem afetar a criação de reservas.