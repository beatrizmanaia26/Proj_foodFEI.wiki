# Modelo de processo de software para o desenvolvimento do software.
   Escolhemos o Scrum pois ele define de forma mais detalhada o que deve ser feito e temos experiência usando ele.

# Stakeholders
    gerentes do estabelecimento 
    funcionários do estabelecimento 
    clientes

# técnica para a coleta de requisitos do seu software: 
    Questionário, pois gostaríamos de coletar a maior quantidade de informações dos gerentes de todas as filiais para adequar o aplicativo a seus gostos
 No questionário também é mais fácil de registrar as demandas

#Requisito funcional 
RF01: O sistema deve permitir o cadastro de gerentes, clientes e filiais

# Regras de negócio:
- Somente gerentes podem cadastrar gerentes e filiais
- Para cadastrar gerentes é preciso informar  nome, cpf, filial e senha.
- Para cadastrar filiais é necessário fornecer localização, nome, produtos que as filiais terão.
- Se o usuário não for gerente, o sistema deve bloquear o cadastro de novos gerentes ou filiais.
- Para cadastrar clientes é preciso fornecer nome, cpf, telefone, endereço, email e senha.

#Requisito funcional 
RF02: O sistema deve permitir o cadastro de produtos nas filiais

#Regra de negócio:
-Gerentes só podem cadastrem produtos em suas respectivas filiais se fornecerem nome ingredientes preço e imagem.

#Requisito funcional:
RF03: Sistema deve permitir a alteração do produto

#Regra de negócio:
-Para alterar o produto é preciso que você seja o gerente da filial onde ele esta cadastrado

#Requisito funcional:
RF04: O sistema deve permitir a compra de produtos 

#Regra de negócio:
-Para comprar um produto ele deve estar em uma filial próxima a localização desejada pelo cliente

#Requisito funcional:
RF05: Sistema deve permitir que usuário cadastre vários cartões

#Regra de negócio:
-O cartão só é cadastrado se seus dados forem validos.

#Requisito funcional:
RF06: O sistema deve permitir que cliente e gerente alterem informações das suas contas 

#Regra de Negócio:
-Se você for cliente, só pode alterar informações dos cartões, senha, sua localização.
-Se você for gerente, pode alterar a filial que você é responsável.

#Requisito funcional:
RF07: O sistema deve permitir a visualização de faturamento

#Regra de negócio:
-Somente gerentes podem acessar o faturamento das filiais que ele é responsável

#Requisito funcional
RF08: O sistema deve permitir a compra e venda de produtos

#Regra de negócio:
-O pedido só pode ser efetuado se tiver algum cartão cadastrado.
-Para comprar um produto é preciso ter conta cadastrada previamente
-Para que um produto fique disponível para venda, deve possuir todas as informações necessárias(nome, ingredientes, preço e imagem)
-O produto tem que ter ingredientes na validade para estar disponível
-Produtos incompletos ou sem estoque ficam indisponíveis para compra.

#Regra funcional:
RF09: O sistema deve permitir a avaliação da compra 

#Regra de negócio:
-Para o cliente avaliar a compra ele precisa ter retirado o pedido da filial.
-Caso a avaliação do cliente seja maldosa o cliente não poderá fazer novas avaliações para qualquer pedido de qualquer filial.

#Requisito funcional:
RF10: O sistema deve permitir a alteração de pedido:

#Regra de negócio:
-O cliente pode escolher alterar para: cancelar, trocar ou devolver o pedido.
-O cliente só pode alterar o pedido até 5 minutos após ele ser solicitado.
-A solicitação do cliente tem que ser enviado para aprovação do gerente.
-Dependendo da situação do pedido, o cliente tem a opção de escolher entre outro produto ou reembolso.
-Se você for gerente é possível escolher alterar o pedido para cancelar ou altera.
-O gerente pode cancelar o pedido após 1hora e 30 minutos que o cliente não o buscou na filial
-Gerentes devem aprovar solicitações de alteração de pedidos (troca, cancelamento ou devolução)
-Se o pedido já estiver finalizado ou retirado, o sistema não permite mais alterações. 

# Requisitos não funcionais:

## RNF01: Sistema deve validar a veracidade das informações (senhas, emails, nome, cpf, endereços, cartões) dos usuarios 
## RNF02: Sistema deve criptografar informações (senhas, emails, nome, cpf, endereços, cartões) dos usuarios
## RNF03: Sistema deve ter um tempo de resposta de até 3 segundos
## RNF04: Sistema deve identificar os usuarios(Gerentes e Clientes) por ID
## RNF05: Sistema estará disponivel 100% do tempo
## RNF06: As manutenções do Sistema devem ocorrer as 15:00 até 16:00 (horário de brasília)
## RNF07: O sistema deve ter inforamções internas que explicam cada usualidade do sistema quando mouse repousa sobre seus icones
## RNF08: Sistema deve seguir todas as normas de LGPD para evitar vazamentos de dados de funcionários e clientes

    