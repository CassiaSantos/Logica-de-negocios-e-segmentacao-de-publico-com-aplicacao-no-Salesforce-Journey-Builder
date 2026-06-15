# Entendimento sobre jornadas de compra, jornadas de cliente, segmentações de público, regras de negócio aplicadas às campanhas de CRM e lógica utilizada na construção de jornadas no Journey Builder
Esse repositório tem como objetivo centralizar o resumo do que estudei e desenvolvi ao longo da minha jornada de aprendizado sobre jornadas de compra, jornadas de cliente, segmentações de público, regras de negócio aplicadas às campanhas de CRM e lógica utilizada na construção de jornadas no Journey Builder:

## Lógica de negócios: 
A Lógica de Negócio é o conjunto de regras e restrições que determinam como os dados são criados, armazenados, modificados e calculados para atender às necessidades reais de uma empresa ou operação. Com isso, no contexto de um CRM, as regras de negócio servem para automatizar processos de vendas, garantir a qualidade dos dados e direcionar a forma que a empresa se relaciona com os clientes. 
**Exemplos de aplicação da lógica de negócios para evitar a saturação da base (fadiga do cliente) e manter a consistência de marca:**
* **Pressão de Marketing:** Máximo de 3 impactos comerciais por canal semanalmente (controlado via tabelas de exclusão ou *Frequency Split*).
* **Campos de Bloqueio (Opt-Out / Supressão):** Uso obrigatório do campo `Block_Marketing_Send = True` em roteiros de atendimento para pausar disparos automatizados automáticos enquanto o cliente estiver insatisfeito.
* **Critérios de Saída (Goal / Exit Criteria):** Se o objetivo da jornada é a conversão, o momento em que o dado transacional muda no CRM força a saída imediata do contato do fluxo, eliminando ruídos de comunicação.


## Fundamentos Analíticos e Psicológicos na decisão de compra:

### O Cérebro na Decisão de Compra
As decisões de consumo não seguem uma lógica estritamente racional. Baseando-se na psicologia comportamental (Teoria dos Sistemas de Daniel Kahneman), o marketing de relacionamento atua diretamente em dois eixos:
* **Sistema 1 (Subconsciente/Emocional):** Responsável por 95% das decisões rápidas. É ativado por gatilhos de pertencimento, escassez, prova social e aversão à perda.
* **Sistema 2 (Consciente/Racional):** Entra em ação tardiamente para justificar o gasto emocional por meio de argumentos lógicos (ex: descontos, garantias, custo-benefício).

### A Não Linearidade da Jornada Moderna
O funil de vendas tradicional (Consciência --> Consideração --> Conversão) faliu. O cliente moderno navega em loops de feedback: descobre um produto por e-mail, pesquisa em redes sociais, abandona o carrinho por distração (pico de cortisol por indecisão), interage com o WhatsApp e compra dias depois via e-commerce, por exemplo.


## Segmentação de Público em CRM

As segmentações aplicadas nas fontes de entrada (**Entry Sources**) dividem-se em camadas dinâmicas de dados:

1.  **Camada Comportamental (Web/App/E-mail):** Monitoramento de cliques, aberturas e abandono de navegação através de *Behavioral Triggers* (Pixel de rastreamento do Marketing Cloud).
2.  **Camada Transacional (Modelo RFM):**
    * **Recência (R):** Dias desde a última compra. Mede o nível de conexão e lembrança da marca.
    * **Frequência (F):** Quantidade de compras no período. Consolida o hábito de consumo.
    * **Valor Monetário (M):** Total investido (LTV). Define o potencial econômico do cluster.
3.  **Camada de Status/Atendimento:** Filtros em tempo real integrados ao *Service Cloud* para isolar clientes com problemas técnicos ou chamados abertos de reclamação.


## A Lógica de Construção no Journey Builder

