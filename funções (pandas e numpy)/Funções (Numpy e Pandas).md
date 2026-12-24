
---

## NUMPY (`import numpy as np`)

### Criação de Arrays

- `np.array()`: **Quando:** Converter listas ou tuplas Python em arrays NumPy para operações vetoriais. **Ex:** `np.array([1, 2, 3])`
- `np.zeros()`: **Quando:** Inicializar um array com zeros (ex: criar matrizes de pesos em Machine Learning). **Ex:** `np.zeros((2, 3))`
- `np.ones()`: **Quando:** Inicializar um array preenchido com o número 1. **Ex:** `np.ones(4)`
- `np.eye()`: **Quando:** Criar uma matriz identidade (1 na diagonal, 0 no resto), útil em álgebra linear. **Ex:** `np.eye(3)`
- `np.full()`: **Quando:** Criar um array preenchido com um valor constante específico. **Ex:** `np.full((2, 2), 7)`
- `np.arange()`: **Quando:** Gerar sequências numéricas com passo definido (equivalente ao `range()` do Python). **Ex:** `np.arange(0, 10, 2)`
- `np.linspace()`: **Quando:** Gerar sequências com um *número fixo* de elementos espaçados igualmente (ótimo para eixos de gráficos). **Ex:** `np.linspace(0, 1, 5)`
- `np.random.random()`: **Quando:** Gerar números aleatórios (floats) entre 0 e 1 para simulações. **Ex:** `np.random.random(3)`
- `np.random.randint()`: **Quando:** Gerar números inteiros aleatórios dentro de um intervalo. **Ex:** `np.random.randint(1, 10, size=3)`
- `np.random.randn()`: **Quando:** Gerar números com distribuição normal padrão (média 0, desvio 1). **Ex:** `np.random.randn(2, 2)`
- `np.empty()`: **Quando:** Criar um array sem inicializar valores (mais rápido, mas contém "lixo" de memória). **Ex:** `np.empty(3)`
- `np.copy()`: **Quando:** Criar uma cópia independente de um array (evita que alterações afetem o original). **Ex:** `b = np.copy(a)`

### Atributos de Arrays

- `arr.shape`: **Quando:** Verificar as dimensões do array (ex: quantas linhas e colunas). **Ex:** `arr.shape`
- `arr.ndim`: **Quando:** Saber o número de dimensões (ex: 1 para vetor, 2 para matriz). **Ex:** `arr.ndim`
- `arr.size`: **Quando:** Contar o número total de elementos no array. **Ex:** `arr.size`
- `arr.dtype`: **Quando:** Verificar o tipo de dado dos elementos (ex: `int32`, `float64`). **Ex:** `arr.dtype`
- `arr.T`: **Quando:** Transpor o array (trocar linhas por colunas). **Ex:** `arr.T`

### Indexação e Slicing

- `arr[i]`: **Quando:** Acessar o elemento em uma posição específica (1D). **Ex:** `arr[0]`
- `arr[i, j]`: **Quando:** Acessar elemento na linha `i` e coluna `j` (2D). **Ex:** `arr[1, 2]`
- `arr[i:j]`: **Quando:** Fatiar um array 1D (do índice `i` até `j-1`). **Ex:** `arr[1:4]`
- `arr[i:j, k:l]`: **Quando:** Fatiar um array 2D (linhas `i` a `j`, colunas `k` a `l`). **Ex:** `arr[0:2, 1:3]`
- `arr[arr > 5]`: **Quando:** Filtrar elementos que satisfazem uma condição (mascaramento booleano). **Ex:** `arr[arr > 5]`
- `np.where()`: **Quando:** Substituir valores baseados em uma condição (como um `if-else` vetorial). **Ex:** `np.where(arr > 5, 'Alto', 'Baixo')`
- `np.take()`: **Quando:** Extrair elementos usando uma lista de índices. **Ex:** `np.take(arr, [0, 2])`
- `np.put()`: **Quando:** Substituir elementos em índices específicos. **Ex:** `np.put(arr, [0, 1], [9, 9])`

