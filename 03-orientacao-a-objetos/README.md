# Módulo 03 — Orientação a Objetos

**Tempo estimado:** 2 a 3 semanas
**Pré-requisito:** estar confortável com funções, listas e dicionários.

Até agora seus dados eram dicionários soltos e suas regras eram funções soltas.
Orientação a objetos junta as duas coisas: **os dados e o que se pode fazer com eles ficam no mesmo lugar.**

Não tenha pressa aqui. OO é onde muita gente trava — não porque é difícil, mas porque
os exemplos costumam ser abstratos demais. Os projetos abaixo são propositalmente concretos.

---

## Os quatro conceitos

| Conceito | Em uma frase | Onde você pratica |
|----------|--------------|-------------------|
| **Classe / Objeto** | A classe é a receita, o objeto é o bolo | Todos |
| **Encapsulamento** | Esconder o que é interno e proteger os dados | Sistema bancário |
| **Herança** | Uma classe aproveitar o que outra já tem | Biblioteca, RPG |
| **Polimorfismo** | Objetos diferentes respondendo ao mesmo comando de jeitos diferentes | RPG, Jogo de cartas |

---

## Ordem dos projetos

1. [Sistema bancário](01-sistema-bancario/) — classes, métodos, encapsulamento
2. [Biblioteca](02-biblioteca/) — relacionamento entre classes e herança
3. [Sistema de hotel](03-sistema-de-hotel/) — composição, datas e regras de negócio
4. [RPG simples](04-rpg-simples/) — herança e polimorfismo de verdade
5. [Jogo de cartas](05-jogo-de-cartas/) — métodos especiais (`__str__`, `__lt__`) e coleções de objetos

---

## O básico que você precisa saber

```python
class Pessoa:
    # atributo de classe: vale para TODAS as pessoas
    especie = "humano"

    # construtor: roda quando você cria o objeto
    def __init__(self, nome, idade):
        self.nome = nome         # atributo de instância
        self.idade = idade

    # método: uma função que pertence ao objeto
    def apresentar(self):
        return f"Olá, eu sou {self.nome} e tenho {self.idade} anos."

    # como o objeto aparece no print()
    def __str__(self):
        return f"Pessoa({self.nome}, {self.idade})"


ana = Pessoa("Ana", 30)      # criando um objeto (instância)
print(ana.nome)              # Ana
print(ana.apresentar())      # Olá, eu sou Ana...
print(ana)                   # Pessoa(Ana, 30)  <- usa o __str__
```

> **O `self` não é mistério.** Ele é o próprio objeto.
> Quando você escreve `ana.apresentar()`, o Python chama `apresentar(ana)` por baixo dos panos.
> Todo método de instância recebe `self` como primeiro parâmetro. Sempre.

### Encapsulamento

```python
class ContaBancaria:
    def __init__(self, titular, saldo=0):
        self.titular = titular
        self.__saldo = saldo        # dois underscores = "privado"

    @property                       # transforma o método em atributo de leitura
    def saldo(self):
        return self.__saldo

    def depositar(self, valor):
        if valor <= 0:
            raise ValueError("O valor do depósito deve ser positivo.")
        self.__saldo += valor


conta = ContaBancaria("Ana", 100)
print(conta.saldo)        # 100  - funciona, é leitura
conta.saldo = 999999      # AttributeError - não tem setter, está protegido
conta.depositar(50)       # jeito certo de alterar
```

A ideia: **ninguém mexe no saldo sem passar pelas suas regras.**

### Herança

```python
class Animal:
    def __init__(self, nome):
        self.nome = nome

    def falar(self):
        return "..."


class Cachorro(Animal):          # Cachorro herda tudo de Animal
    def falar(self):             # e sobrescreve o falar
        return "Au au!"


class Gato(Animal):
    def falar(self):
        return "Miau!"


# POLIMORFISMO: o mesmo comando, comportamentos diferentes
for animal in [Cachorro("Rex"), Gato("Mimi")]:
    print(f"{animal.nome}: {animal.falar()}")
```

Quando a subclasse precisa do construtor do pai:

```python
class Cachorro(Animal):
    def __init__(self, nome, raca):
        super().__init__(nome)     # chama o __init__ do Animal
        self.raca = raca
```

---

## Como saber se você está usando OO direito

Sinais de que está indo bem:

- Suas classes têm **poucos atributos** e métodos com nomes de **verbo** (`depositar`, `emprestar`, `atacar`)
- As validações estão **dentro** da classe, não espalhadas pelo menu
- Você consegue trocar uma subclasse por outra sem mudar o código que a usa

Sinais de alerta:

- Uma classe só com `get_x` e `set_x` e nenhuma regra → provavelmente devia ser um dicionário
- Uma classe com 20 métodos → ela está fazendo coisa demais, quebre em duas
- Você precisa mexer nos atributos por fora (`conta.__saldo = 500`) → seu encapsulamento falhou

---

## Organizando em arquivos

A partir daqui, separe seu código em módulos:

```
01-sistema-bancario/
├── main.py          <- menu e interação com o usuário
├── conta.py         <- classe Conta e suas subclasses
├── cliente.py       <- classe Cliente
└── banco.py         <- classe Banco (junta tudo)
```

Importando entre arquivos:

```python
# em main.py
from conta import ContaCorrente, ContaPoupanca
from cliente import Cliente
```

---

## Checklist do módulo

- [ ] Projeto 01 — Sistema bancário
- [ ] Projeto 02 — Biblioteca
- [ ] Projeto 03 — Sistema de hotel
- [ ] Projeto 04 — RPG simples
- [ ] Projeto 05 — Jogo de cartas
- [ ] Sei explicar o que é `self` sem hesitar
- [ ] Sei quando usar herança e quando é melhor só ter um atributo (composição)
- [ ] Já usei `super().__init__()` e entendo por quê
- [ ] Consigo explicar polimorfismo com um exemplo meu

Quando terminar, siga para o [Módulo 04](../04-consumindo-apis/).
