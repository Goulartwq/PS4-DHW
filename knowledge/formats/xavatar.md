# Formato xavatar

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | xavatar |
| Tipo | formato |
| Caminho no workspace | `research/pack_doc_extracted/Avatares/` (Extra-Avatars-Anime) |
| Fonte / autor | Sony (formato nativo de avatar PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Formato nativo de avatar do PlayStation 4. O workspace contém 368 arquivos `.xavatar` na categoria Avatares do GOLDHEN PACK V1 (Extra-Avatars-Anime, base Unity/Mono, ~347 avatares). A estrutura do formato não está documentada localmente.

## 3. Funcionamento documentado

Não há documentação da estrutura do formato `.xavatar` no acervo. Os arquivos estão presentes como assets extraídos do PKG de avatares, mas não foram analisados binariamente.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Documentação de formato | Não disponível no acervo |
| Ferramenta de análise | Não identificada no acervo |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Não especificado |
| Console testado | Não especificado |
| Limitações conhecidas | Estrutura do formato não documentada localmente |
| Incompatibilidades | Nenhuma conhecida |

## 6. Referências

- `research/pack_doc_extracted/Avatares/` — pasta com ~347 avatares `.xavatar` (Extra-Avatars-Anime)
- `research/pack_doc_extracted/00_PLANEJAMENTO.md` — menciona categoria Avatares (1 PKG)

## 7. Confiabilidade

**Estado:** DESCONHECIDO

**Justificativa:** O formato `.xavatar` não é documentado em nenhum arquivo do acervo. Os arquivos existem (368 no total, ~347 na categoria Avatares) mas sua estrutura interna não foi identificada.

## 8. Observações

- Os avatares vêm de um PKG com base Unity/Mono (Extra-Avatars-Anime).
- Há também arquivos `.xavatar` em outras partes do acervo (contagem total: 368).

## 9. Pendências

- [ ] Identificar a estrutura do formato `.xavatar` (header, campos, imagem embarcada)
- [ ] Catalogar todos os arquivos `.xavatar` com caminhos
- [ ] Mover para `research/unresolved/` se permanecer não identificado
