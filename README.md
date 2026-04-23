# Python do Zero ao Profissional

Curso interativo de Python — dos fundamentos até as principais bibliotecas de Data Science.

## Como usar

1. Abra um notebook em `notebooks/` para acompanhar as aulas interativas
2. Consulte os scripts em `scripts/` como referência limpa de cada módulo
3. Leia o livro em `livro/` para revisar teoria e exemplos

Para iniciar uma nova aula, use o prompt:
```
/nova-aula M<número> <tópico>
```

---

## Roteiro do Curso

### Módulo 1 — Fundamentos
> `notebooks/modulo_01_fundamentos.ipynb`

- [ ] Variáveis e tipos primitivos (int, float, str, bool)
- [ ] Operadores aritméticos, de comparação e lógicos
- [ ] Entrada e saída de dados (input/print)
- [ ] Conversão de tipos (casting)
- [ ] Strings: fatiamento, métodos e f-strings

### Módulo 2 — Estruturas de Controle
> `notebooks/modulo_02_controle.ipynb`

- [ ] Condicional if / elif / else
- [ ] Laço for e função range()
- [ ] Laço while e controle de fluxo (break, continue, pass)
- [ ] List comprehensions
- [ ] Dict e set comprehensions

### Módulo 3 — Funções e Módulos
> `notebooks/modulo_03_funcoes.ipynb`

- [ ] Definindo funções com def
- [ ] Parâmetros, argumentos e valores padrão
- [ ] *args e **kwargs
- [ ] Funções anônimas (lambda)
- [ ] Escopo de variáveis (local vs global)
- [ ] Importando e criando módulos

### Módulo 4 — Estruturas de Dados
> `notebooks/modulo_04_estruturas_dados.ipynb`

- [ ] Listas: criação, indexação, métodos
- [ ] Tuplas: imutabilidade e uso prático
- [ ] Dicionários: chaves, valores, iteração
- [ ] Conjuntos (sets): operações de conjunto
- [ ] Quando usar cada estrutura

### Módulo 5 — Orientação a Objetos
> `notebooks/modulo_05_poo.ipynb`

- [ ] Classes e objetos
- [ ] Atributos e métodos de instância
- [ ] Método __init__ e self
- [ ] Herança e sobrescrita de métodos
- [ ] Encapsulamento (propriedades com @property)
- [ ] Métodos especiais (dunder methods)

### Módulo 6 — Python Prático
> `notebooks/modulo_06_python_pratico.ipynb`

- [ ] Leitura e escrita de arquivos (txt, csv, json)
- [ ] Tratamento de exceções (try/except/finally)
- [ ] Trabalhando com datas (datetime)
- [ ] Requisições HTTP com requests
- [ ] Boas práticas: PEP 8, type hints, docstrings

### Módulo 7 — NumPy
> `notebooks/modulo_07_numpy.ipynb`

- [ ] Arrays: criação, indexação e fatiamento
- [ ] Operações vetorizadas e broadcasting
- [ ] Funções matemáticas e estatísticas
- [ ] Álgebra linear: produto matricial, transposta, inversa
- [ ] Números aleatórios com numpy.random

### Módulo 8 — Pandas
> `notebooks/modulo_08_pandas.ipynb`

- [ ] Series e DataFrame: criação e inspeção
- [ ] Seleção e filtragem de dados (loc, iloc, query)
- [ ] Limpeza de dados: valores nulos, duplicatas, tipos
- [ ] Agrupamentos com groupby e agregações
- [ ] Leitura e escrita de CSV e Excel

### Módulo 9 — Visualização
> `notebooks/modulo_09_visualizacao.ipynb`

- [ ] Gráficos básicos com Matplotlib (linha, barra, histograma)
- [ ] Personalização: títulos, rótulos, cores, subplots
- [ ] Gráficos estatísticos com Seaborn (boxplot, heatmap, pairplot)
- [ ] Boas práticas de visualização de dados

### Módulo 10 — Scikit-learn
> `notebooks/modulo_10_scikit_learn.ipynb`

- [ ] Fluxo de trabalho em ML: treino, validação, teste
- [ ] Pré-processamento: StandardScaler, LabelEncoder, pipelines
- [ ] Classificação: KNN, Regressão Logística, Árvore de Decisão
- [ ] Regressão: Regressão Linear, Ridge, Lasso
- [ ] Avaliação de modelos: métricas, matriz de confusão, cross-validation

---

## Ambiente

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```
