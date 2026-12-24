# Sistemas de Build PS4

Documento de referência sobre sistemas de build usados no workspace: Makefile, CMake, Ninja e scripts de build.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Sistemas de Build PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/compilation/build-systems.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `apps/PS4TempMonitor/Makefile`, `apps/PS4TempMonitor/build.sh`, `docs/reverse-engineering/02-workspace-architecture.mmd`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta os sistemas de build usados para compilar homebrews PS4 no workspace: Makefile, CMake, Ninja, e scripts de build (build.sh). Baseado em evidências do workspace, principalmente `apps/PS4TempMonitor/`.

---

## 3. Funcionamento documentado

### 3.1 Makefile

Conforme `apps/PS4TempMonitor/Makefile`:

- Sistema de build principal do PS4TempMonitor
- Define `TITLE_ID=BREW99999` (conflito C1 com `param.sfo` que usa `BREW00083`)
- Compila `src/main.cpp` com clang/lld
- Gera `eboot.bin` como saída

### 3.2 CMake e Ninja

Conforme `docs/reverse-engineering/01-workspace-inventory.md` e `02-workspace-architecture.mmd`:

- Parte da toolchain OpenOrbis
- Usados para gerar arquivos de build
- Ninja como build system de baixo nível

### 3.3 Script de build (build.sh)

Conforme `apps/PS4TempMonitor/build.sh`:

- Script shell para automação do build
- Exporta `LD_LIBRARY_PATH` com `tools/libssl11/lib` quando existe
- Orquestra compilação, linkagem, create-fself, PkgTool.Core

### 3.4 Pipeline de build

```
source code → Makefile/CMake → clang/lld → eboot.bin → create-fself → PkgTool.Core → .pkg
```

---

## 4. Requisitos

- Makefile ou CMakeLists.txt no projeto
- Toolchain OpenOrbis configurada (clang, lld, cmake, ninja)
- `OO_PS4_TOOLCHAIN` definido
- `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib` (para PkgTool.Core)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Conflito C1 entre Makefile e param.sfo (Title ID) |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `apps/PS4TempMonitor/Makefile` — sistema de build (TITLE_ID=BREW99999)
- `apps/PS4TempMonitor/build.sh` — script de build
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (CMake, Ninja)
- `docs/reverse-engineering/02-workspace-architecture.mmd` — pipeline de build
- `PS4-DHW/knowledge/tools/openorbis.md` — OpenOrbis Toolchain
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core
- `AGENTS.md` — convenções de build do workspace

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Makefile verificado em `apps/PS4TempMonitor/Makefile`. CMake/Ninja confirmados em `docs/reverse-engineering/01-workspace-inventory.md` e `02-workspace-architecture.mmd`. build.sh verificado em `apps/PS4TempMonitor/build.sh`.

---

## 8. Observações

- Conflito C1: Makefile `TITLE_ID=BREW99999` vs `param.sfo` `TITLE_ID=BREW00083`.
- `eboot.bin` duplicado (raiz vs dist) — conflito C3.
- `build.sh` exporta `LD_LIBRARY_PATH` automaticamente quando `tools/libssl11/lib` existe.

---

## 9. Pendências

- [ ] Documentar conteúdo completo do Makefile do PS4TempMonitor
- [ ] Documentar configuração CMakeLists.txt para novos projetos
- [ ] Criar exemplo de build.sh para novo homebrew
- [ ] Resolver conflito C1 (documentar, não corrigir originais)

---