# Avaliação — Engenharia de Software
**Sistema Integrado de Gestão de Farmácia — MVP Definido pelo Estudante**

Aluno: Augusto de Pauli Duarte
RA: 25000087
Data: 26/03/2026

# 1. Definição do MVP
> Meu mvp inclui o processo de registro de funcionário como usuário, bem como praticamente todas as funções que podem ser realizadas pelos mesmos. 
Também há o controle financeiro como um todo, incluindo contas a pagar e receber, controle de estoques, transações de produtos (compra, venda, devoluções, etc) e contato para a compra com fornecedores. Dentro do escopo do financeiro, o sistema também auxiliará
> a gerência na tomada de decisões com base em indicadores.
> Fora do meu MVP está o registro de clientes. Entendi que esse tipo de registro não é tão importante para o funcionamento efetivo do sistema no momento, tendo baixa prioridade em relação às outras funções, podendo ainda ser implementado no futuro.

# 2. Regras de Negócio (mínimo: 5)
Liste e descreva **cada RN** de forma clara.

**RN01 —**  Falha de Venda por Falta de Produto. A venda do produto falhará se o sistema verificar a falta da quantidade solicitada.
**RN02 —**  Compra de Estoque Mínimo. O sistema irá gerar automaticamente um pedido de compra para a gerência referente a um prdouto com estoque abaixo do valor necessário.
**RN03 —**  Acesso de Acordo com o Cargo. O sistema habilitará ou desabilitará diversas funções e informações de acordo com o cargo do funcionário que está o utilizando.
**RN04 —**  Urgência. O sistema irá notificar os usuários responsáveis automaticamente quando contas a receber, contas a pagar ou outro tipo de atividade com prazo estiver próxima do vencimento.
**RN05 —**  Produtos Não Vendidos. O sistema irá notificar a gerência sobre produtos nunca antes vendidos ou com baixo número de vendas em relação a outros produtos.

(Adicione mais se quiser.)

---

# 3. Requisitos Funcionais (mínimo: 8)
Liste os requisitos funcionais do seu MVP.

**RF01 —**  Cadastro de Produtos no Estoque.
**RF02 —**  Controle de Pagamentos.
**RF03 —**  Notificações.
**RF04 —**  Contas a Pagar.
**RF05 —**  Contas a Receber.
**RF06 —**  Relatórios Gerenciais.
**RF07 —**  Controle de Acesso.
**RF08 —**  Transferência entre unidades.

(Adicione mais se quiser.)

# 🛡 4. Requisitos Não Funcionais (mínimo: 4)
Liste os RNFs do sistema conforme seu MVP.

**RNF01 —** Disponibilidade. O sistema deve estar disponível praticamente durante todo o tempo de operação, para garantir que nenhuma venda, compra ou solicitação de informações seja comprometida.
**RNF02 —** Escalabilidade. O sistema deve ser capaz de suportar diversas instâncias para uso de toda a rede de Farmácias Saúde & Vida.
**RNF03 —** Performance. O tempo de operações deve ser rápido o suficiente para garantir o funcionamento completo do sistema e não diminuir a qualidade do serviço oferecido.
**RNF04 —** Acessibilidade. O sistema deve ser de fácil acesso e uso para os funcionários registrados, bem como garantir a visualização de forma rápida e simples das informações solicitadas.

# 5. Casos de Uso (mínimo: 10)
### Inserir **diagrama de casos de uso geral**, demonstrando claramente:
- UC01 - Venda de Produtos
- UC02 — Controle de Estoque
- UC03 — Compra de Fornecedores
- UC04 — Contas a Pagar
- UC05 — Contas a Receber
- UC06 — Cadastro de Funcionário
- UC07 - Gerar Relatório de Negócio
- UC08 - Envio de Produtos entre Unidades
- UC09 - Validação de Receitas
- UC10 - Autorização de Vendas Controladas

# 6. Documentação dos Casos de Uso
Para **cada caso de uso**, utilize o template abaixo:
---

