# Análise de Pacotes (PKG) PS4

Documento de referência sobre a estrutura, metadados, criptografia e extração de pacotes PKG no workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Análise de Pacotes PKG PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `docs/reverse-engineering/04-packages-libraries.md`, `research/pack_doc_extracted/`, `research/pkg_extracts/` |
| Fonte / autor | OpenCode Superpowers Agent (leitura estática de `docs/reverse-engineering/04-packages-libraries.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Cataloga e analisa os pacotes PKG encontrados no workspace: 65 PKGs totais, com tipos, metadados (Title ID, Content ID), status de criptografia, métodos de extração e exemplos de homebrews empacotados.

---

## 3. Funcionamento documentado

### 3.1 Estrutura do PKG

Conforme `docs/reverse-engineering/04-packages-libraries.md`:

- Magic: `CNT` (contêiner de pacote PS4)
- Tipos de PKG: `0` = application, `1` = Application Scenario #0 (chunked single scenario)
- Title ID e Content ID legíveis de `PARAM.SFO` onde o PKG foi extraído
- PKGs criptografados/assinados (retail) vs PKGs não assinados/fake-signed (homebrew OpenOrbis/PkgTool.Core)

### 3.2 Catálogo de PKGs (65 totais)

Todos os `.pkg` foram localizados via `find`. Tamanhos aproximados via `ls -la`. O status de criptografia é inferido da proveniência.

| Categoria | Exemplo | Local | Status |
|-----------|---------|-------|--------|
| GOLDHEN PACK V1 | 21 PKGs | `research/pack_doc_extracted/` | Referência |
| PKGs extraídos | OneFamily, Apollo, Cheat Manager, Bluetooth Audio, Moonlight, etc. | `research/pkg_extracts/` | Dissectados |
| Homebrew PS4TempMonitor | `.pkg` gerado por PkgTool.Core | `apps/PS4TempMonitor/dist/` | Build OK |

### 3.3 Metadados

- `PARAM.SFO`: Title ID, Content ID, título, outros metadados do título
- `ICON0.PNG`: Ícone do título
- `right.sprx`: Módulo de direitos (referenciado mas não detalhado)

### 3.4 Criptografia e extração

- PKGs homebrew (OpenOrbis/PkgTool.Core): tipicamente não assinados / fake-signed
- PKGs comerciais (`research/pack_doc/`): criptografados/assinados (retail)
- 18 temas RAR criptografados: precisam de passcode de PFS
- Netflix/YouTube PKGs: oficiais Sony, criptografados

---

## 4. Requisitos

- Para extração PKG não criptografada: ferramentas de extração do workspace (`scripts/`)
- Para PKGs criptografados: passcode de PFS (não disponível no acervo)
- Para criação: `PkgTool.Core` + `libssl 1.1` + `create-fself`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | PKGs criptografados não extraíveis sem passcode; temas RAR criptografados inacessíveis |
| Incompatibilidades | PKGs oficiais Sony (Netflix, YouTube, LAPY20009) não extraíveis |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — catálogo completo de PKGs, PRX/SPRX, SDKs, scripts
- `docs/reverse-engineering/01-workspace-inventory.md` — contagem de arquivos (65 PKGs, 173 PRX/SPRX)
- `PS4-DHW/knowledge/formats/pkg.md` — formato PKG detalhado
- `PS4-DHW/knowledge/formats/param-sfo.md` — metadados PARAM.SFO
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — empacotador PKG

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** 65 PKGs contados via `find` e documentados em `04-packages-libraries.md` e `01-workspace-inventory.md`. Tipos de PKG (0 e 1) e magic `CNT` confirmados pelo mesmo documento. Status de criptografia inferido da proveniência (homebrew vs retail).

---

## 8. Observações

- 173 PRX/SPRX identificados no inventário (`01-workspace-inventory.md`).
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- 18 temas RAR criptografados em `research/pack_doc_extracted/Temas/` precisam de passcode de PFS.

---

## 9. Pendências

- [ ] Preencher hashes SHA-256 em `indexes/file-catalog.md`
- [ ] Documentar estrutura detalhada de entradas e offsets do PKG
- [ ] Catalogar todos os 173 PRX/SPRX com NIDs

---