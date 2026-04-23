# Repositório: Python do Zero ao Profissional

## Contexto do Aluno
- **Nível em Python**: Iniciante (nunca programou formalmente)
- **Objetivo**: Dominar Python e as principais bibliotecas de Data Science e Machine Learning

## Estrutura do Curso

O curso é dividido em 10 módulos progressivos. Cada módulo possui **dois artefatos complementares**:

| Módulo | Tema | Notebook (interativo) | Script (referência) |
|--------|------|-----------------------|---------------------|
| 1 | Fundamentos | `notebooks/modulo_01_fundamentos.ipynb` | `scripts/modulo_01_fundamentos.py` |
| 2 | Estruturas de Controle | `notebooks/modulo_02_controle.ipynb` | `scripts/modulo_02_controle.py` |
| 3 | Funções e Módulos | `notebooks/modulo_03_funcoes.ipynb` | `scripts/modulo_03_funcoes.py` |
| 4 | Estruturas de Dados | `notebooks/modulo_04_estruturas_dados.ipynb` | `scripts/modulo_04_estruturas_dados.py` |
| 5 | Orientação a Objetos | `notebooks/modulo_05_poo.ipynb` | `scripts/modulo_05_poo.py` |
| 6 | Python Prático | `notebooks/modulo_06_python_pratico.ipynb` | `scripts/modulo_06_python_pratico.py` |
| 7 | NumPy | `notebooks/modulo_07_numpy.ipynb` | `scripts/modulo_07_numpy.py` |
| 8 | Pandas | `notebooks/modulo_08_pandas.ipynb` | `scripts/modulo_08_pandas.py` |
| 9 | Visualização | `notebooks/modulo_09_visualizacao.ipynb` | `scripts/modulo_09_visualizacao.py` |
| 10 | Scikit-learn | `notebooks/modulo_10_scikit_learn.ipynb` | `scripts/modulo_10_scikit_learn.py` |

### Papel de cada artefato

- **Notebook (`.ipynb`)** — Aula interativa com células de markdown (teoria, exemplos, explicações) intercaladas com células Python executáveis. Cada tópico novo é appended ao notebook do módulo.
- **Script (`.py`)** — Código de referência limpo e consolidado do módulo inteiro. Executável com `python scripts/<arquivo>.py`.
- **Livro (`livro/`)** — Versão em Markdown gerada automaticamente a cada aula, com sumário em `livro/SUMARIO.md`.

## Convenções de Código

- **Linguagem**: Python 3.10+
- **Bibliotecas principais**: `numpy`, `pandas`, `matplotlib`, `seaborn`, `scikit-learn`, `requests`
- Scripts ficam em `scripts/`, notebooks em `notebooks/`
- Todo script deve poder ser executado de forma independente com `python scripts/<arquivo>.py`

### Padrão de Comentários
Cada bloco de código deve ser precedido por um comentário explicando o **porquê**, não apenas o **o quê**:
```python
# Usamos uma lista por comprensão porque é mais concisa e eficiente
# do que um loop for convencional para transformações simples.
quadrados = [x**2 for x in range(10)]
```

### Padrão de Seções nos Scripts
```python
# ============================================================
# MÓDULO X — Nome do Módulo
# Python do Zero ao Profissional
# ============================================================

# ------------------------------------------------------------
# 1. Título da Seção
# ------------------------------------------------------------
```

## Estilo de Ensino

Ao gerar qualquer conteúdo neste repositório, siga sempre esta sequência:
1. **Intuição** — Explique o conceito em linguagem simples, sem jargão
2. **Teoria** — Apresente a sintaxe formal e as regras do conceito
3. **Exemplo manual** — Trace a execução passo a passo "na cabeça"
4. **Código Python** — Implemente com comentários pedagógicos
5. **Visualização** — Nos módulos de DS (7–10), sempre gere um gráfico ilustrativo

## Diretrizes Gerais

- Prefira **clareza sobre brevidade** — o código deve ser legível por um iniciante
- Vincule sempre cada conceito a uma **aplicação prática no mundo real**
- Use **exemplos com dados do cotidiano** (lista de compras, notas de alunos, preços de produtos)
- Ao apresentar novos conceitos, compare com algo que o aluno já sabe
- Após cada tópico, inclua uma seção `# EXERCÍCIOS` com 3 a 5 desafios práticos