## **UC01 — Venda de Produto**
**Ator(es):**  Cliente, Vendedor
**Descrição:**  O vendedor realiza as instruções para completar a venda de um produto desejado pelo cliente. 
**Pré-condições:**  O cliente leva os produtos que deseja ou comunica quais ele deseja ao atendente. Os atendentes então pesquisam produtos pelo nome, código de barras ou fabricante.
**Pós-condições:**  A venda é concluída, e é emitido um comprovante.

### Fluxo Principal
1.  Os atendentes pesquisam produtos pelo nome, código de barras ou fabricante.
2.  Uma vez encontrado o produto, o atendente informa a quantidade desejada. O sistema deve verificar se a quantidade existe no estoque daquela unidade, bem como informar valores atualizados
3.  Definir a forma de pagamento, com controle de vencimentos e status.

### Fluxos Alternativos / Exceções
- FA01 —  Produto está em falta. Nesse caso a venda é cancelada e é notificado no estoque para a compra do produto.
- FA02 —  Caso o cliente não possua cadastro, o atendente poderá registrá-lo rapidamente, permitindo vincular compras ao seu histórico.
- FA03 - Caso a compra seja a prazo, marcar automaticamente em contas a receber.
- FA04 - Caso produto não tenha registro, notifica a gerência para registro do mesmo.

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.

## **UC02 — Controle de Estoque**
**Ator(es):**  Funcionário, Estoque
**Descrição:** Os produtos do estoque devem ser atualizados manualmente pelo sistema, em caso de venda, devolução, perda, transferência e reposição após compra.
**Pré-condições:** O estoque existe e um funcionário realiza uma transação de um produto, ou o sistema detecta o volume do produto abaixo do mínimo
**Pós-condições:**  O estoque é atualizado corretamente, garantindo o funcionamento ou facilitando as outras ações na farmácia.

### Fluxo Principal
1. O sistema pede se o acesso é de funcionário comum ou de gerência.
2. O funcionário informa o produto e a quantidade que está sendo adicionada ou removida, bem como a transação relacionada.
3. O sistema verifica se há a quantidade solicitada no estoque e retorna para o funcionário.
4. O sistema verifica em caso de produto retirado se o número irá abaixo do valor mínimo.
5. O sistema verifica em caso de produto adicionado se o número subirá acima do valor mínimo e adicionará o número informado no estoque.

### Fluxos Alternativos / Exceções
- FA01 —  Em caso de acesso por gerência, será possível cadastrar produtos de forma mais livre ou atualizar informações.
- FA02 - Não haja produto em estoque, retorna um aviso com um pedido de compra e cancela a transação, também informando produtos semelhantes como alternativa.
- FA03 - Caso o sistema detecte que o número do produto informado irá abaixo do valor mínimo, emitirá um alerta e realizará um pedido de compra.

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
---

## **UC03 — Compra de Fornecedores**
**Ator(es):**  Usuário, Farmácia, Fornecedor
**Descrição:** Registra a compra de produtos de um fornecedor, bem como as informações detalhadas da transferência e produtos solicitados.
**Pré-condições:** A farmácia possui em capital o valor necessário para a compra, e o fornecedor possui os produtos solicitados.
**Pós-condições:**  A farmácia recebe os produtos e pode continuar operando com eficiência. Envia os detalhes para o setor financeiro.

### Fluxo Principal
1. O usuário informa para qual unidade de farmácia ele quer realizar a compra.
2. O usuário informa os produtos necessários.
3. O usuário informa a quantidade de cada um dos itens.
4. Retorna o nome do fornecedor, bem como suas informações detalhadas, como nome, endereço, área de atendimento.
5. O sistema informa a data da transação e o prazo.
6. O sistema calcula o valor total, incluindo impostos, fretes, descontos e etc.
7. Emite o valor em contas a pagar, e registra a data de vencimento e o status da transação.

### Fluxos Alternativos / Exceções
- FA01 — Não tem.

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
---

