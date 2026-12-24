# Workflow: Depurar uma Aplicação PS4

Workflow passo a passo para depurar uma aplicação homebrew PS4: identificação de problemas, análise de binários, uso de ferramentas de depuração, e resolução de erros.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Workflow: Depurar uma Aplicação PS4 |
| Tipo | workflow operacional |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/workflows/debug-application.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/tools/debugging-tools.md`, `logs/analysis/`, `docs/reverse-engineering/06-consolidated-report.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Workflow passo a passo para depurar uma aplicação homebrew PS4: identificação de problemas, análise de binários com readoelf, uso de scripts Python (fix_elf_for_ps4.py, parse_apollo_pkg.py, parse_psarc.py), e consulta a relatórios de dissecção.

---

## 3. Funcionamento documentado

### Passos do workflow

### Passo 1: Identificar o problema

| Ação | Detalhe | Referência |
|------|---------|------------|
| Reproduzir o erro | Observar sintoma (crash, tela preta, erro de build) | `troubleshooting/` |
| Consultar relatórios | Ver `logs/analysis/` para problemas conhecidos | `logs/analysis/` |
| Verificar conflitos | Conflitos C1-C5 documentados | `docs/reverse-engineering/06-consolidated-report.md` |

### Passo 2: Analisar o binário

| Ferramenta | Uso | Referência |
|------------|-----|------------|
| `readoelf` | Analisar ELF/SELF (eboot.bin) | `tools/debugging-tools.md` |
| `fix_elf_for_ps4.py` | Corrigir ELF para PS4 | `tools/debugging-tools.md` |

### Passo 3: Analisar pacotes (se aplicável)

| Ferramenta | Uso | Referência |
|------------|-----|------------|
| `parse_apollo_pkg.py` | Analisar PKG | `tools/debugging-tools.md` |
| `parse_psarc.py` | Analisar arquivos PSARC | `tools/debugging-tools.md` |

### Passo 4: Resolver o problema

| Ação | Detalhe | Referência |
|------|---------|------------|
| Corrigir código-fonte | Ajustar com base na análise | `development/` |
| Recompilar | Executar workflow de compilação | `workflows/compile-project.md` |
| Reempacotar | Executar workflow de empacotamento | `workflows/create-package.md` |

---

## 4. Requisitos

- Aplicação compilada (eboot.bin) ou pacote (.pkg)
- Ferramentas de depuração (`readoelf`, scripts Python em `scripts/`)
- Apenas leitura de arquivos existentes (sem execução de binários desconhecidos)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Nenhum binário desconhecido executado; apenas análise estática |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `PS4-DHW/tools/debugging-tools.md` — readoelf, fix_elf_for_ps4.py, parse_apollo_pkg.py, parse_psarc.py
- `PS4-DHW/tools/orbis-tool.md` — Orbis Tool (ferramentas de análise)
- `PS4-DHW/logs/analysis/` — 5 relatórios de dissecção
- `PS4-DHW/docs/reverse-engineering/06-consolidated-report.md` — conflitos e problemas (E1-E19)
- `PS4-DHW/troubleshooting/` — guias de solução de problemas
- `PS4-DHW/development/` — guias de desenvolvimento (para correção)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todas as ferramentas e passos são baseados em evidências do workspace: `PS4-DHW/tools/debugging-tools.md`, `logs/analysis/`, e `docs/reverse-engineering/06-consolidated-report.md`.

---

## 8. Observações

- Nenhum binário desconhecido é executado (regra de ouro da skill).
- Conflitos C1-C5 documentados com caminhos e números de linha.
- Erros de build do PS4TempMonitor documentados em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`.

---

## 9. Pendências

- [ ] Documentar exemplos de uso de cada ferramenta de depuração
- [ ] Adicionar mais cenários de depuração (crash, tela preta, erro de runtime)

---

*Validado end-to-end: todos os caminhos referenciados existem no workspace (verificado em 2026-12-24).*