* **Entry Sources (Fontes de Entrada):** Configuração de *Data Extensions* dinâmicas alimentadas por queries SQL automatizadas (Automation Studio) ou eventos de API disparados por gatilhos em tempo real do ecossistema Salesforce.
* **Controle de Fluxo Baseado em Comportamento:** * *Decision Splits (Divisão de Dados):* Avaliação de variáveis cadastrais do cliente ou dados de transição em tempo real.
    * *Engagement Splits (Divisão de Engajamento):* Validação de abertura (**Opens**), cliques (**Clicks**) ou rejeições (**Bounces**) de e-mails/pushs anteriores após um período de espera específico.
* **Inteligência Artificial:** Aplicação do *Einstein Send Time Optimization (STO)* antecedendo os canais de contato para calibrar o momento biológico ideal de atenção de cada indivíduo.


## Jornadas de clientes construídas no Journey Builder para praticar o que foi aprendido:

### 📥 Jornada 1: Reativação de clientes com histórico de alta frequência e alto valor em risco:
#### Nome: JOR_CassiaSantos_RFM_ReativaçãoExCampeoesEmRisco_BaixaRecencia_AltaFrequencia
#### Desenho Visual do Fluxo:
![Layout da Jornada ReativaçãoExCampeoesEmRisco](img/jornada1_recuperacaoVIPInativos.png)

#### Objetivo Estratégico:
* **Público-Alvo:** Clientes pertencentes ao cluster RFM de alta frequência e alto valor histórico, mas com baixa recência (sem compras há mais de 90 dias).
* **Gatilho Emocional:** Ativação por quebra de padrão, nostalgia e sentimento de pertencimento a um grupo seleto (VIP).
* **Canais Utilizados:** E-mail marketing com conteúdo dinâmico focado em lançamentos exclusivos + Notificação push com cupom de desconto para quem abrir o Email; Para quem ignorar o primeiro contato, será enviado um novo email informando que a pontuação VIP expira em breve mais um cupom de desconto.


### 📥 Jornada 2: Boas-Vindas Não Linear Com Base em Resposta:
#### Nome: JOR_CassiaSantos_BoasVindasNaoLinearComBaseEmResposta
#### Desenho Visual do Fluxo:
![Layout da Jornada de Boas-Vindas Não Linear Com Base em Resposta](img/jornada2_ofertaImpacto_NaoLinear.png)

#### Objetivo Estratégico:
* **Público-Alvo:** Clientes que se cadastraram em uma landing page de material gratuito com cupom de desconto.
* **Gatilho Emocional:** Boas vindas e sentimento de pertencimento com a alegria de ter ganho um cupom de desconto.
* **Canais Utilizados:** E-mail marketing com conteúdo de boas vindas e apresentando a empresa e produtos em que pode usar o cupom; Para quem não abrir o email, será enviado uma propaganda pago no instagram de uma oferta agressiva com tom de urgência; para quem somente abrir o e-mail de boas-vindas, será enviado um email com vídeo explicativo + FAQ para quebra de objeções em relação aos produtos e a empresa; para o público que abrir o email e clicar no link de um dos produtos, será enviado um novo email com ofertas agressivas e tom de urgência.

### 📥 Jornada 3: Carrinho abandonado:
#### Nome: JOR_CassiaSantos_AbandonoDeCarrinho
#### Desenho Visual do Fluxo:
![Layout da Jornada de Carrinho abandonado](img/jornada3_carrinhoAbandonado.png)

#### Objetivo Estratégico:
* **Público-Alvo:** Clientes que colocaram produtos no carrinho mas não finalizaram a compra.
* **Gatilho Emocional:** Aversão à perda e urgência de tomada de ação.
* **Canais Utilizados:** E-mail marketing com conteúdo dinâmico sobre produto deixado no carrinho usando gatilhos de benefícios e ganho de adquirir o produto em questão e CTA de finalizar compra. Ocorre uma espera de 1 dia quem abrir o email 1, receberá um segundo email com depoimentos e prova social para estimular o Sistema 1; já quem não abrir o email 1, receberá um email com tom de escassez com de aversao à Perda e benefícios de adquirir o produto abandonado.