### Operações Aritméticas

- `np.add()`, `np.subtract()`, `np.multiply()`, `np.divide()`: **Quando:** Somar, subtrair, multiplicar ou dividir dois arrays elemento a elemento. **Ex:** `np.add(a, b)`
- `np.power()`: **Quando:** Elevar cada elemento a uma potência. **Ex:** `np.power(a, 2)`
- `np.mod()`: **Quando:** Obter o resto da divisão elemento a elemento. **Ex:** `np.mod(a, 2)`
- `np.dot()`: **Quando:** Calcular o produto escalar (ou multiplicação de matrizes 2D). **Ex:** `np.dot(a, b)`
- `arr @ arr`: **Quando:** Usar a sintaxe moderna e legível para multiplicação de matrizes. **Ex:** `a @ b`
- `np.matmul()`: **Quando:** Multiplicação de matrizes (comportamento mais seguro para arrays >2D que o `dot`). **Ex:** `np.matmul(a, b)`

### Funções Matemáticas

- `np.sqrt()`: **Quando:** Calcular a raiz quadrada de cada elemento. **Ex:** `np.sqrt(arr)`
- `np.exp()`: **Quando:** Calcular a exponencial (e^x) de cada elemento. **Ex:** `np.exp(arr)`
- `np.log()`, `np.log10()`: **Quando:** Calcular o logaritmo natural (base e) ou na base 10. **Ex:** `np.log(arr)`
- `np.log1p()`: **Quando:** Calcular `log(1 + x)` com precisão para valores de `x` muito próximos de zero. **Ex:** `np.log1p(arr)`
- `np.abs()`: **Quando:** Obter o valor absoluto (módulo) de cada elemento. **Ex:** `np.abs(arr)`
- `np.sin()`, `np.cos()`, `np.tan()`: **Quando:** Calcular funções trigonométricas (em radianos) elemento a elemento. **Ex:** `np.sin(arr)`
- `np.round()`: **Quando:** Arredondar valores para um número específico de decimais. **Ex:** `np.round(arr, 2)`
- `np.floor()`, `np.ceil()`: **Quando:** Arredondar para o inteiro mais próximo para baixo (`floor`) ou para cima (`ceil`). **Ex:** `np.floor(arr)`
- `np.clip()`: **Quando:** Limitar (cortar) valores a um intervalo mínimo e máximo. **Ex:** `np.clip(arr, 0, 10)`

### Estatísticas

- `np.mean()`, `np.median()`: **Quando:** Calcular a média aritmética ou a mediana (valor central). **Ex:** `np.mean(arr)`
- `np.std()`, `np.var()`: **Quando:** Medir a dispersão dos dados (desvio padrão ou variância). **Ex:** `np.std(arr)`
- `np.min()`, `np.max()`: **Quando:** Encontrar o menor ou maior valor. **Ex:** `np.min(arr)`
- `np.sum()`, `np.prod()`: **Quando:** Somar ou multiplicar todos os elementos (ou ao longo de um eixo). **Ex:** `np.sum(arr)`
- `np.cumsum()`, `np.cumprod()`: **Quando:** Calcular a soma ou o produto acumulado (corrente). **Ex:** `np.cumsum(arr)`
- `np.percentile()`, `np.quantile()`: **Quando:** Encontrar o valor abaixo do qual uma certa porcentagem dos dados cai. **Ex:** `np.percentile(arr, 75)`
- `np.argmax()`, `np.argmin()`: **Quando:** Obter o *índice* (posição) do valor máximo ou mínimo. **Ex:** `np.argmax(arr)`
- `np.average()`: **Quando:** Calcular a média ponderada (permite passar pesos). **Ex:** `np.average(arr, weights=[0.1, 0.9])`

### Manipulação de Arrays

