# Projeto — Buscar Informações de Filmes

**Dificuldade:** ⭐⭐⭐☆☆
**Arquivo sugerido:** `filmes.py`
**API:** [OMDb](https://www.omdbapi.com/) (chave gratuita por e-mail) ou [TMDB](https://www.themoviedb.org/settings/api)

---

## Objetivo

Buscar filmes por título, listar os resultados e ver os detalhes do escolhido —
elenco, nota, sinopse, ano, diretor.

A novidade aqui é lidar com uma **lista de resultados** e fazer uma segunda requisição para os detalhes.

---

## Antes de começar

1. Peça uma chave gratuita em [omdbapi.com/apikey.aspx](https://www.omdbapi.com/apikey.aspx)
   (chega por e-mail, precisa clicar no link de ativação)
2. Coloque no `.env`:
   ```
   OMDB_API_KEY=sua_chave_aqui
   ```

O plano gratuito permite 1.000 requisições por dia — mais que suficiente.

---

## Requisitos

- [ ] Buscar filmes por título e listar os resultados numerados
- [ ] Deixar o usuário escolher um pelo número
- [ ] Fazer uma segunda requisição buscando os detalhes completos
- [ ] Mostrar: título, ano, duração, gênero, diretor, elenco, nota IMDb, sinopse
- [ ] Tratar "nenhum resultado encontrado"
- [ ] Salvar os filmes favoritos num arquivo JSON
- [ ] Listar os favoritos salvos

---

## Os dois endpoints

**Buscar por título** (devolve uma lista):
```
https://www.omdbapi.com/?apikey=CHAVE&s=matrix&type=movie
```

**Detalhes de um filme** (pelo IMDb ID):
```
https://www.omdbapi.com/?apikey=CHAVE&i=tt0133093&plot=full
```

```python
def buscar(termo):
    r = requests.get(URL, params={"apikey": CHAVE, "s": termo, "type": "movie"}, timeout=10)
    dados = r.json()
    if dados.get("Response") == "False":       # outra API que erra com status 200
        return []
    return dados["Search"]

def detalhes(imdb_id):
    r = requests.get(URL, params={"apikey": CHAVE, "i": imdb_id, "plot": "full"}, timeout=10)
    return r.json()
```

---

## Exemplo de uso

```
=== BUSCADOR DE FILMES ===

Buscar filme: matrix

5 resultados encontrados:
1. The Matrix (1999)
2. The Matrix Reloaded (2003)
3. The Matrix Revolutions (2003)
4. The Matrix Resurrections (2021)
5. The Animatrix (2003)

Escolha um filme (número) ou 0 para nova busca: 1

════════════════════════════════════════════════
  THE MATRIX (1999)
════════════════════════════════════════════════
  ⭐ IMDb: 8.7/10        ⏱ 136 min
  Gênero:  Action, Sci-Fi
  Diretor: Lana Wachowski, Lilly Wachowski
  Elenco:  Keanu Reeves, Laurence Fishburne, Carrie-Anne Moss

  Sinopse:
  Um hacker descobre que a realidade em que vive é uma
  simulação e se junta à rebelião contra as máquinas.
════════════════════════════════════════════════

(1) Salvar nos favoritos  (2) Nova busca  (0) Sair
```

---

## Conceitos que você vai praticar

- Duas requisições encadeadas (buscar → detalhar)
- Percorrer uma lista de resultados vinda da API
- Combinar dados da internet com armazenamento local (favoritos em JSON)
- Campos opcionais: nem todo filme tem nota ou pôster (`"N/A"` aparece bastante)
- Formatação de saída em bloco

---

## Dicas

```python
# a OMDb usa a string "N/A" no lugar de campos vazios
nota = filme.get("imdbRating", "N/A")
if nota == "N/A":
    nota = "sem nota"

# quebrar a sinopse em linhas de até 60 caracteres
import textwrap
for linha in textwrap.wrap(filme["Plot"], width=60):
    print(f"  {linha}")
```

---

## Desafios extras

- [ ] Buscar também séries (`type=series`) e mostrar o número de temporadas
- [ ] Paginação: a OMDb devolve 10 por página, adicione `&page=2` para ver mais
- [ ] Filtrar os resultados por ano
- [ ] Lista "quero assistir" separada dos assistidos, com sua nota pessoal
- [ ] Baixar o pôster do filme (`requests.get(url_poster).content` salvo em `.jpg`)
- [ ] Estatísticas dos favoritos: gênero mais frequente, média das notas, década preferida
- [ ] Migrar para a [TMDB](https://developer.themoviedb.org/), que tem dados em português
