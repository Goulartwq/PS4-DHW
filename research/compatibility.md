# Compatibilidade de Firmware PS4

Documento de referência sobre compatibilidade de firmware: FW 14.00 (console alvo) vs FW 9.00 (ps4libdoc), e considerações de compatibilidade para homebrews PS4.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Compatibilidade de Firmware PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/research/compatibility.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/`, `PS4-DHW/indexes/by-firmware.md`, `AGENTS.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta a compatibilidade de firmware para homebrews PS4 no workspace: FW 14.00 como console alvo, FW 9.00 para ps4libdoc (referência apenas), e considerações de compatibilidade entre versões.

---

## 3. Funcionamento documentado

### 3.1 Firmware alvo

Conforme `AGENTS.md` e `docs/reverse-engineering/README.md`:

- Console alvo: PlayStation 4 Slim, firmware 14.00, desbloqueio GoldHEN
- Todos os homebrews do workspace são direcionados a FW 14.00

### 3.2 Firmware de referência

| Firmware | Uso | Fonte |
|----------|-----|-------|
| FW 14.00 | Console alvo principal | `AGENTS.md`, `docs/reverse-engineering/` |
| FW 9.00 | Referência para ps4libdoc (símbolos/NIDs) | `PS4-DHW/knowledge/libs/ps4libdoc.md` |

### 3.3 Conteúdo por firmware

Conforme `PS4-DHW/indexes/by-firmware.md`:

| Entidade | Caminho | Papel | Status |
|----------|---------|-------|--------|
| PS4 Temp Monitor | `apps/PS4TempMonitor/` | Homebrew de monitor de temperatura | Build OK, erros documentados |
| OpenOrbis Toolchain | `tools/openorbis/` | Toolchain para build | Funcional |
| GoldHEN Plugins SDK | `references/GoldHEN_Plugins_SDK-main/` | SDK PRX para desenvolvimento | Referência |
| GoldHEN Plugins Repository | `references/GoldHEN_Plugins_Repository-main/` | 15 plugins reais | Referência |
| libftps4 | `references/libftps4-master/` | Servidor FTP para PS4 | Referência |
| PS4 Cheats Manager | `research/pack_doc_extracted/Ferramentas/PS4 Cheats Manager/` | Homebrew (PKG criptografado) | Apenas metadados |
| Apollo Save Tool | `research/pack_doc_extracted/Ferramentas/Apollo Save Tool/` | Homebrew (PKG) | Dissectado |

### 3.4 Considerações de compatibilidade

| Consideração | Descrição |
|--------------|-----------|
| Homebrews compilados para FW 14.00 podem não funcionar em FW 9.00 | Syscalls e NIDs podem diferir |
| ps4libdoc (FW 9.00) é referência limitada para FW 14.00 | Symbolos podem não corresponder |
| GoldHEN é específico do FW 14.00 | Desbloqueio necessário para executar homebrews |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN ativo (para FW 14.00)
- Para referência de símbolos: ps4libdoc 9.00 (FW 9.00, uso limitado)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (principal); FW 9.00 (referência limitada via ps4libdoc) |
| Console testado | PS4 Slim |
| Limitações conhecidas | ps4libdoc para FW 9.00, não 14.00; sem documentação oficial de syscalls FW 14.00 |
| Incompatibilidades | Homebrews FW 14.00 podem não funcionar em outros firmwares |

---

## 6. Referências

- `AGENTS.md` — contexto do workspace (FW 14.00, GoldHEN, PS4 Slim)
- `docs/reverse-engineering/README.md` — índice do diretório RE (FW 14.00)
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (FW 14.00)
- `PS4-DHW/indexes/by-firmware.md` — conteúdo organizado por firmware
- `PS4-DHW/knowledge/libs/ps4libdoc.md` — ps4libdoc 9.00 (FW 9.00)
- `PS4-DHW/knowledge/firmware/fw1400.md` — firmware 14.00

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** FW 14.00 como console alvo confirmado em `AGENTS.md`, `docs/reverse-engineering/README.md`, e `01-workspace-inventory.md`. ps4libdoc para FW 9.00 confirmado em `PS4-DHW/knowledge/libs/ps4libdoc.md`. Conteúdo por firmware documentado em `PS4-DHW/indexes/by-firmware.md`.

---

## 8. Observações

- Nenhum homebrew do workspace é testado em firmware diferente de FW 14.00.
- ps4libdoc 9.00 fornece símbolos/NIDs mas para FW 9.00, limitando sua aplicabilidade a FW 14.00.
- GoldHEN é específico do FW 14.00.

---

## 9. Pendências

- [ ] Documentar diferenças de syscalls entre FW 9.00 e FW 14.00
- [ ] Criar guia de portabilidade de homebrews entre firmwares
- [ ] Verificar se ps4libdoc símbolos são compatíveis com FW 14.00 (hipótese)

---