# Documentação Oficial PS4

Documento de referência sobre documentação oficial do PS4 disponível no workspace: headers orbis/*.h, ps4libdoc, e fontes oficiais de consulta.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Documentação Oficial PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/research/official-documentation.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `references/`, `research/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta a documentação oficial do PS4 disponível no workspace para consulta: headers orbis/*.h, ps4libdoc (símbolos/NIDs por módulo), SDKs oficiais de referência, e outras fontes de documentação.

---

## 3. Funcionamento documentado

### 3.1 Fontes de documentação oficial

Conforme `docs/reverse-engineering/04-packages-libraries.md` e a estrutura de `references/`:

| Fonte | Tipo | Local | Descrição |
|-------|------|-------|-----------|
| ps4libdoc 9.00 | Símbolos/NIDs | `references/` | Símbolos/NIDs por módulo para FW 9.00 |
| GoldHEN Plugins SDK | SDK PRX | `references/GoldHEN_Plugins_SDK-main/` | Detour, Patcher, Syscall, GoldHEN.h |
| GoldHEN Plugins Repository | Plugins reais | `references/GoldHEN_Plugins_Repository-main/` | 15 plugins reais como referência |
| libftps4 | Servidor FTP | `references/libftps4-master/` | Código-fonte do servidor FTP PS4 |

### 3.2 Headers orbis/*.h

Não localizados no acervo como documentos oficiais separados. A documentação de syscalls e NIDs vem principalmente do ps4libdoc 9.00 e do GoldHEN Plugins SDK.

### 3.3 Limitações da documentação oficial

- Nenhuma documentação oficial da Sony (SDK oficial, manuais, etc.) está no acervo.
- ps4libdoc é para FW 9.00, não para o console alvo (FW 14.00).
- Todo o conhecimento específico de FW 14.00 vem de homebrew existente e RE.

---

## 4. Requisitos

- Apenas leitura de arquivos existentes em `references/` e `research/`
- Nenhum binário oficial da Sony executado

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 9.00 (ps4libdoc); FW 14.00 (contexto do workspace, via RE) |
| Console testado | PS4 Slim (FW 14.00, via homebrew e RE) |
| Limitações conhecidas | Sem documentação oficial da Sony; ps4libdoc para FW 9.00 (não 14.00) |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de SDKs e bibliotecas (4 SDKs)
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário de referências
- `PS4-DHW/knowledge/libs/ps4libdoc.md` — ps4libdoc 9.00
- `PS4-DHW/knowledge/libs/goldhen-sdk.md` — GoldHEN Plugins SDK
- `PS4-DHW/knowledge/libs/libftps4.md` — libftps4
- `references/GoldHEN_Plugins_SDK-main/` — SDK PRX
- `references/GoldHEN_Plugins_Repository-main/` — 15 plugins
- `references/libftps4-master/` — servidor FTP

---

## 7. Confiabilidade

**Estado:** `PARCIAL`

**Justificativa:** Fontes de documentação oficial são verificadas em `docs/reverse-engineering/04-packages-libraries.md` e na estrutura de `references/`, mas nenhuma documentação oficial da Sony está presente no acervo. ps4libdoc é para FW 9.00 (não FW 14.00), limitando sua aplicabilidade direta.

---

## 8. Observações

- Nenhuma documentação oficial da Sony (SDK oficial, headers orbis/*.h oficiais, manuais) está no acervo.
- ps4libdoc 9.00 fornece símbolos/NIDs mas para FW 9.00, não FW 14.00.
- Todo o conhecimento específico de FW 14.00 vem de homebrew existente e RE (docs/reverse-engineering/).

---

## 9. Pendências

- [ ] Localizar headers orbis/*.h ou documentar sua ausência
- [ ] Documentar syscalls e NIDs específicos de FW 14.00
- [ ] Criar mapeamento de símbolos ps4libdoc (FW 9.00) para FW 14.00 (hipótese)
- [ ] Documentar fontes alternativas de documentação oficial

---