- `np.reshape()`: **Quando:** Alterar as dimensões do array sem mudar os dados subjacentes. **Ex:** `np.reshape(arr, (2, 3))`
- `np.flatten()`, `np.ravel()`: **Quando:** Achatar o array para 1D (`flatten` retorna cópia, `ravel` retorna view, mais eficiente). **Ex:** `arr.ravel()`
- `np.transpose()`: **Quando:** Permutar as dimensões do array (similar a `.T`). **Ex:** `np.transpose(arr)`
- `np.concatenate()`: **Quando:** Juntar dois ou mais arrays ao longo de um eixo existente. **Ex:** `np.concatenate((a, b))`
- `np.vstack()`, `np.hstack()`: **Quando:** Empilhar arrays verticalmente (linhas) ou horizontalmente (colunas). **Ex:** `np.vstack((a, b))`
- `np.column_stack()`: **Quando:** Empilhar arrays 1D como colunas de um novo array 2D. **Ex:** `np.column_stack((a, b))`
- `np.split()`: **Quando:** Dividir um array em múltiplos sub-arrays de tamanhos iguais. **Ex:** `np.split(arr, 3)`
- `np.sort()`, `np.argsort()`: **Quando:** Retornar o array ordenado (`sort`) ou os *índices* que o ordenariam (`argsort`). **Ex:** `np.argsort(arr)`
- `np.unique()`: **Quando:** Encontrar os elementos únicos (removendo duplicatas) do array. **Ex:** `np.unique(arr)`
- `np.delete()`, `np.insert()`, `np.append()`: **Quando:** Remover, inserir em um índice específico, ou adicionar ao final do array. **Ex:** `np.append(arr, [4, 5])`

### Álgebra Linear (`np.linalg`)

- `np.linalg.inv()`: **Quando:** Calcular a inversa de uma matriz quadrada. **Ex:** `np.linalg.inv(A)`
- `np.linalg.det()`: **Quando:** Calcular o determinante de uma matriz quadrada. **Ex:** `np.linalg.det(A)`
- `np.linalg.eig()`: **Quando:** Calcular autovalores e autovetores de uma matriz. **Ex:** `np.linalg.eig(A)`
- `np.linalg.solve()`: **Quando:** Resolver um sistema de equações lineares (Ax = b) de forma eficiente. **Ex:** `np.linalg.solve(A, b)`
- `np.linalg.norm()`: **Quando:** Calcular a norma (magnitude ou distância) de um vetor ou matriz. **Ex:** `np.linalg.norm(v)`
- `np.linalg.qr()`, `np.linalg.svd()`: **Quando:** Realizar fatorações de matrizes (QR ou Decomposição em Valores Singulares) para redução de dimensionalidade ou soluções numéricas. **Ex:** `np.linalg.svd(A)`

### Funções Lógicas e de Comparação

- `np.all()`, `np.any()`: **Quando:** Verificar se *todos* ou *algum* elemento satisfaz uma condição. **Ex:** `np.all(arr > 0)`
- `np.equal()`, `np.not_equal()`, `np.greater()`, `np.less()`: **Quando:** Comparar arrays elemento a elemento (alternativas vetorizadas a `==`, `!=`, `>`, `<`). **Ex:** `np.greater(a, b)`
- `np.logical_and()`, `np.logical_or()`, `np.logical_not()`: **Quando:** Aplicar operadores lógicos E, OU, NÃO de forma vetorizada. **Ex:** `np.logical_and(a > 0, b < 5)`
- `np.select()`: **Quando:** Escolher valores baseados em múltiplas condições (equivalente a `if-elif-else` em cadeia). **Ex:** `np.select([cond1, cond2], [val1, val2])`
- `np.isin()`: **Quando:** Verificar se os elementos de um array estão presentes em outro array. **Ex:** `np.isin(arr, [1, 2])`
- `np.isnan()`, `np.isfinite()`: **Quando:** Identificar valores que são NaN (Not a Number) ou verificar se são finitos (não NaN nem Inf). **Ex:** `np.isnan(arr)`

