# Fluxo de Compilação PS4

Guia passo a passo de compilação de homebrews PS4: do código-fonte ao eboot.bin.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Fluxo de Compilação PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/compilation/compilation-workflow.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/02-workspace-architecture.mmd`, `apps/PS4TempMonitor/build.sh`, `AGENTS.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta o fluxo passo a passo de compilação de homebrews PS4: configuração do ambiente, compilação, linkagem, geração de eboot.bin, e preparação para empacotamento.

---

## 3. Funcionamento documentado

### 3.1 Pipeline de compilação

Conforme `docs/reverse-engineering/02-workspace-architecture.mmd`:

```
source code → clang/clang++ → ld.lld → eboot.bin (SELF/ELF)
```

### 3.2 Etapas do fluxo de compilação

| Etapa | Comando / Ferramenta | Entrada | Saída |
|-------|---------------------|---------|-------|
| 1. Configurar ambiente | Exportar `OO_PS4_TOOLCHAIN`, `LD_LIBRARY_PATH` | — | Ambiente configurado |
| 2. Compilar | `clang`/`clang++` (target `x86_64-pc-freebsd12-elf`) | .cpp, .h | .o |
| 3. Linkar | `ld.lld` | .o | eboot.bin |
| 4. Assinar (opcional) | `create-fself` | eboot.bin | eboot.bin (fself) |

### 3.3 Configuração de ambiente

Conforme `AGENTS.md` e `apps/PS4TempMonitor/build.sh`:

```bash
export OO_PS4_TOOLCHAIN="/home/matheus/Projetos/Ps4 Development/tools/openorbis"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/home/matheus/Projetos/Ps4 Development/tools/libssl11/lib"
```

### 3.4 Build do PS4TempMonitor (referência)

Conforme `apps/PS4TempMonitor/build.sh`:

1. Executa `./build.sh` no diretório `apps/PS4TempMonitor/`
2. Compila `src/main.cpp` com OpenOrbis toolchain
3. Gera `dist/eboot.bin`
4. Se PkgTool.Core estiver funcional, gera também `.pkg`

---

## 4. Requisitos

- Código-fonte em C/C++
- Toolchain OpenOrbis configurada (clang, lld)
- `OO_PS4_TOOLCHAIN` definido
- `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib`
- Makefile ou CMakeLists.txt no projeto

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | `libssl 1.1` necessário para PkgTool.Core; `LD_LIBRARY_PATH` deve ser configurado |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/02-workspace-architecture.mmd` — pipeline de build
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (OpenOrbis, CMake, Ninja)
- `apps/PS4TempMonitor/build.sh` — script de build de referência
- `apps/PS4TempMonitor/Makefile` — sistema de build
- `apps/PS4TempMonitor/dist/eboot.bin` — saída de build (exemplo)
- `PS4-DHW/knowledge/tools/openorbis.md` — OpenOrbis Toolchain
- `AGENTS.md` — convenções de build do workspace

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Pipeline de compilação verificado em `docs/reverse-engineering/02-workspace-architecture.mmd`. Configuração de ambiente (`OO_PS4_TOOLCHAIN`, `LD_LIBRARY_PATH`) confirmada em `AGENTS.md` e `apps/PS4TempMonitor/build.sh`. Build do PS4TempMonitor documentado como "Build OK, erros documentados" em `docs/reverse-engineering/01-workspace-inventory.md`.

---

## 8. Observações

- Build do PS4TempMonitor: "Build OK, erros documentados" (conforme `01-workspace-inventory.md`).
- `eboot.bin` duplicado (raiz vs dist) — conflito C3.
- Erros de build documentados em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`.

---

## 9. Pendências

- [ ] Documentar comandos exatos de compilação (clang flags)
- [ ] Documentar comandos exatos de linkagem (ld.lld flags)
- [ ] Criar exemplo de fluxo de compilação para novo homebrew
- [ ] Documentar como interpretar erros de build

---