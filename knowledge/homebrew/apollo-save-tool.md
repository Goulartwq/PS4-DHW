# Apollo Save Tool

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Apollo Save Tool |
| Tipo | homebrew |
| Título ID | APOL00004 |
| Content ID | IV0000-APOL00004_00-APOLLO0000000PS4 |
| Caminho no workspace | `pkg_extracts/Apollo/IV0000-APOL00004_00-APOLLO0000000PS4.pkg` |
| Fonte / autor | Projeto Apollo (cena PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Ferramenta de backup/save para PS4. Distribuída como PKG (tipo 0 - aplicativo, formato versão 1, atributos 0x0F). Tamanho ~21,75 MB (22.806.528 bytes). Conteúdo extraído em `pkg_extracts/extracted/uroot/`.

## 3. Funcionamento documentado

O relatório de dissecção cobre:
- Origem e identificação do PKG (Content ID, Título ID, tipo, versão do formato, atributos).
- Conteúdo extraído em `pkg_extracts/extracted/uroot/`.
- Análise manual do binário com Python 3 e PkgTool.Core (indisponível por falta de .NET runtime).

O funcionamento detalhado (lógica de backup/save, interface, syscalls) está nos relatórios de `logs/analysis/`.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Firmware | Não especificado no acervo |
| Desbloqueio | GoldHEN (para instalar fpkg) |
| Ferramentas de análise | Python 3, PkgTool.Core (indisponível sem .NET runtime), OpenOrbis PS4 Toolchain v0.5.4 |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Não especificado no acervo |
| Console testado | Não especificado no acervo |
| Limitações conhecidas | PkgTool.Core indisponível para extração completa (sem .NET runtime) |
| Incompatibilidades | Não documentadas no acervo |

## 6. Referências

- `pkg_extracts/Apollo/IV0000-APOL00004_00-APOLLO0000000PS4.pkg` — arquivo PKG
- `pkg_extracts/extracted/uroot/` — conteúdo extraído do PKG
- `logs/analysis/relatorio_apollo_save_tool.md` — dissecção completa do PKG
- `logs/analysis/relatorio_apollo_temperatura_monitor.md` — análise do Apollo + app temperatura
- `DOSSIER_PS4_HOMEBREW.md` — inventário de PKGs

## 7. Confiabilidade

**Estado:** PARCIAL

**Justificativa:** O PKG existe, foi parcialmente extraído (`uroot/`) e há dois relatórios de dissecção com metadados (Content ID, Título ID, tamanho, tipo, atributos). Porém, a extração completa depende do PkgTool.Core (.NET runtime indisponível), então parte do conteúdo não pôde ser verificada.

## 8. Observações

- **Conflito documentado:** O DOSSIER (seção 10.3) confirma que `extracted/uroot/` corresponde a LAPY20006 (PS4 Temperature), NÃO ao Apollo — o relatório do Apollo mistura essa identificação.
- Compartilha imagens similares com o PS4 Cheats Manager (`circle_loading`, `trp_gold`) — possível mesma base de assets, não confirmada.
- Dois relatórios tratam do Apollo: `relatorio_apollo_save_tool.md` (dissecção do PKG) e `relatorio_apollo_temperatura_monitor.md` (Apollo + app temperatura).

## 9. Pendências

- [ ] Resolver o conflito de identificação de `extracted/uroot/` (Apollo vs. LAPY20006/PS4 Temperature)
- [ ] Calcular hash SHA-256 do PKG
- [ ] Disponibilizar .NET runtime para PkgTool.Core e completar a extração
- [ ] Comparar assets com PS4 Cheats Manager para confirmar ou descartar mesma base
