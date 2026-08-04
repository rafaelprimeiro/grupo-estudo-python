# Projeto 01 — Primeiros Testes com pytest

**Dificuldade:** ⭐⭐☆☆☆
**Alvo:** os projetos do [Módulo 01](../../01-logica-de-programacao/)

---

## Objetivo

Escrever seus primeiros testes automatizados, em cima de código que você já conhece bem:
a calculadora e o conversor de temperatura.

---

## ⚠ Você provavelmente vai precisar refatorar antes

Se o seu código do Módulo 01 estava assim:

```python
def calcular():
    a = float(input("Primeiro número: "))
    b = float(input("Segundo número: "))
    print(f"Resultado: {a + b}")
```

**Isso não é testável.** O teste não consegue digitar no `input` nem ler o `print`.

O primeiro trabalho é separar:

```python
# calculadora.py — a lógica, testável
def somar(a: float, b: float) -> float:
    return a + b

def dividir(a: float, b: float) -> float:
    if b == 0:
        raise ZeroDivisionError("Não é possível dividir por zero.")
    return a / b


# main.py — a interface, não testada
def menu():
    a = float(input("Primeiro número: "))
    b = float(input("Segundo número: "))
    print(f"Resultado: {somar(a, b)}")
```

> **Esta é a lição mais importante do módulo:** código difícil de testar quase sempre
> é código mal organizado. Testes não são só sobre encontrar bugs — eles te forçam
> a escrever código melhor.

---

## Estrutura de pastas

```
01-primeiros-testes-pytest/
├── calculadora.py
├── temperatura.py
└── tests/
    ├── test_calculadora.py
    └── test_temperatura.py
```

Rode `pytest` na pasta do projeto.

---

## Requisitos

- [ ] Refatorar a calculadora separando lógica de interface
- [ ] Testar cada operação com valores positivos, negativos e zero
- [ ] Testar que dividir por zero levanta `ZeroDivisionError`
- [ ] Testar as quatro conversões de temperatura
- [ ] Usar `pytest.approx` nas comparações com decimais
- [ ] Usar `@pytest.mark.parametrize` em pelo menos um teste
- [ ] Todos os testes passando com `pytest -v`
- [ ] Escrever um teste que **falha de propósito** e ver a saída do pytest

---

## Testes de exemplo

```python
import pytest
from calculadora import somar, subtrair, multiplicar, dividir


def test_somar_positivos():
    assert somar(2, 3) == 5


def test_somar_negativos():
    assert somar(-2, -3) == -5


def test_somar_com_zero():
    assert somar(5, 0) == 5


@pytest.mark.parametrize("a, b, esperado", [
    (10, 2, 5),
    (7, 2, 3.5),
    (-10, 2, -5),
    (0, 5, 0),
])
def test_dividir(a, b, esperado):
    assert dividir(a, b) == pytest.approx(esperado)


def test_dividir_por_zero_levanta_erro():
    with pytest.raises(ZeroDivisionError):
        dividir(10, 0)


def test_mensagem_do_erro_de_divisao():
    with pytest.raises(ZeroDivisionError, match="dividir por zero"):
        dividir(10, 0)


def test_soma_com_decimais():
    # 0.1 + 0.2 == 0.30000000000000004 em ponto flutuante!
    assert somar(0.1, 0.2) == pytest.approx(0.3)
```

---

## Lendo a saída de uma falha

Quebre um teste de propósito e leia com atenção:

```
========================= FAILURES =========================
_________________ test_somar_positivos _____________________

    def test_somar_positivos():
>       assert somar(2, 3) == 6
E       assert 5 == 6
E        +  where 5 = somar(2, 3)

tests/test_calculadora.py:6: AssertionError
=================== short test summary =====================
FAILED tests/test_calculadora.py::test_somar_positivos - assert 5 == 6
1 failed, 8 passed in 0.03s
```

O pytest mostra o valor de cada lado da comparação. É por isso que você usa `assert` simples
em vez de `assertEqual` — a mensagem já vem pronta.

---

## Exemplo de execução

```
$ pytest -v

tests/test_calculadora.py::test_somar_positivos PASSED           [ 11%]
tests/test_calculadora.py::test_somar_negativos PASSED           [ 22%]
tests/test_calculadora.py::test_dividir[10-2-5] PASSED           [ 33%]
tests/test_calculadora.py::test_dividir[7-2-3.5] PASSED          [ 44%]
tests/test_calculadora.py::test_dividir[-10-2--5] PASSED         [ 55%]
tests/test_calculadora.py::test_dividir_por_zero PASSED          [ 66%]
tests/test_temperatura.py::test_celsius_fahrenheit PASSED        [ 77%]
tests/test_temperatura.py::test_zero_absoluto PASSED             [ 88%]
tests/test_temperatura.py::test_ida_e_volta PASSED               [100%]

========================= 9 passed in 0.04s =========================
```

---

## Conceitos que você vai praticar

- Estrutura e convenções do pytest
- `assert` e o que o pytest faz com ele
- `pytest.raises` e `match`
- `pytest.approx` para decimais
- `parametrize`
- Refatorar separando lógica de I/O

---

## Desafios extras

- [ ] Testar o jogo de adivinhar (dica: extraia a função `avaliar_palpite(palpite, secreto)`)
- [ ] Testar `quem_ganhou()` do pedra-papel-tesoura nos 9 casos possíveis
- [ ] Testar a função `mostrar_palavra()` do jogo da forca
- [ ] Teste de ida e volta: `fahrenheit_para_celsius(celsius_para_fahrenheit(x)) == x`
- [ ] Adicionar um `pytest.ini` configurando as opções padrão
- [ ] Rodar os testes automaticamente ao salvar (`pip install pytest-watch`, comando `ptw`)
