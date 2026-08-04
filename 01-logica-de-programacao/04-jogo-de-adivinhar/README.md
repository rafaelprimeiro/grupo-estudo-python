# Projeto 04 — Jogo de Adivinhar um Número

**Dificuldade:** ⭐⭐☆☆☆
**Arquivo sugerido:** `adivinhar.py`

---

## Objetivo

O computador sorteia um número secreto de 1 a 100 e o jogador tenta descobrir qual é.
A cada tentativa o programa dá uma pista: "é maior" ou "é menor".

---

## Requisitos

- [ ] Sortear um número aleatório entre 1 e 100
- [ ] Ler os palpites do jogador em um laço
- [ ] Dar a pista "maior" ou "menor" a cada palpite errado
- [ ] Contar quantas tentativas o jogador usou
- [ ] Parar e parabenizar quando acertar
- [ ] Não quebrar se o jogador digitar algo que não é número

---

## Passo a passo sugerido

1. Aprenda a sortear: `import random` e `numero = random.randint(1, 100)`.
2. **Para testar, imprima o número secreto no começo.** Apague esse `print` só no final.
3. Faça um palpite só, com `if` comparando maior/menor/igual.
4. Coloque num `while True` e use `break` quando acertar.
5. Adicione o contador de tentativas.
6. Adicione a validação da entrada.

---

## Exemplo de uso

```
=== ADIVINHE O NÚMERO ===
Pensei em um número de 1 a 100. Tente adivinhar!

Palpite: 50
É maior que 50!

Palpite: 75
É menor que 75!

Palpite: 62
É maior que 62!

Palpite: 68
Acertou! O número era 68.
Você usou 4 tentativas. Mandou bem!
```

---

## Conceitos que você vai praticar

- Módulo `random`
- Laço `while` com `break`
- Comparações (`<`, `>`, `==`)
- Acumulador (contador de tentativas)
- Validação de entrada

---

## Dicas

```python
import random

secreto = random.randint(1, 100)   # inclui o 1 e o 100

# laço infinito controlado por break
while True:
    palpite = int(input("Palpite: "))
    if palpite == secreto:
        print("Acertou!")
        break
```

Para validar a entrada sem quebrar:

```python
entrada = input("Palpite: ")
if not entrada.isdigit():
    print("Digite apenas números!")
    continue     # volta pro início do laço
palpite = int(entrada)
```

---

## Desafios extras

- [ ] Limitar em 10 tentativas — se acabar, o jogador perde e o número é revelado
- [ ] Adicionar níveis de dificuldade: fácil (1–50), médio (1–100), difícil (1–500)
- [ ] Perguntar se quer jogar de novo ao terminar
- [ ] Guardar o recorde (menor número de tentativas) da sessão
- [ ] **Inverter os papéis:** você pensa no número e o computador adivinha.
      Dica: ele deve sempre chutar o meio do intervalo (busca binária) e acerta em no máximo 7 tentativas
