# Fontes dos dados

Aqui anoto de onde vieram as bases da minha IC e o que preciso saber antes de usar cada uma. Baixei todas das páginas oficiais em 15/12/2026. Elas estão na pasta `originais/`, cada uma em sua subpasta, sem nenhuma alteração nos nomes ou no conteúdo.

## Reddit

O Reddit é formado por comunidades, chamadas de subreddits. Esta base registra os posts de uma comunidade que trazem um link para outra. Ela foi publicada pela Universidade Stanford, na página [Reddit Hyperlink Network](https://snap.stanford.edu/data/soc-RedditHyperlinks.html), em dois arquivos:

- [`soc-redditHyperlinks-body.tsv`](https://snap.stanford.edu/data/soc-redditHyperlinks-body.tsv) — links que estavam no corpo dos posts.
- [`soc-redditHyperlinks-title.tsv`](https://snap.stanford.edu/data/soc-redditHyperlinks-title.tsv) — links que estavam no título dos posts.

**O que preciso saber**

- Cada linha é um link e mostra a comunidade de origem, a de destino e a data.
- Os dois arquivos se completam. Para ter a rede inteira, preciso juntar os dois.

## Enron

A Enron foi uma empresa americana que faliu depois de um grande caso de fraude. Esta base reúne e-mails reais dos seus funcionários, que se tornaram públicos durante a investigação. Baixei a versão oficial da Carnegie Mellon University, na página [Enron Email Dataset](https://www.cs.cmu.edu/~enron/). É um arquivo só:

- [`enron_mail_20150507.tar.gz`](https://www.cs.cmu.edu/~enron/enron_mail_20150507.tar.gz) — todos os e-mails, separados por funcionário e compactados.

**O que preciso saber**

- Deixei o arquivo compactado de propósito, porque o Windows muda o nome das mensagens na hora de extrair. O Python consegue ler os e-mails sem extrair nada.
- A base não traz os anexos, e algumas mensagens foram retiradas a pedido de funcionários.
- Em abril de 2026, a página passou a avisar sobre uma falha que permitia se passar por outra pessoa nos e-mails da empresa. Preciso levar isso em conta ao montar a rede de quem escreve para quem.

## Elliptic

Esta base é uma rede de transações em Bitcoin. Cada transação é um vértice, e as arestas mostram o dinheiro passando de uma transação para outra. Ela foi publicada pela empresa Elliptic, na página [Elliptic Data Set](https://www.kaggle.com/datasets/ellipticco/elliptic-data-set), do Kaggle. O site entrega um arquivo zip, e guardei os três arquivos que estavam dentro dele:

- `elliptic_txs_features.csv` — características de cada transação.
- `elliptic_txs_edgelist.csv` — ligações entre as transações, ou seja, as arestas da rede.
- `elliptic_txs_classes.csv` — classificação de cada transação: `1` é ilícita, `2` é lícita e `unknown` é desconhecida.

**O que preciso saber**

- O arquivo de características não tem cabeçalho. A primeira coluna é o código da transação, e a segunda é o período em que ela aconteceu.
- Cada transação aparece em um único período e só se liga a outras do mesmo período.
- A maior parte das transações está classificada como desconhecida.
- Em dezembro de 2026, a Elliptic avisou que parte das características foi calculada com informações que só surgiram depois da transação. Antes de usar essas colunas, preciso ler o aviso na página.

## Bot-IoT

Esta base traz o tráfego de uma rede montada em laboratório, com dispositivos de Internet das Coisas simulados e vários tipos de ataque. Ela foi criada pela UNSW, universidade da Austrália, e está na página [The Bot-IoT Dataset](https://research.unsw.edu.au/projects/bot-iot-dataset).

A base completa é muito grande, então baixei somente a amostra oficial de 5%. Ela fica na [pasta compartilhada pelos autores](https://unsw-my.sharepoint.com/:f:/g/personal/z5131399_ad_unsw_edu_au/EjlBDf2KODxPgXmqbO3MxxsBBVARCKZxGUG47OiFHb_AnQ), em `Dataset/5%/All features`, e vem dividida em quatro arquivos, de `UNSW_2018_IoT_Botnet_Full5pc_1.csv` até `UNSW_2018_IoT_Botnet_Full5pc_4.csv`.

**O que preciso saber**

- Cada linha é uma conexão entre dois endereços da rede. Ela mostra quando a conexão começou e terminou, se era um ataque e de que tipo.
- Preciso usar os quatro arquivos juntos. Quase tudo na amostra é ataque, e o pouco tráfego normal está só no quarto arquivo.
- Os autores também oferecem uma versão com menos colunas, mas ela não traz a data e a hora das conexões. Por isso, não baixei.
- A explicação de cada coluna está na mesma pasta compartilhada, em `Dataset/Features Explanation`.

## Artigos para citar

Nos textos da IC, preciso citar o artigo que apresenta cada base. Todos já estão nas referências da minha proposta:

- Reddit — Kumar et al. (2018).
- Enron — Klimt e Yang (2004).
- Elliptic — Weber et al. (2019).
- Bot-IoT — Koroniotis et al. (2019).