## **UC04 — Contas a Pagar**
**Ator(es):** Usuário
**Descrição:** Sistema permite o acompanhamento financeiro  por meio de buscas e filtros das contas a pagar e os dividendos da farmácia através de lançamentos.
**Pré-condições:** Valor lançado vem de compras, despesas, impostos, salários funcionários e outros gastos em geral.
**Pós-condições:**  Informa a gerência do valor total e as medidas necessárias.

### Fluxo Principal
1. Usuário descreve o lançamento recebido em detalhes, incluindo valor, data de vencimento, data que o pagamento foi realizado, status.
2. Verifica a data de vencimento com a data atual e o status, e retorna as ações necessárias.
3. O sistema faz um levantamento geral do valor a pagar e comunica a gerência para que sejam tomadas as medidas cabíveis.

### Fluxos Alternativos / Exceções
- FA01 — Caso a data de vencimento esteja próxima e o status seja "Aberto", emite um alerta informando da urgência.
- FA02 - Caso a data de vencime já tenha passado e/ou o status está "Atrasado", emite um alerta informando da urgência e os possíveis juros

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
---

## **UC05 — Contas a Receber**
**Ator(es):**  Usuário
**Descrição:** Sistema permite o acompanhamento financeiro por meio de buscas e filtros das contas a receber da farmácia através de lançamentos.
**Pré-condições:** Valor lançado vem de vendas a prazo, convênio ou outro tipo de recebimento
**Pós-condições:**  Informa a gerência do valor total a receber e as medidas necessárias.

### Fluxo Principal
1. Usuário descreve o lançamento recebido em detalhes, incluindo valor, data de vencimento, data que o pagamento foi realizado, status.
2. Verifica a data de vencimento com a data atual e o status, e retorna as ações necessárias.
3. O sistema faz um levantamento geral do valor a receber e comunica a gerência para que sejam tomadas as medidas cabíveis.


### Fluxos Alternativos / Exceções
- FA01 — Caso a data de vencimento esteja próxima e o status seja "Aberto", emite um alerta informando da urgência.
- FA02 - Caso a data de vencimento já tenha passado e/ou o status está "Atrasado", emite um alerta informando da urgência e comunica o responsável pela cobrança.

### Relacionamentosd
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
---

## **UC06 — Cadastro de Funcionário**
**Ator(es):**  Administrador
**Descrição:** Sistema deve exigir registro de funcionário para funcionamento e, dependendo da hierarquia, habilitará somente funções relativas àquela função. O administrador será responsável por registrar e alterar o cadastro dos funcionários como bem desejar.
**Pré-condições:** Funcionário está contratado ainda não está registrado.
**Pós-condições:**  Funcionário terá acesso às funções do sistema.

### Fluxo Principal
1. Administração efetua login com sua conta principal, que garante a função de registrar ou excluir funcionários do sistema.
2. Administração informa as informações do funcionário ao sistema bem como seu cargo
3. Sistema então libera acesso ao funcionário de acordo com sua função.


### Fluxos Alternativos / Exceções
- FA01 — Caso o funcionário seja atendente ele terá acesso somente às funções de registro de vendas, consultar produtos, identificar clientes e cadastrar clientes.
- FA02 - Caso o funcionário seja farmacêutico ele terá acesso somente às funções de validação de  receitas e autorização de vendas controladas.
- FA03 - Caso o funcionário seja gerente, terá acesso ao registro de vendas, consultar produtos, identificar clientes, cadastrar clientes, aprovar preços, ajustar estoque, controle de contas a pagar/receber e gerar demonstrativos..
- FA04 - Caso o funcionário seja financeiro terá acesso somente ao controle de contas a pagar/receber e gerar demonstrativos.

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
---

## **UC07 — Gerar Relatório de Negócios**
**Ator(es):**  Usuário
**Descrição:** O gerente, administrador ou funcionário do financeiro poderá gerar relatórios de negócios com base nos diversos indicadores gerados conforme as funções do sistema serão executadas.
**Pré-condições:** Há registros o suficiente de vendas, compras, produtos, entre outros. O usuário tem acesso a essas informações
**Pós-condições:**  O relatório é enviado para os cargos superiores para auxiliar na tomada de decisões e para controle efetivo de gastos.

