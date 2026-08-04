# Projeto 06 — Jogo da Forca

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivo sugerido:** `forca.py`

---

## Objetivo

O jogo final do módulo. Ele junta tudo: strings, listas, laços, condições e funções.
O computador sorteia uma palavra e o jogador tenta adivinhar letra por letra.

---

## Requisitos

- [ ] Sortear uma palavra de uma lista
- [ ] Mostrar a palavra escondida com `_` no lugar das letras não descobertas
- [ ] Ler uma letra por vez
- [ ] Revelar **todas** as ocorrências da letra quando ela estiver na palavra
- [ ] Contar os erros e permitir no máximo 6
- [ ] Mostrar as letras já tentadas
- [ ] Avisar quando a letra já foi tentada (e não contar como erro)
- [ ] Ganhar ao descobrir a palavra inteira; perder ao chegar em 6 erros
- [ ] Revelar a palavra ao perder

---

## Passo a passo sugerido

Este é o maior projeto até aqui. **Não tente fazer tudo de uma vez.** Siga esta ordem:

1. Sorteie a palavra e imprima ela (temporariamente) para testar.
2. Faça a função `mostrar_palavra(palavra, letras_acertadas)` que devolve `"_ _ t _ _"`. Teste isoladamente.
3. Leia uma letra e verifique se está na palavra com o operador `in`.
4. Guarde as letras tentadas numa lista (ou `set`).
5. Faça o laço principal com o contador de erros.
6. Adicione as condições de vitória e derrota.
7. Por último, o boneco da forca em ASCII.

---

## Exemplo de uso

```
=== JOGO DA FORCA ===

Palavra: _ _ _ _ _ _
Erros: 0/6 | Letras tentadas: nenhuma

Digite uma letra: a
Boa! A letra "a" está na palavra.

Palavra: _ _ _ a _ a
Erros: 0/6 | Letras tentadas: a

Digite uma letra: e
Que pena! A letra "e" não está na palavra.

Palavra: _ _ _ a _ a
Erros: 1/6 | Letras tentadas: a, e

Digite uma letra: b
Boa! A letra "b" está na palavra.

Palavra: b a _ a _ a

...

Palavra: b a n a n a
Parabéns! Você acertou a palavra "banana" com 1 erro.
```

---

## Conceitos que você vai praticar

- Strings: percorrer com `for`, o operador `in`, `.lower()`
- Listas e `set` (conjunto sem repetição)
- Funções que constroem e retornam texto
- Laços com múltiplas condições de parada
- `"".join()` para juntar caracteres

---

## Dicas

```python
PALAVRAS = ["python", "banana", "computador", "teclado", "programa"]
palavra = random.choice(PALAVRAS)

# montar a exibição
def mostrar_palavra(palavra, acertadas):
    resultado = ""
    for letra in palavra:
        if letra in acertadas:
            resultado += letra + " "
        else:
            resultado += "_ "
    return resultado.strip()

# set não permite repetição - perfeito para letras tentadas
tentadas = set()
tentadas.add("a")
tentadas.add("a")   # continua com só um "a"

# verificar vitória: todas as letras da palavra foram acertadas?
if all(letra in acertadas for letra in palavra):
    print("Ganhou!")
```

### Boneco da forca (opcional, para o desafio)

```python
BONECOS = [
    "  +---+\n      |\n      |\n      |\n     ===",
    "  +---+\n  O   |\n      |\n      |\n     ===",
    "  +---+\n  O   |\n  |   |\n      |\n     ===",
    "  +---+\n  O   |\n /|   |\n      |\n     ===",
    "  +---+\n  O   |\n /|\\  |\n      |\n     ===",
    "  +---+\n  O   |\n /|\\  |\n /    |\n     ===",
    "  +---+\n  O   |\n /|\\  |\n / \\  |\n     ===",
]
print(BONECOS[erros])
```

---

## Desafios extras

- [ ] Desenhar o boneco da forca a cada erro
- [ ] Adicionar categorias de palavras (frutas, animais, países) e deixar o jogador escolher
- [ ] Aceitar o palpite da palavra inteira (errar custa 2 erros)
- [ ] Tratar acentos: quem digita `a` acerta o `á`
- [ ] Ler a lista de palavras de um arquivo `.txt` — isso é uma prévia do [Módulo 02](../../02-manipulacao-de-dados/)
- [ ] Contar pontos: quanto menos erros, mais pontos
