# 🕵️ FBI Lab — Análise Investigativa com Python

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-green?logo=pandas)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24+-purple?logo=numpy)](https://numpy.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-orange?logo=scikit-learn)](https://scikit-learn.org/)
[![Databricks](https://img.shields.io/badge/Databricks-Notebooks-FF3621?logo=databricks)](https://databricks.com/)

> **Projeto educacional** que aplica algumas funções de numpy e pandas em um contexto investigativo fictício do FBI, usando dados de fugitivos, eventos de captura e rede de contatos.

---

## 📑 Sumário

- [Sobre o Projeto](#-sobre-o-projeto)
- [Contexto Pedagógico](#-contexto-pedagógico)
- [Estrutura do Repositório](#-estrutura-do-repositório)
- [Datasets](#-datasets)
- [Fases da análise](#-Fases-da-análise)
- [Aprendizado de Máquina](#-aprendizado-de-máquina)
- [Funções NumPy e Pandas Utilizadas](#-funções-numpy-e-pandas-utilizadas)
- [Como Executar](#-como-executar)
- [Resultados Esperados](#-resultados-esperados)
- [Licença](#-licença)

---

## 🎯 Sobre o Projeto

O **FBI Lab** é um projeto integrador que demonstra, na prática, como podemos usar o notebook databricks para aplicar as bibliotecas de python para resolver problemas reais de análise de dados e inteligência investigativa.

### 🧩 O Cenário

Imagine que você é um **analista de dados do FBI** responsável por investigar uma rede de fugitivos. Você recebeu 3 arquivos com informações sobre:

| Arquivo | Conteúdo |
|---------|----------|
| `fugitivos.csv` | 61 perfis de fugitivos (idade, recompensa, status, ficha criminal) |
| `fugas_e_prisoes_1000.csv` | 1000 eventos (fugas, prisões, avistamentos, falsos alarmes) |
| `rede_contatos.csv` | 61 contatos associados aos fugitivos (relação, confiabilidade) |

### 🚀 O que o projeto faz

1. **Carrega e limpa** os dados brutos com Pandas
2. **Cria features** (engenharia de atributos) com NumPy
3. **Agrega** informações por fugitivo (`groupby`)
4. **Aplica ML supervisionado** para prever se um fugitivo está foragido
5. **Aplica ML não supervisionado** para descobrir padrões ocultos e anomalias
6. **Visualiza** os resultados com gráficos

---

## Contexto Pedagógico

Este projeto foi desenvolvido com finalidade de usar as bibliotecas numpy, pandas e Machine Learning ao mesmo tempo visualizar diagramas de classe e de banco de dados. Com auxílio do python poderemos dividir em duas fases:

| Fase | Tema | Aplicação no FBI Lab |
|--------|------|----------------------|
| **Fase 1** | Análise de Dados | NumPy, Pandas, feature engineering |
| **Fase 2** | Python Avançado | Scikit-learn, KMeans, Isolation Forest, PCA |

---

## Estrutura do Repositório


```

fbi_lab/
│
├── 📂 UML/
│   └── UML- DIAGRAMA DE CLASSE (DETALHADO).png
│   └── UML- DIAGRAMA DE CLASSE (RESUMIDO).png
│
├── 📂 dados/
│   └── fugas_e_prisoes_1000.csv   # 1000 eventos (formato CSV)
│   └── fugas_e_prisoes_1000.txt   # 1000 eventos (formato TXT com |)
│   └── fugitivos.csv              # 61 perfis de fugitivos
│   └── rede_contatos.csv          # 61 contatos da rede
│
├── 📂 entidades e relacionamento/
│   └── DER-Conceitual (chen).png          
│   └── DER-Físico-fbi-labs.ipynb         
│   └── DER-Lógico.png       
│
├── 📂 funções (pandas e numpy)/
│   └── Funções (Numpy e Pandas).md    
│
├── 📂 mapa visual de arquivos/
│   └── conexoes_fugas_e_prisoes_1000.png          
│   └── conexoes_fugitivos.png         
│   └── conexoes_rede_contatos.png       
│   └── relacionamento_tres_arquivos.png          
│
├── 📂 notebooks/
│   ├── APRENDIZADO NÃO SUPERVISIONADO (com numpy e pandas).ipynb     # Notebook 2: Clustering (KMeans, PCA, IsolationForest)
│   └── APRENDIZADO SUPERVISIONADO (com numpy e pandas).ipynb         # Notebook 1: Classificação (KNN, RF, SVM, MLP)
│
├── 📄 README.md                   # Este arquivo

```   

---

## 🗄️ Datasets

### `fugitivos.csv` — Perfil dos Fugitivos

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `fugitivo_id` | str | Identificador único (ex: `FBI-001`, `FBI-999`) |
| `nome_completo` | str | Nome e codinome |
| `idade` | int | Idade em anos |
| `estado_origem` | str | Sigla do estado (WA, NY, FL...) |
| `ficha_limpa` | bool | `True` = sem antecedentes |
| `passado_criminal` | str | Descrição textual do histórico |
| `recompensa_usd` | float | Valor da recompensa em USD |
| `status` | str | `Foragido` ou `Capturado` ← **rótulo (y)** |

### `fugas_e_prisoes_1000.csv` — Eventos

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `evento_id` | str | ID único (ex: `EV-0001`) |
| `fugitivo_id` | str | FK → `fugitivos.csv` |
| `tipo_evento` | str | Fuga, Prisão inicial, Recaptura, Avistamento, Falso alarme, Transferência abortada |
| `data_hora` | datetime | Timestamp ISO 8601 |
| `cidade` / `estado` | str | Localização |
| `field_office` | str | Escritório do FBI responsável |
| `modal_deslocamento` | str | Meio de fuga (Balsa, Voo fretado, Trem noturno...) |
| `confianca_registro` | float | Score 0.0–1.0 |
| `observacoes` | str | Texto livre |

### `rede_contatos.csv` — Rede de Relacionamentos

| Coluna | Tipo | Descrição |
|--------|------|-----------|
| `contato_id` | str | ID único (ex: `CT-001-1`) |
| `fugitivo_id` | str | FK → `fugitivos.csv` |
| `nome_contato` | str | Nome do contato |
| `relacao` | str | Irmão, Mãe, Ex-sócio, Cúmplice técnico... |
| `ajudou_na_fuga` | str | `Sim`, `Não`, `Suspeito` |
| `confiabilidade` | str | `Alta`, `Média`, `Baixa` |
| `cobertura_alibi` | str | Descrição do álibi |

> **Nota de integridade:** O `FBI-999` (Dario 'Nimbus' Valente) foi adicionado intencionalmente como **registro órfão** para exercícios de auditoria e detecção de anomalias.

---

## Fases da análise

### Fundamentos
- ✅ Variáveis e tipos primitivos (`str`, `int`, `float`, `bool`)
- ✅ Estruturas de dados (`list`, `dict`, `tuple`, `set`)
- ✅ Laços de repetição (`for`, `while`)
- ✅ Condicionais (`if`, `elif`, `else`)
- ✅ Funções (`def`, `lambda`)
- ✅ Comentários e boas práticas (PEP 8)

### Fase 1 — Análise de Dados
- ✅ **NumPy**: arrays, `log1p`, `select`, `where`, `mean`, `std`
- ✅ **Pandas**: `read_csv`, `groupby`, `agg`, `merge`, `fillna`, `astype`
- ✅ String methods: `.str.strip()`, `.str.lower()`, `.str.title()`
- ✅ Indexação booleana e filtragem

### Fase 2 — Python Avançado
- ✅ **Scikit-learn**: KNN, Decision Tree, Random Forest, SVM, MLP
- ✅ **Métricas**: accuracy, precision, recall, F1, confusion matrix
- ✅ **Não supervisionado**: KMeans, PCA, Isolation Forest
- ✅ **Pré-processamento**: MinMaxScaler, train_test_split

---

## Aprendizado de Máquina

### Notebook 1 — APRENDIZADO SUPERVISIONADO (com numpy e pandas)
```
│  X (features)              →  y (rótulo)                      │
│  ├─ idade                  →  status_binario (0/1)            │
│  ├─ ficha_limpa_flag                                          │
│  ├─ log_recompensa                                            │
│  ├─ total_contatos                                            │
│  ├─ qtd_apoio                                                 │
│  ├─ confianca_media_contato                                   │
│  ├─ total_eventos                                             │
│  ├─ total_fugas                                               │
│  ├─ total_prisoes                                             │
│  ├─ total_recapturas                                          │
│  └─ confianca_media_evento                                    │

```
**Modelos comparados:**
| Modelo | Acurácia típica |
|--------|-----------------|
| KNN (5 vizinhos) | ~70% |
| Árvore de Decisão | ~75% |
| Floresta Randômica | ~80% |
| SVM (Linear) | ~72% |
| Rede Neural MLP | ~78% |

### Notebook 2 — APRENDIZADO NÃO SUPERVISIONADO (com numpy e pandas)

- **KMeans**: agrupa fugitivos em 3 perfis comportamentais
- **PCA**: reduz 11 features para 2D (visualização)
- **Isolation Forest**: detecta anomalias (ex: `FBI-999`)
- **Heatmap**: correlações entre features

---

## Funções NumPy e Pandas Utilizadas

### NumPy (8 funções principais)

| Função | Uso no projeto |
|--------|----------------|
| `np.log1p()` | Suavizar outliers da recompensa |
| `np.select()` | Criar prioridade heurística (ALTA/MÉDIA/BAIXA) |
| `np.where()` | Evitar divisão por zero no Z-score |
| `np.mean()` | Estatísticas descritivas |
| `np.std()` | Desvio padrão para padronização |
| `np.argmax()` | Identificar melhor modelo |
| `np.expm1()` | Reverter log na visualização |
| `.to_numpy()` | Converter DataFrame → array |

### Pandas (~20 funções principais)

| Categoria | Funções |
|-----------|---------|
| **Leitura** | `pd.read_csv()` |
| **Inspeção** | `df.head()`, `df.shape`, `df.nunique()`, `df.value_counts()` |
| **Limpeza** | `df.astype()`, `df.fillna()`, `df.replace()` |
| **String** | `.str.strip()`, `.str.lower()`, `.str.title()`, `.str.replace()`, `.isin()` |
| **Agregação** | `df.groupby()`, `.agg()`, `.count()`, `.sum()`, `.mean()` |
| **Merge** | `df.merge()` |
| **Seleção** | `df[coluna]`, `df[['col1', 'col2']]` |
| **Conversão** | `pd.to_numeric()` |

---

## Como Executar

### Opção 1: Databricks (Recomendado)

1. Acesse [Databricks Community Edition](https://community.cloud.databricks.com/)
2. Crie um cluster com runtime **13.3+ (Python 3.10)**
3. Faça upload dos arquivos CSV em `/Workspace/Users/seu_email@dominio.com/fbi_lab/`
4. Importe os notebooks `APRENDIZADO SUPERVISIONADO (com numpy e pandas).ipynb` e `APRENDIZADO NÃO SUPERVISIONADO (com numpy e pandas).ipynb`
5. Execute célula por célula com `Shift + Enter`


## Resultados Esperados

### RESULTADOS DOS MODELOS NÃO SUPERVISIONADOS

```
1- KNN (5 vizinhos)
   Acurácia : 72.22%
   Precisão : 70.00%
   Recall   : 75.00%
   F1-Score : 72.41%
```
```
2- Floresta Randômica
   Acurácia : 83.33%
   Precisão : 80.00%
   Recall   : 87.50%
   F1-Score : 83.56%
```

> MELHOR MODELO: Floresta Randômica
```
3- Matriz de Confusão:
              Previsto 0  Previsto 1
Real 0 (Capturado)  8           2
Real 1 (Foragido)   1           7
```

> Previsão para novo fugitivo (35 anos, $75k recompensa, 3 fugas):
   Status previsto: FORAGIDO


### RESULTADOS DOS MODELOS NÃO SUPERVISIONADOS

> KMEANS — AGRUPAMENTO NÃO SUPERVISIONADO

> K=3 escolhido

> PERFIL DOS CLUSTERS
```
1- Cluster 0 (22 fugitivos):
   Idade média       : 42.3 anos
   Recompensa média  : $180,000
   Fugas médias      : 12.5
   Contatos de apoio : 1.2
```
```
2- Cluster 1 (18 fugitivos):
   Idade média       : 35.1 anos
   Recompensa média  : $45,000
   Fugas médias      : 5.3
   Contatos de apoio : 0.8
```
```
3- Cluster 2 (21 fugitivos):
   Idade média       : 48.7 anos
   Recompensa média  : $320,000
   Fugas médias      : 18.9
   Contatos de apoio : 2.1
```

> ISOLATION FOREST — DETECÇÃO DE ANOMALIAS
> Anomalias detectadas: 3

   • FBI-999 — Dario 'Nimbus' Valente
     Recompensa: $50,000 | Fugas: 2 | Contatos de apoio: 1

## 📜 Licença

Material desenvolvido a partir de bibliografias, sendo destinado exclusivamente para fins educacionais e de capacitação profissional.

  
