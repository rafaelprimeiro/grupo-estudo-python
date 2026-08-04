# Projeto 01 — Sistema Bancário

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivos sugeridos:** `main.py`, `conta.py`, `cliente.py`, `banco.py`

---

## Objetivo

O projeto clássico de OO — e por um bom motivo: dinheiro **exige** encapsulamento.
Ninguém pode alterar um saldo sem passar pelas regras.

---

## Classes que você vai criar

```
Cliente
├── nome, cpf, data_nascimento
└── contas (lista das contas do cliente)

Conta (classe base)
├── numero, agencia, titular, __saldo (privado!)
├── depositar(valor)
├── sacar(valor)
├── extrato()
└── historico (lista de transações)

ContaCorrente(Conta)          ContaPoupanca(Conta)
├── limite_cheque_especial     └── render_juros(taxa)
└── sacar() -> permite usar o limite

Banco
├── clientes, contas
├── criar_conta(), buscar_conta()
└── transferir(origem, destino, valor)
```

---

## Requisitos

- [ ] O saldo deve ser **privado** (`__saldo`) e só acessível por `@property`
- [ ] `depositar()` recusa valores zero ou negativos
- [ ] `sacar()` recusa saque maior que o saldo disponível
- [ ] `ContaCorrente` permite sacar usando o cheque especial
- [ ] `ContaPoupanca` tem rendimento de juros e **não** tem cheque especial
- [ ] Toda operação entra no histórico com data, tipo e valor
- [ ] `extrato()` mostra o histórico e o saldo final
- [ ] Transferência entre contas (que é um saque + um depósito, de forma atômica)
- [ ] Menu no `main.py` — a classe **não** deve ter `input()` nem `print()` de menu

---

## Passo a passo sugerido

1. Só a classe `Conta` com `depositar`, `sacar` e `saldo`. Teste no próprio arquivo, sem menu.
2. Torne o saldo privado e adicione a `@property`. Tente quebrar de propósito: `conta._Conta__saldo`.
3. Adicione o histórico.
4. Crie `ContaCorrente` e `ContaPoupanca` herdando de `Conta`.
5. Crie `Cliente` e `Banco`.
6. Só no final, o menu do terminal.

> **Regra importante deste módulo:** as classes não conversam com o usuário.
> `print()` e `input()` ficam no `main.py`. As classes só recebem valores e devolvem resultados
> ou levantam exceções. Isso vai fazer toda a diferença no [Módulo 08](../../08-testes/), quando você for testá-las.

---

## Exemplo de código

```python
from datetime import datetime


class Conta:
    def __init__(self, numero, titular, saldo_inicial=0):
        self.numero = numero
        self.titular = titular
        self.__saldo = saldo_inicial
        self.historico = []

    @property
    def saldo(self):
        return self.__saldo

    def depositar(self, valor):
        if valor <= 0:
            raise ValueError("O valor do depósito deve ser positivo.")
        self.__saldo += valor
        self._registrar("depósito", valor)

    def sacar(self, valor):
        if valor <= 0:
            raise ValueError("O valor do saque deve ser positivo.")
        if valor > self.__saldo:
            raise ValueError("Saldo insuficiente.")
        self.__saldo -= valor
        self._registrar("saque", valor)

    def _registrar(self, tipo, valor):
        self.historico.append({
            "data": datetime.now().strftime("%d/%m/%Y %H:%M"),
            "tipo": tipo,
            "valor": valor,
            "saldo": self.__saldo,
        })

    def __str__(self):
        return f"Conta {self.numero} | {self.titular} | R$ {self.saldo:.2f}"


class ContaCorrente(Conta):
    def __init__(self, numero, titular, saldo_inicial=0, limite=500):
        super().__init__(numero, titular, saldo_inicial)
        self.limite = limite

    def sacar(self, valor):
        if valor > self.saldo + self.limite:
            raise ValueError("Saldo e limite insuficientes.")
        # ... implemente o resto
```

E no `main.py`, o tratamento fica no menu:

```python
try:
    conta.sacar(valor)
    print("Saque realizado!")
except ValueError as erro:
    print(f"Erro: {erro}")
```

---

## Exemplo de uso

```
=== BANCO PYTHON ===
Cliente: Ana Silva (CPF 123.456.789-00)
Conta corrente 0001-5 | Saldo: R$ 1.000,00 | Limite: R$ 500,00

1 - Depositar  2 - Sacar  3 - Extrato  4 - Transferir  0 - Sair

Opção: 2
Valor do saque: 1300
Saque realizado! Saldo: R$ -300,00 (usando R$ 300,00 do limite)

Opção: 3

=== EXTRATO — Conta 0001-5 ===
04/08/2026 09:10  depósito     + R$ 1.000,00   saldo: R$ 1.000,00
04/08/2026 09:15  saque        - R$ 1.300,00   saldo: R$  -300,00

Saldo atual: R$ -300,00
Limite disponível: R$ 200,00
```

---

## Conceitos que você vai praticar

- Classes, `__init__` e `self`
- Encapsulamento com `__atributo` e `@property`
- Herança e `super().__init__()`
- Sobrescrita de método (`sacar` diferente em cada conta)
- `raise ValueError` para sinalizar erro de regra de negócio
- `__str__`
- Separação entre lógica (classes) e interface (menu)

---

## Desafios extras

- [ ] Salvar e carregar as contas em JSON (dica: método `to_dict()` e `from_dict()`)
- [ ] Limite de 3 saques por dia na conta corrente
- [ ] Cobrar tarifa de manutenção mensal
- [ ] `ContaPoupanca.render_juros()` aplicando a taxa sobre o saldo
- [ ] Criar exceções próprias: `SaldoInsuficienteError(Exception)`
- [ ] Um cliente pode ter várias contas, e o extrato consolidado soma todas
