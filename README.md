# Análise Eleitoral e Socioeconômica dos Municípios de São Paulo (TSE + IBGE)

Projeto de Ciência de Dados que cruza resultados eleitorais do **TSE (1º e 2º turno)** com indicadores demográficos e socioeconômicos do **IBGE (Censo 2022, IDHM e PIB Municipal)** para segmentar os **645 municípios do estado de São Paulo** via análise exploratória e Machine Learning não supervisionado (**K-Means + PCA**).

![Mapa Socioeconômico e Eleitoral de SP](imagens/mapa_clusters_sp.png)

---

## Principais Descobertas

1. **Território vs. População:** Flávio Bolsonaro venceu em **88,8% dos municípios** (`573/645`) no 2º turno, mas o placar estadual fechou em **51,67% contra 44,29%** de Lula — reflexo direto do peso populacional da capital e da Região Metropolitana de São Paulo.
2. **Renda e IDHM sozinhos não explicam o voto:** Os clusters **Metrópoles** e **Polos Regionais** têm IDHM (`0,76`) e PIB per capita (`~R$ 74 mil`) praticamente idênticos, mas divergem em quase **15 pontos percentuais** no 1º turno. Na EDA, `% População Preta e Parda` teve a correlação de Spearman mais forte no 2º turno (`+0,59` Lula / `-0,57` Flávio), superando `IDHM` (`-0,30`) e `PIB per capita` (`-0,20`).
3. **Padrão não linear motiva o K-Means:** Na dispersão de `Densidade Demográfica vs. Lula (2º T)`, a correlação simples quase se anula (`r = -0,12`) por formar um padrão em **"U"** — desempenho alto nos extremos (cidades pequenas de menor IDHM e grandes metrópoles) e queda nos polos intermediários.
4. **Geografia reconstruída sem coordenadas:** Mesmo sem receber latitude, longitude ou mesorregião, o K-Means identificou blocos territoriais reais — o eixo metropolitano/rodoviário, o interior envelhecido no oeste/noroeste e os municípios de menor IDHM no Vale do Ribeira e Pontal do Paranapanema.
5. **Validação externa no 2º turno:** Treinado apenas com dados do 1º turno, o K-Means separou dinâmicas distintas de migração. Nas **Metrópoles**, o salto de Lula (`+8,97 p.p.` vs. `+2,66 p.p.` de Flávio) reverteu a liderança média do grupo; em **Pequenos Agro**, Flávio registrou seu menor avanço (`+1,44 p.p.`).
6. **Auditoria de Dados (Cidades Prisionais):** Na inspeção de outliers, `PCT_MULHERES` atingiu z-score de `-10,41` em municípios pequenos com grandes complexos penitenciários masculinos (ex.: Balbinos, `16,3%` de mulheres), pois o Censo contabiliza detentos como residentes. O efeito foi tratado com **winsorização no percentil 5% (`47,3%`)** antes da padronização.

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

## EDA e Migração de Votos (1º → 2º Turno)

* **Terceira via urbana:** Os votos em `Outros (1º T)` concentraram-se fortemente nos municípios maiores e mais escolarizados (`r = 0,71` com população e densidade; `r = 0,68` com alfabetização).
* **Avanço generalizado e assimétrico:** No 2º turno, Lula cresceu em **todos os 645 municípios** (média de `+6,54 p.p.`, mínimo `+2,27 p.p.`), enquanto Flávio avançou `+2,01 p.p.` na média (com recuo de até `-1,15 p.p.`). Cidades com maior votação em Augusto Cury (`r = 0,70` vs. `0,55`) e Renan (`r = 0,69` vs. `0,55`) tiveram correlação maior com o avanço de Lula; já em Ronaldo Caiado, a associação foi equilibrada (`0,50` vs. `0,52`).
* **Nota metodológica (falácia ecológica):** Por trabalhar com dados agregados por município e não com entrevistas individuais, o estudo mede associações territoriais — sem inferir motivações individuais de voto.

![Migração de Votos por Cluster](imagens/migracao_t1_t2_clusters.png)

---

## Pipeline e Metodologia

* **01. ETL e Integração (`01_etl_tratamento.ipynb`):** Consolidação de votos por município/turno (TSE) e cruzamento com 100% de match (`645/645`) contra as bases do IBGE via normalização de chaves e código `CD_IBGE`, além da engenharia de features (faixas etárias e agrupamento de terceiras vias).
* **02. Análise Exploratória (`02_eda_analise_exploratoria.ipynb`):** Comparação entre placar estadual e municipal, diagnóstico visual de assimetrias/outliers (justificando `log1p` e winsorização), matriz de correlação de Spearman, dispersões e estudo de migração entre turnos.
* **03. Clusterização e Geovisualização (`03_clusterizacao_kmeans.ipynb`):** Pré-processamento (`log1p`, winsorização e `StandardScaler`), modelagem `KMeans(n_clusters=4)`, projeção `PCA`, validação externa no 2º turno e mapa coroplético via API oficial de malhas do IBGE.

---

## Estrutura do Projeto

```text
├── dados/
│   └── processados/        # Bases consolidadas
├── imagens/                # Gráficos e mapas exportados em alta resolução
├── notebooks/
│   ├── 01_etl_tratamento.ipynb
│   ├── 02_eda_analise_exploratoria.ipynb
│   └── 03_clusterizacao_kmeans.ipynb
├── requirements.txt
└── README.md
