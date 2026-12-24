# Formato PKG PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PKG PS4 |
| Tipo | formato |
| Caminho no workspace | Vários (ex.: `apps/PS4TempMonitor/dist/*.pkg`, `pkg_extracts/`, `research/pack_doc_extracted/`) |
| Fonte / autor | Sony (formato oficial); cena PS4 (fpkg) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Contêiner de pacote do PlayStation 4 usado para distribuir aplicações, temas, atualizações e homebrews (fpkg). Identificado pelo magic `0x7F 'CNT'`. O workspace contém 67 arquivos `.pkg` no total.

## 3. Funcionamento documentado

Estrutura geral do PKG:
- Magic: `0x7F 'CNT'` (presente em todos os PKGs do acervo).
- Tipos de conteúdo: tipo 0 (aplicativo), tipo 1 (Application, Scenario #0).
- Cenários: Scenario #0 (chunked, single scenario) é comum no acervo.
- Entradas típicas: `PARAM_SFO` (índice 9), `ICON0_PNG` (índice 10, quando presente), eboot.bin, SPRX, assets.
- Alguns PKGs têm par `_1.pkg` / `_2.pkg`: o `_1.pkg` costuma ter título curto; o `_2.pkg` adiciona ícone e pode ter `PUBTOOLINFO` mais antigo.
- PKGs oficiais Sony (Netflix, YouTube, LAPY20009) são criptografados — só metadados acessíveis via `pkg_listentries`.
- Temas RAR criptografados precisam de passcode de PFS para extração completa.

Exemplo de diferenças entre `_1.pkg` e `_2.pkg` (Tema TLOU2 Duality):
- `_1.pkg`: TITLE curto "TLOUP2DT", sem PROVIDER.
- `_2.pkg`: TITLE completo com traduções PT-BR e PT-PT, PROVIDER "Sony Interactive Entertainment Inc.", adiciona `ICON0_PNG`.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Ferramenta de listagem | `pkg_listentries` (para metadados de PKGs criptografados) |
| Ferramenta de extração | PkgTool.Core (OpenOrbis) — depende de libssl 1.1 |
| Para fpkg no console | GoldHEN com patches de assinatura/licença ativos (bypass de verificação de assinatura/PKG e checagens de licença/NPDRM) |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Varia por PKG; oficiais Sony podem exigir FW específico |
| Console testado | PS4 Slim, FW 14.00, GoldHEN |
| Limitações conhecidas | PKGs criptografados não são extraíveis sem passcode/chave; PkgTool.Core requer libssl 1.1 e .NET runtime |
| Incompatibilidades | Temas RAR criptografados (18 itens do GOLDHEN PACK V1) não extraíveis sem passcode |

## 6. Referências

- `apps/PS4TempMonitor/dist/IV0000-BREW00083_00-PS4TEMP000000000.pkg` — PKG gerado pelo build do PS4TempMonitor
- `pkg_extracts/PS4_Cheat_Manager/IV0000-CHTM00777_00-PS4CHEATSMANAGER.pkg` — PKG criptografado do Cheats Manager
- `pkg_extracts/Apollo/IV0000-APOL00004_00-APOLLO0000000PS4.pkg` — PKG do Apollo Save Tool
- `research/pack_doc_extracted/` — 21 PKGs do GOLDHEN PACK V1 (categorizados)
- `logs/analysis/dissecacao_ps4_cheat_manager_detalhado.txt` — análise de header do PKG do Cheats Manager
- `logs/analysis/relatorio_apollo_save_tool.md` — dissecção do PKG do Apollo
- `research/pack_doc_extracted/DOSSEI_PACK_DOC.md` — dossiê com PARAM_SFO de múltiplos PKGs

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** O magic `CNT` foi confirmado em todos os PKGs do acervo; estrutura de entradas (`PARAM_SFO`, `ICON0_PNG`) documentada no DOSSEI_PACK_DOC.md para múltiplos temas; tipos de PKG (0 e 1) e Scenario #0 relatados nos relatórios de dissecção.

## 8. Observações

- Vários temas do GOLDHEN PACK V1 compartilham o mesmo `TITLE_ID` `CUSA17416` (Persona 5 Royal: Makoto, Futaba, Goro, Haru, Justine&Caroline, Kasumi, Lavenza) — variantes diferentes do mesmo tema base.
- `passcode` zerado no `.gp4` do OneFamily indica homebrew sem proteção de passcode.
- Ausência de `npbind/rif` em `extracted/uroot/` confirma caráter de homebrew (não retail).

## 9. Pendências

- [ ] Calcular hash SHA-256 de cada PKG do acervo
- [ ] Documentar diferença entre PKG criptografado (oficial) e fpkg assinado pela cena
- [ ] Listar todas as 67 PKGs com seus Content ID e Título ID
