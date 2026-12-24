# Formato SPRX / PRX PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | SPRX / PRX PS4 |
| Tipo | formato |
| Caminho no workspace | Vários (ex.: `libc.prx`, `libSceFios2.prx`, `right.sprx` em múltiplos apps) |
| Fonte / autor | Sony (módulo/biblioteca do sistema PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

SPRX (e PRX) são módulos/bibliotecas do sistema PlayStation 4. São compartilhados por múltiplos homebrews e aplicações. O workspace contém 173 arquivos `.prx`/`.sprx` no total. Exemplos: `libc.prx`, `libSceFios2.prx`, `right.sprx`.

## 3. Funcionamento documentado

- Módulos carregados pelo sistema ou pelo homebrew em runtime.
- `right.sprx` do OneFamily menciona OpenOrbis — indica relação com a toolchain.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- `libc.prx` é biblioteca C do sistema, presente em múltiplos apps.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Presença no console | O SPRX deve estar disponível no sistema ou empacotado com o homebrew |
| Toolchain | OpenOrbis para compilar/linkar contra SPRX (quando desenvolvendo) |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Depende do SPRX; módulos do sistema variam por FW |
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (conforme log de erros 20261223.txt) |
| Incompatibilidades | SPRX de um FW pode não funcionar em outro FW |

## 6. Referências

- `DOSSIER_PS4_HOMEBREW.md` seção 8 — mapeamento de APIs/funções PS4 por área (inclui módulos)
- `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` — `libSceFios2.prx` LOCALIZADA (conforme seção 1C, 52816 bytes).
- `logs/analysis/dissecacao_onefamily_detalhada.txt` — `right.sprx` menciona OpenOrbis
- `references/ps4libdoc-9.00/` — símbolos/NIDs por módulo (FW 9.00, referência)

## 7. Confiabilidade

**Estado:** PARCIAL

**Justificativa:** A existência de `libc.prx`, `libSceFios2.prx` e `right.sprx` é confirmada pelo acervo (mencionados em relatórios e logs). Porém, a lista completa de SPRXs presentes, suas versões e funções exportadas não foi catalogada detalhadamente (ps4libdoc cobre FW 9.00, não o FW 14.00 alvo).

## 8. Observações

- `right.sprx` do OneFamily menciona OpenOrbis, ligando o homebrew à toolchain do workspace.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- Vários SPRXs são repetidos entre apps (PS4TempMonitor, APOLLO, Bluetooth Audio, Moonlight, etc.) — módulos do sistema compartilhados.

## 9. Pendências

- [ ] Catalogar todos os 173 arquivos `.prx`/`.sprx` do acervo com caminhos
- [ ] Verificar se `libSceFios2.prx` está presente em algum local do workspace — JÁ LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx`
- [ ] Mapear funções exportadas dos SPRXs mais usados