### Funções Úteis Gerais

- `np.set_printoptions()`: **Quando:** Configurar a exibição de arrays no console (ex: limitar casas decimais). **Ex:** `np.set_printoptions(precision=2)`
- `np.save()`, `np.load()`: **Quando:** Salvar/carregar arrays em formato binário `.npy` (rápido e preserva tipos). **Ex:** `np.save('dados.npy', arr)`
- `np.savetxt()`, `np.loadtxt()`: **Quando:** Salvar/carregar arrays em arquivos de texto legíveis (ex: `.csv`, `.txt`). **Ex:** `np.savetxt('dados.txt', arr)`
- `np.vectorize()`: **Quando:** Transformar uma função Python comum em uma função que opera elemento a elemento em arrays. **Ex:** `np.vectorize(minha_func)(arr)`
- `np.apply_along_axis()`: **Quando:** Aplicar uma função ao longo de um eixo específico de um array N-dimensional. **Ex:** `np.apply_along_axis(np.mean, 0, arr)`
- `np.broadcast_to()`: **Quando:** "Esticar" (broadcast) um array para uma nova forma sem copiar dados na memória. **Ex:** `np.broadcast_to(arr, (3, 3))`

---

## PANDAS (`import pandas as pd`)

### Leitura e Escrita de Dados

- `pd.read_csv()`, `read_excel()`, `read_json()`, `read_html()`, `read_sql()`, `read_parquet()`, `read_pickle()`: **Quando:** Carregar dados de diferentes formatos para um DataFrame. **Ex:** `pd.read_csv('dados.csv')`
- `df.to_csv()`, `to_excel()`, `to_json()`, `to_sql()`, `to_parquet()`, `to_pickle()`: **Quando:** Exportar um DataFrame para diferentes formatos de arquivo. **Ex:** `df.to_csv('saida.csv', index=False)`

### Criação de DataFrames e Series

- `pd.DataFrame()`: **Quando:** Criar uma tabela bidimensional a partir de dicionários, listas ou arrays. **Ex:** `pd.DataFrame({'A': [1, 2], 'B': [3, 4]})`
- `pd.Series()`: **Quando:** Criar uma única coluna unidimensional com índice. **Ex:** `pd.Series([10, 20, 30])`
- `pd.date_range()`, `pd.timedelta_range()`: **Quando:** Gerar sequências de datas ou intervalos de tempo (deltas) com frequência definida. **Ex:** `pd.date_range('2023-01-01', periods=3)`
- `pd.Categorical()`: **Quando:** Criar uma variável categórica (economiza memória e impõe ordem lógica). **Ex:** `pd.Categorical(['baixo', 'alto', 'baixo'])`

### Inspeção e Informação

- `df.head()`, `df.tail()`: **Quando:** Visualizar rapidamente as primeiras ou últimas 5 linhas dos dados. **Ex:** `df.head(3)`
- `df.info()`: **Quando:** Obter um resumo conciso (tipos de dados, contagem de não-nulos, uso de memória). **Ex:** `df.info()`
- `df.describe()`: **Quando:** Obter estatísticas descritivas (média, desvio, min, max, quartis) de colunas numéricas. **Ex:** `df.describe()`
- `df.shape`: **Quando:** Verificar o número de (linhas, colunas). **Ex:** `df.shape`
- `df.columns`, `df.index`: **Quando:** Acessar os nomes das colunas ou os rótulos das linhas. **Ex:** `df.columns`
- `df.dtypes`: **Quando:** Verificar o tipo de dado de cada coluna individualmente. **Ex:** `df.dtypes`
- `df.nunique()`: **Quando:** Contar o número de valores *únicos* (distintos) em cada coluna. **Ex:** `df.nunique()`
- `df.memory_usage()`: **Quando:** Verificar quantos bytes cada coluna está consumindo na memória. **Ex:** `df.memory_usage(deep=True)`
- `df.isnull()`, `df.isna()`: **Quando:** Identificar valores ausentes (retorna um DataFrame booleano). **Ex:** `df.isnull()`
- `df.notnull()`, `df.notna()`: **Quando:** Identificar valores que *não* são ausentes. **Ex:** `df.notna()`
- `df.value_counts()`: **Quando:** Contar a frequência de cada valor único em uma coluna (Series). **Ex:** `df['cidade'].value_counts()`

