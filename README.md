# Análise Eleitoral e Socioeconômica dos Municípios de São Paulo (TSE + IBGE)

Projeto de Ciência de Dados que cruza resultados eleitorais do **TSE (1º e 2º turno)** com indicadores demográficos e socioeconômicos do **IBGE (Censo 2022, IDHM e PIB Municipal)** para segmentar os **645 municípios do estado de São Paulo** via Machine Learning não supervisionado (**K-Means + PCA**).

![Mapa Socioeconômico e Eleitoral de SP](imagens/mapa_clusters_sp.png)

---

## Principais Descobertas

1. **Renda e IDHM sozinhos não explicam o voto em SP:** Os clusters **Metrópoles** e **Polos Regionais** possuem praticamente o mesmo IDHM médio (`0,76`) e PIB per capita próximo (`~R$ 74 mil`), mas divergem em quase **15 pontos percentuais** na votação do 1º turno — acompanhando diferenças em densidade demográfica, juventude e composição racial.
2. **Geografia reconstruída sem coordenadas:** Mesmo sem receber dados de latitude, longitude ou mesorregião, o K-Means identificou padrões territoriais claros — como o eixo metropolitano/rodoviário, o interior envelhecido do noroeste/oeste e o bloco de menor IDHM no Vale do Ribeira e Pontal do Paranapanema.
3. **Insight de Qualidade de Dados (Cidades Prisionais):** Na auditoria de outliers, `PCT_MULHERES` atingiu z-score de `-10,41` em municípios pequenos que abrigam grandes complexos penitenciários masculinos (ex.: Balbinos com 16,3% de mulheres), pois o Censo do IBGE contabiliza detentos como moradores residentes. O efeito foi tratado com **winsorização (clipping no percentil 5%)** antes da padronização, preservando a variável sem distorcer os clusters.

---

## Perfil dos 4 Clusters Identificados (K-Means, K=4)

O número de grupos foi validado via **Método do Cotovelo**, **Silhouette Score** (`0,1755` em 12 dimensões) e interpretabilidade dos perfis. A projeção em **PCA** preservou **58,8% da variância em 2D** (e **71,5% em 3D**).

| Cluster | Municípios | Perfil Socioeconômico (IBGE) | Comportamento no 1º Turno | Exemplos |
| :--- | :---: | :--- | :--- | :--- |
| **Metrópoles e Adensamentos** | 53 | Densidade extrema (`2.798 hab/km²`), população mais jovem e diversa (`49%` preta/parda), IDHM `0,76` | Disputa mais equilibrada (Flávio `45,1%` vs. Lula `39,1%`) | São Paulo, Guarulhos, Campinas, Osasco, Ribeirão Preto |
| **Polos Regionais (Alto IDHM)** | 191 | Cidades médias/grandes prósperas, mesmo IDHM (`0,76`) e PIB (`R$ 74,1k`), menos densas e mais brancas | Forte inclinação pró-Flávio (`59,7%` vs. `27,1%`) | São José dos Campos, Rio Preto, Jundiaí, Santos, Bauru |
| **Interior Pequeno Envelhecido** | 202 | Municípios pequenos (`8,3k hab.`), maior proporção de 55+ anos do estado (`35,4%`), IDHM `0,74` | Forte inclinação pró-Flávio (`59,4%` vs. `29,8%`) | Socorro, Pres. Venceslau, Casa Branca, Piracaia |
| **Pequenos Agro / Menor IDHM** | 199 | Menor IDHM (`0,71`), menor alfabetização (`93,4%`), maior `%` preta/parda (`47,2%`) | Segundo melhor desempenho de Lula (`37,2%` vs. `51,8%`) | Bertioga, Capão Bonito, Pontal, Guariba, Pitangueiras |

![Painel PCA 2D e Assinatura dos Clusters](imagens/pca_heatmap_clusters_sp.png)

---

## Pipeline e Metodologia

* **ETL e Integração (`01_etl_tratamento.ipynb`):**
  * Consolidação de votos por município/turno (TSE) e cruzamento com 100% de match (`645/645`) contra as bases do IBGE via normalização de chaves textuais e código `CD_IBGE`.
  * Engenharia de features: consolidação de faixas etárias em 3 blocos, agrupamento de candidatos menores do 1º turno e eliminação de colunas redundantes/espelhadas.
* **Clusterização e Visualização (`03_clusterizacao_kmeans.ipynb`):**
  * Transformação logarítmica (`np.log1p`) em variáveis assimétricas (`População`, `Densidade`, `PIB per capita`), winsorização de `PCT_MULHERES` e padronização (`StandardScaler`).
  * Treinamento com `KMeans(n_clusters=4)`, redução de dimensionalidade com `PCA` e geração de mapa coroplético municipal via API oficial de malhas do IBGE.

---

## Estrutura do Projeto

```text
├── dados/
│   └── processados/        # Bases consolidadas em formato Parquet
├── imagens/                # Gráficos e mapas exportados em alta resolução
├── notebooks/
│   ├── 01_etl_tratamento.ipynb
│   └── 03_clusterizacao_kmeans.ipynb
├── requirements.txt
└── README.md
