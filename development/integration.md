# Integração de Módulos e Componentes PS4

Guia de integração entre módulos e componentes de um homebrew PS4: Scene2D, lógica de backend, syscalls, metadados e empacotamento.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Integração de Módulos e Componentes PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/development/integration.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `apps/PS4TempMonitor/`, `apps/_common/`, `docs/reverse-engineering/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta como integrar os diferentes módulos e componentes de um homebrew PS4: Scene2D (frontend), syscalls de libkernel (backend), metadados (PARAM.SFO, ícone), e pipeline de build/empacotamento.

---

## 3. Funcionamento documentado

### 3.1 Componentes e integração

| Componente | Responsabilidade | Integra com |
|------------|-----------------|-------------|
| Scene2D (`apps/_common/`) | Renderização 2D, framebuffer | main.cpp (UI) |
| main.cpp (`apps/PS4TempMonitor/src/`) | Lógica de backend, loop principal | Scene2D, syscalls libkernel |
| param.sfo (`sce_sys/`) | Metadados do título | Build, empacotamento PKG |
| icon0.png (`sce_sys/`) | Ícone do título | Empacotamento PKG |
| create-fself | Assinatura do eboot | Build pipeline |
| PkgTool.Core | Geração do .pkg | eboot.bin + metadados |

### 3.2 Fluxo de integração (PS4TempMonitor)

```
1. main.cpp inclui Scene2D (apps/_common/graphics.h)
2. main.cpp chama syscalls libkernel (temperatura, controle, vídeo)
3. Scene2D inicializa vídeo (sceVideoOutOpen) e aloca memória
4. Loop principal: ler temperatura → ler controle → renderizar via Scene2D → flip
5. Build: clang/lld → eboot.bin
6. Empacotamento: create-fself → PkgTool.Core → .pkg
7. Metadados: param.sfo (TITLE_ID=BREW00083) + icon0.png
```

### 3.3 Pontos de integração conhecidos

| Ponto | Descrição | Conflito / Problema |
|-------|-----------|---------------------|
| Title ID | Makefile `BREW99999` vs `param.sfo` `BREW00083` | Conflito C1 — metadados inconsistentes |
| libSceFios2.prx | LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes) | Nenhum impacto na integração |
| eboot.bin | Duplicado (raiz vs dist) | Conflito C3 — artefato duplicado |
| GRAPHICS_USES_FONT | Definido mas não usado | Fonte 5x7 não ativada |

---

## 4. Requisitos

- Todos os componentes compilados com a mesma toolchain (OpenOrbis)
- `sce_sys/param.sfo` e `icon0.png` presentes para empacotamento
- Title ID consistente entre Makefile, param.sfo, e código

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Conflito C1 (Title ID), `GRAPHICS_USES_FONT` não usado |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `apps/PS4TempMonitor/` — exemplo de integração completa
- `apps/_common/graphics.h` / `apps/_common/graphics.cpp` — Scene2D
- `apps/PS4TempMonitor/src/main.cpp` — loop principal e syscalls
- `apps/PS4TempMonitor/sce_sys/param.sfo` — metadados
- `apps/PS4TempMonitor/Makefile` — build (conflito C1 documentado)
- `docs/reverse-engineering/02-workspace-architecture.mmd` — pipeline de build
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos e problemas

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Fluxo de integração verificado diretamente no código de `apps/PS4TempMonitor/` e `apps/_common/`, com conflitos documentados em `docs/reverse-engineering/06-consolidated-report.md`.

---

## 8. Observações

- Conflito C1 (Title ID) não resolvido — usar `BREW00083` (param.sfo) como referência até correção.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- `GRAPHICS_USES_FONT` definido mas não utilizado — renderização de texto pode ser limitada.

---

## 9. Pendências

- [ ] Documentar dependências entre Scene2D e main.cpp em detalhe
- [ ] Criar diagrama de integração de componentes
- [ ] Resolver conflito C1 (documentar, não corrigir originais)
- [ ] Localizar `libSceFios2.prx` — JÁ LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (remover desta lista)

---