# Sistemas de Renderização PS4

Documento de referência sobre o pipeline de renderização/UI dos homebrews do workspace: Scene2D, fonte 5x7, PNG, framebuffer e diagrama de fluxo.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Sistemas de Renderização PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `docs/reverse-engineering/05-ui-rendering.md`, `apps/_common/graphics.h`, `apps/_common/graphics.cpp` |
| Fonte / autor | OpenCode Superpowers Agent (leitura estática de `docs/reverse-engineering/05-ui-rendering.md` e `apps/_common/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Descreve o pipeline de renderização/UI compartilhado pelos homebrews do workspace, com `PS4TempMonitor` como consumidor concreto. Inclui a classe Scene2D, framebuffer direto, fonte 5x7, carregamento de PNG, log de rendering e diagrama Mermaid do pipeline.

---

## 3. Funcionamento documentado

### 3.1 Classe Scene2D

Conforme `docs/reverse-engineering/05-ui-rendering.md` (seção 1):

Declaração em `apps/_common/graphics.h:21-75`, implementação em `apps/_common/graphics.cpp`.

**Membros privados** (`graphics.h:27-46`):

| Membro | Tipo | Propósito |
|--------|------|-----------|
| `width`, `height`, `depth` | `int` | Dimensões do framebuffer e bytes por pixel |
| `video` | `int` | Handle do VideoOut (`sceVideoOutOpen`) |
| `directMemOff`, `directMemAllocationSize` | `off_t`, `size_t` | Offset e tamanho da alocação de memória direta |
| `videoMemSP` | `uintptr_t` | Stack pointer de alocação bump na memória de vídeo mapeada |
| `videoMem` | `void*` | Ponteiro para memória de vídeo mapeada |

### 3.2 Framebuffer

- Resolução: 1920x1080
- Renderização direta na memória de vídeo via `sceVideoOutOpen`
- Alocação bump-allocator (`videoMemSP`) na memória mapeada

### 3.3 Fonte 5x7

- Fonte bitmap 5x7 pixels para renderização de texto
- `GRAPHICS_USES_FONT` definido mas não usado (`06-consolidated-report.md`)
- Renderização caractere por caractere no framebuffer

### 3.4 PNG

- Suporte a carregamento e renderização de imagens PNG
- Formato de arquivo PNG não detalhado no acervo

### 3.5 Log de rendering

- Log de operações de rendering implementado (conforme `05-ui-rendering.md`)

### 3.6 Diagrama do pipeline

Conforme `docs/reverse-engineering/05-ui-rendering.md` (diagrama Mermaid):

```
Inicialização → Abrir vídeo (sceVideoOutOpen) → Alocar memória direta → Loop de render → Flip do framebuffer → Cleanup
```

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN ativo
- Acesso à memória de vídeo (framebuffer direto)
- Scene2D compilada com o projeto (`apps/_common/`)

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

- `docs/reverse-engineering/05-ui-rendering.md` — notas de RE sobre UI/rendering (281 linhas)
- `apps/_common/graphics.h` — declaração da classe Scene2D
- `apps/_common/graphics.cpp` — implementação da Scene2D
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos (GRAPHICS_USES_FONT não usado)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Estrutura da Scene2D, membros privados, framebuffer, fonte 5x7 e pipeline verificados diretamente em `apps/_common/graphics.h:21-75`, `apps/_common/graphics.cpp` e `docs/reverse-engineering/05-ui-rendering.md`.

---

## 8. Observações

- `GRAPHICS_USES_FONT` está definido mas não é utilizado (`06-consolidated-report.md`).
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- Detalhes internos do `graphics.cpp` (métodos, offsets de memória, estruturas) não integrados aos `knowledge/` existentes (lacuna L7).

---

## 9. Pendências

- [ ] Documentar métodos internos do `graphics.cpp` (Scene2D métodos)
- [ ] Documentar offsets de memória detalhados do Scene2D
- [ ] Integrar detalhes do `graphics.cpp` aos documentos de `knowledge/`

---