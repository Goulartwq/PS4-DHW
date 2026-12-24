# Toolchains de Compilação PS4

Documento de referência sobre toolchains usadas para compilar homebrews PS4: OpenOrbis, clang/lld, target, flags e configuração.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Toolchains de Compilação PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/compilation/toolchains.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/01-workspace-inventory.md`, `PS4-DHW/knowledge/tools/openorbis.md`, `AGENTS.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta as toolchains de compilação usadas no workspace para desenvolvimento homebrew PS4: OpenOrbis PS4 Toolchain (clang/clang++ com target `x86_64-pc-freebsd12-elf`, linker ld.lld), CMake, Ninja, e ferramentas associadas (create-fself, PkgTool.Core).

---

## 3. Funcionamento documentado

### 3.1 OpenOrbis PS4 Toolchain

Conforme `docs/reverse-engineering/01-workspace-inventory.md`, `PS4-DHW/knowledge/tools/openorbis.md`, e `AGENTS.md`:

- Compilador: `clang`/`clang++` com target `x86_64-pc-freebsd12-elf`
- Linker: `ld.lld`
- Build system: CMake, Ninja
- Ferramentas: `create-fself` (assinatura/fake-sign), `PkgTool.Core` (empacotamento PKG)
- Caminho: `tools/openorbis/`
- Versão: OpenOrbis v0.5.4 (conforme `audit-20261224.md`)

### 3.2 Target e flags

| Item | Valor | Descrição |
|------|-------|-----------|
| Target | `x86_64-pc-freebsd12-elf` | Target do clang para PS4 (FreeBSD 12 ELF) |
| Linker | `ld.lld` | Linker LLVM usado para linkagem |
| Variável de ambiente | `OO_PS4_TOOLCHAIN` | Caminho para a toolchain OpenOrbis |
| Variável de ambiente | `LD_LIBRARY_PATH` | Inclui `tools/libssl11/lib` quando existe |

### 3.3 Dependências externas

| Dependência | Propósito | Local |
|-------------|-----------|-------|
| `libssl 1.1` | Necessário para PkgTool.Core | `tools/libssl11/lib` |
| .NET runtime | Necessário para PkgTool.Core | Não verificado no acervo |

### 3.4 Pipeline de compilação

Conforme `docs/reverse-engineering/02-workspace-architecture.mmd`:

```
source code → clang/clang++ → ld.lld → eboot.bin → create-fself → PkgTool.Core → .pkg
```

---

## 4. Requisitos

- Host: Linux x86_64 (CachyOS conforme AGENTS.md)
- Toolchain: OpenOrbis PS4 Toolchain (`tools/openorbis/`)
- Para PkgTool.Core: `libssl 1.1` em `tools/libssl11/lib`
- Variáveis de ambiente: `OO_PS4_TOOLCHAIN`, `LD_LIBRARY_PATH`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | PkgTool.Core depende de libssl 1.1; LD_LIBRARY_PATH deve ser configurado |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `tools/openorbis/` — toolchain OpenOrbis
- `tools/libssl11/lib` — libssl 1.1 para PkgTool.Core
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (OpenOrbis v0.5.4)
- `docs/reverse-engineering/02-workspace-architecture.mmd` — pipeline de build
- `PS4-DHW/knowledge/tools/openorbis.md` — OpenOrbis Toolchain
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core
- `AGENTS.md` — convenções de build do workspace
- `apps/PS4TempMonitor/build.sh` — script de build de referência

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Toolchain (clang/lld, target `x86_64-pc-freebsd12-elf`, ld.lld) verificada em `docs/reverse-engineering/01-workspace-inventory.md` e `02-workspace-architecture.mmd`. Variáveis de ambiente confirmadas em `AGENTS.md`.

---

## 8. Observações

- O workspace inclui `tools/libssl11/` com libssl 1.1 para o PkgTool.Core.
- O `build.sh` do PS4TempMonitor já exporta `LD_LIBRARY_PATH` quando `tools/libssl11/lib` existe (conforme AGENTS.md).
- Solução registrada em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`.

---

## 9. Pendências

- [ ] Documentar flags exatas de clang/lld para build PS4
- [ ] Documentar configuração completa de CMake/Ninja para PS4
- [ ] Documentar uso de create-fself e PkgTool.Core com exemplos
- [ ] Verificar se .NET runtime é necessário para PkgTool.Core

---