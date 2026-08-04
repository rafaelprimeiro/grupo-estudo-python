# Projeto 02 — Conversor de Temperatura

**Dificuldade:** ⭐☆☆☆☆
**Arquivo sugerido:** `temperatura.py`

---

## Objetivo

Converter temperaturas entre Celsius, Fahrenheit e Kelvin.

---

## Requisitos

- [ ] Mostrar um menu com as opções de conversão
- [ ] Ler a temperatura digitada pelo usuário
- [ ] Converter e mostrar o resultado com 1 casa decimal
- [ ] Cada conversão deve estar em uma **função separada**
- [ ] Repetir até o usuário escolher sair

---

## As fórmulas

```
Celsius    -> Fahrenheit :  F = C * 9/5 + 32
Fahrenheit -> Celsius    :  C = (F - 32) * 5/9
Celsius    -> Kelvin     :  K = C + 273.15
Kelvin     -> Celsius    :  C = K - 273.15
```

---

## Passo a passo sugerido

1. Escreva **só** a função `celsius_para_fahrenheit(c)` e teste com `print(celsius_para_fahrenheit(100))`.
   Deve dar `212.0`. Se der, sua função está certa.
2. Escreva as outras funções do mesmo jeito, testando uma por uma.
3. Só depois monte o menu e o `input()`.
4. Junte tudo num `while`.

> Essa ordem — **função primeiro, interface depois** — é como programadores experientes trabalham.
> Acostume-se com ela desde já.

---

## Exemplo de uso

```
=== CONVERSOR DE TEMPERATURA ===
1 - Celsius para Fahrenheit
2 - Fahrenheit para Celsius
3 - Celsius para Kelvin
4 - Kelvin para Celsius
0 - Sair

Escolha uma opção: 1
Digite a temperatura em Celsius: 37

37.0 °C = 98.6 °F

Escolha uma opção: 0
Até mais!
```

---

## Conceitos que você vai praticar

- Funções com parâmetro e `return`
- Operações matemáticas e precedência
- Menu com `if` / `elif`
- Formatação de números: `f"{valor:.1f}"`

---

## Valores para conferir se está certo

| Entrada | Conversão | Resultado esperado |
|---------|-----------|--------------------|
| 0 °C | → °F | 32.0 |
| 100 °C | → °F | 212.0 |
| 98.6 °F | → °C | 37.0 |
| 0 °C | → K | 273.15 |
| 0 K | → °C | -273.15 |

---

## Desafios extras

- [ ] Avisar quando a temperatura for abaixo do zero absoluto (-273.15 °C), que é fisicamente impossível
- [ ] Adicionar uma mensagem contextual: abaixo de 0 °C "congelando", acima de 35 °C "muito quente"
- [ ] Converter Fahrenheit ↔ Kelvin direto, sem passar por Celsius
- [ ] Fazer uma tabela: converter de 0 a 100 °C de 10 em 10 usando `for` e `range`
