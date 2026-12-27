# PlayStation Payload Center — Envio de Payloads (PC)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PlayStation Payload Center |
| Tipo | Ferramenta de desktop (PC) para envio de payloads homebrew |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/playstation-payload-center.md` |
| Fonte / autor | Pharaoh2k (github.com/Pharaoh2k/PlayStation-Payload-Center) |
| Licença | Proprietária (direitos reservados, uso pessoal, sem redistribuição/reverse-engineering sem permissão) |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (README e documentação do repositório verificados) |

## 2. Descrição

PlayStation Payload Center é uma ferramenta de desktop multiplataforma (Windows, macOS, Linux) para descobrir, baixar, verificar SHA-256, enfileirar e enviar payloads homebrew para consoles PS4 e PS5 jailbreakados via rede local. Não instala nada no console — apenas conecta a um loader de payload que já esteja ouvindo.

## 3. Funcionamento documentado

### 3.1 Arquitetura

É uma aplicação PC-side (lado do computador). O console executa um loader de payload que escuta na rede, e o Payload Center se conecta e envia. Nada é instalado no console.

Construído com Avalonia + FluentAvalonia sobre .NET 10. Publicado como binário self-contained por plataforma (sem necessidade de instalar .NET runtime).

### 3.2 Funcionalidades principais

| Funcionalidade | Detalhe |
|----------------|---------|
| Envio de payloads | Stream `.bin` / `.elf` sobre TCP, chunked, com progresso ao vivo e cancelamento |
| Descoberta de consoles | UDP broadcast (PS4 porta 987, PS5 porta 9302) |
| Catálogos de payloads | Adicionar múltiplas fontes JSON (`payloads.json`), navegar in-app |
| Verificação SHA-256 | Download e verificação de checksum na biblioteca local; hash ruim é rejeitado |
| Detecção de atualização | Por nome base; versões novas são flagged e substituem o arquivo antigo |
| Fila de envio | Construir fila, arrastar para reordenar, delay por item, salvar/carregar playlists |
| Detecção de duplicatas | Por conteúdo (SHA-256) |
| Avisos de conflito | Flag pares de payloads incompatíveis conhecidos na fila |
| Log de atividade | Persistente: arquivo, alvo, tamanho, duração, resultado |
| Perfis | Salvar endpoints de console (nome + IP + porta) |
| Interface | Light/Dark/System, 13 idiomas com troca ao vivo (sem reinício) |

### 3.3 Protocolo de rede

| Etapa | Protocolo | Porta |
|-------|-----------|-------|
| Descoberta | UDP `SRCH` broadcast | PS4: 987, PS5: 9302 |
| Envio | TCP stream | Loader: 9020 / 9021 (comum) |

### 3.4 Formato de catálogo personalizado

Um catálogo é um arquivo JSON hospedado em qualquer local (GitHub Pages, servidor estático, etc.):

```json
{
  "name": "Meus Payloads",
  "payloads": [
    {
      "name": "FTP Server",
      "filename": "ftpsrv_v0.19.elf",
      "url": "https://exemplo.com/ftpsrv_v0.19.elf",
      "description": "Servidor FTP simples",
      "version": "v0.19",
      "checksum": "<sha256 hex 64 chars>"
    }
  ]
}
```

`description`, `version` e `checksum` são opcionais; quando o checksum está presente, downloads são verificados. Um array JSON simples de objetos de payload também é aceito.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Host | Windows 10/11, macOS (Intel ou Apple Silicon), ou Linux (x64, X11/Wayland) |
| Console | PS4 ou PS5 jailbreakado com loader de payload ativo (ex.: GoldHEN BinLoader 9090, elfldr 9021) |
| Rede | LAN/Wi-Fi local entre PC e console |
| Dependências | Nenhuma (binários self-contained) |

## 5. Compatibilidade

| Plataforma | Build | Status |
|------------|-------|--------|
| Windows (x64) | `PlayStation Payload Center 02.01 win-x64.zip` | Suportado |
| Linux (x64) | `PlayStation Payload Center 02.01 linux-x64.tar.gz` | Suportado |
| macOS (Apple Silicon) | `PlayStation Payload Center 02.01 osx-arm64.tar.gz` | Suportado |
| macOS (Intel) | `PlayStation Payload Center 02.01 osx-x64.tar.gz` | Suportado |

## 6. Referências

- `[[knowledge/tools/playstation-payload-center.md]]` ← este documento
- https://github.com/Pharaoh2k/PlayStation-Payload-Center (código, README, releases)
- https://github.com/Pharaoh2k (perfil do autor)
- https://discord.com/invite/9QDk42Rq8H (Discord do projeto)
- https://x.com/_Pharaoh2k (X/Twitter do autor)
- https://www.youtube.com/@Pharaoh2k (YouTube do autor)

## 7. Confiabilidade

**CONFIRMADO** — README e documentação completa do repositório GitHub verificados. Funcionalidades, portas de rede, formato de catálogo e requisitos de sistema confirmados diretamente na documentação oficial.

## 8. Observações

- O código-fonte não é fornecido (apenas binários); reverse-engineering e trabalhos derivados não são permitidos sem permissão por escrito.
- Não afiliado à Sony Interactive Entertainment.
- Versão 02.01 (stable) verificada na documentação.
- Downloads são self-contained por plataforma (sem .NET runtime necessário).

## 9. Pendências

- Verificar se novas versões foram lançadas após 02.01
- Testar integração com loaders específicos (elfldr, bin_loader, etc.)
- Documentar exemplos de catálogos JSON públicos existentes