### Seleção e Indexação

- `df[coluna]`: **Quando:** Selecionar uma única coluna (retorna Series). **Ex:** `df['nome']`
- `df[['col1', 'col2']]`: **Quando:** Selecionar múltiplas colunas (retorna DataFrame). **Ex:** `df[['A', 'B']]`
- `df.loc[]`: **Quando:** Selecionar dados por *rótulo* (nome da linha/coluna) ou por máscara booleana. **Ex:** `df.loc[0, 'nome']`
- `df.iloc[]`: **Quando:** Selecionar dados por *posição* inteira (índice numérico, como em listas). **Ex:** `df.iloc[0:2, 1]`
- `df.at[]`, `df.iat[]`: **Quando:** Acessar um *único valor* escalar de forma muito rápida por rótulo (`at`) ou posição (`iat`). **Ex:** `df.at[0, 'A']`
- `df.query()`: **Quando:** Filtrar linhas usando uma expressão de string legível (ótimo para cadeias de métodos). **Ex:** `df.query('idade > 18 and cidade == "SP"')`
- `df.filter()`: **Quando:** Filtrar colunas (ou linhas) por nome usando padrões como `like` ou `regex`. **Ex:** `df.filter(like='id')`
- `df.sample()`: **Quando:** Obter uma amostra aleatória de linhas do DataFrame. **Ex:** `df.sample(n=5)`

### Manipulação de Dados

- `df.rename()`: **Quando:** Renomear colunas ou índices. **Ex:** `df.rename(columns={'old': 'new'})`
- `df.drop()`: **Quando:** Remover linhas ou colunas específicas. **Ex:** `df.drop('coluna_inutil', axis=1)`
- `df.drop_duplicates()`: **Quando:** Remover linhas que são duplicatas exatas. **Ex:** `df.drop_duplicates()`
- `df.dropna()`: **Quando:** Remover linhas ou colunas que contêm valores ausentes (NaN). **Ex:** `df.dropna()`
- `df.fillna()`: **Quando:** Preencher valores ausentes com um valor específico, média, ou método (ex: 'ffill'). **Ex:** `df.fillna(0)`
- `df.replace()`: **Quando:** Substituir valores específicos por outros (ex: corrigir erros de digitação). **Ex:** `df.replace('N/A', np.nan)`
- `df.astype()`: **Quando:** Converter o tipo de dado de uma ou mais colunas (ex: float para int). **Ex:** `df['id'].astype(str)`
- `df.apply()`: **Quando:** Aplicar uma função personalizada ao longo de um eixo (linhas ou colunas). **Ex:** `df['A'].apply(lambda x: x*2)`
- `df.applymap()`: **Quando:** Aplicar uma função elemento a elemento em *todo* o DataFrame (Nota: `map` no DataFrame é preferido no Pandas 2.1+). **Ex:** `df.applymap(lambda x: str(x))`
- `df.map()`: **Quando:** Substituir valores em uma Series usando um dicionário, Series ou função. **Ex:** `df['cor'].map({'r': 'vermelho'})`
- `df.copy()`: **Quando:** Criar uma cópia profunda do DataFrame (evita o temido `SettingWithCopyWarning`). **Ex:** `df2 = df.copy()`
- `df.set_index()`, `df.reset_index()`: **Quando:** Definir uma coluna como índice (`set_index`) ou voltar o índice para numérico padrão (`reset_index`). **Ex:** `df.set_index('id')`
- `df.melt()`: **Quando:** Transformar colunas em linhas (converter formato "largo" para "longo"). **Ex:** `pd.melt(df, id_vars=['id'])`
- `df.pivot()`, `df.pivot_table()`: **Quando:** Remodelar dados de "longo" para "largo". `pivot` sem agregação, `pivot_table` com agregação (ex: média). **Ex:** `df.pivot_table(values='V', index='G', aggfunc='mean')`
- `df.stack()`, `df.unstack()`: **Quando:** Empilhar colunas para dentro do índice (`stack`) ou mover o índice para colunas (`unstack`). **Ex:** `df.stack()`
- `df.explode()`: **Quando:** Transformar elementos de uma lista dentro de uma célula em linhas separadas. **Ex:** `df.explode('lista_col')`
- `df.assign()`: **Quando:** Criar ou substituir colunas de forma encadeável (method chaining), sem modificar o original. **Ex:** `df.assign(nova_col=df['A']*2)`
- `df.insert()`, `df.pop()`: **Quando:** Inserir uma coluna em uma posição exata (`insert`) ou remover e retornar uma coluna (`pop`). **Ex:** `df.insert(0, 'nova', [1, 2])`

