# Projeto 05 — Pedra, Papel e Tesoura

**Dificuldade:** ⭐⭐☆☆☆
**Arquivo sugerido:** `jokenpo.py`

---

## Objetivo

Jogar pedra, papel e tesoura contra o computador, com placar acumulado.

---

## Requisitos

- [ ] O jogador escolhe pedra, papel ou tesoura
- [ ] O computador escolhe aleatoriamente
- [ ] Mostrar as duas escolhas e quem venceu a rodada
- [ ] Manter o placar: vitórias, derrotas e empates
- [ ] Continuar jogando até o jogador digitar "sair"
- [ ] Mostrar o placar final ao encerrar

---

## As regras

```
pedra   ganha de   tesoura
tesoura ganha de   papel
papel   ganha de   pedra
igual              = empate
```

---

## Passo a passo sugerido

1. Faça o computador escolher: `random.choice(["pedra", "papel", "tesoura"])`.
2. Escreva a função `quem_ganhou(jogador, computador)` que devolve `"jogador"`, `"computador"` ou `"empate"`.
3. Teste essa função com valores fixos, cobrindo os 9 casos possíveis, antes de montar o jogo.
4. Monte o laço principal com o placar.

---

## Exemplo de uso

```
=== PEDRA, PAPEL E TESOURA ===
Digite pedra, papel, tesoura ou "sair"

Sua jogada: pedra
Você: pedra  x  Computador: tesoura
Você venceu esta rodada!
Placar -> Você: 1 | Computador: 0 | Empates: 0

Sua jogada: papel
Você: papel  x  Computador: tesoura
Computador venceu esta rodada!
Placar -> Você: 1 | Computador: 1 | Empates: 0

Sua jogada: sair

=== PLACAR FINAL ===
Vitórias: 1 | Derrotas: 1 | Empates: 0
Foi um empate geral!
```

---

## Conceitos que você vai praticar

- `random.choice()` com listas
- Funções que retornam texto
- Lógica de regras com `if` encadeado
- Acumuladores (contadores de placar)
- Laço com condição de saída

---

## Dica: existe uma forma mais elegante

A versão com `if` gigante funciona, e você **deve** fazer ela primeiro.
Depois que funcionar, tente refazer usando um dicionário de quem ganha de quem:

```python
GANHA_DE = {
    "pedra": "tesoura",
    "tesoura": "papel",
    "papel": "pedra",
}

if GANHA_DE[jogador] == computador:
    return "jogador"
```

Compare os dois códigos. Perceber essa diferença é o começo de escrever código bom.

---

## Desafios extras

- [ ] Jogar melhor de 5: quem chegar a 3 vitórias primeiro vence
- [ ] Aceitar abreviações: `p` para pedra, `pa` para papel, `t` para tesoura
- [ ] Mostrar a porcentagem de vitórias no final
- [ ] Implementar a versão estendida: **pedra, papel, tesoura, lagarto, Spock**
- [ ] Fazer o computador "trapacear": ele repete a jogada que mais te venceu
