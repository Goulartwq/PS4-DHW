# Desenvolvimento de Homebrew PS4

Guia de planejamento e arquitetura para criar homebrews para PlayStation 4, baseado em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Desenvolvimento de Homebrew PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/development/homebrew-development.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/`, `apps/PS4TempMonitor/`, `PS4-DHW/knowledge/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta o processo de planejamento e arquitetura para criar um homebrew PS4 do zero: escolha de Title ID, estrutura de diretórios, dependências, syscalls, ciclo de vida, e integração com o pipeline de build do OpenOrbis.

---

## 3. Funcionamento documentado

### 3.1 Planejamento de um homebrew

Antes de escrever código, definir:

| Item | Descrição | Exemplo (PS4TempMonitor) |
|------|-----------|--------------------------|
| Nome do projeto | Identificador amigável | PS4 Temp Monitor |
| Title ID | ID único do título (9 chars alfanuméricos) | BREW00083 (param.sfo) / BREW99999 (Makefile — conflito) |
| Content ID | ID de conteúdo | IV0000-BREW99999... |
| Firmware alvo | Versão mínima do console | FW 14.00 |
| Desbloqueio | GoldHEN ativo | Necessário |
| Tipo de aplicação | Jogo, utilitário, ferramenta | Utilitário de monitoramento |
| Saída de build | eboot.bin (SELF/ELF) | `apps/PS4TempMonitor/dist/eboot.bin` |

### 3.2 Decisões de arquitetura

- **UI**: renderização 2D direta no framebuffer via Scene2D (`apps/_common/`)
- **Lógica**: syscalls nativas do libkernel (temperatura, controle, vídeo)
- **Build**: clang/lld com target `x86_64-pc-freebsd12-elf`, linker ld.lld
- **Empacotamento**: `create-fself` → `PkgTool.Core` → `.pkg`
- **Metadados**: `sce_sys/param.sfo` com `TITLE_ID`, `CONTENT_ID`, `ICON0.PNG`

### 3.3 Syscalls e APIs comuns

| API / Syscall | Propósito | Usado em |
|---------------|-----------|----------|
| `sceKernelGetCpuTemperature` | Lê temperatura da CPU | `apps/PS4TempMonitor/src/main.cpp` |
| `sceVideoOutOpen` | Abre saída de vídeo (framebuffer) | `apps/_common/graphics.cpp` |
| `scePadRead` | Lê estado do controle | `apps/PS4TempMonitor/src/main.cpp` |
| `sceKernel...` | Outras syscalls libkernel | NIDs não catalogados |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN ativo
- Host: Linux x86_64, toolchain OpenOrbis PS4 Toolchain
- Para build: `cmake`, `ninja`, `clang`, `ld.lld`, `create-fself`, `PkgTool.Core`, `libssl 1.1`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | `GRAPHICS_USES_FONT` definido mas não usado |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `apps/PS4TempMonitor/src/main.cpp` — exemplo de homebrew completo (220 linhas)
- `apps/_common/graphics.h` / `apps/_common/graphics.cpp` — Scene2D (renderização 2D)
- `apps/PS4TempMonitor/sce_sys/param.sfo` — metadados (TITLE_ID=BREW00083)
- `apps/PS4TempMonitor/Makefile` — build (TITLE_ID=BREW99999 — conflito documentado)
- `docs/reverse-engineering/03-applications.md` — análise de aplicações
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos e problemas
- `PS4-DHW/knowledge/PS4_ARCHITECTURE.md` — arquitetura do sistema
- `PS4-DHW/knowledge/SYSTEM_INTERNALS.md` — estruturas internas

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Baseado em evidências diretas do workspace: código fonte de `apps/PS4TempMonitor/`, `apps/_common/`, e relatórios de `docs/reverse-engineering/` com citações de caminhos e linhas.

---

## 8. Observações

- Conflito C1: Makefile usa `BREW99999`, `param.sfo`/README/build.sh/main.cpp usam `BREW00083`. Usar `BREW00083` como referência até correção.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- Nenhuma documentação oficial da Sony no acervo.

---

## 9. Pendências

- [ ] Resolver conflito de Title ID (Makefile vs param.sfo)
- [ ] Definir convenção de Title ID para novos homebrews
- [ ] Documentar processo de escolha de Content ID
- [ ] Adicionar exemplo de homebrew mínimo (Hello World)

---