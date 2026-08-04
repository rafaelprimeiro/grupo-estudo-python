# Módulo 08 — Testes

**Tempo estimado:** 1 a 2 semanas
**Objetivo:** garantir que seu código funciona — e continua funcionando.

Pouquíssimos iniciantes estudam testes. É exatamente por isso que este módulo faz tanta diferença:
saber escrever testes é o que separa "programa que roda na minha máquina" de "software que outras
pessoas confiam".

---

## Por que testar

Você já testa. Toda vez que roda o programa e digita valores para ver se funciona, isso é um teste —
só que manual, lento e que você refaz do zero a cada alteração.

Testes automatizados são a mesma coisa, escritos uma vez e executados em milissegundos, quantas vezes quiser.

O momento em que a ficha cai é este: você muda uma função, roda `pytest`, e ele aponta que
**outra coisa**, em outro arquivo, quebrou. Sem os testes, você só descobriria isso semanas depois.

---

## Instalando

```bash
pip install pytest pytest-cov httpx
pip freeze > requirements.txt
```

Rodando:

```bash
pytest                    # roda tudo
pytest -v                 # mostra cada teste
pytest -x                 # para no primeiro erro
pytest -k "saque"         # só os testes com "saque" no nome
pytest --cov=app          # com relatório de cobertura
```

---

## O básico

```python
# arquivo: test_calculadora.py
from calculadora import somar, dividir
import pytest


def test_somar_dois_positivos():
    assert somar(2, 3) == 5


def test_somar_com_negativo():
    assert somar(-1, 1) == 0


def test_dividir_por_zero_levanta_erro():
    with pytest.raises(ZeroDivisionError):
        dividir(10, 0)
```

Convenções que o pytest exige (não são opcionais):

- Arquivos: `test_*.py` ou `*_test.py`
- Funções: começam com `test_`
- Classes: começam com `Test` (e sem `__init__`)

---

## A estrutura AAA

Todo bom teste tem três partes:

```python
def test_saque_diminui_o_saldo():
    # ARRANGE — preparar o cenário
    conta = ContaCorrente("0001", "Ana", saldo_inicial=1000)

    # ACT — executar a ação
    conta.sacar(300)

    # ASSERT — verificar o resultado
    assert conta.saldo == 700
```

Um teste testa **uma coisa**. Se você precisa de vários `assert` sem relação entre si,
provavelmente são vários testes.

---

## Nomes de teste são documentação

```python
# ❌ ruim - não diz nada
def test_1(): ...
def test_conta(): ...

# ✅ bom - descreve o comportamento esperado
def test_saque_maior_que_saldo_levanta_erro(): ...
def test_deposito_negativo_e_recusado(): ...
def test_login_com_senha_errada_devolve_401(): ...
```

Quando um teste falha no meio de 200, o nome dele é a primeira coisa que você lê.
Ele deve dizer exatamente o que parou de funcionar.

---

## Fixtures — preparar o cenário sem repetição

```python
import pytest


@pytest.fixture
def conta():
    return ContaCorrente("0001", "Ana", saldo_inicial=1000)


def test_saque(conta):            # o pytest injeta a fixture pelo nome do parâmetro
    conta.sacar(300)
    assert conta.saldo == 700


def test_deposito(conta):         # cada teste recebe uma conta NOVA
    conta.depositar(500)
    assert conta.saldo == 1500
```

Fixtures compartilhadas entre arquivos vão em `conftest.py`, na raiz de `tests/`.

---

## Testes parametrizados — muitos casos, um teste

```python
@pytest.mark.parametrize("celsius, esperado", [
    (0, 32.0),
    (100, 212.0),
    (37, 98.6),
    (-40, -40.0),
])
def test_conversao_celsius_fahrenheit(celsius, esperado):
    assert celsius_para_fahrenheit(celsius) == pytest.approx(esperado)
```

Isso vira 4 testes independentes. Se o de -40 falhar, os outros três continuam passando
e o relatório aponta exatamente qual caso quebrou.

> Use `pytest.approx` para comparar números decimais. `0.1 + 0.2 == 0.3` é `False` em Python —
> ponto flutuante tem erro de arredondamento.

---

## O que testar primeiro

Você não vai testar tudo, e nem deve. Priorize:

1. **Regras de negócio** — saque, cálculo de multa, desconto. É onde bug custa caro.
2. **Casos de borda** — zero, negativo, vazio, `None`, valor gigante, lista vazia.
3. **Caminhos de erro** — o que deve dar errado *precisa* dar errado.
4. **Bugs que você já encontrou** — antes de corrigir, escreva o teste que reproduz.
   Assim ele nunca volta.

Não vale a pena testar: getters triviais, código de terceiros, o `print` do menu.

---

## Ordem dos projetos

1. [Primeiros testes com pytest](01-primeiros-testes-pytest/) — testar a calculadora do Módulo 01
2. [Testes unitários](02-testes-unitarios/) — testar as classes do Módulo 03
3. [Mock](03-mock/) — testar os clientes de API do Módulo 04 sem internet
4. [Cobertura de testes](04-cobertura-de-testes/) — medir, interpretar e testar a API do Módulo 07

Repare: este módulo não cria projetos novos. Ele **volta** e testa o que você já construiu.
É assim que se aprende teste de verdade — em cima de código que você já entende.

---

## Checklist do módulo

- [ ] Projeto 01 — Primeiros testes
- [ ] Projeto 02 — Testes unitários das classes
- [ ] Projeto 03 — Mock de APIs
- [ ] Projeto 04 — Cobertura e testes de API
- [ ] Sei escrever um teste na estrutura AAA
- [ ] Uso fixtures para não repetir código de preparação
- [ ] Sei testar que uma exceção foi levantada
- [ ] Entendo por que 100% de cobertura não significa código sem bugs
- [ ] Já escrevi um teste que reproduz um bug antes de corrigi-lo

Terminou o módulo 08? Você terminou a grade inteira. Veja as sugestões de próximos passos
no final deste arquivo.
