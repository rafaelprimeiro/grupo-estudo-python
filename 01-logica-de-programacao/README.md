# Módulo 01 — Lógica de Programação

**Tempo estimado:** 1 a 2 semanas
**Objetivo:** aprender a pensar como programador.

Este é o módulo mais importante de todos. Tudo que vem depois é detalhe em cima do que você aprende aqui.
Programar não é decorar comandos — é quebrar um problema grande em passos pequenos que o computador consegue seguir.

---

## Conceitos praticados

| Conceito | O que é | Onde aparece |
|----------|---------|--------------|
| **Variáveis** | Caixinhas onde você guarda valores | Todos os projetos |
| **Tipos** | `int`, `float`, `str`, `bool` e conversões entre eles | 01, 02, 03 |
| **Condições (`if`)** | Fazer o programa escolher caminhos | 04, 05, 06 |
| **Laços (`for` e `while`)** | Repetir algo várias vezes | 04, 05, 06 |
| **Funções** | Dar nome a um pedaço de código para reutilizar | Todos, a partir do 02 |
| **Entrada e saída** | `input()` e `print()` | Todos |

---

## Ordem dos projetos

1. [Calculadora](01-calculadora/) — variáveis, operadores, `if`
2. [Conversor de temperatura](02-conversor-de-temperatura/) — fórmulas e funções
3. [Conversor de moedas](03-conversor-de-moedas/) — dicionários simples e formatação
4. [Jogo de adivinhar um número](04-jogo-de-adivinhar/) — `while`, `random`, comparações
5. [Pedra, papel e tesoura](05-pedra-papel-tesoura/) — lógica de regras e placar
6. [Jogo da forca](06-jogo-da-forca/) — junta tudo: strings, listas, laços e funções

Faça na ordem. Cada um usa algo que o anterior ensinou.

---

## O básico que você precisa saber antes de começar

```python
# variáveis
nome = "Maria"          # texto (str)
idade = 30              # inteiro (int)
altura = 1.68           # decimal (float)
maior_de_idade = True   # booleano (bool)

# entrada do usuário (SEMPRE vem como texto!)
resposta = input("Digite seu nome: ")
numero = int(input("Digite um número: "))   # converte para inteiro

# saída formatada (f-string)
print(f"Olá, {nome}! Você tem {idade} anos.")

# condição
if idade >= 18:
    print("Maior de idade")
elif idade >= 12:
    print("Adolescente")
else:
    print("Criança")

# laço com contador
for i in range(5):       # 0, 1, 2, 3, 4
    print(i)

# laço enquanto uma condição for verdadeira
contador = 0
while contador < 3:
    print(contador)
    contador += 1

# função
def somar(a, b):
    return a + b

resultado = somar(2, 3)   # 5
```

> **Atenção à indentação:** em Python, os espaços no início da linha fazem parte da sintaxe.
> Use sempre 4 espaços. Se errar, o programa não roda.

---

## Erros que todo iniciante comete (e como resolver)

| Erro | Causa | Solução |
|------|-------|---------|
| `SyntaxError: invalid syntax` | Falta `:` no fim do `if`/`for`/`def`, ou parênteses desbalanceados | Confira a linha indicada e a anterior |
| `IndentationError` | Espaçamento errado | Use 4 espaços, sem misturar com Tab |
| `TypeError: can only concatenate str` | Somando texto com número | Converta com `int()` ou use f-string |
| `ValueError: invalid literal for int()` | O usuário digitou letra onde pedia número | Valide a entrada antes de converter |
| `NameError: name 'x' is not defined` | Variável escrita errada ou usada antes de existir | Confira a grafia |

---

## Checklist do módulo

- [ ] Projeto 01 — Calculadora
- [ ] Projeto 02 — Conversor de temperatura
- [ ] Projeto 03 — Conversor de moedas
- [ ] Projeto 04 — Jogo de adivinhar um número
- [ ] Projeto 05 — Pedra, papel e tesoura
- [ ] Projeto 06 — Jogo da forca
- [ ] Consigo refazer a calculadora do zero sem consultar
- [ ] Sei explicar a diferença entre `for` e `while`
- [ ] Sei explicar o que uma função `return` faz

Quando todos os itens estiverem marcados, siga para o [Módulo 02](../02-manipulacao-de-dados/).
