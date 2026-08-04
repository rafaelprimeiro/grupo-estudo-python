# Projeto 02 — Testes Unitários das Classes

**Dificuldade:** ⭐⭐⭐☆☆
**Alvo:** o [sistema bancário](../../03-orientacao-a-objetos/01-sistema-bancario/) e a
[biblioteca](../../03-orientacao-a-objetos/02-biblioteca/) do Módulo 03

---

## Objetivo

Testar objetos com estado. É diferente de testar funções puras: agora você precisa **preparar
um cenário**, executar uma ação e verificar que o estado mudou como deveria.

---

## Requisitos

### Sistema bancário
- [ ] Depósito aumenta o saldo
- [ ] Depósito de valor zero ou negativo levanta `ValueError`
- [ ] Saque diminui o saldo
- [ ] Saque maior que o saldo levanta `ValueError`
- [ ] Saque recusado **não altera** o saldo (importantíssimo!)
- [ ] Conta corrente permite sacar dentro do limite
- [ ] Conta corrente recusa saque acima de saldo + limite
- [ ] Poupança **não** permite saldo negativo
- [ ] Toda operação bem-sucedida entra no histórico
- [ ] Transferência debita da origem e credita no destino
- [ ] Transferência que falha não altera **nenhuma** das duas contas

### Biblioteca
- [ ] Empréstimo marca o item como indisponível
- [ ] Não é possível emprestar item indisponível
- [ ] Usuário com 3 empréstimos ativos não pega o quarto
- [ ] Devolução no prazo não gera multa
- [ ] Devolução atrasada gera multa proporcional aos dias
- [ ] Cada tipo de item tem seu prazo (livro 14, revista 7, DVD 3)

---

## Fixtures — o cenário de cada teste

```python
# tests/conftest.py
import pytest
from conta import ContaCorrente, ContaPoupanca


@pytest.fixture
def conta_zerada():
    return ContaCorrente("0001", "Ana", saldo_inicial=0, limite=500)


@pytest.fixture
def conta_com_saldo():
    return ContaCorrente("0002", "Bruno", saldo_inicial=1000, limite=500)


@pytest.fixture
def poupanca():
    return ContaPoupanca("0003", "Carla", saldo_inicial=1000)
```

Fixtures no `conftest.py` ficam disponíveis para todos os arquivos de teste automaticamente,
sem `import`.

---

## Os testes

```python
import pytest


class TestDeposito:
    def test_deposito_aumenta_saldo(self, conta_zerada):
        conta_zerada.depositar(100)
        assert conta_zerada.saldo == 100

    def test_depositos_acumulam(self, conta_zerada):
        conta_zerada.depositar(100)
        conta_zerada.depositar(50)
        assert conta_zerada.saldo == 150

    @pytest.mark.parametrize("valor", [0, -1, -100])
    def test_deposito_invalido_levanta_erro(self, conta_zerada, valor):
        with pytest.raises(ValueError):
            conta_zerada.depositar(valor)

    def test_deposito_invalido_nao_altera_saldo(self, conta_com_saldo):
        saldo_antes = conta_com_saldo.saldo
        with pytest.raises(ValueError):
            conta_com_saldo.depositar(-50)
        assert conta_com_saldo.saldo == saldo_antes      # <- o que realmente importa


class TestSaque:
    def test_saque_diminui_saldo(self, conta_com_saldo):
        conta_com_saldo.sacar(300)
        assert conta_com_saldo.saldo == 700

    def test_saque_dentro_do_limite(self, conta_com_saldo):
        conta_com_saldo.sacar(1400)          # 1000 de saldo + 400 do limite
        assert conta_com_saldo.saldo == -400

    def test_saque_acima_do_limite_recusado(self, conta_com_saldo):
        with pytest.raises(ValueError, match="insuficiente"):
            conta_com_saldo.sacar(1600)

    def test_poupanca_nao_aceita_saldo_negativo(self, poupanca):
        with pytest.raises(ValueError):
            poupanca.sacar(1001)


class TestEncapsulamento:
    def test_saldo_nao_pode_ser_alterado_diretamente(self, conta_com_saldo):
        with pytest.raises(AttributeError):
            conta_com_saldo.saldo = 999999


class TestTransferencia:
    def test_transferencia_move_o_valor(self, conta_com_saldo, conta_zerada):
        banco.transferir(conta_com_saldo, conta_zerada, 400)
        assert conta_com_saldo.saldo == 600
        assert conta_zerada.saldo == 400

    def test_transferencia_falha_nao_altera_nada(self, conta_com_saldo, conta_zerada):
        antes_origem = conta_com_saldo.saldo
        antes_destino = conta_zerada.saldo

        with pytest.raises(ValueError):
            banco.transferir(conta_com_saldo, conta_zerada, 999999)

        assert conta_com_saldo.saldo == antes_origem
        assert conta_zerada.saldo == antes_destino
```

Agrupar em classes `Test*` organiza a saída e permite rodar um grupo só:
`pytest -k TestSaque`.

---

## Testando código que depende de datas

A biblioteca calcula multa comparando com "hoje". Como testar um atraso de 5 dias
sem esperar 5 dias? **Injete a data:**

```python
# ❌ difícil de testar - a data está grudada no método
class Emprestimo:
    def dias_de_atraso(self):
        return (date.today() - self.data_prevista).days

# ✅ testável - a data vira parâmetro com padrão
class Emprestimo:
    def dias_de_atraso(self, hoje=None):
        hoje = hoje or date.today()
        return max(0, (hoje - self.data_prevista).days)
```

```python
def test_multa_de_cinco_dias_de_atraso():
    emprestimo = Emprestimo(livro, usuario, data_emprestimo=date(2026, 8, 1))
    # data prevista: 15/08. Simulamos que hoje é 20/08.
    assert emprestimo.calcular_multa(hoje=date(2026, 8, 20)) == 5.00


def test_devolucao_no_prazo_nao_tem_multa():
    emprestimo = Emprestimo(livro, usuario, data_emprestimo=date(2026, 8, 1))
    assert emprestimo.calcular_multa(hoje=date(2026, 8, 10)) == 0
```

> Esse padrão — **passar a dependência em vez de buscá-la** — chama-se injeção de dependência.
> É a técnica mais útil para tornar código testável, e você vai reencontrá-la no próximo projeto.

---

## Conceitos que você vai praticar

- Fixtures e `conftest.py`
- Testar estado antes e depois da ação
- Testar que uma operação **falhou sem efeito colateral**
- Agrupar testes em classes
- `parametrize` com fixtures
- Injeção de dependência para controlar datas

---

## Desafios extras

- [ ] Testar o RPG: dano calculado, morte ao zerar a vida, mago sem mana
- [ ] Testar o jogo de cartas: baralho tem 52 cartas únicas, `__lt__` ordena certo, Ás vale 1 ou 11
- [ ] Fixture com escopo de módulo (`@pytest.fixture(scope="module")`) e entender a diferença
- [ ] `pytest.mark.slow` marcando testes lentos e pulando com `-m "not slow"`
- [ ] Testar o sistema de hotel: sobreposição de datas nos 5 casos possíveis
- [ ] Escrever primeiro o teste, depois o código (TDD) para uma funcionalidade nova
