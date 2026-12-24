# Desenvolvimento de Interface (Frontend) PS4

Guia de desenvolvimento de interface para homebrews PS4: framebuffer, fonte 5x7, texto, PNG, Scene2D e boas práticas de rendering.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Desenvolvimento de Interface (Frontend) PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/development/frontend-development.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `apps/_common/graphics.h`, `apps/_common/graphics.cpp`, `docs/reverse-engineering/05-ui-rendering.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta como desenvolver interfaces gráficas para homebrews PS4: uso da classe Scene2D, framebuffer direto, fonte 5x7 para texto, carregamento de PNG, e o pipeline de rendering (inicialização → alocação → loop de render → flip → cleanup).

---

## 3. Funcionamento documentado

### 3.1 Scene2D

Classe de renderização 2D declarada em `apps/_common/graphics.h:21-75` e implementada em `apps/_common/graphics.cpp`.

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
- Flip do framebuffer para exibir o frame renderizado

### 3.3 Fonte 5x7

- Fonte bitmap 5x7 pixels para renderização de texto
- `GRAPHICS_USES_FONT` definido mas não usado (`06-consolidated-report.md`)
- Renderização caractere por caractere no framebuffer

### 3.4 PNG

- Suporte a carregamento e renderização de imagens PNG
- Formato de arquivo PNG não detalhado no acervo

### 3.5 Pipeline de rendering

Conforme `docs/reverse-engineering/05-ui-rendering.md`:

```
Inicialização → Abrir vídeo (sceVideoOutOpen) → Alocar memória direta → Loop de render → Flip do framebuffer → Cleanup
```

### 3.6 Log de rendering

- Log de operações de rendering implementado (conforme `05-ui-rendering.md`)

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

- `apps/_common/graphics.h` — declaração da classe Scene2D (linhas 21-75)
- `apps/_common/graphics.cpp` — implementação da Scene2D
- `docs/reverse-engineering/05-ui-rendering.md` — notas de RE sobre UI/rendering
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos (GRAPHICS_USES_FONT não usado)
- `PS4-DHW/knowledge/SYSTEM_INTERNALS.md` — estruturas internas da Scene2D
- `PS4-DHW/knowledge/RENDERING_SYSTEMS.md` — sistemas de renderização

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Estrutura da Scene2D, membros privados, framebuffer, fonte 5x7 e pipeline verificados diretamente em `apps/_common/graphics.h:21-75`, `apps/_common/graphics.cpp` e `docs/reverse-engineering/05-ui-rendering.md`.

---

## 8. Observações

- `GRAPHICS_USES_FONT` está definido mas não é utilizado (`06-consolidated-report.md`).
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- Detalhes internos do `graphics.cpp` (métodos, offsets de memória) não integrados aos `knowledge/` existentes (lacuna L7).

---

## 9. Pendências

- [ ] Documentar métodos internos do `graphics.cpp` (Scene2D métodos)
- [ ] Documentar offsets de memória detalhados do Scene2D
- [ ] Adicionar exemplo de renderização de texto completo
- [ ] Adicionar exemplo de carregamento e exibição de PNG

---