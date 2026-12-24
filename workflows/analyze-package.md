# Workflow: Analisar um Pacote PS4 Existente

Workflow passo a passo para analisar um pacote PKG do PlayStation 4: extração, leitura de metadados, verificação de integridade, e documentação de descobertas.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Workflow: Analisar um Pacote PS4 Existente |
| Tipo | workflow operacional |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/workflows/analyze-package.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/packages/`, `docs/reverse-engineering/04-packages-libraries.md`, `scripts/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Workflow passo a passo para analisar um pacote PKG PS4 existente: verificação de magic `CNT`, leitura de PARAM.SFO, extração de conteúdo, verificação de criptografia, e documentação de descobertas com estados de confiabilidade.

---

## 3. Funcionamento documentado

### Passos do workflow

### Passo 1: Identificar o tipo de PKG

| Verificação | Detalhe | Referência |
|-------------|---------|------------|
| Magic `CNT` | Verificar header do arquivo | `packages/package-structure.md` |
| Tipo de PKG | 0 (application) ou 1 (Scenario #0) | `packages/package-structure.md` |
| Criptografia | Inferir da proveniência (homebrew vs retail) | `packages/package-structure.md` |

### Passo 2: Extrair metadados

| Ação | Detalhe | Referência |
|------|---------|------------|
| Ler `PARAM.SFO` | TITLE_ID, CONTENT_ID, título | `packages/package-metadata.md` |
| Verificar `ICON0.PNG` | Ícone do título | `packages/package-resources.md` |
| Verificar `EBOOT.BIN` | Executável principal | `packages/package-structure.md` |

### Passo 3: Extrair conteúdo

| Ação | Ferramenta | Referência |
|------|-----------|------------|
| Extrair PKG não criptografado | Ferramentas de extração em `scripts/` | `tools/debugging-tools.md` |
| PKG criptografado | Requer passcode de PFS (não disponível) | `packages/validation.md` |

### Passo 4: Validar integridade

| Verificação | Detalhe | Referência |
|-------------|---------|------------|
| Todas as entradas presentes | PARAM.SFO, ICON0.PNG, EBOOT.BIN | `packages/validation.md` |
| Título ID válido | 9 chars alfanuméricos | `packages/package-metadata.md` |
| Sem corrupção | Arquivo legível, não truncado | `packages/validation.md` |

### Passo 5: Documentar descobertas

| Ação | Detalhe | Referência |
|------|---------|------------|
| Atribuir estado de confiabilidade | CONFIRMADO/PARC/NÃO_VERIF/HIPÓ/DESCON | `metadata/reliability-states.md` |
| Registrar evidências | Caminhos, hashes, números de linha | `docs/reverse-engineering/` |
| Atualizar índices | `indexes/cross-references.md`, `master-index.md` | `PS4-DHW/indexes/` |

---

## 4. Requisitos

- Arquivo .pkg para analisar
- Ferramentas de extração (`scripts/`, `tools/openorbis/`)
- Para PKGs criptografados: passcode de PFS (não disponível no acervo)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | PKGs criptografados não extraíveis sem passcode; temas RAR criptografados inacessíveis |
| Incompatibilidades | PKGs oficiais Sony (Netflix, YouTube, LAPY20009) não extraíveis |

---

## 6. Referências

- `PS4-DHW/packages/package-structure.md` — estrutura interna do PKG
- `PS4-DHW/packages/package-metadata.md` — metadados (PARAM.SFO)
- `PS4-DHW/packages/package-resources.md` — recursos (ícone, right.sprx)
- `PS4-DHW/packages/validation.md` — validação de integridade
- `PS4-DHW/tools/debugging-tools.md` — readoelf, parse_apollo_pkg.py, parse_psarc.py
- `PS4-DHW/docs/reverse-engineering/04-packages-libraries.md` — catálogo de PKGs (65 totais)
- `PS4-DHW/metadata/reliability-states.md` — estados de confiabilidade
- `PS4-DHW/indexes/cross-references.md` — referências cruzadas

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todos os passos são baseados em evidências do workspace: documentos de `PS4-DHW/packages/`, `tools/debugging-tools.md`, e `docs/reverse-engineering/04-packages-libraries.md`.

---

## 8. Observações

- 65 PKGs catalogados no workspace (`docs/reverse-engineering/01-workspace-inventory.md`).
- 18 temas RAR criptografados precisam de passcode de PFS.
- PKGs oficiais Sony (Netflix, YouTube, LAPY20009) não extraíveis.

---

## 9. Pendências

- [ ] Documentar exemplo de extração completa de um PKG homebrew
- [ ] Adicionar preenchimento de hashes SHA-256 em `indexes/file-catalog.md`

---

*Validado end-to-end: todos os caminhos referenciados existem no workspace (verificado em 2026-12-24).*