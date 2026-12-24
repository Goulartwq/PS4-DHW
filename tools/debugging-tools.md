# Ferramentas de Depuração PS4

Documento de referência sobre ferramentas de depuração e análise de binários no workspace: readoelf, fix_elf_for_ps4.py, parse_apollo_pkg.py, parse_psarc.py, e utilitários de extração.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Ferramentas de Depuração PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/tools/debugging-tools.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `scripts/`, `logs/analysis/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta as ferramentas de depuração e análise de binários disponíveis no workspace: readoelf para ELF/SELF, scripts Python para parse de PKG/PSARC/ELF, e utilitários de extração e patch.

---

## 3. Funcionamento documentado

### 3.1 Ferramentas de análise de binário

Conforme `docs/reverse-engineering/04-packages-libraries.md` e `scripts/`:

| Ferramenta | Propósito | Tipo | Local |
|------------|-----------|------|-------|
| `readoelf` | Análise de ELF/SELF | Utilitário | `scripts/` ou `tools/openorbis/` |
| `fix_elf_for_ps4.py` | Correção de ELF para PS4 | Script Python | `scripts/` |
| `parse_apollo_pkg.py` | Análise de PKG (Apollo) | Script Python | `scripts/` |
| `parse_psarc.py` | Análise de arquivos PSARC | Script Python | `scripts/` |

### 3.2 Utilitários de extração e patch

| Utilitário | Propósito | Local |
|------------|-----------|-------|
| Scripts de extração de PKG | Extrair conteúdo de pacotes PKG | `scripts/` |
| Scripts de patch | Patch de binários | `scripts/` |

### 3.3 Relatórios de dissecção

Conforme `logs/analysis/`:

| Relatório | Assunto | Propósito |
|-----------|---------|-----------|
| OneFamily | Análise de homebrew | Dissecção de aplicação |
| Cheats Manager | Análise de PKG criptografado | Análise de package |
| Erros PS4TempMonitor | Log de erros de build | Diagnóstico de compilação |
| Apollo Save Tool | Análise de PKG | Dissecção de package |
| Apollo Temperatura | Análise de temperatura | Análise específica |

---

## 4. Requisitos

- Python 3 para scripts em `scripts/`
- Apenas leitura de arquivos existentes (sem execução de binários desconhecidos)
- Toolchain OpenOrbis para `readoelf`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (contexto de análise) |
| Console testado | N/A (ferramentas de análise, host Linux) |
| Limitações conhecidas | Nenhum binário desconhecido executado; apenas leitura estática |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de 5 scripts de RE
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (5 scripts Python)
- `scripts/` — 5 utilitários Python de análise, patch e empacotamento
- `logs/analysis/` — 5 relatórios de dissecção
- `PS4-DHW/knowledge/DEVELOPMENT_METHODS.md` — métodos de RE aplicados
- `PS4-DHW/tools/orbis-tool.md` — Orbis Tool (ferramentas de análise)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** 5 scripts Python contados em `docs/reverse-engineering/01-workspace-inventory.md`. Nomes confirmados de 4 ferramentas (`readoelf`, `fix_elf_for_ps4.py`, `parse_apollo_pkg.py`, `parse_psarc.py`) em `04-packages-libraries.md`. 5 relatórios de dissecção em `logs/analysis/`.

---

## 8. Observações

- Apenas 4 de 5 scripts têm nomes confirmados; 1 script não tem nome/documentação detalhada.
- Nenhum binário desconhecido é executado (regra de ouro da skill).
- Relatórios de dissecção fornecem evidências para análise de aplicações e pacotes.

---

## 9. Pendências

- [ ] Identificar o 5º script Python não nomeado
- [ ] Documentar uso detalhado de cada ferramenta de depuração
- [ ] Criar exemplos de uso (readoelf em eboot.bin, parse_apollo_pkg.py em PKG)
- [ ] Documentar integração entre ferramentas de depuração

---