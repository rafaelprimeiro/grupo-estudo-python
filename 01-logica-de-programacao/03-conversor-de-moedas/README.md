# Projeto 03 — Conversor de Moedas

**Dificuldade:** ⭐⭐☆☆☆
**Arquivo sugerido:** `moedas.py`

---

## Objetivo

Converter valores entre moedas usando cotações **fixas escritas no código**.

> Aqui as cotações são "chumbadas" de propósito. No [Módulo 04](../../04-consumindo-apis/04-cotacao-de-moedas/)
> você vai refazer este mesmo projeto buscando as cotações reais de uma API na internet.
> Comparar as duas versões vai te mostrar exatamente o que uma API resolve.

---

## Requisitos

- [ ] Guardar as cotações num **dicionário**
- [ ] Perguntar o valor, a moeda de origem e a moeda de destino
- [ ] Mostrar o resultado formatado como dinheiro
- [ ] Avisar quando a moeda digitada não existir na tabela
- [ ] Aceitar a moeda em maiúscula ou minúscula (`usd` e `USD` devem funcionar)

---

## Cotações para usar (base: 1 unidade da moeda em Reais)

```python
COTACOES = {
    "BRL": 1.00,
    "USD": 5.40,
    "EUR": 5.85,
    "GBP": 6.90,
    "ARS": 0.0055,
    "JPY": 0.036,
}
```

Para converter de qualquer moeda para qualquer outra, passe pelo Real:

```
valor_em_reais = valor * COTACOES[origem]
resultado      = valor_em_reais / COTACOES[destino]
```

---

## Passo a passo sugerido

1. Crie o dicionário e imprima ele inteiro para ver como fica.
2. Aprenda a pegar um valor: `print(COTACOES["USD"])`.
3. Faça a conversão com valores fixos no código antes de usar `input()`.
4. Adicione a verificação `if moeda not in COTACOES:`.
5. Use `.upper()` na entrada do usuário para aceitar minúsculas.
6. Liste as moedas disponíveis no menu com um `for`.

---

## Exemplo de uso

```
=== CONVERSOR DE MOEDAS ===
Moedas disponíveis: BRL, USD, EUR, GBP, ARS, JPY

Valor a converter: 100
Moeda de origem: usd
Moeda de destino: brl

100.00 USD = 540.00 BRL

Converter outro valor? (s/n): s

Valor a converter: 50
Moeda de origem: eur
Moeda de destino: xyz

Erro: a moeda "XYZ" não existe na tabela.
```

---

## Conceitos que você vai praticar

- Dicionários: criar, acessar, verificar se uma chave existe
- Métodos de string: `.upper()`, `.strip()`
- `for` percorrendo as chaves de um dicionário
- Formatação de valores monetários

---

## Dicas

```python
# limpar espaços e padronizar em maiúsculas
moeda = input("Moeda: ").strip().upper()

# verificar se a chave existe ANTES de acessar
if moeda not in COTACOES:
    print(f'Erro: a moeda "{moeda}" não existe na tabela.')

# listar as opções disponíveis
print("Moedas disponíveis:", ", ".join(COTACOES.keys()))
```

---

## Desafios extras

- [ ] Mostrar quanto vale 1 unidade da moeda de origem na de destino
- [ ] Permitir que o usuário cadastre uma moeda nova durante a execução
- [ ] Formatar no padrão brasileiro: `R$ 1.234,56` em vez de `1234.56`
- [ ] Criar uma tabela mostrando quanto vale R$ 100 em todas as moedas de uma vez
