# Plugins Oficiais do GoldHEN

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHEN — Plugins Oficiais |
| Tipo | referência / plugins |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-03-goldhen-specialist.md` (seção 6) |
| Fonte / autor | GoldHEN — repositório `GoldHEN/GoldHEN_Plugins_Repository` (GPL-3.0) |
| Licença | GPL-3.0 |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O GoldHEN suporta plugins PRX que se integram ao sistema via o SDK de plugins do GoldHEN. Os plugins são carregados a partir de `/data/GoldHEN/plugins/` e configurados através de `/data/GoldHEN/plugins.ini`. Este documento cataloga os 8 plugins oficiais documentados pelo Agente 3.

---

## 3. Funcionamento documentado

**Interface do plugin:**
- `plugin_load` / `plugin_unload` — carregamento e descarga do plugin.
- `module_start` / `module_stop` — ponto de entrada/saída do módulo PRX.
- Metadados: `g_plugin_name`, `g_plugin_version`, `g_plugin_author`.
- Caminho base: `GOLDHEN_PATH="/data/GoldHEN"`.
- Notificações: `Notify` via `sceKernelSendNotificationRequest`.
- Build: `-lGoldHEN_Hook -lkernel -lSceSysmodule -lSceLibcInternal`, `crtprx.o`, `create-fself --lib=...prx --paid 0x3800000000000011`.

**8 plugins oficiais:**

| Plugin | Função |
|--------|--------|
| AFR | (Auto Frame Rate?) — ajuste de taxa de quadros |
| Button Swap | Inverte botões do controle (ex.: X/O) |
| Force 1080p | Força resolução 1080p |
| Force 30 FPS | Limita taxa de quadros a 30 FPS |
| Fliprate Remover | Remove limitação de taxa de flip |
| FrameTime Logger | Registra tempo de frame |
| GamePad helper | Assistência para controle/gamepad |
| Game Patch | Aplica patches em jogos |
| No Share Blocks | Remove bloqueios de compartilhamento |

---

## 4. Requisitos

- GoldHEN ativo no console.
- SDK de plugins GoldHEN (`GoldHEN.h`, `Detour.h`, `Patcher.h`, `Syscall.h`, `Common.h`).
- Toolchain para compilar PRX (OpenOrbis ou similar).
- Arquivos PRX colocados em `/data/GoldHEN/plugins/`.
- Entradas adicionadas em `/data/GoldHEN/plugins.ini`.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Depende da versão do GoldHEN (5.05–14.04) |
| Console testado | Não testado no workspace |
| Limitações conhecidas | Plugins compilados para um firmware podem não funcionar em outro; requer GoldHEN ativo |
| Incompatibilidades | Plugin PRX deve ser compilado com as flags e paid corretas |

---

## 6. Referências

- `research-lab/reports/agente-03-goldhen-specialist.md` — seção 6 (plugins)
- `https://github.com/GoldHEN/GoldHEN_Plugins_Repository` — repositório oficial de plugins (GPL-3.0)
- `https://github.com/GoldHEN/GoldHEN_Plugins_SDK` — SDK de plugins (MIT)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** Os 8 plugins oficiais e a interface de plugin (estruturas, funções, caminhos) são documentados no repositório oficial `GoldHEN_Plugins_Repository` e confirmados pelo Agente 3.

---

## 8. Observações

- O repositório de plugins inclui um Quick Start e arquivo `plugins.ini` de exemplo.
- A compatibilidade de plugins entre firmwares é uma lacuna identificada (L8 no relatório do Agente 10).

---

## 9. Pendências

- [ ] Verificar compatibilidade de plugins GoldHEN entre firmwares (ex.: plugin compilado para FW 9.00 roda em FW 14.00?)
- [ ] Documentar procedimento completo de build de um plugin PRX

---