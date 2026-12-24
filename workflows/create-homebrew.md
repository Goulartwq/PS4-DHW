# Workflow: Criar um Homebrew PS4 do Zero

Workflow passo a passo para criar um homebrew PS4 do zero: planejamento, estrutura, código, build, metadados e empacotamento.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Workflow: Criar um Homebrew PS4 do Zero |
| Tipo | workflow operacional |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/workflows/create-homebrew.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/development/`, `apps/PS4TempMonitor/`, `docs/reverse-engineering/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Workflow completo para criar um homebrew PS4 do zero, seguindo as boas práticas documentadas no workspace: planejamento de Title ID, estrutura de diretórios, código-fonte com Scene2D e syscalls, build com OpenOrbis, metadados (param.sfo, ícone), e empacotamento com PkgTool.Core.

---

## 3. Funcionamento documentado

### Passos do workflow

### Passo 1: Planejamento

| Ação | Detalhe | Referência |
|------|---------|------------|
| Definir nome do projeto | Identificador amigável | `development/homebrew-development.md` |
| Escolher Title ID | ID único (9 chars alfanuméricos) | `development/project-structure.md` |
| Definir firmware alvo | FW 14.00 | `research/compatibility.md` |
| Confirmar desbloqueio | GoldHEN ativo | `tools/goldhen.md` |

### Passo 2: Estrutura de diretórios

```
<projeto>/
├── Makefile ou CMakeLists.txt
├── build.sh
├── src/main.cpp
├── sce_sys/param.sfo
├── sce_sys/icon0.png
└── dist/
```

Referência: `development/project-structure.md`

### Passo 3: Código-fonte

- Implementar `main.cpp` como entry point
- Usar Scene2D (`apps/_common/`) para renderização 2D
- Usar syscalls libkernel (`sceKernelGetCpuTemperature`, `scePadRead`, `sceVideoOutOpen`)

Referência: `development/application-lifecycle.md`, `development/frontend-development.md`, `development/backend-development.md`

### Passo 4: Metadados

- Criar `sce_sys/param.sfo` com TITLE_ID, CONTENT_ID
- Colocar `sce_sys/icon0.png` (512x512 RGB)

Referência: `packages/package-metadata.md`, `packages/package-resources.md`

### Passo 5: Build

- Configurar `OO_PS4_TOOLCHAIN` e `LD_LIBRARY_PATH`
- Compilar com clang/lld (target `x86_64-pc-freebsd12-elf`)
- Linkar com ld.lld → `eboot.bin`

Referência: `compilation/toolchains.md`, `compilation/build-systems.md`, `compilation/compilation-workflow.md`

### Passo 6: Empacotamento

- Executar `create-fself` no eboot.bin
- Executar `PkgTool.Core` para gerar `.pkg`

Referência: `packages/packaging-workflow.md`, `compilation/toolchains.md`

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00, GoldHEN ativo
- Host: Linux x86_64, OpenOrbis toolchain
- `libssl 1.1` para PkgTool.Core

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Conflito C1 (Title ID entre Makefile e param.sfo) |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `PS4-DHW/development/homebrew-development.md` — planejamento e arquitetura
- `PS4-DHW/development/project-structure.md` — estrutura de diretórios
- `PS4-DHW/development/application-lifecycle.md` — ciclo de vida
- `PS4-DHW/development/frontend-development.md` — interface (Scene2D)
- `PS4-DHW/development/backend-development.md` — lógica (syscalls)
- `PS4-DHW/development/package-development.md` — criação de PKG
- `PS4-DHW/development/integration.md` — integração de componentes
- `PS4-DHW/compilation/` — toolchains, build, compilação
- `PS4-DHW/packages/` — estrutura, metadados, empacotamento, validação
- `apps/PS4TempMonitor/` — exemplo de referência

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todos os passos são baseados em evidências do workspace: código de `apps/PS4TempMonitor/`, documentos de `PS4-DHW/development/`, `compilation/`, e `packages/`, e relatórios de `docs/reverse-engineering/`.

---

## 8. Observações

- Conflito C1: Title ID inconsistente entre Makefile e param.sfo no exemplo de referência.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- Nenhuma documentação oficial da Sony no acervo.

---

## 9. Pendências

- [ ] Documentar solução para conflito C1 em novos projetos
- [ ] Adicionar exemplo de homebrew mínimo (Hello World)

---

*Validado end-to-end: todos os caminhos referenciados existem no workspace (verificado em 2026-12-24).*