### Fluxo Principal
1. O usuário, após a requisição inicial, recebe diversos indicadores, como compra e venda de produtos, produtos mais vendidos, estoque por unidade, vendas totais por dia, semana e mês
total comprado por fornecedor, contas a pagar e a receber em aberto ou vencidas, produtos comprados mas ainda não estocados, produtos que nunca foram vendidos.
2. O usuário seleciona quais informações quer incluir em seu relatório
3. O sistema gera o relatório e notifica os cargos responsáveis.


### Fluxos Alternativos / Exceções
- FA01 — Não tem

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
---

## **UC08 - Envio de Produtos entre Unidades**
**Ator(es):**  Usuário
**Descrição:** Alternativamente, em vez de realizar uma compra em caso de falta de produto, os gerentes podem enviar produtos entre si, como acharem pertinente, para reduzir gastos desnecessários.
**Pré-condições:** Uma farmácia se encontra com o número de um produto abaixo do valor mínimo.
**Pós-condições:** O sistema irá gerar um pedido de envio e notificar os responsáveis

### Fluxo Principal
1. O usuário responsável seleciona qual unidade quer acessar o estoque
2. O usuário seleciona no estoque os produtos que quer enviar, bem como a quantidade.
3. O usuário responsável seleciona a unidade para qual quer enviar estes produtos.
4. Aguarda a confirmação pelo responsável do estoque da  outra unidade, que receberá os produtos.


### Fluxos Alternativos / Exceções
- FA01 — A quantidade indicada a ser enviada deixará o estoque da farmácia que enviará abaixo do valor mínimo. Nesse caso, o sistema irá notificar a gerência e pedir por confirmação.
- FA02 - Caso não haja produto no estoque da farmácia que enviará, a solicitação é cancelada e o usuário é avisado.

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
---

- ## **UC09 - Validação de Receitas**
**Ator(es):**  Farmacêutico
**Descrição:** Validação e registro de receitas para compra de produtos controlados por um farmacêutico competente e habilitado.
**Pré-condições:** Vendedor fez solicitação ao farmacêutico para validação de receita.
**Pós-condições:** A venda para o produto solicitado é devidamente habilitada.

### Fluxo Principal
1. O farmacêutico verifica as informações da receita para o medicamento e escolhe se irá validá-la ou negá-la, de acordo como achar pertinente.
2. É feito o registro da receita, incluindo seus detalhes, como nome, produto, dosagem, data, farmacêutico responsável, médico, entre outros.
3. O produto então é liberado para a venda. Os setores responsáveis então são devidamente notificados do registro da receita


### Fluxos Alternativos / Exceções
- FA01 — O farmacêutico nega a receita. O produto então é bloqueado para ser vendido e não pode ser retirado do estoque.

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.

- - ## **- UC10 - Autorização de Vendas Controladas**
**Ator(es):**  Farmacêutico e Vendedor
**Descrição:** Farmacêutico autoriza a venda de produtos controlados.
**Pré-condições:** Vendedor fez solicitação ao farmacêutico para conclusão da venda de produto controlado após a validação da receita.
**Pós-condições:** A venda para o produto controlado é concluída e os setores competentes recebem os registros

### Fluxo Principal
1. O vendedor solicita ao farmacêutico a autorização para a venda.
2. O farmacêutico aceita ou recusa a venda, como achar pertinente.
3. A venda é concluída e o controle de estoque é devidamente realizado.


### Fluxos Alternativos / Exceções
- FA01 — O farmacêutico recusa a venda. A venda então é bloqueada e a validação da receita é revisada.

### Relacionamentos
- **Include:** (listar quando aplicável)  
- **Extend:** (listar quando aplicável)  

### Inserir o diagrama de atividades do Caso de Uso, demonstrando tudo o fluxo princial e alternativos/exceções.
