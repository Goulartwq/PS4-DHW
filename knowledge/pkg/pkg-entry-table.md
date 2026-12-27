# Tabela de Entradas do PKG PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PKG PS4 — Tabela de Entradas |
| Tipo | formato |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-04-pkg-package-research.md` (seção 3.5–3.6); `scripts/parse_apollo_pkg.py` |
| Fonte / autor | Sony (formato oficial); cena PS4 (fpkg) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

A **tabela de entradas** do PKG PS4 é uma estrutura de entradas de 0x20 bytes cada, que referencia os arquivos e metadados contidos dentro do pacote. Cada entrada tem um ID que identifica o tipo de conteúdo (ex.: PARAM_SFO, ICON0_PNG, digests, chaves, metadados) e um offset/tamanho para localizar os dados dentro do PKG.

---

## 3. Funcionamento documentado

**Entrada (0x20 bytes cada):**
Cada entrada da tabela contém campos para ID, offset, tamanho e outros metadados que permitem localizar e extrair o conteúdo correspondente dentro do arquivo PKG.

**IDs de entrada documentados:**

| ID | Nome | Descrição |
|----|------|-----------|
| 0x0001 | DIGESTS | Hashes/digests dos arquivos |
| 0x0010 | ENTRY_KEYS | Chaves de entrada |
| 0x0020 | IMAGE_KEY | Chave de imagem |
| 0x0080 | GENERAL_DIGESTS | Digests gerais |
| 0x0100 | METAS | Metadados |
| 0x0200 | ENTRY_NAMES | Nomes de entrada |
| 0x1000 | PARAM_SFO | Metadados do título (TITLE_ID, TITLE, etc.) |
| 0x1200 | ICON0_PNG | Ícone do título (quando presente) |

**Entradas típicas encontradas em PKGs do acervo:**
- `PARAM_SFO` (índice 9) — sempre presente.
- `ICON0_PNG` (índice 10) — quando presente.
- `eboot.bin`, `SPRX`, assets.

**Fluxo de extração:**
1. Ler a tabela de entradas a partir do offset especificado no header PKG.
2. Para cada entrada, ler o ID e identificar o tipo de conteúdo.
3. Extrair os dados no offset/tamanho especificados pela entrada.
4. Para `PARAM_SFO`, interpretar como formato SFO (magic `\x00PSF`).

---

## 4. Requisitos

- Header PKG lido e validado (magic `0x7FCNT`).
- Offset da tabela de entradas extraído do header.
- Ferramenta de parsing (LibOrbisPkg, Orbis, parse_apollo_pkg.py, etc.).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Formato | PKG PS4 (todos os tipos) |
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | Entradas de PKGs criptografados podem não ser acessíveis sem chave |
| Incompatibilidades | Formato de tabela de entradas específico do PKG PS4 |

---

## 6. Referências

- `research-lab/reports/agente-04-pkg-package-research.md` — seção 3.5–3.6 (tabela de entradas)
- `scripts/parse_apollo_pkg.py` — parser local (tabela de entradas, setor 0x8000)
- `PS4-DHW/knowledge/formats/param-sfo.md` — formato PARAM.SFO (entrada 0x1000)
- `https://github.com/maxton/LibOrbisPkg` — LibOrbisPkg (parsing de entradas)
- `https://github.com/Antti/orbis` — Orbis (extração de entradas)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** Os IDs de entrada e a estrutura de 0x20 bytes são confirmados por LibOrbisPkg, Orbis e pelo script `parse_apollo_pkg.py` no workspace.

---

## 8. Observações

- O documento existente `PS4-DHW/knowledge/formats/pkg.md` menciona entradas típicas (PARAM_SFO índice 9, ICON0_PNG índice 10). Este documento expande com a tabela completa de IDs.
- Não há contradição entre os documentos.

---

## 9. Pendências

- [ ] Documentar o layout completo de cada campo dentro de uma entrada de 0x20 bytes
- [ ] Verificar se todos os IDs listados estão presentes em PKGs do acervo

---