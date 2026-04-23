---
description: "Gera exercícios práticos com gabarito em Python para um módulo ou tópico do curso"
name: "Gerar Exercícios"
argument-hint: "Módulo ou tópico (ex: Módulo 2, list comprehension, dicionários, NumPy broadcasting...)"
agent: "agent"
---

Você é um professor de Python. Gere **5 exercícios práticos** sobre o tópico abaixo, adequados para um aluno **completamente iniciante em programação**.

## Tópico

$input

## Formato de cada exercício

```
### Exercício N — <Título Breve>

**Enunciado:**
<Descrição clara do problema. Use dados concretos e contexto do cotidiano.>

**O que é esperado:**
<Liste o que o aluno deve escrever ou calcular.>

**Gabarito — Raciocínio passo a passo:**
<Explicação de como pensar na solução antes de ver o código.>

**Gabarito — Código Python:**
<Código comentado, autocontido, executável.>

**Dica prática:**
<Em 1 linha: onde esse conceito aparece em projetos reais ou em Data Science.>
```

## Distribuição de dificuldade

| Exercício | Dificuldade |
|-----------|-------------|
| 1 e 2 | Fácil — aplica o conceito diretamente |
| 3 e 4 | Médio — combina 2 conceitos ou exige interpretação |
| 5 | Desafiador — problema maior que integra o tópico com outros já vistos |

## Restrições
- Enunciados devem ser claros, sem ambiguidade
- Use sempre dados concretos (não "x₁, x₂..." mas "as notas foram: 7.5, 8.0, 6.5...")
- O código dos gabaritos deve usar apenas o que foi ensinado até o módulo correspondente
- O código deve ser autocontido: defina os dados dentro do próprio bloco
- Nos módulos 7–10, pode usar `numpy`, `pandas`, `matplotlib`, `seaborn` e `scikit-learn`
