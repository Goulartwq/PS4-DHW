# Índice Mestre — PS4-DHW

Índice navegável de toda a skill PS4-DHW (PlayStation 4 Documentation & Homebrew).

---

## 📖 Documentos da skill (metadados e templates)

| Documento | Caminho | Descrição |
|-----------|---------|-----------|
| Manual operacional | `PS4-DHW/SKILL.md` | O que a skill faz, como usar, regras de ouro |
| Índice mestre | `PS4-DHW/master-index.md` | Este arquivo |
| Template de documento | `PS4-DHW/templates/document-template.md` | Modelo obrigatório com 9 seções |
| Metadados da skill | `PS4-DHW/metadata/skill-info.md` | Nome, versão, propósito, autor |
| Estados de confiabilidade | `PS4-DHW/metadata/reliability-states.md` | 5 estados: CONFIRMADO, PARCIAL, NÃO VERIFICADO, HIPÓTESE, DESCONHECIDO |

---

## 📚 Base de conhecimento (knowledge/)

### homebrew/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| PS4 Temp Monitor | `knowledge/homebrew/ps4tempmonitor.md` | Homebrew de monitor de temperatura (FW 14.00/GoldHEN) | PARCIAL |
| OneFamily v1.2.3 | `knowledge/homebrew/onefamily.md` | Homebrew duplo (daemon C + companion C++) | CONFIRMADO |
| PS4 Cheats Manager | `knowledge/homebrew/ps4-cheats-manager.md` | Gerenciador de trapas (PKG criptografado) | PARCIAL |
| Apollo Save Tool | `knowledge/homebrew/apollo-save-tool.md` | Ferramenta de backup/save (PKG) | PARCIAL |

### libs/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| GoldHEN Plugins SDK | `knowledge/libs/goldhen-sdk.md` | SDK PRX (Detour, Patcher, Syscall, GoldHEN.h) | CONFIRMADO |
| ps4libdoc 9.00 | `knowledge/libs/ps4libdoc.md` | Símbolos/NIDs por módulo (FW 9.00) | PARCIAL |
| libftps4 | `knowledge/libs/libftps4.md` | Servidor FTP para PS4 | CONFIRMADO |

### formats/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| PKG PS4 | `knowledge/formats/pkg.md` | Contêiner de pacote PS4 (magic `CNT`) | CONFIRMADO |
| SELF / ELF | `knowledge/formats/self-elf.md` | Executável assinado do PS4 | CONFIRMADO |
| SPRX / PRX | `knowledge/formats/sprx.md` | Módulo/biblioteca PS4 | PARCIAL |
| PARAM.SFO | `knowledge/formats/param-sfo.md` | Metadados do título (TITLE, TITLE_ID…) | CONFIRMADO |
| xavatar | `knowledge/formats/xavatar.md` | Formato nativo de avatar PS4 | DESCONHECIDO |

### payloads/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| AnyController.elf | `knowledge/payloads/anycontroller.md` | Bridge USB → controle virtual PS4 (x86-64) | PARCIAL |

### firmware/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| Firmware 14.00 | `knowledge/firmware/fw1400.md` | FW do console alvo (PS4 Slim, GoldHEN) | CONFIRMADO |

### tools/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| OpenOrbis Toolchain | `knowledge/tools/openorbis.md` | Toolchain PS4 (clang, lld, cmake, ninja, create-fself, PkgTool.Core) | CONFIRMADO |
| PkgTool.Core | `knowledge/tools/pkgtool-core.md` | Empacotador de PKG (depende de libssl 1.1) | CONFIRMADO |

---

## 🔍 Índices de busca

| Índice | Caminho | Descrição |
|--------|---------|-----------|
| Catálogo de arquivos | `PS4-DHW/indexes/file-catalog.md` | Arquivos-chave do acervo com caminhos e hashes |
| Referências cruzadas | `PS4-DHW/indexes/cross-references.md` | Matriz homebrew ↔ libs/SDKs/formats/payloads/firmware/tools/docs |
| Por firmware | `PS4-DHW/indexes/by-firmware.md` | Conteúdo organizado por versão de firmware |

---

## 🪵 Logs de auditoria

| Log | Caminho | Data | Escopo |
|-----|---------|------|--------|
| Auditoria inicial | `PS4-DHW/logs/audit-20261224.md` | 24/12/2026 | Criação da skill e inventário FASE 1 |

---

## 🧪 Pesquisa não resolvida (research/)

| Item | Caminho | Descrição |
|------|---------|-----------|
| Arquivos não identificados | `PS4-DHW/research/unresolved/` | Formatos não documentados (.sb, .xavatar, temas RAR criptografados…) |

---

## ➕ Como navegar

- Comece por `SKILL.md` se quiser entender como a skill funciona.
- Use `master-index.md` para localizar qualquer documento.
- Cada documento em `knowledge/` segue o template de `templates/document-template.md`.
- Use `indexes/cross-references.md` para navegar de um homebrew para suas dependências.

---

*Última atualização: 2026-12-24. Workspace não é um repositório git.*
