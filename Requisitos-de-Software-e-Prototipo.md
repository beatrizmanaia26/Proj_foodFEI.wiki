# Modelo de processo de software para o desenvolvimento do software.
Escolhemos o Scrum pois ele define de forma mais detalhada o que deve ser feito e temos experiência usando ele.

# Stakeholders
gerentes do estabelecimento:
    - tem seu trabalho facilitado ao passo que conseguem cadastrar filiais e produtos, além de ver de maneira organizada os faturamentos de suas filiais, a plataforma também é um local que reúne as indagações dos clientes (solicitação de troca de cancelamento do pedido).

funcionários do estabelecimento:
    - conseguem controlar as retiradas dos pedidos nas filiais.

clientes:
    - tem um local para fazer seus pedidos de acordo com sua localização atual, ou de preferência, e conseguem interagir com os gerentes por meio de formulários.

# técnica para a coleta de requisitos do seu software:
Questionário, pois gostaríamos de coletar a maior quantidade de informações dos gerentes de todas as filiais para adequar o aplicativo aos gostos deles.  
No questionário também é mais fácil de registrar as demandas.

link do questionário: https://docs.google.com/forms/d/1P_V2oG2eAzkQOFBf8IzYqIQ4X2Mip1XfpsnfYGh2n8g/edit
---

# Requisito funcional  
RF01: O sistema deve permitir o cadastro de gerentes, clientes e filiais

# Regras de negócio:
- Somente gerentes podem cadastrar gerentes e filiais.  
- Para cadastrar gerentes é preciso informar nome, cpf, filial e senha.  
- Para cadastrar filiais é necessário fornecer localização, nome e produtos que as filiais terão.  
- Se o usuário não for gerente, o sistema deve bloquear o cadastro de novos gerentes ou filiais.  
- Para cadastrar clientes é preciso fornecer nome, cpf, telefone, endereço, email e senha.

---

# Requisito funcional  
RF02: O sistema deve permitir o selecionar os produtos nas filiais

# Regra de negócio:
- Gerentes só podem cadastrar produtos para, no cadastro das filiais, alterá-los nas suas respectivas filiais se fornecerem nome, ingredientes, preço e imagem.

---

# Requisito funcional:
RF03: Sistema deve permitir a alteração do produto

# Regra de negócio:
- Para alterar o produto, é preciso que o usuário seja o gerente da filial onde ele está cadastrado.

---
---

# Requisito funcional:
RF04: Sistema deve permitir que o usuário cadastre vários cartões

# Regra de negócio:
- O cartão só é cadastrado se seus dados forem válidos.

---

# Requisito funcional:
RF05: O sistema deve permitir que cliente e gerente alterem informações das suas contas

# Regra de negócio:
- Se você for cliente, só pode alterar informações dos cartões, senha e sua localização.  
- Se você for gerente, pode alterar a filial que você é responsável, além dos dados necessários (por exemplo, senha).

---

# Requisito funcional:
RF06: O sistema deve permitir a visualização de faturamento

# Regra de negócio:
- Somente gerentes podem acessar o faturamento das filiais pelas quais são responsáveis.

---

# Requisito funcional
RF07: O sistema deve permitir a compra e venda de produtos

# Regras de negócio:
- Para comprar um produto, ele deve estar em uma filial próxima à localização desejada pelo cliente.
- O pedido só pode ser efetuado se tiver algum cartão cadastrado.  
- O pagamento do pedido pode ser feito por: débito, crédito ou pix
- Para comprar um produto, é preciso ter conta cadastrada previamente.  
- Para que um produto fique disponível para venda, deve possuir todas as informações necessárias (nome, ingredientes, preço e imagem).  
- O produto tem que ter ingredientes na validade para estar disponível.  
- Produtos incompletos ou sem estoque ficam indisponíveis para compra.

---

# Requisito funcional:
RF08: O sistema deve permitir a avaliação da compra

# Regra de negócio:
- Para o cliente avaliar a compra, ele precisa ter retirado o pedido da filial.  
- Caso a avaliação do cliente seja maldosa, o cliente não poderá fazer novas avaliações para qualquer pedido de qualquer filial.

---

# Requisito funcional:
RF9: O sistema deve permitir a alteração de pedido

# Regras de negócio:
- O cliente pode escolher alterar para: cancelar, trocar ou devolver o pedido.  
- O cliente só pode alterar o pedido até 5 minutos após ele ser solicitado.  
- A solicitação do cliente deve ser enviada para aprovação do gerente.  
- Dependendo da situação do pedido, o cliente tem a opção de escolher entre outro produto ou reembolso.  
- Se você for gerente, é possível alterar o pedido para cancelar ou modificar.  
- O gerente pode cancelar o pedido após 1 hora e 30 minutos, caso o cliente não o tenha buscado na filial.  
- Gerentes devem aprovar solicitações de alteração de pedidos (troca, cancelamento ou devolução).  
- Se o pedido já estiver finalizado ou retirado, o sistema não permite mais alterações.

---

# Requisitos não funcionais:

## RNF01: 
Sistema deve validar a veracidade das informações (senhas, emails, nome, cpf, endereços, cartões) dos usuários.

## RNF02: 
Sistema deve criptografar informações (senhas, emails, nome, cpf, endereços, cartões) dos usuários.

## RNF03: 
Sistema deve ter um tempo de resposta de até 3 segundos.

## RNF04: 
Sistema deve identificar os usuários (Gerentes e Clientes) por ID.

## RNF05: 
Sistema estará disponível 100% do tempo.

## RNF06: 
As manutenções do Sistema devem ocorrer das 15:00 até 16:00 (horário de Brasília).

## RNF07: 
O sistema deve ter informações internas que explicam cada funcionalidade do sistema quando o mouse repousa sobre seus ícones.

## RNF08: 
Sistema deve seguir todas as normas de LGPD para evitar vazamentos de dados de funcionários e clientes.

---

## Requisitos de Software usando técnica de Histórias de Usuário

-Eu como cliente quero me cadastrar na plataforma para fazer pedidos na região que eu escolher, porque economiza meu tempo de espera.

-Eu como gerente quero cadastrar outros gerentes, filiais e produtos na plataforma para conseguirmos controlar as vendas dos produtos por filial, porque um sistema facilitaria a organização interna do estabelecimento. 

-Eu como funcionário quero ter o controle de pedidos a serem retirados para não ocorrer equivoco na retirada.

-Eu como cliente quero fazer pedido de cancelamento de produto, caso tenha efetuado a compra sem querer.

-Eu como gerente quero solicitar alteração de pedido, caso não tenha estoque suficiente.

-Eu como cliente quero fazer pedido de alteração de produto, caso eu tenho clicado em algum item sem querer ou esquecido de selecionar algo do mesmo produto

-Eu como cliente quero comprar produtos de uma filial próxima a mim pois quero poder comer lanches da lanchonete de qualquer lugar.

-Eu como cliente quero poder pagar pelo meu pedido com cartões ou pix, porque são os métodos mais atuais de pagamento.

-Eu como gerente quero poder alterar s informações da minha conta, porque quero que ela esteja sempre atualizada.

-Eu como gerente quero acessar o faturamento das minhas filiais, porque facilita o monitoramento das faturas.

-Eu como cliente quero poder avaliar minha compra porque facilitaria a melhoria do atendimento do estabelecimento.

# Telas:

fluxograma no miro: https://miro.com/app/board/uXjVIJMNseU=/
telas com navegação noflutterflow: https://app.flutterflow.io/project/food-f-e-i-mlzwla?tab=pageSelector&page=NotificacoesCliente
