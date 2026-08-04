# Projeto 01 — Calculadora

**Dificuldade:** ⭐☆☆☆☆
**Arquivo sugerido:** `calculadora.py`

---

## Objetivo

Criar uma calculadora que roda no terminal, pergunta dois números e uma operação, e mostra o resultado.

---

## Requisitos

- [ ] Perguntar o primeiro número
- [ ] Perguntar a operação (`+`, `-`, `*`, `/`)
- [ ] Perguntar o segundo número
- [ ] Mostrar o resultado formatado
- [ ] Tratar a divisão por zero sem quebrar o programa
- [ ] Perguntar se o usuário quer fazer outra conta e repetir se ele disser que sim

---

## Passo a passo sugerido

1. Comece só somando dois números fixos no código (`a = 10`, `b = 5`). Rode e veja funcionar.
2. Troque os valores fixos por `input()`. Lembre: `input()` devolve **texto**, converta com `float()`.
3. Adicione o `if` para escolher a operação.
4. Adicione a proteção contra divisão por zero.
5. Envolva tudo num `while` para repetir.
6. Por último, separe cada operação em uma função (`somar`, `subtrair`, `multiplicar`, `dividir`).

---

## Exemplo de uso

```
=== CALCULADORA ===
Digite o primeiro número: 10
Digite a operação (+ - * /): /
Digite o segundo número: 4

10.0 / 4.0 = 2.5

Deseja fazer outra conta? (s/n): s

Digite o primeiro número: 8
Digite a operação (+ - * /): /
Digite o segundo número: 0

Erro: não é possível dividir por zero.

Deseja fazer outra conta? (s/n): n
Até mais!
```

---

## Conceitos que você vai praticar

- Variáveis e tipos (`str`, `float`)
- Conversão de tipos: `float("10")`
- `input()` e `print()` com f-strings
- Condições: `if` / `elif` / `else`
- Laço `while`
- Funções com `return`

---

## Dicas

```python
# input SEMPRE devolve texto
numero = float(input("Digite um número: "))

# comparando texto
if operacao == "+":
    ...

# arredondando o resultado para 2 casas
print(f"Resultado: {resultado:.2f}")
```

---

## Desafios extras

- [ ] Adicionar as operações de potência (`**`) e resto da divisão (`%`)
- [ ] Validar a operação: se o usuário digitar `x`, avisar que é inválida e perguntar de novo
- [ ] Não deixar o programa quebrar quando o usuário digitar letra no lugar do número
- [ ] Guardar o histórico das contas numa lista e mostrar tudo ao sair
- [ ] Aceitar a conta inteira numa linha só: `10 + 5`
