# Orbis Tool — Ferramentas de Análise e Reverse Engineering PS4

Documento de referência sobre o Orbis Tool: ferramentas de análise e RE disponíveis no workspace para engenharia reversa de homebrews PS4.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Orbis Tool — Ferramentas de Análise e RE PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/tools/orbis-tool.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/01-workspace-inventory.md`, `scripts/`, `docs/reverse-engineering/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta as ferramentas de análise e reverse engineering disponíveis no workspace para engenharia reversa de homebrews PS4: scripts Python, utilitários de extração, parse de ELF/SELF, parse de PKG, e parse de PSARC.

---

## 3. Funcionamento documentado

### 3.1 Scripts Python no workspace

Conforme `docs/reverse-engineering/01-workspace-inventory.md` (5 scripts) e `04-packages-libraries.md`:

| Script | Propósito | Uso |
|--------|-----------|-----|
| `fix_elf_for_ps4.py` | Correção de ELF para PS4 | Análise e correção de executáveis |
| `parse_apollo_pkg.py` | Análise de PKG (Apollo Save Tool) | Extração e análise de pacotes PKG |
| `parse_psarc.py` | Análise de arquivos PSARC | Parse de arquivos compactados PSARC |
| (2 outros scripts) | Análise, patch e empacotamento | Utilitários gerais de RE |

### 3.2 Utilitários de RE

| Utilitário | Propósito | Local |
|------------|-----------|-------|
| `readoelf` | Análise de ELF/SELF | `scripts/` ou `tools/openorbis/` |
| Scripts de extração | Extração de PKGs | `scripts/` |
| Scripts de patch | Patch de binários | `scripts/` |

### 3.3 Metodologia de RE

Conforme `docs/reverse-engineering/README.md` e `06-consolidated-report.md`:

1. Leitura estática apenas (nenhum arquivo modificado)
2. Nenhum binário desconhecido executado
3. Toda afirmação cita caminhos e números de linha
4. Estados de confiabilidade aplicados (CONFIRMADO, PARCIAL, etc.)

---

## 4. Requisitos

- Python 3 para executar os scripts em `scripts/`
- Apenas leitura de arquivos existentes (sem execução de binários desconhecidos)
- Toolchain OpenOrbis para `readoelf` e outras ferramentas de análise

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (contexto de RE) |
| Console testado | N/A (ferramentas de análise, não rodam no console) |
| Limitações conhecidas | Scripts em Python; nenhum binário desconhecido executado |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (5 scripts Python)
- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de scripts de RE
- `docs/reverse-engineering/06-consolidated-report.md` — relatório consolidado com estados de confiabilidade
- `scripts/` — 5 utilitários Python de análise, patch e empacotamento
- `PS4-DHW/knowledge/DEVELOPMENT_METHODS.md` — métodos de RE aplicados

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** 5 scripts Python contados em `docs/reverse-engineering/01-workspace-inventory.md`. Nomes e propósitos de 3 scripts (`fix_elf_for_ps4.py`, `parse_apollo_pkg.py`, `parse_psarc.py`) confirmados em `04-packages-libraries.md`. Metodologia de RE documentada em `README.md` e `06-consolidated-report.md`.

---

## 8. Observações

- Apenas 3 de 5 scripts têm nomes confirmados no acervo; 2 scripts não têm nome/documentação detalhada.
- Nenhum binário desconhecido é executado (regra de ouro da skill).
- O Orbis Tool não é um produto comercial único; refere-se ao conjunto de ferramentas de análise do workspace.

---

## 9. Pendências

- [ ] Identificar nomes e propósitos dos 2 scripts Python não documentados
- [ ] Documentar uso detalhado de cada script de RE
- [ ] Criar guia de engenharia reversa passo a passo
- [ ] Documentar integração entre scripts de RE

---