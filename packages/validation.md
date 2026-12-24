# Validação de Pacotes PKG PS4

Guia de validação de integridade de pacotes PKG: verificações, ferramentas e critérios de aceitação.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Validação de Pacotes PKG PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/packages/validation.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `PS4-DHW/knowledge/formats/pkg.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta o processo de validação de pacotes PKG do PlayStation 4: verificações de integridade, ferramentas disponíveis no workspace, e critérios de aceitação para um PKG ser considerado válido.

---

## 3. Funcionamento documentado

### 3.1 Verificações de integridade

| Verificação | Descrição | Ferramenta / Método |
|-------------|-----------|---------------------|
| Magic `CNT` | Verificar que o arquivo começa com `CNT` | Leitura de header (estática) |
| Tipo de PKG | Verificar tipo 0 (application) ou 1 (Scenario #0) | Leitura do header |
| PARAM.SFO | Verificar que PARAM.SFO está presente e legível | Extração do PKG |
| TITLE_ID | Verificar TITLE_ID válido (9 chars alfanuméricos) | Leitura do PARAM.SFO |
| CONTENT_ID | Verificar CONTENT_ID presente | Leitura do PARAM.SFO |
| EBOOT.BIN | Verificar que o executável principal está presente | Extração do PKG |
| ICON0.PNG | Verificar que o ícone está presente | Extração do PKG |

### 3.2 Ferramentas de validação

| Ferramenta | Propósito | Local no workspace |
|------------|-----------|---------------------|
| `readoelf` | Análise de ELF/SELF | `scripts/` ou `tools/openorbis/` |
| `fix_elf_for_ps4.py` | Correção de ELF para PS4 | `scripts/` |
| `parse_apollo_pkg.py` | Análise de PKG (Apollo) | `scripts/` |
| `parse_psarc.py` | Análise de PSARC | `scripts/` |

### 3.3 Critérios de aceitação

Um PKG é considerado válido quando:
1. Magic `CNT` está presente no header
2. Tipo de PKG é 0 ou 1
3. PARAM.SFO está presente e legível com TITLE_ID válido
4. EBOOT.BIN está presente
5. Para PKGs homebrew: não criptografado (fake-signed ou não assinado)

### 3.4 Status de validação no acervo

| PKG | Status | Observação |
|-----|--------|------------|
| PS4TempMonitor .pkg | Build OK | Gerado por PkgTool.Core, erros documentados |
| PKGs comerciais (retail) | Criptografados | Não extraíveis sem passcode |
| Temas RAR criptografados | Inacessíveis | Precisam de passcode de PFS |

---

## 4. Requisitos

- Arquivo .pkg para validar
- Ferramentas de extração/análise do workspace (`scripts/`, `tools/openorbis/`)
- Para PKGs criptografados: passcode de PFS (não disponível)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | PKGs criptografados não validáveis sem descriptografia; temas RAR inacessíveis |
| Incompatibilidades | PKGs oficiais Sony (Netflix, YouTube, LAPY20009) não extraíveis |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de PKGs, tipos, criptografia, extração
- `docs/reverse-engineering/01-workspace-inventory.md` — contagem de arquivos (65 PKGs)
- `PS4-DHW/knowledge/formats/pkg.md` — formato PKG detalhado
- `PS4-DHW/knowledge/formats/self-elf.md` — formato SELF/ELF
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core
- `scripts/` — 5 utilitários Python de análise, patch e empacotamento

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Critérios de validação baseados em `docs/reverse-engineering/04-packages-libraries.md` e `PS4-DHW/knowledge/formats/pkg.md`. Ferramentas listadas em `scripts/` e `01-workspace-inventory.md`.

---

## 8. Observações

- Conflito C1: Title ID inconsistente pode causar falha de validação se esperado `BREW00083` mas encontrado `BREW99999`.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- 18 temas RAR criptografados em `research/pack_doc_extracted/Temas/` precisam de passcode de PFS.

---

## 9. Pendências

- [ ] Documentar comandos exatos de validação (readoelf, parse_apollo_pkg.py, etc.)
- [ ] Criar checklist de validação para PKGs homebrew
- [ ] Documentar como lidar com PKGs criptografados (quando passcode estiver disponível)
- [ ] Adicionar exemplo de relatório de validação

---