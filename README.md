# PySpark | Data Processing & Machine Learning

**Jornada do Dado #01**

## Sobre o projeto

Projeto de processamento, transformação e análise de dados utilizando Apache Spark com PySpark, aplicado a dados de vídeos do YouTube Trending.

O objetivo é desenvolver um fluxo de preparação de dados e aplicar técnicas de Machine Learning para estimar a quantidade de comentários dos vídeos.

## Estrutura do projeto

```text
pyspark-data-processing-machine-learning/
│
├── notebooks/
│   ├── 01_tratamento_dados.ipynb
│   └── 02_preparacao_machine_learning.ipynb
│
├── .gitignore
└── README.md
```

## Etapas do projeto

### 01 — Tratamento e Transformação de Dados

[**Acessar notebook — Tratamento de Dados**](https://github.com/Matheus-Barbosaa/pyspark-data-processing-machine-learning/blob/main/notebooks/01_tratamento_dados.ipynb)

- Leitura e exploração dos arquivos CSV.
- Verificação e tratamento de valores nulos.
- Remoção de registros duplicados.
- Conversão e padronização de tipos de dados.
- Criação de novas colunas.
- Junção de DataFrames.
- Armazenamento dos dados tratados em formato Parquet.

### 02 — Preparação de Dados e Machine Learning

[**Acessar notebook — Preparação e Machine Learning**](https://github.com/Matheus-Barbosaa/pyspark-data-processing-machine-learning/blob/main/notebooks/02_preparacao_machine_learning.ipynb)

- Leitura dos dados tratados em formato Parquet.
- Extração do mês a partir da data de publicação.
- Divisão dos dados em conjuntos de treinamento e teste.
- Transformação de variáveis categóricas com StringIndexer.
- Construção de vetores de características com VectorAssembler.
- Padronização das características com StandardScaler.
- Redução de dimensionalidade com PCA.
- Treinamento de modelos de Regressão Linear.
- Avaliação dos modelos utilizando RMSE e R².

## Resultados dos modelos

O objetivo dos modelos foi estimar a quantidade de comentários (`Comments`) dos vídeos, utilizando as características selecionadas durante a etapa de preparação dos dados.

Foram desenvolvidas duas abordagens:

**Modelo 1 — Regressão Linear com características padronizadas**

Utilizou as características processadas pelo StandardScaler.

| Métrica | Resultado |
|---|---:|
| RMSE | 9.133,67 |
| R² | 0,8443 |

**Modelo 2 — Regressão Linear com PCA**

Utilizou a redução de dimensionalidade por PCA, com uma componente principal.

| Métrica | Resultado |
|---|---:|
| RMSE | 13.286,95 |
| R² | 0,6706 |

A comparação demonstrou que o primeiro modelo apresentou melhor desempenho preditivo, com menor erro (RMSE) e maior capacidade explicativa (R²) em relação ao modelo que utilizou PCA.

## Fontes dos dados

Para desenvolver este projeto, foram utilizados conjuntos de dados públicos disponíveis no Kaggle, com informações sobre vídeos do YouTube e seus comentários.

Os arquivos utilizados foram:

- [YouTube Statistics — Advay Patil](https://www.kaggle.com/datasets/advaypatil/youtube-statistics): `videos-stats.csv` e `comments.csv`.
- [Trending YouTube Video Statistics — datasnaek](https://www.kaggle.com/datasets/datasnaek/youtube-new): `USvideos.csv`.

Os dados podem ser consultados e obtidos diretamente nas páginas do Kaggle, onde também estão disponíveis as informações sobre suas respectivas licenças.

## Como reproduzir o projeto

O projeto foi desenvolvido no **Google Colab**, ambiente utilizado para executar os notebooks Python com PySpark.

O Google Colab foi utilizado como ambiente de desenvolvimento por facilitar a configuração e a execução do Apache Spark, além de permitir a integração com o Google Drive e o acesso a recursos computacionais em nuvem.

Para reproduzir o projeto em outro ambiente, siga as etapas:

1. **Obtenha os dados:** acesse os conjuntos de dados disponibilizados na seção Fontes dos dados e baixe os arquivos CSV necessários.
2. **Configure o Google Drive:** crie a estrutura de diretórios `spark/data/` no seu Google Drive e disponibilize os arquivos CSV nessa pasta.
3. **Abra os notebooks no Google Colab:** acesse o [Google Colab](https://colab.research.google.com/) e importe os arquivos `.ipynb` deste repositório.
4. **Configure os caminhos:** ajuste a variável `data_path` nos notebooks para apontar para o diretório de dados do seu Google Drive.
5. **Execute os notebooks na sequência:**
   - `01_tratamento_dados.ipynb`: realiza o tratamento e a transformação dos dados, gerando os arquivos Parquet.
   - `02_preparacao_machine_learning.ipynb`: utiliza os dados tratados para preparar as características, treinar os modelos de Regressão Linear e avaliar seus resultados.

**Importante:** os notebooks possuem códigos e saídas das execuções realizadas, permitindo consultar o desenvolvimento do projeto diretamente pelo GitHub, sem necessidade de executá-los novamente.

Para reproduzir o processamento, é necessário obter os arquivos de origem, abrir os notebooks no Google Colab e configurar os caminhos de acesso conforme a organização do Google Drive utilizado.

## Tecnologias utilizadas

- Python
- Apache Spark
- PySpark
- PySpark MLlib
- Google Colab
- Parquet
- Git e GitHub

## Considerações finais

O projeto demonstra a aplicação prática de técnicas de processamento, transformação e análise de dados com PySpark, abrangendo desde a ingestão e preparação dos dados até a aplicação de técnicas de Machine Learning para o desenvolvimento e avaliação de modelos preditivos.

Esta jornada representa uma etapa de aprendizado e desenvolvimento de habilidades em Engenharia de Dados, Análise de Dados e Machine Learning, utilizando Apache Spark.
