# Estrutura Interna do Pacote PKG PS4

Documento de referência sobre a estrutura interna de pacotes PKG: entradas, offsets, metadados e layout de arquivo.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Estrutura Interna do Pacote PKG PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/packages/package-structure.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `PS4-DHW/knowledge/formats/pkg.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta a estrutura interna de pacotes PKG do PlayStation 4: magic number, tipos de PKG, entradas, offsets, metadados (PARAM.SFO, ícone), e layout geral do arquivo. Baseado em evidências do workspace.

---

## 3. Funcionamento documentado

### 3.1 Estrutura geral do PKG

Conforme `docs/reverse-engineering/04-packages-libraries.md`:

- Magic: `CNT` (contêiner de pacote PS4)
- Tipos de PKG: `0` = application, `1` = Application Scenario #0 (chunked single scenario)
- Title ID e Content ID legíveis de `PARAM.SFO` onde o PKG foi extraído
- Status de criptografia inferido da proveniência (homebrew vs retail)

### 3.2 Entradas do PKG

| Entrada | Descrição | Obrigatório |
|---------|-----------|-------------|
| Magic `CNT` | Identificador do formato PKG | Sim |
| Tipo de PKG | 0 (application) ou 1 (Scenario #0) | Sim |
| PARAM.SFO | Metadados do título | Sim (para títulos) |
| ICON0.PNG | Ícone do título | Sim (para títulos) |
| EBOOT.BIN | Executável principal | Sim |
| Outros assets | Imagens, sons, etc. | Não |

### 3.3 Metadados

| Campo | Local | Descrição |
|-------|-------|-----------|
| TITLE_ID | `PARAM.SFO` | Identificador único (ex.: BREW00083, BREW99999, CUSA17416) |
| CONTENT_ID | `PARAM.SFO` | Identificador de conteúdo (ex.: IV0000-BREW99999...) |
| Título | `PARAM.SFO` | Nome amigável do título |

### 3.4 Criptografia e assinatura

- PKGs homebrew (OpenOrbis/PkgTool.Core): tipicamente não assinados / fake-signed
- PKGs comerciais (retail): criptografados/assinados
- 18 temas RAR criptografados: precisam de passcode de PFS

### 3.5 Layout de arquivo (resumo)

```
PKG file:
├── Header (magic CNT, tipo, tamanho)
├── Tabela de entradas (offsets, tamanhos)
├── Entrada 1: PARAM.SFO
├── Entrada 2: ICON0.PNG
├── Entrada 3: EBOOT.BIN
└── Entradas N: outros assets
```

---

## 4. Requisitos

- Para leitura de PKG não criptografado: ferramentas de extração do workspace
- Para PKGs criptografados: passcode de PFS (não disponível no acervo)
- Para criação: `PkgTool.Core` + `libssl 1.1` + `create-fself`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | PKGs criptografados não extraíveis sem passcode; temas RAR criptografados inacessíveis |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de PKGs (65 totais), tipos, criptografia, extração
- `docs/reverse-engineering/01-workspace-inventory.md` — contagem de arquivos (65 PKGs)
- `PS4-DHW/knowledge/formats/pkg.md` — formato PKG detalhado
- `PS4-DHW/knowledge/formats/param-sfo.md` — metadados PARAM.SFO
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Estrutura do PKG (magic `CNT`, tipos 0/1, PARAM.SFO, ICON0.PNG) verificada em `docs/reverse-engineering/04-packages-libraries.md`. 65 PKGs contados via `find` em `01-workspace-inventory.md`.

---

## 8. Observações

- Conflito C1: Makefile `BREW99999` vs `param.sfo` `BREW00083` — afeta TITLE_ID do PKG.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- 18 temas RAR criptografados em `research/pack_doc_extracted/Temas/` precisam de passcode de PFS.

---

## 9. Pendências

- [ ] Documentar offsets detalhados de cada entrada do PKG
- [ ] Documentar formato da tabela de entradas
- [ ] Criar exemplo de extração de PKG com ferramentas do workspace
- [ ] Preencher hashes SHA-256 em `indexes/file-catalog.md`

---