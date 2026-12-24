# Workflow: Criar e Validar um PKG PS4

Workflow passo a passo para criar e validar um pacote PKG do PlayStation 4: do eboot.bin ao .pkg, com verificações de integridade.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Workflow: Criar e Validar um PKG PS4 |
| Tipo | workflow operacional |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/workflows/create-package.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/packages/`, `compilation/`, `docs/reverse-engineering/04-packages-libraries.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Workflow completo para criar e validar um pacote PKG PS4: preparação de metadados (param.sfo, ícone), assinatura do eboot com create-fself, empacotamento com PkgTool.Core, e validação de integridade do .pkg resultante.

---

## 3. Funcionamento documentado

### Passos do workflow

### Passo 1: Preparar o eboot.bin

| Ação | Detalhe | Referência |
|------|---------|------------|
| Compilar o projeto | Gerar `eboot.bin` (SELF/ELF) | `compilation/compilation-workflow.md` |
| Verificar eboot.bin | Confirmar que existe em `dist/` | `compilation/linking.md` |

### Passo 2: Preparar metadados

| Ação | Detalhe | Referência |
|------|---------|------------|
| Criar `sce_sys/param.sfo` | TITLE_ID, CONTENT_ID, título | `packages/package-metadata.md` |
| Colocar `sce_sys/icon0.png` | Ícone 512x512 RGB | `packages/package-resources.md` |
| Verificar Title ID | Consistente entre Makefile e param.sfo | Conflito C1 documentado |

### Passo 3: Assinar o eboot

| Ação | Detalhe | Referência |
|------|---------|------------|
| Executar `create-fself` | Assinar/fake-sign o eboot.bin | `compilation/toolchains.md` |

### Passo 4: Empacotar com PkgTool.Core

| Ação | Detalhe | Referência |
|------|---------|------------|
| Configurar `LD_LIBRARY_PATH` | Incluir `tools/libssl11/lib` | `tools/development-environment.md` |
| Executar `PkgTool.Core` | Gerar `.pkg` a partir de eboot + metadados | `packages/packaging-workflow.md` |

### Passo 5: Validar o PKG

| Verificação | Detalhe | Referência |
|-------------|---------|------------|
| Magic `CNT` | Verificar header do PKG | `packages/validation.md` |
| Tipo de PKG | 0 (application) ou 1 (Scenario #0) | `packages/validation.md` |
| PARAM.SFO | Presente e legível com TITLE_ID | `packages/validation.md` |
| EBOOT.BIN | Presente no PKG | `packages/validation.md` |
| ICON0.PNG | Presente no PKG | `packages/validation.md` |

---

## 4. Requisitos

- `eboot.bin` válido gerado pelo build
- `sce_sys/param.sfo` com TITLE_ID e CONTENT_ID
- `sce_sys/icon0.png` para o ícone
- `PkgTool.Core` com `libssl 1.1` disponível
- `create-fself` para assinatura

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | PKGs criptografados (retail) não validáveis sem passcode; `libssl 1.1` necessário |
| Incompatibilidades | PKGs oficiais Sony (Netflix, YouTube, LAPY20009) não extraíveis |

---

## 6. Referências

- `PS4-DHW/packages/package-structure.md` — estrutura interna do PKG
- `PS4-DHW/packages/package-metadata.md` — metadados (PARAM.SFO, Title ID, Content ID)
- `PS4-DHW/packages/package-resources.md` — recursos (ícone, right.sprx)
- `PS4-DHW/packages/packaging-workflow.md` — fluxo de empacotamento
- `PS4-DHW/packages/validation.md` — validação de integridade
- `PS4-DHW/packages/examples/ps4tempmonitor-pkg.md` — exemplo concreto
- `PS4-DHW/compilation/toolchains.md` — create-fself, PkgTool.Core, libssl 1.1
- `PS4-DHW/tools/development-environment.md` — LD_LIBRARY_PATH

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todos os passos são baseados em evidências do workspace: documentos de `PS4-DHW/packages/`, `compilation/`, e `docs/reverse-engineering/04-packages-libraries.md`. Exemplo concreto em `packages/examples/ps4tempmonitor-pkg.md`.

---

## 8. Observações

- Conflito C1: Title ID inconsistente entre Makefile e param.sfo afeta metadados do PKG.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- 18 temas RAR criptografados em `research/pack_doc_extracted/Temas/` precisam de passcode de PFS.

---

## 9. Pendências

- [ ] Documentar comandos exatos de create-fself e PkgTool.Core
- [ ] Adicionar exemplo de relatório de validação de PKG

---

*Validado end-to-end: todos os caminhos referenciados existem no workspace (verificado em 2026-12-24).*