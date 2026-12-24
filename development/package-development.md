# Desenvolvimento de Pacotes (PKG) PS4

Guia de criação de pacotes PKG para homebrews PS4: metadados, empacotamento, validação e exemplos.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Desenvolvimento de Pacotes (PKG) PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/development/package-development.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `PS4-DHW/knowledge/tools/pkgtool-core.md`, `PS4-DHW/knowledge/formats/pkg.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta o processo de criação de pacotes PKG para homebrews PS4: geração de metadados (PARAM.SFO), empacotamento com `PkgTool.Core`, validação de integridade, e exemplos concretos baseados no PS4TempMonitor.

---

## 3. Funcionamento documentado

### 3.1 Fluxo de empacotamento

Conforme `docs/reverse-engineering/04-packages-libraries.md` e `02-workspace-architecture.mmd`:

```
source code → clang/lld → eboot.bin (SELF/ELF) → create-fself → PkgTool.Core → .pkg
```

### 3.2 Metadados necessários

| Metadado | Local | Descrição |
|----------|-------|-----------|
| TITLE_ID | `sce_sys/param.sfo` | Identificador único do título (ex.: BREW00083) |
| CONTENT_ID | `sce_sys/param.sfo` | Identificador de conteúdo (ex.: IV0000-BREW99999...) |
| Título | `sce_sys/param.sfo` | Nome amigável do título |
| Ícone | `sce_sys/icon0.png` | Ícone do título (512x512 RGB) |

### 3.3 Ferramentas de empacotamento

| Ferramenta | Propósito | Dependências |
|----------|-----------|--------------|
| `create-fself` | Assinatura/fake-sign do eboot | OpenOrbis toolchain |
| `PkgTool.Core` | Geração do `.pkg` | `libssl 1.1` (em `tools/libssl11/lib`) |

### 3.4 Tipos de PKG

| Tipo | Descrição |
|------|-----------|
| 0 | Application |
| 1 | Application Scenario #0 (chunked single scenario) |

### 3.5 Criptografia

- PKGs homebrew (OpenOrbis/PkgTool.Core): tipicamente não assinados / fake-signed
- PKGs comerciais (retail): criptografados/assinados, não extraíveis sem passcode

---

## 4. Requisitos

- `eboot.bin` válido (SELF/ELF) gerado pelo build
- `sce_sys/param.sfo` com TITLE_ID e CONTENT_ID
- `sce_sys/icon0.png` para o ícone do título
- `PkgTool.Core` com `libssl 1.1` disponível
- `create-fself` para assinatura do eboot

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | `libssl 1.1` necessário para PkgTool.Core; PKGs criptografados não extraíveis |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de PKGs (65 totais), tipos, criptografia
- `docs/reverse-engineering/02-workspace-architecture.mmd` — pipeline de build
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core
- `PS4-DHW/knowledge/formats/pkg.md` — formato PKG
- `PS4-DHW/knowledge/formats/param-sfo.md` — metadados PARAM.SFO
- `apps/PS4TempMonitor/dist/` — exemplo de saída de build (eboot.bin, .pkg)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Fluxo de empacotamento verificado em `docs/reverse-engineering/04-packages-libraries.md` e `02-workspace-architecture.mmd`. Tipos de PKG (0 e 1) e magic `CNT` confirmados no mesmo documento.

---

## 8. Observações

- Conflito C1: Makefile `BREW99999` vs `param.sfo` `BREW00083` — afeta metadados do PKG.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- 18 temas RAR criptografados em `research/pack_doc_extracted/Temas/` precisam de passcode de PFS.

---

## 9. Pendências

- [ ] Documentar estrutura detalhada de entradas e offsets do PKG
- [ ] Criar exemplo passo a passo de empacotamento
- [ ] Documentar validação de integridade de PKG
- [ ] Resolver conflito C1 (Title ID) para metadados consistentes

---