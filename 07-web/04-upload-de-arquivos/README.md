# Projeto 04 — Upload de Arquivos

**Dificuldade:** ⭐⭐⭐⭐☆
**Arquivos:** `app/routers/arquivos.py`, `uploads/`

---

## Objetivo

Fechar o módulo permitindo que os usuários enviem arquivos: foto de perfil, anexos, documentos.
Com validação, armazenamento seguro e download.

---

## ⚠ Upload é a porta de entrada favorita dos atacantes

Toda validação abaixo existe por um motivo real:

| Risco | Proteção |
|-------|----------|
| Alguém envia um arquivo de 50 GB e enche seu disco | Limite de tamanho |
| Alguém envia `.php`/`.exe` para ser executado no servidor | Lista de extensões permitidas |
| Nome `../../etc/passwd` sobrescreve arquivo do sistema (*path traversal*) | **Nunca** use o nome enviado — gere um UUID |
| Extensão `.jpg` mas conteúdo é executável | Verificar os primeiros bytes (magic number) |
| Sobrescrever o arquivo de outro usuário | Nome único por upload |

> **A regra que resume tudo:** o nome do arquivo enviado pelo cliente é dado hostil.
> Guarde-o só como metadado no banco; no disco, use um nome que **você** gerou.

---

## Requisitos

- [ ] `POST /arquivos/upload` recebendo um arquivo
- [ ] Validar a extensão contra uma lista permitida
- [ ] Validar o tamanho máximo (ex: 5 MB)
- [ ] Validar o content-type
- [ ] Salvar com nome único gerado por UUID
- [ ] Registrar no banco: nome original, nome no disco, tamanho, tipo, dono, data
- [ ] `GET /arquivos` listando só os arquivos do usuário logado
- [ ] `GET /arquivos/{id}/download` devolvendo o arquivo
- [ ] `DELETE /arquivos/{id}` apagando do banco **e** do disco
- [ ] Upload de múltiplos arquivos de uma vez
- [ ] Rota protegida por autenticação (do projeto anterior)

---

## O endpoint

```python
import shutil
import uuid
from pathlib import Path

from fastapi import APIRouter, Depends, File, HTTPException, UploadFile, status
from fastapi.responses import FileResponse

router = APIRouter(prefix="/arquivos", tags=["arquivos"])

PASTA = Path("uploads")
PASTA.mkdir(exist_ok=True)

EXTENSOES_PERMITIDAS = {".jpg", ".jpeg", ".png", ".gif", ".pdf", ".docx", ".xlsx"}
TAMANHO_MAXIMO = 5 * 1024 * 1024        # 5 MB


@router.post("/upload", status_code=status.HTTP_201_CREATED)
async def upload(
    arquivo: UploadFile = File(...),
    usuario: Usuario = Depends(get_usuario_atual),
    db: Session = Depends(get_db),
):
    extensao = Path(arquivo.filename or "").suffix.lower()
    if extensao not in EXTENSOES_PERMITIDAS:
        raise HTTPException(
            status.HTTP_400_BAD_REQUEST,
            f"Extensão não permitida. Aceitas: {', '.join(sorted(EXTENSOES_PERMITIDAS))}",
        )

    # tamanho real, sem confiar no header Content-Length
    arquivo.file.seek(0, 2)              # vai para o fim
    tamanho = arquivo.file.tell()
    arquivo.file.seek(0)                 # volta para o início
    if tamanho > TAMANHO_MAXIMO:
        raise HTTPException(
            status.HTTP_413_REQUEST_ENTITY_TOO_LARGE,
            f"Arquivo muito grande. Máximo: {TAMANHO_MAXIMO // 1024 // 1024} MB",
        )

    # NOME GERADO POR NÓS - nunca o do cliente
    nome_no_disco = f"{uuid.uuid4().hex}{extensao}"
    destino = PASTA / nome_no_disco

    with destino.open("wb") as saida:
        shutil.copyfileobj(arquivo.file, saida)

    registro = Arquivo(
        nome_original=arquivo.filename,
        nome_disco=nome_no_disco,
        tamanho=tamanho,
        content_type=arquivo.content_type,
        dono_id=usuario.id,
    )
    db.add(registro)
    db.commit()
    db.refresh(registro)
    return registro
```

## Download

```python
@router.get("/{arquivo_id}/download")
def download(arquivo_id: int, usuario: Usuario = Depends(get_usuario_atual),
             db: Session = Depends(get_db)):
    registro = db.get(Arquivo, arquivo_id)

    # 404 (e não 403) quando é de outro usuário: não revele que o arquivo existe
    if registro is None or registro.dono_id != usuario.id:
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Arquivo não encontrado")

    caminho = PASTA / registro.nome_disco
    if not caminho.exists():
        raise HTTPException(status.HTTP_404_NOT_FOUND, "Arquivo não está no disco")

    return FileResponse(
        path=caminho,
        filename=registro.nome_original,      # o usuário baixa com o nome original
        media_type=registro.content_type,
    )
```

## Validando o conteúdo de verdade (magic number)

Extensão mente. Os primeiros bytes não:

```python
ASSINATURAS = {
    b"\xff\xd8\xff": ".jpg",
    b"\x89PNG\r\n\x1a\n": ".png",
    b"GIF89a": ".gif",
    b"%PDF": ".pdf",
}

def tipo_real(conteudo: bytes) -> str | None:
    for assinatura, extensao in ASSINATURAS.items():
        if conteudo.startswith(assinatura):
            return extensao
    return None
```

---

## Exemplo de uso

```bash
curl -X POST http://127.0.0.1:8000/arquivos/upload \
  -H "Authorization: Bearer $TOKEN" \
  -F "arquivo=@/Users/ana/foto.jpg"
```

```json
201 Created
{
  "id": 7,
  "nome_original": "foto.jpg",
  "nome_disco": "a3f9c1e84b2d4e7a9c0f1b2d3e4f5a6b.jpg",
  "tamanho": 248301,
  "content_type": "image/jpeg",
  "criado_em": "2026-08-04T10:15:00"
}
```

```
400 Bad Request  — { "detail": "Extensão não permitida. Aceitas: .docx, .gif, .jpeg, ..." }
413 Payload Too Large — { "detail": "Arquivo muito grande. Máximo: 5 MB" }
401 Unauthorized — sem token
```

---

## Conceitos que você vai praticar

- `UploadFile` e `multipart/form-data`
- Escrita de arquivo em disco com `shutil.copyfileobj` (não carrega tudo na memória)
- Validação em camadas: extensão, tamanho, content-type, magic number
- UUID para nomes únicos
- `FileResponse`
- Autorização por dono do recurso
- Consistência entre banco e sistema de arquivos

---

## Desafios extras

- [ ] Gerar miniatura das imagens com `Pillow`
- [ ] Servir os arquivos por uma rota estática com `StaticFiles`
- [ ] Barra de progresso no upload (streaming em chunks)
- [ ] Deduplicação por hash: mesmo arquivo enviado duas vezes ocupa espaço uma vez só
- [ ] Cota por usuário (máximo 100 MB no total)
- [ ] Limpeza automática de arquivos órfãos (no disco mas não no banco)
- [ ] Enviar para a nuvem (S3 / Cloudflare R2) em vez do disco local
- [ ] Escanear com antivírus antes de aceitar (`clamav`)
