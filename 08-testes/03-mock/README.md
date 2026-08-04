# Projeto 03 — Mock: Testando sem Depender do Mundo Externo

**Dificuldade:** ⭐⭐⭐⭐☆
**Alvo:** os clientes de API do [Módulo 04](../../04-consumindo-apis/)

---

## Objetivo

Testar código que consome APIs **sem chamar a API de verdade**.

---

## Por que mock existe

Testar chamando a API real é uma péssima ideia:

- É **lento** (cada teste espera a rede)
- É **instável** (a API cai, a internet oscila, e seu teste falha sem que seu código tenha bug)
- **Gasta cota** de requisições
- Você **não consegue testar os erros**: como forçar um 500? E um timeout? E um JSON malformado?
- Os dados mudam: a cotação do dólar hoje não é a de amanhã

Mock é substituir a chamada real por uma resposta controlada, que **você** define.
Com ele, testar o caso "a API devolveu 500" é tão fácil quanto testar o caso de sucesso.

---

## Requisitos

- [ ] Testar a busca de CEP com uma resposta simulada de sucesso
- [ ] Testar CEP inexistente (o `{"erro": true}` com status 200)
- [ ] Testar timeout
- [ ] Testar erro de conexão
- [ ] Testar status 500
- [ ] Testar JSON malformado
- [ ] Verificar que a URL chamada foi a correta (com os parâmetros certos)
- [ ] Testar o conversor de moedas com cotações fixas
- [ ] Testar que a chave de API **não** aparece em nenhum log

---

## O básico do mock

```python
from unittest.mock import patch, Mock
import pytest
import requests
from cep import consultar_cep


RESPOSTA_OK = {
    "cep": "01310-100",
    "logradouro": "Avenida Paulista",
    "bairro": "Bela Vista",
    "localidade": "São Paulo",
    "uf": "SP",
}


@patch("cep.requests.get")                    # substitui o requests.get DENTRO do módulo cep
def test_consulta_bem_sucedida(mock_get):
    mock_get.return_value.status_code = 200
    mock_get.return_value.json.return_value = RESPOSTA_OK

    resultado = consultar_cep("01310100")

    assert resultado["logradouro"] == "Avenida Paulista"
    assert resultado["uf"] == "SP"


@patch("cep.requests.get")
def test_cep_inexistente(mock_get):
    mock_get.return_value.status_code = 200
    mock_get.return_value.json.return_value = {"erro": "true"}

    assert consultar_cep("99999999") is None


@patch("cep.requests.get")
def test_timeout_e_tratado(mock_get):
    mock_get.side_effect = requests.Timeout("tempo esgotado")

    with pytest.raises(requests.Timeout):
        consultar_cep("01310100")


@patch("cep.requests.get")
def test_url_chamada_esta_correta(mock_get):
    mock_get.return_value.status_code = 200
    mock_get.return_value.json.return_value = RESPOSTA_OK

    consultar_cep("01310-100")               # com hífen!

    url_chamada = mock_get.call_args[0][0]
    assert url_chamada == "https://viacep.com.br/ws/01310100/json/"   # sem hífen
    assert mock_get.call_args[1]["timeout"] == 10                     # e com timeout
```

> **A pegadinha do `patch`:** você aplica onde o objeto é **usado**, não onde ele foi definido.
> Se o `cep.py` faz `import requests` e chama `requests.get`, você aplica `@patch("cep.requests.get")`.
> Se ele faz `from requests import get`, você aplica `@patch("cep.get")`.
> Errar isso é o motivo número um de "meu mock não funciona".

---

## Validação sem mock: valide a entrada antes de chamar a rede

```python
def test_cep_curto_nem_chama_a_api():
    with pytest.raises(ValueError):
        consultar_cep("123")
    # nenhum mock necessário: a validação acontece antes da requisição
```

Se o seu código só valida *depois* de chamar a API, esse teste não passa —
e isso é um sinal de que a ordem está errada.

---

## Fixture reutilizável

```python
@pytest.fixture
def resposta_mock():
    def criar(json_data, status=200):
        resposta = Mock()
        resposta.status_code = status
        resposta.json.return_value = json_data
        resposta.raise_for_status.side_effect = (
            requests.HTTPError(response=resposta) if status >= 400 else None
        )
        return resposta
    return criar


@patch("cep.requests.get")
def test_erro_500(mock_get, resposta_mock):
    mock_get.return_value = resposta_mock({}, status=500)

    with pytest.raises(requests.HTTPError):
        consultar_cep("01310100")
```

---

## Alternativa mais limpa: `responses`

```bash
pip install responses
```

```python
import responses

@responses.activate
def test_com_a_biblioteca_responses():
    responses.add(
        responses.GET,
        "https://viacep.com.br/ws/01310100/json/",
        json=RESPOSTA_OK,
        status=200,
    )

    resultado = consultar_cep("01310100")

    assert resultado["localidade"] == "São Paulo"
    assert len(responses.calls) == 1
```

Ela intercepta as requisições HTTP num nível mais baixo — o código sob teste não muda nada,
e você não precisa se preocupar com onde aplicar o `patch`.

---

## Exemplo de execução

```
$ pytest tests/test_cep.py -v

test_consulta_bem_sucedida PASSED                    [ 12%]
test_cep_inexistente PASSED                          [ 25%]
test_cep_curto_nem_chama_a_api PASSED                [ 37%]
test_timeout_e_tratado PASSED                        [ 50%]
test_erro_de_conexao PASSED                          [ 62%]
test_erro_500 PASSED                                 [ 75%]
test_json_malformado PASSED                          [ 87%]
test_url_chamada_esta_correta PASSED                 [100%]

===================== 8 passed in 0.06s =====================
```

8 cenários — incluindo timeout, erro de servidor e JSON quebrado — testados em 0,06 segundo,
com o wi-fi desligado.

---

## Conceitos que você vai praticar

- `unittest.mock.patch` e `Mock`
- `return_value` vs `side_effect`
- Onde aplicar o patch (o erro clássico)
- Inspecionar chamadas com `call_args` e `assert_called_once_with`
- Testar caminhos de erro que são impossíveis de provocar de verdade
- A biblioteca `responses`

---

## Desafios extras

- [ ] Testar o cliente do GitHub, incluindo a paginação (várias respostas em sequência com `side_effect=[...]`)
- [ ] Testar a lógica de cache: primeira chamada vai à API, segunda não
- [ ] Testar o código assíncrono com `pytest-asyncio` e `httpx.MockTransport`
- [ ] Testar leitura de arquivo com `mock_open`
- [ ] Mock do banco de dados usando SQLite em memória (`sqlite:///:memory:`)
- [ ] Testar o envio de e-mail do Módulo 06 sem enviar e-mail nenhum
- [ ] Adicionar **um** teste de integração real, marcado com `@pytest.mark.integration`,
      que só roda quando você pede (`pytest -m integration`)
