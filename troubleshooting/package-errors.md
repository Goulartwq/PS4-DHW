# Erros de Empacotamento PS4

Guia de erros de empacotamento de pacotes PKG PS4: causas, sintomas e soluções baseadas em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Erros de Empacotamento PS4 |
| Tipo | guia de troubleshooting |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/troubleshooting/package-errors.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/packages/validation.md`, `docs/reverse-engineering/04-packages-libraries.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta erros específicos de empacotamento de pacotes PKG PS4: falhas de PkgTool.Core, problemas de libssl 1.1, metadados inconsistentes (Title ID), e PKGs criptografados não extraíveis.

---

## 3. Funcionamento documentado

### 3.1 Erros de empacotamento conhecidos

| ID do erro | Descrição | Causa provável | Solução | Referência |
|------------|-----------|----------------|---------|------------|
| ERRO-PKG-01 | Falha do PkgTool.Core | `libssl 1.1` não encontrado | Configurar `LD_LIBRARY_PATH` com `tools/libssl11/lib` | `tools/development-environment.md` |
| ERRO-PKG-02 | Title ID inconsistente | Makefile `BREW99999` vs `param.sfo` `BREW00083` | Usar `BREW00083` como referência | Conflito C1 |
| ERRO-PKG-03 | PKG criptografado | PKG comercial/retail | Requer passcode de PFS (não disponível) | `04-packages-libraries.md` |
| ERRO-PKG-04 | (a documentar) | — | — | Placeholder |

### 3.2 Problemas conhecidos de empacotamento

| Problema | Descrição | Impacto | Solução |
|----------|-----------|---------|---------|
| `libssl 1.1` ausente | PkgTool.Core depende de libssl 1.1 | Falha ao gerar .pkg | Configurar `LD_LIBRARY_PATH` |
| Conflito C1 (Title ID) | Makefile `BREW99999` vs `param.sfo` `BREW00083` | Metadados inconsistentes no PKG | Usar `BREW00083` como referência |
| PKG criptografado | Não extraível sem passcode | Não possível analisar PKG retail | Requer passcode de PFS |

---

## 4. Requisitos

- `eboot.bin` válido gerado pelo build
- `sce_sys/param.sfo` com TITLE_ID e CONTENT_ID
- `PkgTool.Core` com `libssl 1.1` disponível
- Para PKGs criptografados: passcode de PFS (não disponível)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | PKGs criptografados (retail) não empacotáveis/extraíveis sem passcode; `libssl 1.1` necessário |
| Incompatibilidades | PKGs oficiais Sony (Netflix, YouTube, LAPY20009) não extraíveis |

---

## 6. Referências

- `PS4-DHW/packages/validation.md` — validação de integridade de PKG
- `PS4-DHW/packages/packaging-workflow.md` — fluxo de empacotamento
- `PS4-DHW/packages/package-metadata.md` — metadados (PARAM.SFO, Title ID)
- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de PKGs, tipos, criptografia
- `PS4-DHW/tools/development-environment.md` — LD_LIBRARY_PATH para libssl 1.1
- `PS4-DHW/compilation/toolchains.md` — create-fself, PkgTool.Core, libssl 1.1

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Problemas de empacotamento (libssl 1.1, conflito C1, PKGs criptografados) documentados em `PS4-DHW/packages/`, `docs/reverse-engineering/04-packages-libraries.md`, e `tools/development-environment.md`.

---

## 8. Observações

- ERRO-PKG-04 é um placeholder sem detalhes.
- 18 temas RAR criptografados em `research/pack_doc_extracted/Temas/` precisam de passcode de PFS.
- Conflito C1 afeta metadados do PKG gerado.

---

## 9. Pendências

- [ ] Preencher detalhes de ERRO-PKG-04
- [ ] Documentar comandos exatos de PkgTool.Core com mensagens de erro
- [ ] Criar checklist de validação pré-empacotamento
- [ ] Documentar como lidar com PKGs criptografados (quando passcode estiver disponível)

---