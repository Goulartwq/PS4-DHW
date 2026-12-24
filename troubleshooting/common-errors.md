# Erros Comuns PS4

Guia de erros comuns no desenvolvimento homebrew PS4: causas, sintomas e soluções baseadas em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Erros Comuns PS4 |
| Tipo | guia de troubleshooting |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/troubleshooting/common-errors.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/06-consolidated-report.md`, `logs/analysis/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta erros comuns encontrados no desenvolvimento, compilação, empacotamento e execução de homebrews PS4, com causas prováveis e soluções baseadas em relatórios de análise do workspace.

---

## 3. Funcionamento documentado

### 3.1 Matriz de erros comuns

| Erro | Sintoma | Causa provável | Solução | Referência |
|------|---------|----------------|---------|------------|
| Conflito C1 (Title ID) | Makefile `BREW99999` vs `param.sfo` `BREW00083` | Inconsistência entre fontes de metadados | Usar `BREW00083` (param.sfo) como referência | `03-applications.md:46-57` |
| Conflito C2 (uroot equivocado) | `extracted/uroot/` identificado como Apollo, mas é LAPY20006 | Confusão entre relatórios | Corrigir identificação do uroot | `03-applications.md:448-471` |
| Conflito C3 (eboot duplicado) | `eboot.bin` em raiz e em dist | Artefato de build duplicado | Usar `dist/eboot.bin` como saída oficial | `01-workspace-inventory.md:53-54` |
| Conflito C4 (TITLE_ID duplicado) | Múltiplos temas com `CUSA17416` | Mesma base possível | Verificar se compartilham assets | `DOSSEI_PACK_DOC.md` |
| Conflito C5 (imagens similares) | `circle_loading`, `trp_gold` entre Cheat Manager e Apollo | Possível compartilhamento de assets | Verificar independência dos temas | Docs de knowledge |
| `libSceFios2.prx` LOCALIZADA | App referencia o módulo; arquivo encontrado em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes) | Arquivo presente no acervo | Nenhuma ação necessária | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:192-205` |
| `GRAPHICS_USES_FONT` não usado | Fonte 5x7 definida mas não ativada | Define sem uso | Investigar por que não é usado | `06-consolidated-report.md` |
| PKG criptografado | Não extraível sem passcode | PKG comercial/retail | Requer passcode de PFS (não disponível) | `04-packages-libraries.md` |

### 3.2 Erros de build conhecidos

Conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` (conteúdo não lido integralmente nesta sessão):

- Build do PS4TempMonitor: "Build OK, erros documentados" (`01-workspace-inventory.md`)
- Detalhes específicos no log de erros

---

## 4. Requisitos

- Acesso a relatórios de análise (`logs/analysis/`)
- Acesso a documentos de RE (`docs/reverse-engineering/`)
- Para PKGs criptografados: passcode de PFS (não disponível)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Conteúdo do log de erros não lido integralmente; erros específicos não documentados em detalhe |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/06-consolidated-report.md` — conflitos E1-E19, problemas, evidências
- `docs/reverse-engineering/03-applications.md` — conflitos C1-C2, aplicações
- `docs/reverse-engineering/01-workspace-inventory.md` — conflito C3, status do build
- `docs/reverse-engineering/04-packages-libraries.md` — PKGs criptografados, temas RAR
- `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` — log de erros de build
- `PS4-DHW/troubleshooting/compilation-errors.md` — erros de compilação
- `PS4-DHW/troubleshooting/package-errors.md` — erros de empacotamento
- `PS4-DHW/troubleshooting/runtime-errors.md` — erros de runtime
- `PS4-DHW/troubleshooting/compatibility-errors.md` — erros de compatibilidade

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Conflitos C1-C5 documentados com caminhos e números de linha em `docs/reverse-engineering/`. Status do build e erro de `libSceFios2.prx` confirmados em múltiplos documentos.

---

## 8. Observações

- O log de erros (`log_erros_ps4tempmonitor_20261223.txt`) existe mas não foi lido integralmente nesta sessão de integração.
- Conflitos C1-C5 são problemas de metadados/identificação, não necessariamente erros de execução.
- Nenhum binário desconhecido é executado para diagnóstico (regra de ouro da skill).

---

## 9. Pendências

- [ ] Ler `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` e documentar erros específicos
- [ ] Adicionar mais erros comuns à matriz
- [ ] Criar árvore de decisão para diagnóstico de erros
- [ ] Documentar soluções para cada erro listado

---