### Ordenação

- `df.sort_values()`: **Quando:** Ordenar o DataFrame pelo valor de uma ou mais colunas. **Ex:** `df.sort_values('idade', ascending=False)`
- `df.sort_index()`: **Quando:** Ordenar o DataFrame pelo seu índice (linhas ou colunas). **Ex:** `df.sort_index()`
- `df.nlargest()`, `df.nsmallest()`: **Quando:** Obter as N maiores ou menores linhas de forma eficiente (melhor que ordenar tudo). **Ex:** `df.nlargest(3, 'salario')`
- `df.rank()`: **Quando:** Calcular o ranking (posição ordenada) dos valores, lidando bem com empates. **Ex:** `df['nota'].rank()`

### Agregação e GroupBy

- `df.groupby()`: **Quando:** Agrupar dados por uma ou mais colunas para aplicar agregações (o "GROUP BY" do SQL). **Ex:** `df.groupby('cidade').mean()`
- `df.agg()`, `df.aggregate()`: **Quando:** Aplicar múltiplas funções de agregação de uma vez, possivelmente por coluna. **Ex:** `df.groupby('A').agg({'B': ['min', 'max']})`
- `df.sum()`, `mean()`, `median()`, `min()`, `max()`, `std()`, `var()`, `count()`: **Quando:** Calcular estatísticas básicas nas colunas (similar ao NumPy, mas alinhado por índice e ignorando NaNs por padrão). **Ex:** `df['val'].sum()`
- `df.size`: **Quando:** Contar o número total de elementos (incluindo NaNs) no DataFrame ou Series. **Ex:** `df.size`
- `df.cumsum()`, `cumprod()`, `cummax()`, `cummin()`: **Quando:** Calcular estatísticas acumuladas ao longo do índice. **Ex:** `df['vendas'].cumsum()`
- `df.transform()`: **Quando:** Aplicar uma função que retorna um objeto do *mesmo tamanho* (ex: normalizar dados dentro de cada grupo). **Ex:** `df.groupby('A')['B'].transform(lambda x: (x - x.mean()) / x.std())`
- `df.rolling()`: **Quando:** Calcular estatísticas em uma janela deslizante de tamanho fixo (ex: média móvel de 7 dias). **Ex:** `df['val'].rolling(7).mean()`
- `df.expanding()`: **Quando:** Calcular estatísticas acumulativas (janela que cresce do início até o ponto atual). **Ex:** `df['val'].expanding().mean()`
- `df.resample()`: **Quando:** Agrupar dados temporais (com índice de data) por frequência (ex: mensal 'M', anual 'Y') para resampling. **Ex:** `df.resample('M').sum()`

### Merge e Join

