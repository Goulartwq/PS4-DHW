# Desenvolvimento de Lógica (Backend) PS4

Guia de desenvolvimento de lógica para homebrews PS4: syscalls, leitura de temperatura, controle, memória e integração com a interface.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Desenvolvimento de Lógica (Backend) PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/development/backend-development.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `apps/PS4TempMonitor/src/main.cpp`, `docs/reverse-engineering/03-applications.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta como desenvolver a lógica de backend de um homebrew PS4: uso de syscalls nativas do libkernel (temperatura, controle), acesso a hardware, e integração com a interface de usuário via Scene2D.

---

## 3. Funcionamento documentado

### 3.1 Syscalls e APIs do backend

Conforme `apps/PS4TempMonitor/src/main.cpp`:

| API / Syscall | Propósito | Uso no PS4TempMonitor |
|---------------|-----------|----------------------|
| `sceKernelGetCpuTemperature` | Lê temperatura da CPU | Loop principal, leitura periódica |
| `scePadRead` | Lê estado do controle | Detecção de botões (sair, etc.) |
| Outras syscalls libkernel | Operações do kernel | Não detalhadas no acervo |

### 3.2 Lógica de exemplo: PS4TempMonitor

Conforme `apps/PS4TempMonitor/src/main.cpp` (220 linhas):

1. **Inicialização**: configura Scene2D e framebuffer
2. **Loop principal**:
   - Lê temperatura da CPU via `sceKernelGetCpuTemperature`
   - Lê controle via `scePadRead`
   - Atualiza display com temperatura lida
   - Renderiza frame via Scene2D
3. **Limpeza**: libera recursos e encerra

### 3.3 Acesso a hardware

| Hardware | API | Status no acervo |
|----------|-----|------------------|
| Temperatura da CPU | `sceKernelGetCpuTemperature` | Usado em PS4TempMonitor |
| Controle (DualShock) | `scePadRead` | Usado em PS4TempMonitor |
| Vídeo / framebuffer | `sceVideoOutOpen` | Usado via Scene2D |
| Sistema de arquivos | Não documentado | Não usado no acervo |
| Rede | Não documentado | Não usado no acervo |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN ativo
- Acesso a syscalls do libkernel
- Toolchain OpenOrbis para compilação

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | NIDs de syscalls não catalogados |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `apps/PS4TempMonitor/src/main.cpp` — lógica de backend (220 linhas)
- `docs/reverse-engineering/03-applications.md` — análise de aplicações
- `docs/reverse-engineering/05-ui-rendering.md` — pipeline de rendering (integração frontend/backend)
- `PS4-DHW/knowledge/PS4_ARCHITECTURE.md` — arquitetura do sistema (syscalls)
- `PS4-DHW/knowledge/SYSTEM_INTERNALS.md` — estruturas internas
- `PS4-DHW/knowledge/TECHNICAL_GLOSSARY.md` — NID, syscalls

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Syscalls (`sceKernelGetCpuTemperature`, `scePadRead`) verificadas diretamente em `apps/PS4TempMonitor/src/main.cpp`. Lógica de backend documentada no mesmo arquivo.

---

## 8. Observações

- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- NIDs de syscalls não estão catalogados como referência técnica (lacuna L8).
- Nenhuma documentação oficial da Sony sobre syscalls do Orbis OS no acervo.

---

## 9. Pendências

- [ ] Catalogar NIDs de syscalls do Orbis OS
- [ ] Documentar mais syscalls além de temperatura e controle
- [ ] Localizar `libSceFios2.prx` — JÁ LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (remover desta lista)
- [ ] Adicionar exemplo de acesso a sistema de arquivos e rede

---