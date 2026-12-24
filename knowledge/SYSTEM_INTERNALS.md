# Estruturas Internas do Sistema PS4

Documento de referência sobre estruturas internas de dados, Scene2D, framebuffer, memória direta e NIDs, baseado em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Estruturas Internas do Sistema PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `apps/_common/graphics.h`, `apps/_common/graphics.cpp`, `docs/reverse-engineering/05-ui-rendering.md` |
| Fonte / autor | OpenCode Superpowers Agent (leitura estática de `apps/_common/` e `docs/reverse-engineering/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta as estruturas de memória e dados usadas pelos homebrews do workspace: a classe Scene2D (framebuffer direto, alocação de memória de vídeo, renderização 2D), membros privados da classe, pipeline de renderização, e como os homebrews interagem com o hardware do PS4 via syscalls e bibliotecas do sistema.

---

## 3. Funcionamento documentado

### 3.1 Classe Scene2D

Declarada em `apps/_common/graphics.h:21-75` e implementada em `apps/_common/graphics.cpp`.

**Membros privados** (`graphics.h:27-46`):

| Membro | Tipo | Propósito |
|--------|------|-----------|
| `width`, `height`, `depth` | `int` | Dimensões do framebuffer e bytes por pixel |
| `video` | `int` | Handle do VideoOut retornado por `sceVideoOutOpen` |
| `directMemOff`, `directMemAllocationSize` | `off_t`, `size_t` | Offset e tamanho alocado da memória direta |
| `videoMemSP` | `uintptr_t` | "Stack pointer" de alocação bump na memória de vídeo mapeada |
| `videoMem` | `void*` | Ponteiro para a memória de vídeo mapeada |

### 3.2 Framebuffer

- Resolução: 1920x1080 (conforme `main.cpp`)
- Renderização direta na memória de vídeo via `sceVideoOutOpen`
- Alocação bump-allocator (`videoMemSP`) na memória mapeada

### 3.3 Fonte e texto

- Fonte 5x7 pixels (definida em `GRAPHICS_USES_FONT`, mas não usada conforme `06-consolidated-report.md`)
- Renderização de texto caractere por caractere no framebuffer

### 3.4 PNG

- Suporte a carregamento e renderização de imagens PNG
- Formato de arquivo não detalhado no acervo

### 3.5 Syscalls e APIs usadas

| API / Syscall | Propósito | Fonte |
|---------------|-----------|-------|
| `sceVideoOutOpen` | Abre handle de saída de vídeo | `apps/_common/graphics.cpp` |
| `sceKernelGetCpuTemperature` | Lê temperatura da CPU | `apps/PS4TempMonitor/src/main.cpp` |
| `scePadRead` | Lê estado do controle | `apps/PS4TempMonitor/src/main.cpp` |
| `sceKernel...` | Outras syscalls libkernel | NIDs não catalogados no acervo |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN ativo
- Acesso à memória de vídeo (framebuffer direto)
- Toolchain OpenOrbis para compilação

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

- `apps/_common/graphics.h` — declaração da classe Scene2D (linhas 21-75)
- `apps/_common/graphics.cpp` — implementação da Scene2D
- `apps/PS4TempMonitor/src/main.cpp` — uso de syscalls (temperatura, controle, vídeo)
- `apps/PS4TempMonitor/sce_module/libSceFios2.prx` — módulo do sistema LOCALIZADO (52816 bytes, conforme log de erros 20261223.txt seção 1C)
- `docs/reverse-engineering/05-ui-rendering.md` — notas de RE sobre UI/rendering
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos e problemas identificados

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Estruturas da classe Scene2D verificadas diretamente em `apps/_common/graphics.h:21-75` e `apps/_common/graphics.cpp`. Syscalls verificadas em `apps/PS4TempMonitor/src/main.cpp`. `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).

---

## 8. Observações

- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C). Também presente em `tools/openorbis/samples/*/sce_module/libSceFios2.prx`.
- `GRAPHICS_USES_FONT` está definido mas não é utilizado (`06-consolidated-report.md`).
- NIDs de syscalls não estão catalogados como referência técnica no acervo (lacuna L8 do plano de integração).

---

## 9. Pendências

- [ ] Catalogar NIDs de syscalls do Orbis OS
- [ ] Documentar offsets de memória detalhados do Scene2D

---