- `pd.merge()`: **Quando:** Combinar dois DataFrames com base em colunas ou índices comuns (o "JOIN" do Pandas). **Ex:** `pd.merge(df1, df2, on='id', how='left')`
- `df.join()`: **Quando:** Combinar DataFrames principalmente por índice (atalho conveniente para `merge` por índice). **Ex:** `df1.join(df2)`
- `pd.concat()`: **Quando:** Empilhar DataFrames verticalmente (linhas, `axis=0`) ou horizontalmente (colunas, `axis=1`). **Ex:** `pd.concat([df1, df2], axis=0)`
- `df.append()`: **Quando:** *(Obsoleto no Pandas 2.0+)* Adicionar linhas. Use `pd.concat([df1, df2])` no lugar.

### Tratamento de Dados Temporais

- `pd.to_datetime()`: **Quando:** Converter strings ou números em objetos de data/hora do Pandas (essencial para análise temporal). **Ex:** `pd.to_datetime(df['data'])`
- `pd.to_timedelta()`: **Quando:** Converter strings ou números em durações de tempo (deltas). **Ex:** `pd.to_timedelta('2 days')`
- `df.dt.year`, `month`, `day`, `hour`, `minute`, `second`, `weekday`: **Quando:** Extrair componentes específicos de uma coluna de datetime. **Ex:** `df['data'].dt.year`
- `df.dt.strftime()`: **Quando:** Formatar datas como strings personalizadas. **Ex:** `df['data'].dt.strftime('%Y-%m')`
- `pd.Timestamp()`, `pd.Timedelta()`: **Quando:** Criar um único objeto escalar de data/hora ou duração. **Ex:** `pd.Timestamp('2023-01-01')`

### Funções de String (`.str`)

- `df.col.str.lower()`, `upper()`, `title()`: **Quando:** Padronizar texto para minúsculas, maiúsculas ou primeira letra maiúscula. **Ex:** `df['nome'].str.lower()`
- `df.col.str.strip()`, `lstrip()`, `rstrip()`: **Quando:** Remover espaços em branco indesejados do início, fim ou ambos. **Ex:** `df['texto'].str.strip()`
- `df.col.str.replace()`: **Quando:** Substituir substrings ou padrões de expressão regular. **Ex:** `df['tel'].str.replace('-', '')`
- `df.col.str.contains()`: **Quando:** Verificar se uma substring ou regex está presente na string (retorna booleanos). **Ex:** `df['email'].str.contains('@')`
- `df.col.str.startswith()`, `endswith()`: **Quando:** Verificar se a string começa ou termina com um padrão específico. **Ex:** `df['arq'].str.endswith('.csv')`
- `df.col.str.split()`: **Quando:** Dividir strings em listas com base em um separador. **Ex:** `df['nome'].str.split(' ')`
- `df.col.str.len()`: **Quando:** Calcular o comprimento (número de caracteres) de cada string. **Ex:** `df['texto'].str.len()`
- `df.col.str.extract()`: **Quando:** Extrair grupos de captura de uma expressão regular em novas colunas. **Ex:** `df['tel'].str.extract(r'(\d{3})')`
- `df.col.str.findall()`: **Quando:** Encontrar todas as ocorrências de um padrão regex (retorna listas). **Ex:** `df['texto'].str.findall(r'\d+')`
- `df.col.str.cat()`: **Quando:** Concatenar strings de uma Series, opcionalmente com um separador. **Ex:** `df['A'].str.cat(df['B'], sep='-')`

### Visualização (requer `matplotlib`)

- `df.plot()` e variações (`bar`, `barh`, `hist`, `box`, `scatter`, `pie`, `area`, `kde`): **Quando:** Criar gráficos exploratórios rápidos e integrados diretamente a partir do DataFrame. **Ex:** `df.plot.scatter(x='A', y='B')`

### Funções Estatísticas Avançadas

