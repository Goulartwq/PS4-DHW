# Workflow: Validar um Build PS4

Workflow passo a passo para validar um build de homebrew PS4: verificação de eboot.bin, metadados, e preparação para empacotamento.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Workflow: Validar um Build PS4 |
| Tipo | workflow operacional |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/workflows/validate-build.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/compilation/`, `PS4-DHW/packages/validation.md`, `docs/reverse-engineering/01-workspace-inventory.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Workflow passo a passo para validar um build de homebrew PS4: verificação de eboot.bin (SELF/ELF), consistência de metadados (Title ID), e preparação para empacotamento com PkgTool.Core.

---

## 3. Funcionamento documentado

### Passos do workflow

### Passo 1: Verificar o eboot.bin

| Verificação | Detalhe | Referência |
|-------------|---------|------------|
| Arquivo existe | `dist/eboot.bin` gerado | `compilation/compilation-workflow.md` |
| Formato SELF/ELF | Executável válido para PS4 | `compilation/linking.md` |
| Não corrompido | Arquivo legível, não truncado | `compilation/troubleshooting.md` |

### Passo 2: Verificar consistência de metadados

| Verificação | Detalhe | Referência |
|-------------|---------|------------|
| Title ID consistente | Makefile vs `param.sfo` (conflito C1) | `packages/package-metadata.md` |
| CONTENT_ID presente | Em `param.sfo` | `packages/package-metadata.md` |
| Ícone presente | `sce_sys/icon0.png` (512x512 RGB) | `packages/package-resources.md` |

### Passo 3: Verificar dependências

| Dependência | Status | Referência |
|-------------|--------|------------|
| `libc.prx` | Referenciado | `knowledge/SYSTEM_INTERNALS.md` |
| `libSceFios2.prx` | LOCALIZADA (`apps/PS4TempMonitor/sce_module/libSceFios2.prx`, 52816 bytes) | `knowledge/SYSTEM_INTERNALS.md` |
| `right.sprx` | Presente (`sce_sys/about/`) | `packages/package-resources.md` |

### Passo 4: Preparar para empacotamento

| Ação | Detalhe | Referência |
|------|---------|------------|
| Executar `create-fself` | Assinar/fake-sign o eboot | `compilation/toolchains.md` |
| Configurar `LD_LIBRARY_PATH` | Incluir `tools/libssl11/lib` | `tools/development-environment.md` |
| Executar `PkgTool.Core` | Gerar `.pkg` | `packages/packaging-workflow.md` |

---

## 4. Requisitos

- `eboot.bin` gerado pelo build
- `sce_sys/param.sfo` com TITLE_ID e CONTENT_ID
- `sce_sys/icon0.png` para o ícone
- Toolchain OpenOrbis configurada

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Conflito C1 (Title ID) |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `PS4-DHW/compilation/compilation-workflow.md` — fluxo de compilação
- `PS4-DHW/compilation/linking.md` — ld.lld, eboot.bin
- `PS4-DHW/packages/package-metadata.md` — metadados (PARAM.SFO)
- `PS4-DHW/packages/package-resources.md` — recursos (ícone, right.sprx)
- `PS4-DHW/packages/validation.md` — validação de integridade
- `PS4-DHW/packages/packaging-workflow.md` — fluxo de empacotamento
- `PS4-DHW/tools/development-environment.md` — variáveis de ambiente
- `docs/reverse-engineering/01-workspace-inventory.md` — status do build (Build OK)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todos os passos são baseados em evidências do workspace: documentos de `PS4-DHW/compilation/`, `packages/`, e `docs/reverse-engineering/01-workspace-inventory.md`.

---

## 8. Observações

- Build do PS4TempMonitor: "Build OK, erros documentados" (conforme `01-workspace-inventory.md`).
- Conflito C1: Title ID inconsistente entre Makefile e param.sfo.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- `eboot.bin` duplicado (raiz vs dist) — conflito C3.

---

## 9. Pendências

- [ ] Documentar checklist de validação de build
- [ ] Adicionar exemplo de relatório de validação de build

---

*Validado end-to-end: todos os caminhos referenciados existem no workspace (verificado em 2026-12-24).*