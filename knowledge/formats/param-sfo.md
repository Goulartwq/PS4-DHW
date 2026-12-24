# Formato PARAM.SFO

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PARAM.SFO |
| Tipo | formato |
| Caminho no workspace | Dentro de todo PKG do acervo (índice 9 típico), `apps/PS4TempMonitor/dist/` |
| Fonte / autor | Sony (formato oficial de metadados de título PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Arquivo de metadados presente em todo título PS4 (PKG). Contém campos como `TITLE`, `TITLE_ID`, `CONTENT_ID`, `PROVIDER`, `PUBTOOLINFO` e traduções de título (`TITLE_17` PT-BR, `TITLE_20` PT-PT). Usado para identificar o título no sistema e no XMB.

## 3. Funcionamento documentado

O PARAM.SFO é uma entrada típica (índice 9) dentro de um PKG PS4. Exemplos observados no acervo:

**PS4TempMonitor:**
- `TITLE_ID`: BREW00083
- `Content ID`: IV0000-BREW00083_00-PS4TEMP000000000

**TLOU2 Duality Dynamic Theme (`_2.pkg`):**
- `TITLE`: The Last Of Us Part II Duality Dynamic Theme
- `TITLE_17`: The Last of Us Parte II Tema Dinâmico Dualidade (PT-BR)
- `TITLE_20`: The Last of Us Parte II Tema Dinámico Dualidad (PT-PT)
- `TITLE_ID`: CUSA07820
- `PROVIDER`: Sony Interactive Entertainment Inc.
- `PUBTOOLINFO`: c_date=20200127,bgmhome_loud=-28.50,...

**Tema Persona 5 Royal Goro Akechi Special:**
- `TITLE`: Persona®5 Royal Goro Akechi Special Theme
- `TITLE_ID`: CUSA17416
- `PROVIDER`: SEGA of America, Inc.
- `PUBTOOLINFO`: c_date=20200803,...

**Diferença `_1.pkg` vs `_2.pkg`:** o `_1.pkg` costuma ter título curto; o `_2.pkg` adiciona ícone (`ICON0_PNG`, índice 10) e pode ter `PUBTOOLINFO` com data diferente.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Ferramenta de leitura | `pkg_listentries` ou similar para extrair de PKG |
| Contexto | Presente em PKGs do tipo aplicativo e tema |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Todos os FW do PS4 (formato do sistema) |
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | PKGs criptografados permitem leitura parcial do PARAM_SFO |
| Incompatibilidades | Nenhuma conhecida no acervo |

## 6. Referências

- `research/pack_doc_extracted/DOSSEI_PACK_DOC.md` — tabelas de PARAM_SFO de múltiplos temas e apps
- `logs/analysis/dissecacao_ps4_cheat_manager_detalhado.txt` — Content ID e Título ID do Cheats Manager
- `apps/PS4TempMonitor/dist/` — metadados do app buildado

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Múltiplos exemplos de PARAM_SFO lidos diretamente de PKGs do acervo (TLOU2, Persona 5 Royal, Cheats Manager, Apollo), com campos `TITLE`, `TITLE_ID`, `Content ID`, `PROVIDER`, `PUBTOOLINFO` documentados no DOSSEI_PACK_DOC.md.

## 8. Observações

- O `PUBTOOLINFO` contém `c_date` (data de criação) e `bgmhome_loud` (áudio), útil para diferenciar versões de `_1.pkg` e `_2.pkg`.
- Alguns temas compartilham o mesmo `TITLE_ID` `CUSA17416` mas são variantes distintas.

## 9. Pendências

- [ ] Especificar estrutura binária detalhada do SFO (tabela de offsets, tipos de dados)
- [ ] Extrair PARAM_SFO de todos os 67 PKGs do acervo para catálogo
