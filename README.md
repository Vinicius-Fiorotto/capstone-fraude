# Detecção de Fraude em Compras Online

Análise exploratória de 150 mil compras online para entender o que diferencia uma compra fraudulenta de uma legítima.

## Contexto

Fraudes em compras online geram prejuízo direto para as lojas, com estornos e produtos perdidos. A loja já usa um modelo que dá um score de fraude para cada compra, mas ele ainda confunde muitas compras legítimas com fraudes.

Este projeto investiga os dados das compras para responder: **o que muda entre compras legítimas e fraudes?**

## Dados

- Arquivos disponibilizados pela pós graduação em Ciência de Dados
- 150.000 compras, depois da remoção de 250 linhas duplicadas
- 5% das compras são fraude (base desbalanceada)

Depois da limpeza, os dados foram separados em duas bases, ligadas pela coluna `id_compra`:

| Base | Conteúdo |
|---|---|
| `dados_compra.csv` | data, hora, dia da semana, valor, país, produto, documentos entregues e a marcação de fraude |
| `fraude_scores.csv` | os 10 scores de fraude, o score do modelo atual e a marcação de fraude |

## Estrutura do projeto

```text
├── 1.data/
│   ├── 1.raw/                  # dados originais
│   └── 2.processed/            # dados unificados, limpos e separados
├── 2.notebooks/
│   ├── 01_carregamento.ipynb
│   ├── 02_limpeza-dados.ipynb
│   ├── 03_analise-univariada.ipynb
│   ├── 04_analise-bivariada.ipynb
│   ├── 05_imagens-analises.ipynb
├── 3.images/
├── pyproject.toml
└── uv.lock
```

## Etapas

### 1. Carregamento

Cada fonte vem em um formato diferente, então cada uma usa uma função de leitura específica:

| Arquivo | Formato | Função | Observações | Dimensão |
|---|---|---|---|---|
compras_marco.xlsx | Excel | pd.read_excel() | leitura padrão | 76.961 linhas × 18 colunas
compras_abril.csv | CSV | pd.read_csv() | sep=";" e decimal="," (padrão brasileiro) | 73.289 linhas × 18 colunas
documentos.json | JSON | pd.read_json() | informa a entrega de documentos por compra | 150.000 linhas × 4 colunas


#### Padronização dos nomes das colunas

Na base de documentos, as colunas foram renomeadas com .rename() para seguir o padrão snake_case usado nas bases de compras. Isso permitiu usar id_compra como chave de junção.

#### Unificação e Exportação

A unificação foi feita em duas etapas, de forma análoga a operações de SQL:

1. Empilhamento (pd.concat): as bases de março e abril foram concatenadas verticalmente (equivalente a UNION ALL), com ignore_index=True para gerar um novo índice contínuo.
2. Junção (pd.merge): o resultado foi unido à base de documentos com how="left" e on="id_compra" (equivalente a LEFT JOIN). Assim, todas as compras são mantidas, mesmo as que não têm registro de documentos.

A base unificada é salva em ../1.data/2.processed/dados_marco_abril.csv com to_csv(), para ser usada nas próximas etapas do projeto.

### 2. Limpeza e preparação

O CSV gerado na etapa anterior é lido com pd.read_csv() e inspecionado com .head() e .info(). Nesse momento, data_compra aparece como texto (str), e há valores nulos em score_2, score_3, score_4, score_6, score_9, score_10, pais e entrega_doc_2.

| Problema | Decisão |
|---|---|
| 250 linhas duplicadas (exportadas duas vezes) | removidas |
| Data lida como texto | convertida para data |
| País ausente em 194 compras | preenchido com "Desconhecido" |
| Scores com até 8,66% de ausentes | preenchidos com a mediana de cada score |
| Documento 2 ausente em 72,57% das compras | preenchidos como não entregue |
| Documentos em formatos diferentes (`1`/`0` e `Y`/`N`) | padronizados para `1`/`0` |

