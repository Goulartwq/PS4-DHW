# Ciclo de Vida da Aplicação Homebrew PS4

Guia do ciclo de vida de um homebrew PS4: inicialização, loop principal, renderização, limpeza e encerramento.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Ciclo de Vida da Aplicação Homebrew PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/development/application-lifecycle.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `apps/PS4TempMonitor/src/main.cpp`, `apps/_common/graphics.cpp`, `docs/reverse-engineering/03-applications.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta o ciclo de vida típico de um homebrew PS4: desde a inicialização (abrir vídeo, alocar memória), passando pelo loop principal (ler entrada, atualizar lógica, renderizar frame), até a limpeza e encerramento. Baseado na aplicação de referência PS4TempMonitor.

---

## 3. Funcionamento documentado

### 3.1 Fases do ciclo de vida

| Fase | Descrição | Syscalls / APIs | Exemplo em PS4TempMonitor |
|------|-----------|-----------------|---------------------------|
| 1. Inicialização | Abrir saída de vídeo, alocar memória direta, inicializar Scene2D | `sceVideoOutOpen`, alocação bump | `apps/_common/graphics.cpp` |
| 2. Loop principal | Ler controle, atualizar lógica, renderizar frame, flip do framebuffer | `scePadRead`, Scene2D render | `apps/PS4TempMonitor/src/main.cpp` |
| 3. Limpeza | Liberar memória, fechar vídeo, encerrar | Cleanup de Scene2D | `apps/_common/graphics.cpp` |
| 4. Encerramento | Sair da aplicação | `sceKernelExit...` | `main.cpp` |

### 3.2 Exemplo: PS4TempMonitor

Conforme `apps/PS4TempMonitor/src/main.cpp` (220 linhas):

1. **Entry point**: `main()` inicia a aplicação
2. **Inicialização de UI**: Scene2D com framebuffer 1920x1080
3. **Loop principal**:
   - Lê temperatura da CPU via `sceKernelGetCpuTemperature`
   - Lê controle via `scePadRead`
   - Renderiza temperatura na tela via Scene2D
   - Flip do framebuffer
4. **Limpeza**: libera recursos alocados

### 3.3 APIs e syscalls por fase

| Fase | API / Syscall | Propósito |
|------|---------------|-----------|
| Inicialização | `sceVideoOutOpen` | Abre handle de saída de vídeo |
| Inicialização | Alocação bump (`videoMemSP`) | Aloca memória de vídeo |
| Loop | `sceKernelGetCpuTemperature` | Lê temperatura da CPU |
| Loop | `scePadRead` | Lê estado do controle |
| Loop | Scene2D render | Desenha texto e gráficos no framebuffer |
| Limpeza | Liberação de `videoMem` | Libera memória de vídeo |
| Encerramento | `sceKernelExit...` | Encerra a aplicação |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN ativo
- Acesso à memória de vídeo (framebuffer direto)
- Scene2D ou equivalente para renderização 2D

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | `libSceFios2.prx` não localizada; `GRAPHICS_USES_FONT` não usado |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `apps/PS4TempMonitor/src/main.cpp` — ciclo de vida completo (220 linhas)
- `apps/_common/graphics.h` / `apps/_common/graphics.cpp` — Scene2D (inicialização, renderização, limpeza)
- `docs/reverse-engineering/03-applications.md` — análise de aplicações
- `docs/reverse-engineering/05-ui-rendering.md` — pipeline de rendering
- `PS4-DHW/knowledge/SYSTEM_INTERNALS.md` — estruturas internas (Scene2D membros)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Ciclo de vida verificado diretamente no código fonte de `apps/PS4TempMonitor/src/main.cpp` e `apps/_common/graphics.cpp`, com syscalls citadas.

---

## 8. Observações

- O loop principal do PS4TempMonitor não tem taxa de frame fixa documentada.
- `GRAPHICS_USES_FONT` definido mas não usado — renderização de texto pode ser limitada.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).

---

## 9. Pendências

- [ ] Documentar taxa de frame recomendada
- [ ] Documentar tratamento de eventos de controle (botões, analógicos)
- [ ] Adicionar exemplo de tratamento de erro no ciclo de vida
- [ ] Documentar suspend/resume (se suportado pelo GoldHEN)

---