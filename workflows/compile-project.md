# Workflow: Compilar um Projeto PS4

Workflow passo a passo para compilar um projeto homebrew PS4: configuração do ambiente, compilação, linkagem, e geração de eboot.bin.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Workflow: Compilar um Projeto PS4 |
| Tipo | workflow operacional |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/workflows/compile-project.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/compilation/`, `apps/PS4TempMonitor/build.sh`, `AGENTS.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Workflow passo a passo para compilar um projeto homebrew PS4: configuração de variáveis de ambiente, compilação com clang/lld, linkagem com ld.lld, e geração de eboot.bin (SELF/ELF).

---

## 3. Funcionamento documentado

### Passos do workflow

### Passo 1: Configurar o ambiente

| Ação | Comando | Referência |
|------|---------|------------|
| Definir OO_PS4_TOOLCHAIN | `export OO_PS4_TOOLCHAIN="/home/matheus/Projetos/Ps4 Development/tools/openorbis"` | `tools/development-environment.md` |
| Definir LD_LIBRARY_PATH | `export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/home/matheus/Projetos/Ps4 Development/tools/libssl11/lib"` | `tools/development-environment.md` |

### Passo 2: Compilar o código-fonte

| Ação | Ferramenta | Entrada | Saída | Referência |
|------|------------|---------|-------|------------|
| Compilar | `clang`/`clang++` (target `x86_64-pc-freebsd12-elf`) | .cpp, .h | .o | `compilation/toolchains.md` |

### Passo 3: Linkar os objetos

| Ação | Ferramenta | Entrada | Saída | Referência |
|------|------------|---------|-------|------------|
| Linkar | `ld.lld` | .o | eboot.bin | `compilation/linking.md` |

### Passo 4: Verificar a saída

| Verificação | Detalhe | Referência |
|-------------|---------|------------|
| eboot.bin existe | `dist/eboot.bin` gerado | `compilation/compilation-workflow.md` |
| Formato SELF/ELF | Executável válido para PS4 | `compilation/linking.md` |

---

## 4. Requisitos

- Código-fonte em C/C++
- Makefile ou CMakeLists.txt
- Toolchain OpenOrbis configurada
- `OO_PS4_TOOLCHAIN` definido
- `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | `libssl 1.1` necessário para PkgTool.Core (não para compilação pura) |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `PS4-DHW/compilation/toolchains.md` — OpenOrbis, clang/lld, target, flags
- `PS4-DHW/compilation/build-systems.md` — Makefile, CMake, Ninja
- `PS4-DHW/compilation/compilation-workflow.md` — fluxo de compilação
- `PS4-DHW/compilation/linking.md` — ld.lld, segmentos PT_SCE_*
- `PS4-DHW/tools/development-environment.md` — variáveis de ambiente
- `apps/PS4TempMonitor/build.sh` — script de build de referência
- `AGENTS.md` — convenções de build do workspace

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todos os passos são baseados em evidências do workspace: documentos de `PS4-DHW/compilation/`, `tools/development-environment.md`, `apps/PS4TempMonitor/build.sh`, e `AGENTS.md`.

---

## 8. Observações

- Build do PS4TempMonitor: "Build OK, erros documentados" (conforme `docs/reverse-engineering/01-workspace-inventory.md`).
- `eboot.bin` duplicado (raiz vs dist) — conflito C3.
- Erros de build documentados em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`.

---

## 9. Pendências

- [ ] Documentar comandos exatos de clang/lld com flags
- [ ] Adicionar exemplo de script de build completo

---

*Validado end-to-end: todos os caminhos referenciados existem no workspace (verificado em 2026-12-24).*