A coluna pais tem 52 valores distintos, mas a maioria tem pouquíssimos registros. Países com muitos dados (BR e AR, com mais de 10 mil registros cada) foram mantidos, e os demais foram agrupados em "Outros", por meio da função agrupar_paises() aplicada com .apply(). O resultado foi guardado na nova coluna pais_agrupado, e a coluna pais original foi preservada.

A base limpa foi dividida em duas, por tema. id_compra e fraude estão nas duas, para permitir juntar ou cruzar as bases quando necessário.

1. dados_compras: informações da compra.

2. fraudes_scores: scores de cada compra.

Ambas são exportadas com to_csv(..., index=False), sem a coluna de índice.

### 3. Análise univariada

- Praticada seleção e filtragem (`loc`, `iloc`, filtros com `&`, `|`, `~`).
- Usado `.describe()` e gráficos por tipo de variável: histograma e boxplot (numéricas) e barras (categóricas).
- Em `valor_compra`, usado histograma com zoom e em escala log, por causa da assimetria.
- **Resultados:**
  - 5% das compras são fraude (base desbalanceada).
  - `valor_compra` tem mediana de R$ 20,61 e máximo de R$ 3.696,35.
  - Há outliers em `score_3`, `score_5` e `score_6`.
  - Cerca de 74% das compras são do Brasil.

### 4. Análise bivariada

- Cruzada as variáveis com `fraude` usando `groupby`, `pivot`, `melt` e mapas de calor.
- **Resultados:**
  - **Valor:** a média das fraudes é maior (R$ 72,97 contra R$ 41,97), mas a mediana é próxima, o que indica poucos casos de valor muito alto.
  - **Horário:** a madrugada (0h–5h) concentra as maiores taxas de fraude, com picos acima de 20%, contra uma média geral de 5%.
  - **Documentos:** as fraudes entregam menos o documento 1 (68% contra 91%) e o documento 3 (32% contra 57%).
  - **Scores:** nenhum tem correlação forte com `fraude` (o maior é `score_fraude_modelo`, com 0,17). `score_4` e `score_10` são correlacionados entre si (0,59).

## Principais descobertas

**1. Quem não entrega nenhum documento frauda muito mais:** 16% de fraude, contra 4% de quem entrega.

![Taxa de fraude por entrega de documento](https://github.com/Vinicius-Fiorotto/capstone-fraude/blob/main/3.images/entrega_documentos.png)

**2. O Brasil tem a maior taxa de fraude:** 5,5%, contra 3,7% da Argentina e 2,5% dos outros países.

![Taxa de fraude por país](https://github.com/Vinicius-Fiorotto/capstone-fraude/blob/main/3.images/fraude_por_pais.png)

**3. A madrugada concentra as fraudes:** em vários dias, a taxa passa de 15% nesse horário.

![Taxa de fraude por dia e hora](https://github.com/Vinicius-Fiorotto/capstone-fraude/blob/main/3.images/fraude_por_pais.png)

**4. As fraudes custam um pouco mais**, com mediana de R$ 26 contra R$ 20, mas com bastante sobreposição.

![Valor da compra por classe](https://github.com/Vinicius-Fiorotto/capstone-fraude/blob/main/3.images/valor_por_classe.png)

**5. Nenhum score sozinho explica a fraude:** a maior correlação, a do score do modelo atual, é de apenas 0,17. A fraude aparece na combinação de vários sinais.

## Como executar

Pré-requisito: ter o [uv](https://docs.astral.sh/uv/) instalado.

```bash
git clone [link do repositório]
cd [nome da pasta]
uv sync
```

O `uv sync` instala todas as bibliotecas nas versões usadas no projeto. Depois, abra os notebooks da pasta `notebooks/` na ordem, do `01` ao `05`.

## Próximos passos

- [ ] Treinar um modelo de classificação usando as variáveis mais promissoras
- [ ] Comparar o novo modelo com o score do modelo atual

## Tecnologias

Python, Pandas, NumPy, Matplotlib, Seaborn e uv.

## Autor

Vinicius Teixeira Fiorotto · [Linkedin](https://github.com/Vinicius-Fiorotto) · [GitHub](linkedin.com/in/vinicius-fiorotto-484597203/)
