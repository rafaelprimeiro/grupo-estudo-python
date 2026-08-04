# Projeto 05 — Jogo de Cartas

**Dificuldade:** ⭐⭐⭐⭐☆
**Arquivos sugeridos:** `main.py`, `baralho.py`, `jogo.py`

---

## Objetivo

Modelar um baralho de 52 cartas e implementar pelo menos um jogo completo (sugestão: **Blackjack / 21**).

Este projeto fecha o módulo ensinando os **métodos especiais** (`__str__`, `__eq__`, `__lt__`, `__len__`),
que fazem seus objetos se comportarem como tipos nativos do Python.

---

## Classes que você vai criar

```
Carta
├── valor ("A", "2".."10", "J", "Q", "K"), naipe ("♠","♥","♦","♣")
├── __str__()  -> "A♠"
├── __eq__()   -> comparar cartas com ==
├── __lt__()   -> comparar cartas com <  (habilita sorted())
└── pontos()   -> valor numérico no jogo

Baralho
├── cartas (as 52)
├── embaralhar()
├── comprar(n=1)
├── __len__()  -> len(baralho) funciona
└── esta_vazio()

Mao
├── cartas
├── adicionar(carta)
├── pontuacao()
└── estourou()

Jogador
├── nome, mao, fichas
└── apostar(valor)

JogoBlackjack
├── baralho, jogador, dealer
├── distribuir_inicial()
├── turno_jogador()   -> pedir carta ou parar
├── turno_dealer()    -> compra até 17
└── determinar_vencedor()
```

---

## Requisitos

- [ ] Baralho completo com 52 cartas geradas automaticamente (nada de digitar uma por uma)
- [ ] Embaralhar
- [ ] Comprar cartas, removendo do baralho
- [ ] `__str__` fazendo `print(carta)` mostrar `"A♠"`
- [ ] `__lt__` fazendo `sorted(cartas)` funcionar
- [ ] `__len__` fazendo `len(baralho)` funcionar
- [ ] Jogo do 21 completo: distribuir, pedir/parar, dealer automático, apurar vencedor
- [ ] Ás valendo 1 ou 11 (o que for melhor para a mão)
- [ ] Sistema de fichas e apostas

---

## Gerando o baralho sem repetição de código

```python
NAIPES = ["♠", "♥", "♦", "♣"]
VALORES = ["A", "2", "3", "4", "5", "6", "7", "8", "9", "10", "J", "Q", "K"]

class Baralho:
    def __init__(self):
        self.cartas = [Carta(v, n) for n in NAIPES for v in VALORES]

    def embaralhar(self):
        random.shuffle(self.cartas)

    def comprar(self, quantidade=1):
        if len(self.cartas) < quantidade:
            raise ValueError("Não há cartas suficientes no baralho.")
        return [self.cartas.pop() for _ in range(quantidade)]

    def __len__(self):
        return len(self.cartas)
```

Esse `for n in NAIPES for v in VALORES` aninhado gera as 52 combinações numa linha só.

---

## Métodos especiais (dunder methods)

```python
class Carta:
    ORDEM = {"A": 14, "K": 13, "Q": 12, "J": 11, "10": 10, "9": 9,
             "8": 8, "7": 7, "6": 6, "5": 5, "4": 4, "3": 3, "2": 2}

    def __init__(self, valor, naipe):
        self.valor = valor
        self.naipe = naipe

    def __str__(self):
        return f"{self.valor}{self.naipe}"

    def __repr__(self):          # como aparece dentro de uma lista
        return self.__str__()

    def __eq__(self, outra):
        return self.valor == outra.valor

    def __lt__(self, outra):     # habilita <, sorted(), min(), max()
        return Carta.ORDEM[self.valor] < Carta.ORDEM[outra.valor]


mao = [Carta("K", "♥"), Carta("3", "♠"), Carta("A", "♦")]
print(sorted(mao))        # [3♠, K♥, A♦]  <- funciona por causa do __lt__
print(max(mao))           # A♦
```

---

## A regra do Ás no 21

O Ás vale 11, a não ser que isso estoure os 21 — aí vale 1.

```python
def pontuacao(self):
    total = 0
    ases = 0
    for carta in self.cartas:
        if carta.valor == "A":
            ases += 1
            total += 11
        elif carta.valor in ("J", "Q", "K"):
            total += 10
        else:
            total += int(carta.valor)

    while total > 21 and ases > 0:    # rebaixa os ases um a um
        total -= 10
        ases -= 1
    return total
```

---

## Passo a passo sugerido

1. `Carta` com `__str__`. Imprima uma.
2. `Baralho` gerando as 52 cartas. Confira: `len(baralho) == 52`.
3. Embaralhar e comprar.
4. `Mao` com `pontuacao()` — teste a regra do Ás isoladamente.
5. Rodada completa do 21.
6. Apostas e fichas.

---

## Exemplo de uso

```
=== BLACKJACK ===
Fichas: 100

Aposta: 20

Suas cartas:    K♥  7♠      (17 pontos)
Dealer mostra:  9♦  [??]

(1) Pedir carta  (2) Parar: 2

Dealer revela:  9♦  6♣      (15 pontos)
Dealer compra:  8♥          (23 pontos)

💥 Dealer estourou! Você venceu!
+20 fichas  |  Total: 120

Jogar de novo? (s/n):
```

---

## Conceitos que você vai praticar

- Métodos especiais: `__str__`, `__repr__`, `__eq__`, `__lt__`, `__len__`
- List comprehension aninhada
- `random.shuffle()` e `list.pop()`
- Coleções de objetos (uma lista de `Carta`)
- Regras condicionais complexas (o Ás)
- Turnos e estado de jogo

---

## Desafios extras

- [ ] Implementar o **Truco** ou o **Buraco** (bem mais complexo, ótimo desafio)
- [ ] Jogo da memória com cartas viradas
- [ ] Blackjack com múltiplos jogadores
- [ ] Regras avançadas do 21: dobrar aposta, dividir par (split)
- [ ] Blackjack (21 nas duas primeiras cartas) pagando 1.5×
- [ ] Contador de cartas mostrando a probabilidade de estourar
- [ ] Arte ASCII das cartas em vez de texto simples
