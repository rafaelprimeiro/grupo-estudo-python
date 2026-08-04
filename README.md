# Guia de Estudo de Python

Um roteiro prático para aprender Python do zero até conseguir construir aplicações completas.
A ideia é simples: **cada pasta é um passo, cada subpasta é um projeto para você codar do zero.**

Não existe pressa. O que existe é constância: melhor 40 minutos por dia do que 6 horas no domingo.

---

## Como usar este repositório

1. Entre na pasta `01-logica-de-programacao` e leia o `README.md` dela.
2. Faça os projetos **na ordem**. Cada projeto tem seu próprio `README.md` com o que construir.
3. Só avance de módulo quando conseguir refazer pelo menos 2 projetos do módulo atual **sem consultar nada**.
4. Escreva o código você mesmo. Copiar e colar de IA ou do YouTube parece produtivo, mas não gruda.

> Regra de ouro: se travar por mais de 30 minutos, procure ajuda ou dica.
> Travar 30 minutos ensina. Travar 4 horas desanima.

---

## Preparando o ambiente

Você precisa do Python 3.10 ou superior. Confira no terminal:

```bash
python3 --version
```

Se não tiver, baixe em [python.org/downloads](https://www.python.org/downloads/).

Editor recomendado: [VS Code](https://code.visualstudio.com/) com a extensão oficial **Python** da Microsoft.

### Ambiente virtual (venv)

A partir do módulo 04 você vai instalar bibliotecas. Sempre faça isso dentro de um ambiente virtual,
que é uma "caixinha" de dependências separada por projeto:

```bash
# dentro da pasta do projeto
python3 -m venv .venv

# ativar (macOS / Linux)
source .venv/bin/activate

# ativar (Windows PowerShell)
.venv\Scripts\Activate.ps1

# instalar uma biblioteca
pip install requests

# salvar as dependências do projeto
pip freeze > requirements.txt

# sair do ambiente
deactivate
```

Quando o venv está ativo, aparece `(.venv)` no início da linha do terminal.

### Rodando um programa

```bash
python3 main.py
```

---

## A grade de estudo

| # | Módulo | Tempo estimado | O que você vai conseguir fazer no final |
|---|--------|----------------|------------------------------------------|
| [01](01-logica-de-programacao/) | Lógica de programação | 1–2 semanas | Resolver problemas com variáveis, condições, laços e funções |
| [02](02-manipulacao-de-dados/) | Manipulação de dados | 2 semanas | Guardar e ler dados em listas, dicionários, JSON e CSV |
| [03](03-orientacao-a-objetos/) | Orientação a objetos | 2–3 semanas | Modelar sistemas com classes, herança e encapsulamento |
| [04](04-consumindo-apis/) | Consumindo APIs | 1–2 semanas | Buscar dados reais na internet |
| [05](05-banco-de-dados/) | Banco de dados | 2 semanas | Guardar dados de verdade com SQL, SQLite e PostgreSQL |
| [06](06-automatizacao/) | Automatização | 1–2 semanas | Automatizar tarefas chatas do dia a dia |
| [07](07-web/) | Web | 3–4 semanas | Construir uma API REST completa com FastAPI |
| [08](08-testes/) | Testes | 1–2 semanas | Garantir que seu código funciona com pytest |

Total: aproximadamente **4 a 5 meses** em ritmo tranquilo.

---

## Estrutura das pastas

```
01-logica-de-programacao/
├── README.md              <- o que estudar neste módulo
├── 01-calculadora/
│   └── README.md          <- o que construir neste projeto (seu código vai aqui)
├── 02-conversor-de-temperatura/
└── ...
```

Cada `README.md` de projeto tem sempre a mesma estrutura:

- **Objetivo** — o que o programa precisa fazer
- **Requisitos** — a lista do que é obrigatório entregar
- **Passo a passo sugerido** — por onde começar quando bater o branco
- **Exemplo de uso** — como deve ficar rodando no terminal
- **Conceitos que você vai praticar**
- **Desafios extras** — para quando quiser ir além
- **Checklist** — marque `[x]` quando terminar

---

## Dicas que valem mais que qualquer tutorial

- **Erros são normais.** Leia a mensagem de erro **de baixo para cima**: a última linha diz o que aconteceu.
- **Use `print()` sem medo.** Não sabe o que tem numa variável? Imprima ela.
- **Faça pequeno primeiro.** Um programa que soma dois números funcionando vale mais que uma calculadora completa quebrada.
- **Commit sempre.** Se estiver usando Git, salve o progresso a cada projeto terminado.
- **Documentação oficial** ([docs.python.org/pt-br](https://docs.python.org/pt-br/3/)) é chata no começo e indispensável depois.

---

## Como saber que você terminou um projeto

Um projeto está pronto quando:

1. Ele roda sem erro do começo ao fim.
2. Ele não quebra quando você digita algo errado de propósito (letra onde pede número, campo vazio, etc.).
3. Você consegue explicar em voz alta o que cada função faz.

Se os três forem verdade, marque o checklist e siga para o próximo.

Bons estudos. 🐍