- `df.corr()`, `df.cov()`: **Quando:** Calcular a correlação (ex: Pearson) ou covariância entre colunas numéricas. **Ex:** `df.corr()`
- `df.skew()`, `df.kurtosis()`: **Quando:** Medir a assimetria (skew) ou o achatamento (curtose) da distribuição dos dados. **Ex:** `df.skew()`
- `df.mode()`: **Quando:** Encontrar o valor mais frequente (moda) em cada coluna. **Ex:** `df.mode()`
- `df.quantile()`: **Quando:** Calcular quantis específicos (ex: 0.25, 0.75, 0.9). **Ex:** `df.quantile(0.9)`
- `df.pct_change()`, `df.diff()`: **Quando:** Calcular a variação percentual ou a diferença numérica entre o elemento atual e o anterior (ótimo para séries temporais). **Ex:** `df['preco'].pct_change()`

### Funções de Categorical

- `df.col.cat.categories`: **Quando:** Listar as categorias únicas definidas para a coluna. **Ex:** `df['status'].cat.categories`
- `df.col.cat.codes`: **Quando:** Obter a representação numérica (inteira) das categorias (útil para modelos de ML). **Ex:** `df['status'].cat.codes`
- `df.col.cat.rename_categories()`: **Quando:** Renomear as categorias existentes de forma segura. **Ex:** `df['status'].cat.rename_categories(['A', 'B'])`

### Funções de Window (Janela)

- `df.rolling(window).mean()`, `sum()`, `std()`: **Quando:** Calcular métricas em uma janela deslizante de tamanho fixo. **Ex:** `df['vendas'].rolling(3).mean()`
- `df.expanding().mean()`: **Quando:** Calcular métricas acumulativas desde o início até o ponto atual. **Ex:** `df['vendas'].expanding().mean()`
- `df.ewm().mean()`: **Quando:** Calcular a média móvel exponencial (dá mais peso a dados recentes, comum em finanças). **Ex:** `df['preco'].ewm(span=3).mean()`

### Funções de I/O Especializadas

- `pd.read_table()`, `read_fwf()`, `read_clipboard()`, `read_stata()`, `read_sas()`, `read_spss()`, `read_hdf()`, `read_feather()`, `read_orc()`: **Quando:** Carregar dados de formatos de nicho (arquivos de largura fixa, área de transferência do sistema, ou softwares estatísticos/bancos de dados big data). **Ex:** `pd.read_clipboard()`

---

## As 20 Funções Mais Usadas

Estas funções já estão detalhadas acima, mas aqui está o motivo prático de serem o "Top 20" no dia a dia:

**NumPy (10 principais)**

1. `np.array()`: A base de tudo; converte dados Python em estrutura de cálculo rápido.
2. `np.zeros()` / 3. `np.ones()`: Inicialização rápida e segura de estruturas de dados.
3. `np.arange()` / 5. `np.linspace()`: Geração de sequências para loops, índices ou eixos de gráficos.
4. `np.random.random()`: Essencial para simulações, amostragem e inicialização de pesos em ML.
5. `np.mean()` / 8. `np.std()` / 9. `np.sum()`: As três estatísticas descritivas mais fundamentais.
6. `np.dot()`: O coração da álgebra linear, multiplicação de matrizes e redes neurais.

**Pandas (10 principais)**

1. `pd.read_csv()`: O formato de dados tabulares mais ubíquo e comum do mundo.
2. `pd.DataFrame()`: A estrutura central e mais poderosa de análise de dados no Python.
3. `df.head()` / 4. `df.info()` / 5. `df.describe()`: A "santíssima trindade" da inspeção inicial de qualquer dataset novo.
4. `df.groupby()`: A ferramenta mais poderosa para segmentação e agregação de dados (o "GROUP BY" do SQL).
5. `pd.merge()`: Integração de fontes de dados distintas (o "JOIN" do Python).
6. `df.sort_values()`: Organização lógica dos dados para análise, ranking ou apresentação.
7. `df.fillna()`: Passo essencial e inevitável na limpeza de dados reais (que sempre têm falhas).
8. `df.plot()`: Visualização rápida e integrada para identificar padrões, outliers e tendências visualmente.
