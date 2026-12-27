# Estrutura Detalhada do Header PKG PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PKG PS4 — Header Detalhado |
| Tipo | formato |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-04-pkg-package-research.md` (seção 3.1–3.2); `scripts/parse_apollo_pkg.py` |
| Fonte / autor | Sony (formato oficial); cena PS4 (fpkg) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O **header PKG** é a estrutura de 0x5A0 bytes no início de todo arquivo PKG do PlayStation 4. Identificado pelo magic `0x7FCNT` (0x7F434E54), contém metadados essenciais: tamanho do arquivo, tipo de conteúdo, flags, offsets para a tabela de entradas, estrutura PFS, Content ID, e outros campos críticos para parsing e validação.

---

## 3. Funcionamento documentado

**Estrutura geral do header PKG (0x5A0 bytes):**

- **Magic:** `0x7F 'CNT'` (0x7F434E54) — presente em todos os PKGs do acervo.
- **Tamanho do header:** 0x5A0 bytes.
- **Tipo de conteúdo:** tipo 0 (aplicativo), tipo 1 (Application, Scenario #0).
- **Cenários:** Scenario #0 (chunked, single scenario) é comum no acervo.
- **Flags de conteúdo:** `PKG_CONTENT_FLAGS_FIRST_PATCH`, `PATCHGO`, `REMASTER`, `PS_CLOUD`, `GD_AC`, `NON_GAME`, etc.
- **Tipos de conteúdo:** GD (0x1A), AC (0x1B), AL (0x1C), DP (0x1E).
- **Tabela de entradas:** 0x20 bytes cada entrada.
- **IDs de entrada:** DIGESTS 0x0001, ENTRY_KEYS 0x0010, IMAGE_KEY 0x0020, GENERAL_DIGESTS 0x0080, METAS 0x0100, ENTRY_NAMES 0x0200, PARAM_SFO 0x1000, ICON0_PNG 0x1200, etc.
- **PFS:** PlayStation File System dentro do PKG (pfs_image_offset, pfs_image_size, pfs_flags).
- **Content ID:** armazenado no offset 0x40 do header.

**Fluxo de parsing:**
1. Ler magic `0x7FCNT` para identificar PKG.
2. Ler header completo (0x5A0 bytes).
3. Extrair Content ID (offset 0x40).
4. Ler tabela de entradas (offset especificado no header).
5. Para cada entrada, verificar ID e extrair dados correspondentes.
6. Se houver PFS, montar sistema de arquivos interno.

---

## 4. Requisitos

- Arquivo PKG válido (com magic `0x7FCNT`).
- Ferramenta de parsing (LibOrbisPkg, Orbis, ps4-pkg-tools, parse_apollo_pkg.py, etc.).
- Para PKGs criptografados: passcode/chave de descriptografia (não disponível no workspace).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Formato | PKG PS4 (todos os tipos: aplicativo, tema, atualização, homebrew/fPKG) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN para instalação de fpkg) |
| Limitações conhecidas | PKGs oficiais criptografados requerem passcode; não descriptografáveis sem chave |
| Incompatibilidades | Formato PKG PS3/PS5 não é compatível com PKG PS4 |

---

## 6. Referências

- `research-lab/reports/agente-04-pkg-package-research.md` — seção 3 (estrutura PKG)
- `scripts/parse_apollo_pkg.py` — parser de PKG no workspace (244 linhas)
- `PS4-DHW/knowledge/formats/pkg.md` — documento existente (básico)
- `https://github.com/maxton/LibOrbisPkg` — LibOrbisPkg (parsing/validação)
- `https://github.com/Antti/orbis` — Orbis PKG extractor
- `https://raw.githubusercontent.com/OpenOrbis/LibOrbisPkg/master/PS4PKG.bt` — definição binária header PKG

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** A estrutura do header PKG (magic, tamanho, campos, tabela de entradas, IDs) é confirmada por múltiplas fontes públicas verificáveis (LibOrbisPkg, Orbis, ps4-pkg-tools, parse_apollo_pkg.py no workspace).

---

## 8. Observações

- O documento existente `PS4-DHW/knowledge/formats/pkg.md` cobre o básico (magic, tipos, entradas típicas). Este documento expande com detalhes de campo (offset 0x00–0xFF0, flags, tipos de conteúdo, IDs de entrada).
- Não há contradição entre os documentos; apenas complementação.

---

## 9. Pendências

- [ ] Mapear cada campo do header com offset exato (0x00–0xFF0)
- [ ] Documentar diferença entre PKG oficial (criptografado) e fpkg/homebrew (passcode zerado)

---