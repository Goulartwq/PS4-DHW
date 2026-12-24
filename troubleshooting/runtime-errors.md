# Erros de Runtime PS4

Guia de erros de runtime de homebrews PS4: causas, sintomas e soluções baseadas em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Erros de Runtime PS4 |
| Tipo | guia de troubleshooting |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/troubleshooting/runtime-errors.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/03-applications.md`, `PS4-DHW/knowledge/SYSTEM_INTERNALS.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta erros de runtime de homebrews PS4: falhas de syscalls, bibliotecas ausentes (`libSceFios2.prx`), problemas de framebuffer, e erros de execução no console.

---

## 3. Funcionamento documentado

### 3.1 Erros de runtime conhecidos

| ID do erro | Descrição | Causa provável | Solução | Referência |
|------------|-----------|----------------|---------|------------|
| ERRO-APP-01 | `libSceFios2.prx` LOCALIZADA | Biblioteca do sistema presente em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` | Nenhuma ação necessária | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:192-205` |
| ERRO-APP-02 | `GRAPHICS_USES_FONT` não usado | Fonte 5x7 definida mas não ativada | Investigar por que não é usado | `06-consolidated-report.md` |
| ERRO-APP-03 | (a documentar) | — | — | Placeholder |

### 3.2 Problemas conhecidos de runtime

| Problema | Descrição | Impacto | Solução |
|----------|-----------|---------|---------|
| `libSceFios2.prx` não localizada | Referenciado pelo PS4TempMonitor, não encontrado no acervo | Possível falha de runtime se a lib for necessária | Localizar no acervo ou confirmar ausência |
| `GRAPHICS_USES_FONT` não usado | Fonte 5x7 definida mas não utilizada | Renderização de texto pode ser limitada | Habilitar ou remover a define |
| Conflito C1 (Title ID) | Metadados inconsistentes | Pode causar problemas de identificação do título | Usar `BREW00083` (param.sfo) como referência |

---

## 4. Requisitos

- Aplicação compilada e executando no console (PS4 Slim, FW 14.00, GoldHEN)
- Acesso a logs de runtime (se disponíveis)
- Para análise de bibliotecas ausentes: leitura estática de `apps/` e `docs/reverse-engineering/`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Nenhum binário desconhecido executado; apenas leitura estática para diagnóstico |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/03-applications.md` — análise de aplicações, dependências de runtime
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos (GRAPHICS_USES_FONT, libSceFios2.prx)
- `PS4-DHW/knowledge/SYSTEM_INTERNALS.md` — estruturas internas (Scene2D, memória, syscalls)
- `PS4-DHW/knowledge/APPLICATION_ANALYSIS.md` — análise de aplicações
- `PS4-DHW/tools/debugging-tools.md` — ferramentas de análise de binário

---

## 7. Confiabilidade

**Estado:** `PARCIAL`

**Justificativa:** ERRO-APP-01 e ERRO-APP-02 são baseados em problemas documentados (`libSceFios2.prx` não localizada, `GRAPHICS_USES_FONT` não usado) mas os erros específicos de runtime não foram observados em execução (não executamos binários). ERRO-APP-03 é um placeholder.

---

## 8. Observações

- Nenhum binário desconhecido é executado (regra de ouro da skill), então erros de runtime são inferidos por leitura estática.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- `GRAPHICS_USES_FONT` definido mas não utilizado (`06-consolidated-report.md`).

---

## 9. Pendências

- [ ] Preencher detalhes de ERRO-APP-03
- [ ] Documentar sintomas específicos de erros de runtime (crash, tela preta, congelamento)
- [ ] Criar árvore de decisão para diagnóstico de erros de runtime
- [ ] Adicionar exemplos de logs de runtime (se disponíveis)

---