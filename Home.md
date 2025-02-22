# Projeto Food FEI 

### Food FEI será um aplicativo de drive thru de lanches que une o cliente à filial mais próxima a ele. 
Será mostrado a modelagem dos processos de negócio para o aplicativo.

## Processos: 

## 1)Cadastro do Gerente
    ### Para cadastrar o Gerente é preciso fornecer o nome, CPF, filial que ele esta associado, e senha.
O gerente consegue cadastrar outros gerentes. 

## 2)Cadastro da filial
 ### Somente o gerente pode cadastrar uma filial, para cadastrar a filial é preciso fornecer localização, nome e produtos que ela terá. Dentro da filiais ocorre o cadastro dos produtos. O gerente que conse

## 3)Cadastro do cliente
  ###  Para cadastrar o cliente é preciso fornecer nome, CPF, telefone, endereço, e-mail, senha. O cliente pode alterar a conta(ex: cadastrar cartão) e comprar um produto de qualquer filial, avaliar a compra e fazer a alteração do pedido.
 
## 4)Cadastro do produto
 ### Para cadastrar um produto é preciso fornecer nome, ingredientes, preço. Estes são atribuídos pelos gerentes às suas filiais que os possuem, assim ficando disponíveis para alterações pelos mesmos ou para compra por seus clientes.

## 5)Cadastro do cartão
 ###   O cadastro do cartão pode ser feito em 2 cenários: quando o cliente altera sua conta e assim pode alterar seus cartões disponíveis ou, ao fazer um pedido, se ele não houver cartão cadastrado, é solicitado que ele cadastre um cartão. 

## 6)Processo de alterar conta
  ### Para mudar a conta é preciso fornecer o campo que deseja modificar e caso os dados inseridos sejam válidos a solicitação é aceita e armazenada no banco de dados. Tanto gerentes quanto clientes podem usufruir deste processo para alterar suas distintas contas.

##7)Processo de alterar produto
  ### Este processo pode ser realizado pelo gerente e é constituído por ao escolher um determinado produto, alterar os campos desejados do mesmo e salvar no banco de dados.

## 8)Processo de venda 
 ### O cliente vai selecionar todos os itens que deseja, no qual só aparecera se estiver disponivel, após terminar colocar todos os itens no carrinho, ele ira escolher qual cartão cadastrado vai usar ou adicionar um outro cartão(obrigatorio caso não tenha cartão cadastrado), realizara o pagamento, com isso será reservado os itens no estoque da filial mais proxima e notificado ao cliente para buscar

## 9)Processo de faturamento
    O Gerente solicita de quais filiais ele deseja ver o faturamento e, se ele for gerente da filial,terá acesso ao resultado, caso contrário receberá uma mensagem de que não pode ver o faturamento.

## 10)Processo de NPS
   ###Para realizar a avaliação do pedido, o cliente entra na plataforma após a compra e, se sua avaliação for construtiva, ela é publicada com sucesso, caso contrário é rejeitada.

## 11)Processo de alterar o pedido (cliente)
   ### Para alterar o pedido, se você for o cliente é preciso escolher o que você deseja (cancelar, trocar, devolver) e esperar a validação do gerente da filial. 

## 12)Processo de alterar o pedido (gerente)
   ### Para alterar o pedido, se você for o gerente é preciso escolher o que você deseja (cancelar ou alterar), então envia ao sistema, caso seja cancelamento o sistema irá notificar o cliente que foi cancelado, caso seja alteração o sistema irá notificar que o cliente pode escolher entre mudar o item (por algum semelhante selecionado pelo gerente) ou cancelá-lo e receber o valor de volta, depois é devolvido a plataforma.  



