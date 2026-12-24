# Dependências de Compilação PS4

Documento de referência sobre dependências de compilação: bibliotecas, PRX, libssl 1.1, .NET, e ferramentas necessárias.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Dependências de Compilação PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/compilation/dependencies.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `PS4-DHW/knowledge/tools/pkgtool-core.md`, `AGENTS.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta as dependências necessárias para compilar e empacotar homebrews PS4: bibliotecas do sistema (libc.prx, libSceFios2.prx, right.sprx), libssl 1.1 para PkgTool.Core, .NET runtime, e outras ferramentas.

---

## 3. Funcionamento documentado

### 3.1 Dependências de build (host)

| Dependência | Propósito | Local no workspace |
|-------------|-----------|---------------------|
| OpenOrbis toolchain | clang/lld, cmake, ninja, create-fself | `tools/openorbis/` |
| libssl 1.1 | Necessário para PkgTool.Core | `tools/libssl11/lib` |
| .NET runtime | Necessário para PkgTool.Core | Não verificado no acervo |

### 3.2 Dependências de runtime (console)

| Dependência | Propósito | Status no acervo |
|-------------|-----------|-------------------|
| `libc.prx` | Biblioteca do sistema C | Presente (`sce_module/libc.prx`) |
| `libSceFios2.prx` | Biblioteca do sistema | LOCALIZADA (`apps/PS4TempMonitor/sce_module/libSceFios2.prx`, 52816 bytes) |
| `right.sprx` | Módulo de direitos | Presente (`sce_sys/about/right.sprx`) |

### 3.3 SDKs e bibliotecas de compatibilidade

| SDK / Lib | Propósito | Local |
|-----------|-----------|-------|
| OpenOrbis PS4 Toolchain | Toolchain completa | `tools/openorbis/` |
| GoldHEN Plugins SDK | SDK PRX para desenvolvimento | `references/GoldHEN_Plugins_SDK-main/` |
| libftps4 | Servidor FTP para PS4 | `references/libftps4-master/` |
| ps4libdoc 9.00 | Símbolos/NIDs por módulo (FW 9.00) | `references/` |
| libssl 1.1.1w | Biblioteca de compatibilidade para PkgTool.Core | `tools/libssl11/lib` |

---

## 4. Requisitos

- OpenOrbis toolchain instalada e configurada
- `libssl 1.1` em `tools/libssl11/lib` para PkgTool.Core
- `OO_PS4_TOOLCHAIN` definido
- `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | `libSceFios2.prx` não localizada; .NET runtime não verificado |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de pacotes, libs, SDKs, scripts
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (4 SDKs, OpenSSL 1.1.1w, 5 scripts)
- `PS4-DHW/knowledge/tools/openorbis.md` — OpenOrbis Toolchain
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core (depende de libssl 1.1)
- `PS4-DHW/knowledge/libs/goldhen-sdk.md` — GoldHEN Plugins SDK
- `PS4-DHW/knowledge/libs/libftps4.md` — libftps4
- `PS4-DHW/knowledge/libs/ps4libdoc.md` — ps4libdoc 9.00
- `AGENTS.md` — convenções de build e LD_LIBRARY_PATH

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Dependências de build (OpenOrbis, libssl 1.1) verificadas em `docs/reverse-engineering/04-packages-libraries.md` e `01-workspace-inventory.md`. Dependências de runtime (libc.prx, libSceFios2.prx, right.sprx) confirmadas em `03-applications.md`. libssl 1.1 local em `tools/libssl11/lib` (conforme AGENTS.md).

---

## 8. Observações

- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C). Também presente em `tools/openorbis/samples/*/sce_module/libSceFios2.prx`.
- .NET runtime necessário para PkgTool.Core mas não verificado no acervo.
- libssl 1.1.1w documentada como biblioteca de compatibilidade em `04-packages-libraries.md`.

---

## 9. Pendências

- [ ] Localizar `libSceFios2.prx` — JÁ LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (remover desta lista)
- [ ] Verificar se .NET runtime é necessário para PkgTool.Core
- [ ] Documentar versões exatas de cada dependência
- [ ] Criar checklist de dependências para novo projeto

---