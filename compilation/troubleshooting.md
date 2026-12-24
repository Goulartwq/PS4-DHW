# Erros de Compilação PS4

Guia de solução de problemas de compilação: erros comuns, causas e soluções baseadas em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Erros de Compilação PS4 |
| Tipo | guia de troubleshooting |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/compilation/troubleshooting.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`, `docs/reverse-engineering/06-consolidated-report.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta erros comuns de compilação de homebrews PS4, suas causas e soluções, baseados em relatórios de análise do workspace (especialmente erros de build do PS4TempMonitor).

---

## 3. Funcionamento documentado

### 3.1 Erros conhecidos

Conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` e `docs/reverse-engineering/06-consolidated-report.md`:

| Erro | Descrição | Causa provável | Solução |
|------|-----------|----------------|---------|
| ERRO-BUILD-01 | Erro de build do PS4TempMonitor | Detalhes em log de erros | Ver `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` |
| ERRO-BUILD-02 | (a documentar) | — | — |
| ERRO-BUILD-03 | (a documentar) | — | — |
| ERRO-BUILD-04 | (a documentar) | — | — |
| ERRO-BUILD-05 | (a documentar) | — | — |
| ERRO-BUILD-06 | (a documentar) | — | — |

### 3.2 Status do build do PS4TempMonitor

Conforme `docs/reverse-engineering/01-workspace-inventory.md`:
- Build: "Build OK, erros documentados"
- Erros detalhados em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`

### 3.3 Problemas conhecidos de compilação

| Problema | Descrição | Impacto |
|----------|-----------|---------|
| Conflito C1 (Title ID) | Makefile `BREW99999` vs `param.sfo` `BREW00083` | Metadados inconsistentes no PKG |
| `libssl 1.1` ausente | PkgTool.Core depende de libssl 1.1 | Falha no empacotamento .pkg |
| `LD_LIBRARY_PATH` não configurado | Não inclui `tools/libssl11/lib` | PkgTool.Core não encontra libssl |
| `libSceFios2.prx` não localizada | Referenciado pelo app, não encontrado | Possível erro de runtime |

---

## 4. Requisitos

- Log de erros de build (`logs/analysis/log_erros_ps4tempmonitor_20261223.txt`)
- Toolchain OpenOrbis configurada
- Acesso aos arquivos de build (eboot.bin, .pkg, logs)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Erros de build documentados apenas no log; não há lista exaustiva de erros |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` — log de erros de build do PS4TempMonitor
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos e problemas (E1-E19)
- `docs/reverse-engineering/01-workspace-inventory.md` — status do build (Build OK, erros documentados)
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core (depende de libssl 1.1)
- `AGENTS.md` — convenções de build e LD_LIBRARY_PATH

---

## 7. Confiabilidade

**Estado:** `PARCIAL`

**Justificativa:** Erros de build do PS4TempMonitor estão documentados em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`, mas o conteúdo detalhado do log não foi lido integralmente nesta sessão. Outros erros (ERRO-BUILD-02 a 06) estão listados como placeholders sem detalhes.

---

## 8. Observações

- O log de erros (`log_erros_ps4tempmonitor_20261223.txt`) existe mas não foi lido nesta sessão de integração.
- Conflito C1 (Title ID) é um problema de metadados, não de compilação propriamente dita, mas afeta o PKG gerado.
- `libssl 1.1` é uma dependência conhecida que pode causar falha de empacotamento se não configurada.

---

## 9. Pendências

- [ ] Ler `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` e documentar erros específicos
- [ ] Preencher detalhes de ERRO-BUILD-02 a ERRO-BUILD-06
- [ ] Adicionar soluções para cada erro conhecido
- [ ] Criar checklist de diagnóstico de erros de build

---