# Projeto 03 — Sistema de Hotel

**Dificuldade:** ⭐⭐⭐⭐☆
**Arquivos sugeridos:** `main.py`, `quarto.py`, `hospede.py`, `reserva.py`, `hotel.py`

---

## Objetivo

Gerenciar reservas de um hotel: disponibilidade por período, check-in, check-out e cálculo da diária.

Este é o projeto mais próximo de um sistema comercial de verdade que você fez até aqui.
O desafio central é: **saber se um quarto está livre entre duas datas.**

---

## Classes que você vai criar

```
Quarto (classe base)
├── numero, capacidade, preco_diaria
├── esta_disponivel(entrada, saida, reservas)
└── descricao()

QuartoSimples   QuartoDuplo   Suite
└── R$ 150      └── R$ 250    └── R$ 500 (+ café da manhã incluso)

Hospede
├── nome, cpf, telefone, email
└── historico_reservas

Reserva
├── codigo, quarto, hospede, data_entrada, data_saida
├── status: "reservada" | "em_andamento" | "finalizada" | "cancelada"
├── total_diarias()
├── valor_total()
└── aplicar_desconto()

Hotel
├── quartos, hospedes, reservas
├── quartos_disponiveis(entrada, saida)
├── reservar(), check_in(), check_out(), cancelar()
└── taxa_de_ocupacao()
```

---

## Requisitos

- [ ] Três tipos de quarto com preços diferentes
- [ ] Listar os quartos livres em um período informado
- [ ] Não permitir reservas com datas sobrepostas no mesmo quarto
- [ ] Não permitir data de saída anterior à de entrada
- [ ] Check-in só a partir da data de entrada
- [ ] Check-out calculando o valor total (diárias × preço)
- [ ] Cancelamento com política: grátis até 48h antes, senão cobra 1 diária
- [ ] Desconto de 10% para estadias de 7 noites ou mais
- [ ] Taxa de ocupação do hotel

---

## O problema central: detectar sobreposição de datas

Duas reservas **não** se sobrepõem quando uma termina antes da outra começar.
A regra fica mais fácil se você inverter:

```python
def ha_conflito(entrada_a, saida_a, entrada_b, saida_b):
    return entrada_a < saida_b and entrada_b < saida_a
```

Desenhe no papel os cinco casos possíveis (antes, depois, dentro, engolindo, parcial)
e confira essa linha em cada um. Vale o tempo gasto.

```python
from datetime import date

def esta_livre(self, entrada, saida, reservas):
    for r in reservas:
        if r.quarto.numero != self.numero:
            continue
        if r.status == "cancelada":
            continue
        if entrada < r.data_saida and r.data_entrada < saida:
            return False
    return True
```

---

## Passo a passo sugerido

1. `Quarto` e subclasses, sem datas ainda.
2. `Hospede` e `Reserva` com as datas.
3. **Só a função de conflito de datas**, testada isoladamente com casos que você inventar.
4. `Hotel.quartos_disponiveis()`.
5. Check-in, check-out e o cálculo do valor.
6. Cancelamento, descontos, relatórios.

---

## Exemplo de uso

```
=== HOTEL PYTHON ===

1 - Consultar disponibilidade   2 - Reservar   3 - Check-in
4 - Check-out   5 - Cancelar    6 - Ocupação   0 - Sair

Opção: 1
Data de entrada (dd/mm/aaaa): 10/09/2026
Data de saída  (dd/mm/aaaa): 17/09/2026

=== DISPONÍVEIS DE 10/09 A 17/09 (7 noites) ===
101  Simples   1 pessoa    R$ 150,00/noite   total: R$ 1.050,00
203  Duplo     2 pessoas   R$ 250,00/noite   total: R$ 1.750,00
501  Suíte     4 pessoas   R$ 500,00/noite   total: R$ 3.500,00
     (café da manhã incluso)

Opção: 2
Quarto: 203
Hóspede (CPF): 123.456.789-00

Reserva RES0042 confirmada!
Quarto 203 (Duplo) | 10/09/2026 → 17/09/2026 | 7 noites
Subtotal: R$ 1.750,00
Desconto (7+ noites, 10%): - R$ 175,00
TOTAL: R$ 1.575,00

Opção: 6
Taxa de ocupação hoje: 68% (17 de 25 quartos)
```

---

## Conceitos que você vai praticar

- Herança com atributos padrão diferentes por subclasse
- Composição (`Reserva` referencia `Quarto` e `Hospede`)
- Máquina de estados simples (o `status` da reserva)
- Aritmética de datas
- Regras de negócio compostas (desconto + política de cancelamento)

---

## Desafios extras

- [ ] Consumo do frigobar lançado na conta do quarto
- [ ] Alta temporada: preço 30% maior em dezembro e janeiro
- [ ] Relatório de faturamento por mês
- [ ] Sugerir o quarto mais barato que caiba no número de hóspedes
- [ ] Persistir tudo em JSON (cuidado: `date` não é serializável direto, converta para string)
- [ ] Overbooking controlado: aceitar 5% a mais de reservas que o número de quartos
