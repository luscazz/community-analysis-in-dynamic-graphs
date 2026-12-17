# Fichamento de Palla, Barabási e Vicsek (2007)

PALLA, G.; BARABÁSI, A.-L.; VICSEK, T. Quantifying social group evolution. *Nature*, v. 446, p. 664–667, 2007.

Lido em 13/12/2026. [Página do artigo](https://doi.org/10.1038/nature05670)

## O que os autores estudaram

- **Objetivo** — Entender como as comunidades evoluem ao longo do tempo e como a troca de integrantes se relaciona com a duração de um grupo.

- **Bases de dados** (*datasets*) — Foram estudadas duas redes sociais, uma de coautoria científica e outra de ligações telefônicas. Os vértices representam pessoas e as arestas representam as interações entre elas. A primeira foi analisada mensalmente e a segunda em períodos de duas semanas.

- **Diferenças entre as redes** — A rede de coautoria apresenta grupos mais densos e com maior sobreposição, pois um artigo conecta todos os seus coautores entre si. Já uma ligação telefônica conecta duas pessoas por vez (Figs. 1a–b).

## Como identificaram e acompanharam os grupos

- **Clique** — Conjunto de vértices em que todos estão diretamente conectados entre si.

- **CPM** (*Clique Percolation Method*) — O método de percolação de cliques une cliques de mesmo tamanho que compartilham todos os integrantes menos um. Por exemplo, considerando cliques de três pessoas, os trios Ana–Bia–Caio e Ana–Bia–Davi formam uma comunidade porque compartilham Ana e Bia. Nesse caso, Caio e Davi podem pertencer à mesma comunidade mesmo sem uma conexão direta entre eles.

- **Parâmetros do CPM** — A identificação das comunidades depende do tamanho das cliques consideradas (k) e, em redes ponderadas, do peso mínimo das arestas.

- **Comunidades sobrepostas** (*overlapping communities*) — Um mesmo vértice pode pertencer a mais de uma comunidade simultaneamente. Por exemplo, um pesquisador pode participar de dois grupos de pesquisa diferentes. Nas Figuras 1a–b, os vértices vermelhos pertencem a mais de uma comunidade, enquanto os pretos não pertencem a nenhuma.

- **Comunidades não sobrepostas** (*non-overlapping communities*) — Cada vértice pertence a apenas uma comunidade por vez. É o caso dos algoritmos Louvain e Leiden em suas versões tradicionais. Mesmo que um vértice tenha conexões fortes com dois grupos, ele será atribuído a apenas um deles.

- **Correspondência entre períodos** (*matching*) — Os autores reuniram as arestas de dois períodos consecutivos e identificaram novamente as comunidades nessa rede unida. Cada comunidade dos períodos originais fica contida em uma comunidade da rede unida. Quando havia várias correspondências possíveis, deram preferência aos grupos com maior proporção de integrantes em comum (Fig. 1f).

- **Evolução das comunidades** (*community evolution*) — Uma comunidade pode nascer (*birth*), crescer (*growth*), diminuir (*contraction*), se fundir com outra (*merging*), se dividir (*splitting*) ou desaparecer (*death*) (Fig. 1e).

## Como mediram as mudanças

- **Autocorrelação** (*auto-correlation*) — Mede a semelhança entre a composição de uma mesma comunidade em dois momentos diferentes (Eq. 1).

- **Índice de Jaccard** (*Jaccard index*) — A fórmula da Equação 1 corresponde a esse índice. Divide-se o número de integrantes em comum pelo total de integrantes distintos nos dois períodos. Se um grupo passa de {Ana, Bia, Caio} para {Ana, Bia, Davi}, o resultado é 2/4 = 0,5. Quanto mais próximo de 1, maior a semelhança entre os grupos.

- **Estacionariedade** (*stationarity*) — É a média dessas semelhanças entre períodos consecutivos durante a existência da comunidade. Quanto maior a estacionariedade, mais estável é a composição do grupo (Eq. 2).

- **Idade** (*age*) — Tempo transcorrido desde o nascimento da comunidade até o momento analisado.

- **Tempo de vida** (*lifetime* ou *life-span*) — Quantidade de períodos entre o nascimento e o desaparecimento de uma comunidade.

## O que encontraram

- **Tamanho e idade** — As comunidades maiores eram, em média, mais antigas (Fig. 2a).

- **Velocidade de mudança** — Nas duas redes estudadas, os grupos maiores apresentaram uma renovação de integrantes mais rápida que os menores (Fig. 2b).

- **Tamanho e duração** — Os grupos pequenos duraram mais, em média, quando mantiveram os mesmos integrantes. Nos grupos grandes, a maior duração esteve associada à renovação dos membros (Figs. 2c–d e 3).

- **Relações externas** (*outside commitments*) — Quanto maior a proporção do peso das conexões de uma pessoa com indivíduos de fora da sua comunidade, maior a probabilidade de ela deixar o grupo no período seguinte. Uma relação semelhante foi observada entre as conexões externas de uma comunidade e sua probabilidade de dissolução (Fig. 4).

- **Colaboração externa** — Na rede de coautoria, as comunidades com níveis intermediários de colaboração externa apresentaram maior duração média. Isso indica que manter relações com outros grupos também pode estar associado à continuidade de uma comunidade (Fig. 4b).

- **Continuidade de uma comunidade** — Um grupo pode continuar existindo mesmo que todos os seus integrantes originais sejam substituídos ao longo do tempo. Os autores utilizam como exemplo escolas e empresas.

## Minha IC

### Apontamentos após a leitura

- **Evolução natural das comunidades** — A entrada e a saída de integrantes fazem parte da evolução natural das comunidades. Dessa forma, uma alteração na composição de um grupo não é suficiente, por si só, para caracterizar uma anomalia.

- **Tamanho das comunidades** — Nas duas redes estudadas, as comunidades maiores apresentaram uma renovação de integrantes mais rápida que as menores. Portanto, o tamanho dos grupos deve ser considerado na interpretação das mudanças observadas.

- **Rastreamento das comunidades** — A identificação das comunidades em cada snapshot não é suficiente para compreender sua evolução. É necessário estabelecer correspondências entre os grupos de diferentes períodos para acompanhar suas transformações individualmente.

- **Entrada e saída de vértices** — A saída de um vértice de uma comunidade não implica necessariamente sua saída da rede, uma vez que ele pode passar a integrar outro grupo. Essa distinção deve ser considerada na comparação entre snapshots.

- **Composição e conexões** — Uma comunidade pode manter os mesmos integrantes e apresentar mudanças significativas nas conexões entre eles. Nesse caso, o índice de Jaccard aplicado aos integrantes permaneceria igual a 1, evidenciando uma limitação da análise baseada apenas na composição dos grupos.

- **Conexões externas** — Os autores observaram que uma maior proporção do peso das conexões externas esteve associada a uma maior probabilidade de dissolução da comunidade no período seguinte. Essa característica pode ser útil como indicador complementar de mudanças estruturais.

- **Comunidades sobrepostas** — Um vértice pode pertencer a diferentes comunidades simultaneamente. Considerar essa possibilidade pode ajudar a compreender como ele se relaciona com diferentes grupos e como essas relações mudam ao longo do tempo.

### Dúvidas e pontos para estudar

- **Janelas temporais** — Uma mudança identificada em uma janela semanal poderia passar despercebida em uma janela mensal? Como determinar uma divisão temporal adequada às características de cada base?

- **Louvain e Leiden** — Como estabelecer a correspondência entre as comunidades identificadas por esses algoritmos em snapshots consecutivos?

- **Métricas de comparação** — A utilização de ARI e AMI para comparar as partições da rede pode ocultar mudanças em comunidades menores? A autocorrelação e a estacionariedade poderiam complementar essa análise?

- **Diferenças entre as bases** — Os padrões de evolução encontrados pelos autores também serão observados nas bases de diferentes domínios previstas na IC?

- **Detecção de anomalias** — Como distinguir uma reorganização natural das comunidades de uma mudança estrutural potencialmente anômala?

- **CPM × PCC** — O CPM permite identificar comunidades sobrepostas, enquanto determinadas abordagens baseadas em competição e cooperação entre partículas também fornecem graus de pertencimento (*membership degrees*). A análise desses valores ao longo do tempo poderia evidenciar mudanças graduais antes que fossem identificadas pelo Louvain ou Leiden? Seria interessante considerar o CPM como um método adicional de comparação?

- **Leitura complementar** — Pretendo ler o trabalho de [Breve e Zhao (2013)](https://www.fabriciobreve.com/artigos/SoftComputing2011-Overlap.pdf), citado no meu projeto, para compreender melhor o funcionamento do PCC, sua relação com as comunidades sobrepostas e suas possíveis aplicações na minha pesquisa.
