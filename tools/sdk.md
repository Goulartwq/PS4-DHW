# SDKs e Bibliotecas de Desenvolvimento PS4

Documento de referência sobre SDKs e bibliotecas disponíveis no workspace: OpenOrbis, GoldHEN Plugins SDK, libftps4, ps4libdoc, e bibliotecas de compatibilidade.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | SDKs e Bibliotecas de Desenvolvimento PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/tools/sdk.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `PS4-DHW/knowledge/libs/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta os SDKs e bibliotecas de desenvolvimento disponíveis no workspace: OpenOrbis PS4 Toolchain, GoldHEN Plugins SDK, libftps4, ps4libdoc 9.00, e bibliotecas de compatibilidade (OpenSSL 1.1.1w).

---

## 3. Funcionamento documentado

### 3.1 SDKs disponíveis

Conforme `docs/reverse-engineering/04-packages-libraries.md`:

| SDK | Propósito | Local | Confiabilidade |
|-----|-----------|-------|----------------|
| OpenOrbis PS4 Toolchain | Toolchain completa (clang, lld, cmake, ninja, create-fself, PkgTool.Core) | `tools/openorbis/` | CONFIRMADO |
| GoldHEN Plugins SDK | SDK PRX (Detour, Patcher, Syscall, GoldHEN.h) | `references/GoldHEN_Plugins_SDK-main/` | CONFIRMADO |
| ps4libdoc 9.00 | Símbolos/NIDs por módulo (FW 9.00) | `references/` | PARCIAL |
| libftps4 | Servidor FTP para PS4 | `references/libftps4-master/` | CONFIRMADO |

### 3.2 Bibliotecas de compatibilidade

| Biblioteca | Propósito | Local |
|------------|-----------|-------|
| libssl 1.1.1w | Necessário para PkgTool.Core | `tools/libssl11/lib` |

### 3.3 Bibliotecas do sistema (runtime)

| Biblioteca | Propósito | Status |
|------------|-----------|--------|
| `libc.prx` | Biblioteca do sistema C | Referenciado pelo PS4TempMonitor |
| `libSceFios2.prx` | Biblioteca do sistema | LOCALIZADA (`apps/PS4TempMonitor/sce_module/libSceFios2.prx`, 52816 bytes) |
| `right.sprx` | Módulo de direitos | Presente (`sce_sys/about/right.sprx`) |

---

## 4. Requisitos

- Para build: OpenOrbis PS4 Toolchain
- Para PkgTool.Core: libssl 1.1 (`tools/libssl11/lib`)
- Para desenvolvimento de plugins GoldHEN: GoldHEN Plugins SDK

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo); FW 9.00 para ps4libdoc (referência apenas) |
| Console testado | PS4 Slim |
| Limitações conhecidas | ps4libdoc é para FW 9.00 (não FW 14.00); `libSceFios2.prx` não localizada |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de 4 SDKs, OpenSSL, bibliotecas
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (SDKs, bibliotecas)
- `PS4-DHW/knowledge/libs/goldhen-sdk.md` — GoldHEN Plugins SDK
- `PS4-DHW/knowledge/libs/libftps4.md` — libftps4
- `PS4-DHW/knowledge/libs/ps4libdoc.md` — ps4libdoc 9.00
- `PS4-DHW/knowledge/tools/openorbis.md` — OpenOrbis Toolchain
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core (depende de libssl 1.1)
- `references/GoldHEN_Plugins_SDK-main/` — SDK PRX
- `references/libftps4-master/` — servidor FTP
- `tools/libssl11/lib` — libssl 1.1

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** 4 SDKs catalogados em `docs/reverse-engineering/04-packages-libraries.md` com localizações e estados de confiabilidade. ps4libdoc para FW 9.00 (PARCIAL, não FW 14.00). libssl 1.1.1w como biblioteca de compatibilidade confirmada no mesmo documento.

---

## 8. Observações

- ps4libdoc é para FW 9.00, não para o console alvo (FW 14.00) — usar como referência apenas.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- libssl 1.1.1w está em `tools/libssl11/lib` e é exportada via `LD_LIBRARY_PATH` no `build.sh`.

---

## 9. Pendências

- [ ] Documentar detalhes do GoldHEN Plugins SDK (Detour, Patcher, Syscall, GoldHEN.h)
- [ ] Documentar uso de libftps4 para transferência de arquivos
- [ ] Documentar símbolos/NIDs do ps4libdoc 9.00
- [ ] Localizar `libSceFios2.prx` — JÁ LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (remover desta lista)

---