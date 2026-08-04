# Projeto 02 — Sistema de Biblioteca

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivos sugeridos:** `main.py`, `acervo.py`, `usuario.py`, `emprestimo.py`, `biblioteca.py`

---

## Objetivo

Controlar empréstimos e devoluções de uma biblioteca.
O foco aqui é **relacionamento entre classes**: um empréstimo liga um usuário a um item, com prazo.

---

## Classes que você vai criar

```
ItemAcervo (classe base)
├── codigo, titulo, ano, disponivel
├── dias_emprestimo() -> cada tipo tem um prazo diferente
└── descricao()

Livro(ItemAcervo)      Revista(ItemAcervo)     DVD(ItemAcervo)
├── autor, isbn        ├── edicao, mes         ├── diretor, duracao
└── 14 dias            └── 7 dias              └── 3 dias

Usuario
├── matricula, nome, email
├── emprestimos_ativos
└── pode_emprestar() -> máximo de 3 itens e sem atrasos

Emprestimo
├── item, usuario, data_emprestimo, data_prevista, data_devolucao
├── esta_atrasado()
├── dias_de_atraso()
└── calcular_multa()

Biblioteca
├── acervo, usuarios, emprestimos
├── emprestar(codigo, matricula)
├── devolver(codigo)
└── relatorio_atrasos()
```

---

## Requisitos

- [ ] Três tipos de item herdando de `ItemAcervo`, cada um com prazo próprio
- [ ] Não emprestar item que já está emprestado
- [ ] Um usuário não pode ter mais de 3 empréstimos ativos
- [ ] Usuário com item atrasado não pode pegar outro
- [ ] Calcular a multa por atraso (R$ 1,00 por dia)
- [ ] Registrar a devolução e liberar o item
- [ ] Relatório de itens atrasados
- [ ] Busca no acervo por título ou autor

---

## Trabalhando com datas

```python
from datetime import date, timedelta

hoje = date.today()
prazo = hoje + timedelta(days=14)      # 14 dias no futuro

atraso = (date.today() - prazo).days    # negativo se ainda está no prazo
if atraso > 0:
    multa = atraso * 1.00
```

---

## Passo a passo sugerido

1. `ItemAcervo` e as três subclasses. Teste criando uns objetos e imprimindo.
2. `Usuario`.
3. `Emprestimo` ligando os dois, com as datas.
4. `Biblioteca` orquestrando (`emprestar`, `devolver`).
5. Regras: limite de itens, bloqueio por atraso, multa.
6. Menu.

---

## Exemplo de uso

```
=== BIBLIOTECA MUNICIPAL ===

1 - Emprestar  2 - Devolver  3 - Acervo  4 - Meus empréstimos  5 - Atrasos  0 - Sair

Opção: 1
Matrícula do usuário: 2026001
Código do item: L003

Empréstimo registrado!
Livro: "Duna" — Frank Herbert
Usuário: Ana Silva
Devolver até: 18/08/2026 (14 dias)

Opção: 1
Matrícula do usuário: 2026001
Código do item: L007

Erro: Ana Silva já possui 3 empréstimos ativos.

Opção: 5

=== ITENS EM ATRASO ===
D001  "Matrix" (DVD)      Bruno Costa   12 dias de atraso   multa: R$ 12,00
L002  "O Hobbit" (Livro)  Carla Dias     3 dias de atraso   multa: R$  3,00

Total em multas: R$ 15,00
```

---

## Conceitos que você vai praticar

- Herança com comportamento diferente por subclasse (`dias_emprestimo`)
- Polimorfismo: percorrer o acervo chamando `descricao()` sem se importar com o tipo
- Composição: `Emprestimo` **tem** um `Usuario` e **tem** um `ItemAcervo`
- Regras de negócio dentro das classes
- `datetime` / `timedelta`

---

## Dicas

```python
class ItemAcervo:
    def __init__(self, codigo, titulo, ano):
        self.codigo = codigo
        self.titulo = titulo
        self.ano = ano
        self.disponivel = True

    def dias_emprestimo(self):
        raise NotImplementedError("Cada subclasse define seu prazo.")

    def descricao(self):
        return f"{self.titulo} ({self.ano})"


class Livro(ItemAcervo):
    def __init__(self, codigo, titulo, ano, autor, isbn):
        super().__init__(codigo, titulo, ano)
        self.autor = autor
        self.isbn = isbn

    def dias_emprestimo(self):
        return 14

    def descricao(self):
        return f"{self.titulo} — {self.autor} ({self.ano})"
```

> `raise NotImplementedError` na classe base é a forma de dizer:
> "toda subclasse **precisa** implementar isso". Se esquecer, o erro aparece na hora.

---

## Desafios extras

- [ ] Renovar um empréstimo (só se não estiver atrasado e ninguém tiver reservado)
- [ ] Fila de reservas para itens emprestados
- [ ] Histórico de leitura por usuário
- [ ] Persistir tudo em JSON
- [ ] Relatório dos itens mais emprestados
- [ ] Bloquear o usuário por 7 dias a cada devolução com mais de 30 dias de atraso
