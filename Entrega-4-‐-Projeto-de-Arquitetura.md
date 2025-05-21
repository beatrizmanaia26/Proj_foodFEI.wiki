# 1 Objetivo do Documento

Este documento tem como objetivo: mostrar o padrão arquitetural para organizar os componentes do projeto FOOD Fei; elaborar o projeto de arquitetura, identificando os componentes, camadas, serviços e mostrar os relacionamentos entre estes componentes; detalhar os requisitos não funcionais contemplados neste projeto de arquitetura.

# 2 Escolha de Padrões Arquiteturais 
O padrão escolhido o de 3 camadas pois acreditamos que fica mais organizado na estrutura que seria utilizada para a implementação de um futuro código em (MVC). O modelo de 3 camadas facilita a manutenção, escalabilidade e reutilização, tendo em vista que separa as funcionalidades em camada de apresentação (UI) camada de negócio (lógica de negócio) e camada de dados (persistência) 

# 3 Projeto de Arquitetura 
![image](https://github.com/user-attachments/assets/0c560463-5d22-4880-8aee-290365a32aaf)


# 4 Requisitos Não Funcionais

RF01 – Cadastro de gerentes, clientes e filiais
Atende à criação e manutenção de usuários e filiais. É suportado pelos formulários na camada de apresentação, pelas regras de permissão na camada de serviços e pelo banco relacional no repositório. No diagrama arquitetural vê-se a API User ligada diretamente ao banco, garantindo integridade dos cadastros.
→ RNFs envolvidas: Segurança, Disponibilidade e Manutenibilidade.

RF06 – Visualização de faturamento
Permite que apenas gerentes consultem relatórios das suas filiais. A política de autorização está no gateway e o serviço de relatórios agrega dados de pedidos no banco analítico. O diagrama mostra o fluxo “Relatórios → Auth → DB”, evidenciando controle de acesso e consultas otimizadas.
→ RNFs envolvidas: Desempenho, Segurança e Confiabilidade.

RF07 – Compra e venda de produtos
Cobre todo o ciclo de pedido: consulta de estoque, pagamento (cartão/PIX) e confirmação. O serviço Orders conversa com Estoque para reservar itens e com o gateway de pagamento para atualizar o estado do pedido. Essas trocas assíncronas aparecem no diagrama, garantindo consistência e escalabilidade.
→ RNFs envolvidas: Escalabilidade, Desempenho e Confiabilidade.

RF08 – Cancelamento / Troca / Devolução
Cliente solicita a ação no app; o pedido muda para “Cancelamento Solicitado” e aguarda aprovação do gerente no Service Orders. Eventos “PedidoCancelado” devolvem estoque.
→ RNFs envolvidas: Usabilidade, Confiabilidade e Manutenibilidade.

RF09 – Avaliação NPS dos pedidos
Após a entrega, o Service NPS envia push para o cliente avaliar (0-10). As notas são salvas em DB NPS e exibidas em dashboards dos gerentes.
→ RNFs envolvidas: Usabilidade, Desempenho e Escalabilidade.
