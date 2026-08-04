# Projeto 04 — RPG Simples

**Dificuldade:** ⭐⭐⭐⭐☆
**Arquivos sugeridos:** `main.py`, `personagens.py`, `itens.py`, `batalha.py`

---

## Objetivo

Um jogo de batalha por turnos no terminal. Este é **o** projeto para entender polimorfismo:
guerreiro, mago e arqueiro atacam de formas completamente diferentes, mas o código da batalha
chama `personagem.atacar(alvo)` sem saber (nem se importar) de qual classe se trata.

Além de tudo, é o projeto mais divertido do módulo.

---

## Classes que você vai criar

```
Personagem (classe base)
├── nome, vida, vida_maxima, forca, defesa, nivel, xp
├── atacar(alvo)      -> cada classe implementa do seu jeito
├── receber_dano(dano)
├── esta_vivo()
├── curar(pontos)
└── subir_nivel()

Guerreiro(Personagem)     Mago(Personagem)          Arqueiro(Personagem)
├── muita vida/defesa     ├── pouca vida, mana      ├── equilibrado
├── golpe_poderoso()      ├── bola_de_fogo()        ├── tiro_duplo()
└── ataque físico         └── gasta mana            └── chance de crítico

Inimigo(Personagem)
└── escolher_acao() -> IA simples

Item
├── nome, efeito
└── usar(personagem)

Pocao(Item)     Arma(Item)     Armadura(Item)

Batalha
├── heroi, inimigo, turno
├── executar_turno()
└── iniciar()
```

---

## Requisitos

- [ ] `Personagem` como classe base com `atacar()` genérico
- [ ] Três classes jogáveis, cada uma sobrescrevendo `atacar()`
- [ ] Cálculo de dano considerando força, defesa e um fator aleatório
- [ ] Batalha por turnos até alguém zerar a vida
- [ ] Inventário com poções que curam
- [ ] Ganho de XP e subida de nível (aumenta os atributos)
- [ ] Mago consome mana e não pode lançar magia sem ela
- [ ] Arqueiro tem chance de acerto crítico (dano dobrado)
- [ ] Log da batalha na tela, turno a turno

---

## O coração do projeto: polimorfismo

```python
import random


class Personagem:
    def __init__(self, nome, vida, forca, defesa):
        self.nome = nome
        self.vida = vida
        self.vida_maxima = vida
        self.forca = forca
        self.defesa = defesa
        self.nivel = 1
        self.xp = 0

    def atacar(self, alvo):
        dano = max(1, self.forca - alvo.defesa + random.randint(-2, 2))
        alvo.receber_dano(dano)
        return f"{self.nome} ataca {alvo.nome} causando {dano} de dano!"

    def receber_dano(self, dano):
        self.vida = max(0, self.vida - dano)

    def esta_vivo(self):
        return self.vida > 0

    def __str__(self):
        return f"{self.nome} (Nv.{self.nivel}) — {self.vida}/{self.vida_maxima} HP"


class Mago(Personagem):
    def __init__(self, nome):
        super().__init__(nome, vida=70, forca=6, defesa=3)
        self.mana = 50
        self.inteligencia = 15

    def atacar(self, alvo):
        if self.mana >= 10:
            self.mana -= 10
            dano = max(1, self.inteligencia * 2 - alvo.defesa)
            alvo.receber_dano(dano)
            return f"🔥 {self.nome} lança BOLA DE FOGO em {alvo.nome}: {dano} de dano!"
        return super().atacar(alvo)      # sem mana, ataca com o cajado mesmo


# A MÁGICA: este código não sabe se é Mago, Guerreiro ou Arqueiro.
# E não precisa saber.
for combatente in [heroi, inimigo]:
    print(combatente.atacar(outro))
```

Repare no `return super().atacar(alvo)` do mago: quando falta mana, ele **reutiliza**
o ataque da classe base. Isso é herança bem usada.

---

## Passo a passo sugerido

1. `Personagem` com vida, ataque e `receber_dano`. Faça dois lutarem num `while` simples.
2. Crie `Guerreiro` e `Mago` sobrescrevendo `atacar()`. Veja o polimorfismo funcionando.
3. Adicione o `Arqueiro` e o acerto crítico.
4. Monte a classe `Batalha` para organizar os turnos.
5. Itens e inventário.
6. XP e subida de nível.

---

## Exemplo de uso

```
=== BATALHA ===
Escolha sua classe: (1) Guerreiro (2) Mago (3) Arqueiro: 2
Nome do herói: Merlin

Merlin, o Mago  —  70/70 HP  |  50/50 MP
VS
Goblin Sombrio  —  45/45 HP

--- TURNO 1 ---
(1) Atacar  (2) Usar item  (3) Defender  (4) Fugir
Ação: 1

🔥 Merlin lança BOLA DE FOGO em Goblin Sombrio: 27 de dano!
Goblin Sombrio ataca Merlin causando 8 de dano!

Merlin: 62/70 HP | 40/50 MP
Goblin Sombrio: 18/45 HP

--- TURNO 2 ---
Ação: 1

🔥 Merlin lança BOLA DE FOGO em Goblin Sombrio: 27 de dano!
Goblin Sombrio foi derrotado!

🏆 VITÓRIA!
+50 XP  (85/100 para o nível 2)
Item encontrado: Poção de Vida
```

---

## Conceitos que você vai praticar

- Polimorfismo de verdade (o mesmo método, comportamentos diferentes)
- `super()` reutilizando o comportamento do pai
- Herança em vários níveis
- Estado mutável (vida, mana, XP)
- `random` para variação de dano e críticos
- Composição: personagem **tem** um inventário de itens

---

## Desafios extras

- [ ] Sistema de esquiva (chance de o ataque errar)
- [ ] Efeitos de status: veneno (dano por turno), atordoamento (perde o turno)
- [ ] Equipar arma e armadura, alterando os atributos
- [ ] Batalhas em sequência (dungeon com 5 inimigos e um chefe)
- [ ] Loja para comprar itens com o ouro dos inimigos
- [ ] Salvar o progresso do personagem em JSON
- [ ] Fazer o inimigo mais esperto: usar poção quando estiver com pouca vida
