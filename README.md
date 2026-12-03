# Análise Eleitoral: TSE + IBGE

> 🚧 **Status:** Em desenvolvimento (estruturação da base unificada e métricas iniciais).

Projeto em Python para consolidação e análise de resultados eleitorais do **TSE** cruzados com informações municipais do **IBGE**.

## Decisões de Arquitetura dos Dados

Para manter o código limpo, evitar repetição e facilitar análises comparativas, a base foi estruturada seguindo dois princípios:

1. **Base única (TSE + IBGE):** Os arquivos CSV de votação e de dados municipais são unificados logo no início do fluxo usando o código do município como chave.
2. **Turnos consolidados:** Os registros de 1º e 2º turno permanecem no mesmo DataFrame, utilizando a coluna `NR_TURNO` como filtro dinâmico conforme a necessidade de cada análise.

## O que já está implementado

- [x] Leitura e unificação das bases CSV do TSE e do IBGE
- [x] Padronização das chaves municipais (`SG_UF`, `CD_MUNICIPIO`, `NM_MUNICIPIO`)
- [x] Agregação de votos por turno, município e candidato (`groupby` + `agg`)
- [x] Cálculo do total de votos por município/turno (`transform`) e percentual por candidato
- [x] Cruzamento com indicadores socioeconômicos do IBGE
- [ ] Visualizações e análises exploratórias

## Tecnologias

* **Python 3**
* **Pandas**
* **Jupyter Notebook / Google Colab**

## Como está estruturado o cálculo principal

```python
# Exemplo de filtro por turno e leitura do resumo municipal
turno_escolhido = 1
df_analise = df_resumo[df_resumo['NR_TURNO'] == turno_escolhido]
```

## Fonte dos Dados

* **TSE:** Repositório de Dados Eleitorais
* **IBGE:** Malha e indicadores municipais
