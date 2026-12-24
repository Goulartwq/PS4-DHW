# ps4libdoc 9.00

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | ps4libdoc 9.00 |
| Tipo | lib / referência de símbolos |
| Caminho no workspace | `references/ps4libdoc-9.00/` (+ doc em `references/ps4libdoc-doc/`) |
| Fonte / autor | Cena PS4 (documentação de símbolos/NIDs por módulo) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Banco de símbolos/NIDs por módulo do PS4, específico do firmware 9.00. Fornece JSON com símbolos e NIDs (Navegation IDs) de cada módulo do sistema. Útil para engenharia reversa e desenvolvimento de homebrew que precisa chamar funções do sistema por NID.

## 3. Funcionamento documentado

- Mapa de símbolos por módulo (áreas: VideoOut, Pad/Input, User Service, System Service, etc.).
- Arquivos JSON com símbolos e NIDs.
- Documentação adicional em `references/ps4libdoc-doc/`.

Áreas mapeadas (conforme DOSSIER_PS4_HOMEBREW.md seção 8):
- 8.1 Kernel (`orbis/Kernel.h`): alocação de memória, threads, equeue, eventos, semáforos, mutexes.
- 8.2 File I/O (`orbis/FileIO.h`): fopen, fread, fwrite, fclose, etc.
- 8.3 System Service (`orbis/SystemService.h`): status, eventos, suspensão.
- 8.4 User Service (`orbis/UserService.h`): usuários, login, foreground.
- 8.5 Pad/Input (`orbis/Pad.h`): controle, botões, light bar, vibração.
- 8.6 VideoOut / gráfico (`orbis/VideoOut.h`): buffers, flip, pixel format, VSYNC.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Contexto | Desenvolvimento/RE de homebrew PS4 |
| Firmware de referência | FW 9.00 (não o FW 14.00 alvo do workspace) |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 9.00 (documentação específica) |
| Console testado | Não aplicável (referência de símbolos) |
| Limitações conhecidas | Cobre FW 9.00, não o FW 14.00 alvo do workspace — usar como referência cruzada apenas |
| Incompatibilidades | NIDs e símbolos podem diferir entre FW 9.00 e FW 14.00 |

## 6. Referências

- `references/ps4libdoc-9.00/` — símbolos/NIDs por módulo (JSON)
- `references/ps4libdoc-doc/` — documentação do ps4libdoc
- `DOSSIER_PS4_HOMEBREW.md` seção 8 — APIs/funções PS4 úteis (mapa por área)

## 7. Confiabilidade

**Estado:** PARCIAL

**Justificativa:** O ps4libdoc 9.00 está presente e documentado, mas cobre FW 9.00, não o FW 14.00 alvo do workspace. Os símbolos e NIDs podem não corresponder ao FW 14.00, então a confiabilidade para o alvo real é parcial.

## 8. Observações

- O mapeamento de APIs no DOSSIER_PS4_HOMEBREW.md seção 8 se baseia nos cabeçalhos `orbis/*.h` e é compatível com a abordagem do ps4libdoc.
- Para o FW 14.00, seria necessário um ps4libdoc específico desse firmware (não presente no acervo).

## 9. Pendências

- [ ] Verificar se os símbolos do ps4libdoc 9.00 são compatíveis com FW 14.00 (provavelmente não são)
- [ ] Buscar documentação de símbolos para FW 14.00 no acervo (se existir)
