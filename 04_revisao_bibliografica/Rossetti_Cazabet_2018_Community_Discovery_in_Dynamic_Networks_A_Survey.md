# Fichamento de Rossetti e Cazabet (2018)

ROSSETTI, G.; CAZABET, R. Community discovery in dynamic networks: a survey. *ACM Computing Surveys*, v. 51, n. 2, artigo 35, p. 1–37, 2018.

Lido em 15/12/2026. [Página do artigo](https://doi.org/10.1145/3172867)

## O que os autores estudaram

- **Objetivo** — Organizar os métodos de detecção de comunidades em redes dinâmicas e ajudar o pesquisador a escolher uma abordagem adequada ao seu problema.

- **Tipo de trabalho** (*survey*) — Trata-se de uma revisão da literatura. Os autores classificam os métodos em três classes principais, considerando a maneira como utilizam as informações temporais da rede (Fig. 4).

- **Definição de comunidade** — Não existe uma definição única de comunidade nem um algoritmo adequado para todos os problemas. Uma mesma rede pode ser dividida de diferentes maneiras, e cada divisão pode revelar informações relevantes.

- **Detecção de comunidades dinâmicas** (*Dynamic Community Discovery*, DCD) — Consiste em identificar as comunidades de uma rede e acompanhar suas transformações ao longo do tempo.

- **Bases de dados** (*datasets*) — Os autores apresentam bases utilizadas em outros trabalhos, classificadas em redes de colaboração, sociais, de comunicação e tecnológicas (Tabelas 1–4). Entre elas está a rede de e-mails da Enron, também prevista na minha IC.

## Como a rede é representada ao longo do tempo

- **Snapshots** (*snapshot networks*) — A rede é representada por uma sequência de grafos, cada um referente a um instante ou período. Essa representação permite utilizar algoritmos desenvolvidos para redes estáticas.

- **Redes temporais** (*temporal networks*) — Os vértices e as arestas possuem informações sobre os momentos em que aparecem e desaparecem. Essa representação permite preservar informações temporais que poderiam ser perdidas ao agrupar os dados em períodos (Fig. 1).

- **Redes de relações** (*relation networks*) — Representam relações que permanecem durante determinado tempo, como uma amizade entre duas pessoas.

- **Redes de interações** (*interaction networks*) — Representam acontecimentos pontuais, como uma ligação telefônica ou o envio de um e-mail.

- **Memória da rede** (*network memory*) — <mark>Determina por quanto tempo as informações anteriores permanecem na rede.</mark> Uma rede com memória perfeita (*perfect memory*) acumula as conexões ao longo do tempo. Em uma rede com memória limitada (*limited memory*), os vértices e as arestas podem desaparecer.

- **Tempo de permanência** (*time to live*, TTL) — Duração atribuída a uma conexão. Por exemplo, ao construir uma rede de e-mails, pode-se definir que uma interação permanecerá representada por sete dias.

- **Janela temporal** (*time window*) — Intervalo de tempo utilizado para agrupar os dados. <mark>A escolha do tamanho da janela depende das características da rede e pode influenciar os resultados da análise.</mark>

### Tipos de janelas e duração das conexões

- **Janela fixa** (*fixed-size static time window*) — Os dados são agrupados em intervalos previamente definidos, como semanas ou meses.

- **Janela deslizante** (*fixed-size sliding time window*) — Cada interação permanece ativa durante um intervalo de duração fixa, contado a partir do momento em que ocorreu.

- **Janela dinâmica** (*dynamic-size time window*) — A duração da janela pode variar de acordo com o comportamento da rede, como em períodos de maior ou menor atividade.

- **Função de decaimento** (*decay function*) — Permite determinar a duração das conexões individualmente, considerando a atividade da rede ou dos próprios vértices.

## Como as comunidades evoluem

- **Comunidade dinâmica** (*dynamic community*) — É formada pelos vértices de um grupo e pelos períodos em que cada um participou dele. Um integrante pode entrar, sair e posteriormente retornar à mesma comunidade.

- **Eventos** (*community events*) — Além dos seis eventos apresentados por [Palla et al. (2007)](palla_2007_quantifying_social_group_evolution.md), os autores apresentam outras duas possibilidades. Uma comunidade pode permanecer sem alterações (*continue*) ou <mark>desaparecer temporariamente e retornar com os mesmos integrantes</mark> (*resurgence*) (Fig. 2).

- **Ciclo de vida** (*community life cycle*) — Representa o histórico das transformações de uma comunidade, incluindo seu nascimento, crescimento, fusões, divisões e desaparecimento (Fig. 3).

- **Identidade da comunidade** — <mark>Determinar se uma comunidade continua sendo a mesma após mudanças em seus integrantes depende dos critérios adotados.</mark> Os autores utilizam o paradoxo do navio de Teseu para ilustrar essa questão. Em uma fusão, por exemplo, é possível considerar que um dos grupos permaneceu ou que ambos deram origem a uma nova comunidade.

- **Correspondência entre períodos** (*matching*) — Permite relacionar comunidades identificadas em diferentes snapshots e acompanhar sua evolução ao longo do tempo.

## Instabilidade e suavização temporal

- **Instabilidade** (*instability*) — <mark>Um algoritmo pode identificar comunidades diferentes após uma pequena alteração na rede ou até mesmo quando executado novamente sobre a mesma rede, caso envolva aleatoriedade.</mark>

- **Exemplo do Louvain** — Em um experimento de Aynaud e Guillaume (2010), citado pelos autores, <mark>a remoção de um único vértice de uma rede com aproximadamente 9 mil vértices resultou em cerca de 2 mil mudanças de comunidade no Louvain. Mesmo assim, a NMI apresentou um valor próximo de 0,9</mark> (Seção 3.2).

- **Suavização temporal** (*temporal smoothing*) — Conjunto de estratégias que procuram reduzir a instabilidade dos resultados e tornar a evolução das comunidades mais coerente ao longo do tempo. Os autores apresentam quatro estratégias principais.

### Estratégias de suavização

- **Suavização por bootstrap** (*smoothing by bootstrap*) — Consiste em <mark>executar o mesmo algoritmo várias vezes sobre a mesma rede para identificar os integrantes que permanecem juntos nas diferentes execuções.</mark> Esses integrantes formam núcleos estáveis (*stable community cores*), que podem facilitar o acompanhamento das comunidades ao longo do tempo.

- **Suavização explícita** (*explicit smoothing*) — O algoritmo considera diretamente a semelhança entre as comunidades do período atual e do anterior. Geralmente, utiliza um parâmetro α para equilibrar a qualidade da divisão atual e sua semelhança com a divisão anterior.

- **Suavização implícita** (*implicit smoothing*) — A estabilidade é favorecida pelo próprio funcionamento do algoritmo. Uma possibilidade é <mark>utilizar as comunidades encontradas no período anterior como ponto de partida para o período atual.</mark> Outra é atualizar apenas os grupos afetados pelas mudanças na rede.

- **Suavização global** (*global smoothing*) — Considera todos os períodos simultaneamente para encontrar comunidades coerentes ao longo do tempo. Uma possibilidade é conectar os snapshots em uma única rede e realizar a detecção de comunidades sobre ela.

## Classificação dos métodos de detecção de comunidades

Os autores dividem os métodos em três classes principais, de acordo com a forma como consideram a evolução temporal da rede (Fig. 4).

### Instant Optimal

- **Funcionamento** — <mark>As comunidades são identificadas de forma independente em cada snapshot. Posteriormente, os grupos podem ser relacionados entre os diferentes períodos</mark> (Fig. 5).

- **Vantagem** — Permite utilizar praticamente qualquer algoritmo de detecção de comunidades desenvolvido para redes estáticas.

- **Limitação** — A instabilidade dos resultados pode dificultar a identificação das mudanças que realmente ocorreram na rede.

- **Exemplo** — O método utilizado por Palla et al. (2007) pertence a essa classe.

#### Estratégias de correspondência

- **Correspondência por semelhança** (*iterative similarity-based*) — Compara os integrantes das comunidades de períodos consecutivos utilizando uma medida de semelhança, como o <mark>índice de Jaccard.</mark>

- **Correspondência por vértices centrais** (*iterative core nodes-based*) — Identifica os vértices mais representativos de cada comunidade e acompanha sua permanência nos períodos seguintes.

- **Correspondência entre múltiplos períodos** (*multistep matching*) — Permite comparar comunidades de períodos não consecutivos. Pode ajudar a reconhecer grupos que desaparecem temporariamente e voltam a surgir, como em comportamentos sazonais.

### Temporal Trade-off

- **Funcionamento** — As comunidades são identificadas considerando a estrutura atual da rede e informações dos períodos anteriores (Fig. 6).

- **Vantagem** — Pode reduzir a instabilidade entre períodos e permitir o acompanhamento contínuo da rede.

- **Limitação** — A influência dos resultados anteriores pode fazer com que as comunidades se afastem gradualmente da estrutura que seria identificada considerando apenas a rede atual. Os autores chamam esse problema de efeito avalanche (*avalanche effect*).

- **Exemplo** — <mark>Inicializar o Louvain com as comunidades identificadas no snapshot anterior</mark> (Seção 4.2.1).

### Cross-Time

- **Funcionamento** — As comunidades são identificadas considerando todos os períodos da rede em um único processo (Fig. 7).

- **Vantagem** — Favorece a coerência das comunidades ao longo do tempo e <mark>apresenta potencial para identificar mudanças graduais e anomalias locais.</mark>

- **Limitação** — Exige o conhecimento de todo o histórico da rede, dificultando sua aplicação em tempo real. Além disso, muitos métodos dessa classe possuem restrições para representar fusões e divisões de comunidades.

## Como os resultados são avaliados

- **Avaliação externa** (*external evaluation*) — Avalia os resultados utilizando comunidades de referência ou uma função de qualidade, como a modularidade.

- **Avaliação interna** (*internal evaluation*) — Analisa as características dos grupos encontrados e aspectos do algoritmo, como tempo de execução, complexidade e capacidade de trabalhar com redes maiores.

- **Comunidades de referência** (*ground truth*) — Comunidades cuja composição é previamente conhecida ou definida como referência. Permitem avaliar o quanto os resultados de um algoritmo se aproximam dos grupos esperados.

- **NMI** (*Normalized Mutual Information*) — Mede a semelhança entre duas partições da rede, assumindo valores entre 0 e 1. Quanto mais próximo de 1, maior a semelhança entre as partições (Eq. 2).

- **Precisão** (*precision*) — Indica qual proporção dos integrantes encontrados pelo algoritmo pertence à comunidade de referência.

- **Revocação** (*recall*) — Indica qual proporção dos integrantes da comunidade de referência foi recuperada pelo algoritmo.

- **F1-community** — Combina precisão e revocação para avaliar a correspondência entre as comunidades identificadas e as comunidades de referência. Permite observar o desempenho do algoritmo em cada grupo individualmente (Fig. 8).

- **Modularidade** (*modularity*) — Avalia se existem mais conexões dentro das comunidades do que seria esperado em uma rede de referência. <mark>Utilizar apenas essa métrica para comparar algoritmos pode favorecer aqueles desenvolvidos para maximizá-la.</mark>

- **Limite de resolução** (*resolution limit*) — <mark>Ao maximizar a modularidade, comunidades pequenas podem ser incorporadas a grupos maiores, dificultando sua identificação.</mark>

- **Condutância** (*conductance*) — Mede o quanto uma comunidade está conectada ao restante da rede em relação ao volume de conexões dos grupos considerados. Valores menores geralmente indicam comunidades mais separadas do restante da rede.

- **Redes sintéticas** (*synthetic networks*) — Redes geradas artificialmente para testar algoritmos em condições controladas. Os modelos GN e LFR foram originalmente desenvolvidos para redes estáticas. Já o <mark>RDyn permite gerar redes dinâmicas com comunidades conhecidas que evoluem ao longo do tempo</mark> (Seção 5.1).

## Visualização das comunidades

- **Visualização dinâmica** (*dynamic visualization*) — Utiliza animações para representar as mudanças na rede ao longo do tempo.

- **Visualização estática** (*static visualization*) — Representa diferentes momentos da evolução da rede em uma única imagem, facilitando a comparação entre períodos.

- **Diagrama aluvial** (*alluvial diagram*) — Representa a evolução das comunidades por meio de faixas que mostram a movimentação dos integrantes entre os grupos. A largura das faixas representa a quantidade de vértices, facilitando a visualização de fusões e divisões (Fig. 11).

## O que os autores concluíram

- **Qualidade e coerência temporal** — <mark>As melhores partições encontradas em cada período individualmente podem formar uma sequência pouco coerente ao longo do tempo.</mark>

- **Escolha do método** — A classe Instant Optimal prioriza a identificação das comunidades em cada período. A Cross-Time prioriza a coerência ao longo do tempo. A Temporal Trade-off busca um equilíbrio entre essas duas características.

- **Representação da rede** — Quando os dados possuem poucas observações ao longo do tempo, os snapshots costumam ser adequados. Quando existem muitos registros temporais detalhados, métodos que trabalham diretamente com redes temporais são mais adequados.

- **Dificuldade de avaliação** — Até a publicação do artigo, ainda não havia um benchmark amplamente aceito para redes dinâmicas equivalente ao LFR das redes estáticas, nem uma comparação sistemática entre os diferentes métodos.

## Minha IC

### Apontamentos após a leitura

- **Minha abordagem** — Aplicar o Louvain e o Leiden separadamente em cada snapshot, como está no projeto, é o que os autores chamam de Instant Optimal. O principal problema dessa classe é a instabilidade dos resultados.

- **Instabilidade dos algoritmos** — <mark>Uma queda no ARI ou no AMI pode ser consequência da própria variação do algoritmo.</mark> Por isso, preciso executar cada método várias vezes no mesmo snapshot, com sementes diferentes, e ver quanto o resultado muda.

- **Métricas de comparação** — No exemplo do Louvain, a NMI ficou perto de 0,9 mesmo com cerca de 2 mil mudanças de comunidade. Ou seja, <mark>um valor elevado de similaridade pode esconder alterações relevantes.</mark>

- **Rastreamento das comunidades** — <mark>O ARI e o AMI permitem comparar as partições da rede nos vértices comuns entre snapshots, mas não identificam diretamente quais comunidades se fundiram ou se dividiram.</mark> Para isso, posso usar o índice de Jaccard, o que responde em parte a uma dúvida que tive na leitura de Palla et al. (2007).

### Dúvidas e pontos para estudar

- **Janelas temporais** — Como escolher o tamanho da janela para cada base? Comparar alguns tamanhos já é suficiente para justificar a escolha?

- **Instabilidade e anomalias** — <mark>Como determinar se uma mudança observada entre dois snapshots é maior que a variação provocada pelo próprio algoritmo?</mark>

- **Suavização temporal** — <mark>Até que ponto a suavização pode reduzir a instabilidade do algoritmo sem esconder mudanças estruturais relevantes para minha pesquisa?</mark>

- **Núcleos estáveis** — <mark>Os vértices que permanecem juntos em diferentes execuções do Louvain ou Leiden poderiam ser utilizados como sementes no modelo de partículas?</mark>

