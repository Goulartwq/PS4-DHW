# PARAM.SFO — Formato Detalhado

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PARAM.SFO PS4 — Formato Detalhado |
| Tipo | formato |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-04-pkg-package-research.md` (seção 4); `apps/PS4TempMonitor/sce_sys/param.sfo`; `DOSSEI_PACK_DOC.md` |
| Fonte / autor | Sony (formato oficial) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O **PARAM.SFO** é um arquivo de metadados binário presente em todo título do PlayStation 4 (jogos, aplicações, homebrews, temas). Contém informações como TITLE_ID, TITLE, APP_VER, SYSTEM_VER, CATEGORY e CONTENT_ID. É armazenado dentro do PKG (entrada 0x1000 da tabela de entradas) e também no sistema de arquivos do jogo instalado (`sce_sys/param.sfo`).

---

## 3. Funcionamento documentado

**Estrutura do arquivo PARAM.SFO:**

- **Magic:** `\x00PSF` (4 bytes no início do arquivo).
- **Entrada:** 16 bytes cada, contendo offset para o nome, offset para os dados, tipo, tamanho e outros campos.
- **Chaves típicas:**
  - `TITLE_ID` — identificador do título (ex.: BREW00083 para PS4 Temp Monitor).
  - `TITLE` — nome legível do título.
  - `APP_VER` — versão da aplicação.
  - `SYSTEM_VER` — versão mínima do sistema/firmware.
  - `CATEGORY` — categoria (ex.: "gb" para game base, "hd" para hard disk).
  - `CONTENT_ID` — Content ID completo (ex.: IV0000-BREW00083_00-PS4TEMP000000000).
  - `PROVIDER` — provedor do título.
  - `PUBTOOLINFO` — informação da ferramenta de publicação.

**Regras de consistência:**
- TITLE_ID deve ser consistente com o Content ID (o TITLE_ID aparece no Content ID).
- APP_VER deve seguir o formato de versão esperado pelo sistema.

**Exemplo no workspace:**
- `apps/PS4TempMonitor/sce_sys/param.sfo` — TITLE_ID: BREW00083, Content ID: IV0000-BREW00083_00-PS4TEMP000000000.

---

## 4. Requisitos

- Arquivo PARAM.SFO válido (magic `\x00PSF`).
- Ferramenta de leitura/edição de SFO (LibOrbisPkg, sfo-editor, ps4-pkg-tools, etc.).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Formato | PARAM.SFO PS4 (todos os títulos) |
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | SFO de PKGs criptografados não acessível sem chave |
| Incompatibilidades | Formato SFO específico do PS4 (diferente de PS3/PS5) |

---

## 6. Referências

- `research-lab/reports/agente-04-pkg-package-research.md` — seção 4 (PARAM.SFO)
- `apps/PS4TempMonitor/sce_sys/param.sfo` — exemplo real no workspace
- `DOSSEI_PACK_DOC.md` — documentação de exemplo no workspace
- `PS4-DHW/knowledge/formats/param-sfo.md` — documento existente (básico)
- `https://github.com/maxton/LibOrbisPkg` — LibOrbisPkg (leitura/edição SFO)
- `https://github.com/xXJSONDeruloXx/ps4-pkg-tools` — ps4-pkg-tools (SFO)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** O formato PARAM.SFO (magic `\x00PSF`, entrada de 16 bytes, chaves típicas) é confirmado por exemplo real no workspace (`apps/PS4TempMonitor/sce_sys/param.sfo`) e por LibOrbisPkg/ps4-pkg-tools.

---

## 8. Observações

- O documento existente `PS4-DHW/knowledge/formats/param-sfo.md` cobre o básico. Este documento expande com regras de consistência (TITLE_ID vs Content ID) e exemplo real do workspace.
- Não há contradição entre os documentos.
- Pequena divergência de contagem de PKGs no acervo (65 vs 67) identificada pelo Agente 10; não afeta o formato PARAM.SFO.

---

## 9. Pendências

- [ ] Documentar o layout exato de cada campo de 16 bytes da entrada SFO
- [ ] Calcular hash SHA-256 do PARAM.Sfo do PS4 Temp Monitor para verificação

---