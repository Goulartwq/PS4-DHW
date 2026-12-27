# GoldHEN SDK de Plugins — Cabeçalhos e Comandos

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHEN Plugins SDK — Cabeçalhos |
| Tipo | lib / SDK |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `references/GoldHEN_Plugins_SDK-main/` ; `research-lab/reports/agente-03-goldhen-specialist.md` (seção 6); `research-lab/reports/agente-08-reverse-engineering.md` |
| Fonte / autor | GoldHEN — repositório `GoldHEN/GoldHEN_Plugins_SDK` |
| Licença | MIT |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O **GoldHEN Plugins SDK** fornece cabeçalhos e utilitários para desenvolver plugins PRX que se integram ao GoldHEN. Inclui mecanismos de detour (redirecionamento de funções), patcher de memória, interface de syscalls e o cabeçalho principal `GoldHEN.h` com definições de estruturas e protótipos.

---

## 3. Funcionamento documentado

**Cabeçalhos do SDK:**

| Cabeçalho | Função |
|-----------|--------|
| `GoldHEN.h` | Cabeçalho principal: structs (`jailbreak_backup`, `proc_info`, `proc_rw`), comandos `sys_sdk_cmd`, funções centrais |
| `Detour.h` | Hook de funções x64/x32: macros `HOOK_INIT`, `HOOK32`, `HOOK_CONTINUE`, `UNHOOK` |
| `Patcher.h` | Instalação e restauração de patches em memória |
| `Syscall.h` | Interface para syscalls: `orbis_syscall`, `sys_dynlib_dlsym`, `sys_dynlib_load_prx` |
| `Common.h` | Agregador do SDK (inclui os outros cabeçalhos) |
| `HDE64.h` | Disassembler de instruções x64 (suporte ao Detour) |
| `Table64.h` | Tabela de deslocamentos para x64 |
| `Utilities.h` | Funções utilitárias |

**Comandos SDK (`sys_sdk_cmd`):**

| Comando | Valor | Função |
|---------|-------|--------|
| VERSION | 0 | Versão do SDK |
| KLOG | 1 | Log de kernel |
| JAILBREAK | 2 | Ativar jailbreak |
| UNJAILBREAK | 3 | Desativar jailbreak |
| PROCESS_INFO | 4 | Informações de processo |
| PROCESS_RW | 5 | Leitura/escrita de processo |
| PROCESS_PRX_LOAD | 6 | Carregar PRX em processo |
| PROCESS_PRX_UNLOAD | 7 | Descargar PRX de processo |

**Syscalls Orbis OS exemplos:**
- `sceKernelSendNotificationRequest` — notificações
- `sceSysmoduleLoadModule` — carregar módulo
- `sceKernelOpen` / `sceKernelStat` — operações de arquivo
- `fopen` — I/O padrão
- `sceScreenShot*` — captura de tela
- `sceVideoRecordingSetInfo` — gravação de vídeo
- `sceRemoteplayProhibit*` — controle de Remote Play

---

## 4. Requisitos

- GoldHEN ativo no console.
- Cabeçalhos do SDK (`GoldHEN.h`, `Detour.h`, `Patcher.h`, `Syscall.h`, `Common.h`).
- Toolchain para compilar PRX (OpenOrbis).
- `crtprx.o` para build de PRX.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Depende da versão do GoldHEN |
| Console testado | Não testado no workspace |
| Limitações conhecidas | Headers são para desenvolvimento de plugins, não para uso direto em homebrew sem GoldHEN |
| Incompatibilidades | Plugins requerem GoldHEN carregado na memória |

---

## 6. Referências

- `references/GoldHEN_Plugins_SDK-main/` — código-fonte local dos cabeçalhos
- `research-lab/reports/agente-03-goldhen-specialist.md` — seção 6 (SDK headers)
- `research-lab/reports/agente-08-reverse-engineering.md` — análise do SDK (seção 2.4)
- `https://github.com/GoldHEN/GoldHEN_Plugins_SDK` — repositório oficial do SDK
- `https://raw.githubusercontent.com/GoldHEN/GoldHEN_Plugins_SDK/main/include/GoldHEN.h` — cabeçalho principal
- `https://raw.githubusercontent.com/GoldHEN/GoldHEN_Plugins_SDK/main/include/Detour.h` — Detour
- `https://raw.githubusercontent.com/GoldHEN/GoldHEN_Plugins_SDK/main/include/Patcher.h` — Patcher
- `https://raw.githubusercontent.com/GoldHEN/GoldHEN_Plugins_SDK/main/include/Syscall.h` — Syscall
- `https://raw.githubusercontent.com/GoldHEN/GoldHEN_Plugins_SDK/main/include/Common.h` — Common

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todos os 8 cabeçalhos do SDK foram lidos integralmente no workspace (`references/GoldHEN_Plugins_SDK-main/`) e suas URLs cruas verificadas no GitHub. Estruturas, comandos e macros estão documentados no relatório do Agente 3 e confirmados pela análise estática do Agente 8.

---

## 8. Observações

- O Agente 8 confirmou que os headers `Detour.h`, `Patcher.h`, `Syscall.h`, `GoldHEN.h`, `Common.h`, `HDE64.h`, `Table64.h`, `Utilities.h` estão presentes no workspace.
- O SDK é MIT licensed, enquanto o repositório de plugins é GPL-3.0.

---

## 9. Pendências

- [ ] Documentar exemplo completo de plugin usando Detour + Patcher
- [ ] Verificar compatibilidade do SDK entre versões do GoldHEN

---