## Integrantes
Beatriz Manaia Lourenço Berto

Henrique Hodel Babler

Marjorie Luize Martins Costa

Matheus Ferreira de Freitas

# Projeto Food FEI 

### Food FEI será um aplicativo de drive thru de lanches que une o cliente à filial mais próxima a ele. 
Será mostrado a modelagem dos processos de negócio para o aplicativo.

## Processos: 

## 1) Cadastro do Gerente
 ### Para cadastrar o Gerente é preciso fornecer o nome, CPF, filial que ele esta associado, e senha. O gerente consegue cadastrar outros gerentes. 

![image](https://github.com/user-attachments/assets/236fcce8-22e8-429d-a743-d68d3c62bda0)

## 2) Cadastro da filial
 ### Somente o gerente pode cadastrar uma filial, para cadastrar a filial é preciso fornecer localização, nome e produtos que ela terá. Dentro da filiais ocorre o cadastro dos produtos.

![image](https://github.com/user-attachments/assets/778f743b-51c1-4221-ad70-fd92a67baa6f)

## 3) Cadastro do cliente
  ###  Para cadastrar o cliente é preciso fornecer nome, CPF, telefone, endereço, e-mail, senha. O cliente pode alterar a conta(exemplo: cadastrar cartão) e comprar um produto de qualquer filial, avaliar a compra e fazer a alteração do pedido.

![image](https://github.com/user-attachments/assets/6cd09785-d235-4ea9-a3c2-11961bee5f94)

## 4) Cadastro do produto
 ### Para cadastrar um produto é preciso fornecer nome, ingredientes, preço. Estes são atribuídos pelos gerentes às suas filiais que os possuem, assim ficando disponíveis para alterações pelos mesmos ou para compra por seus clientes.

![image](https://github.com/user-attachments/assets/f4a18057-ad70-4fab-b2c1-7d1a34faa625)

## 5) Cadastro do cartão
 ### O cadastro do cartão pode ser feito em 2 cenários: quando o cliente altera sua conta e assim pode alterar seus cartões disponíveis ou, ao fazer um pedido, se ele não houver cartão cadastrado, é solicitado que ele cadastre um cartão. 

![image](https://github.com/user-attachments/assets/33f908c3-1a11-422d-9c03-46415d5a4478)

## 6) Alterar conta
  ### Para mudar a conta é preciso fornecer o campo que deseja modificar e caso os dados inseridos sejam válidos a solicitação é aceita e armazenada no banco de dados. Tanto gerentes quanto clientes podem usufruir deste processo para alterar suas distintas contas.

![image](https://github.com/user-attachments/assets/bd1f01ae-97b5-43fe-aa48-057c679f7707)

## 7) Alterar produto
  ### Este processo pode ser realizado pelo gerente e é constituído por ao escolher um determinado produto, alterar os campos desejados do mesmo e salvar no banco de dados.

![image](https://github.com/user-attachments/assets/c091c1ca-e20d-45ac-80f7-0df751fda8fd)

## 8)Processo de faturamento
### O Gerente solicita de quais filiais ele deseja ver o faturamento e, se ele for gerente da filial, terá acesso ao resultado, caso contrário receberá uma mensagem de que não pode ver o faturamento.

![image](https://github.com/user-attachments/assets/bf043d2e-6f0e-40b9-a2a9-f25cfd3e138b)

## 9)Processo de venda/compra 
 ### O cliente vai selecionar todos os itens que deseja, no qual só aparecera se estiver disponível, após terminar colocar todos os itens no carrinho, ele ira escolher qual cartão cadastrado vai usar ou adicionar um outro cartão(obrigatório caso não tenha cartão cadastrado), realizara o pagamento, com isso será reservado os itens no estoque da filial mais próxima e notificado ao cliente para buscar.

![image](https://github.com/user-attachments/assets/e829a6a5-7a58-4588-8af9-45a881ef691a)


## 10) NPS
   ### Para realizar a avaliação do pedido, o cliente entra na plataforma após a compra e, se sua avaliação for construtiva, ela é publicada com sucesso, caso contrário é rejeitada.

![image](https://github.com/user-attachments/assets/fecb8916-e8ba-4fcb-bad7-af72f165dac4)

## 11) Alterar o pedido (cliente)
   ### Para alterar o pedido, se você for o cliente é preciso escolher o que você deseja (cancelar, trocar, devolver) e esperar a validação do gerente da filial. 

![image](https://github.com/user-attachments/assets/03bf5b21-85e8-4222-9e52-4c2f8c2d0a8b)

## 12) Alterar o pedido (gerente)
   ### Para alterar o pedido, se você for o gerente é preciso escolher o que você deseja (cancelar ou alterar), então envia ao sistema, caso seja cancelamento o sistema irá notificar o cliente que foi cancelado, caso seja alteração o sistema irá notificar que o cliente pode escolher entre mudar o item (por algum semelhante selecionado pelo gerente) ou cancelá-lo e receber o valor de volta, depois é devolvido a plataforma.  
![image](https://github.com/user-attachments/assets/542a7bb9-0ee0-4a27-becd-4c7dccd91641)

## 13) Selecionar localização
![image](https://github.com/user-attachments/assets/309527e9-4274-4ee9-a1bb-0b7e59dbda9b)
