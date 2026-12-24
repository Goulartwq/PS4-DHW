# Conteúdo por Firmware — PS4-DHW

Organização do acervo por versão de firmware do console alvo.

---

## FW 14.00 (console alvo — PS4 Slim, GoldHEN)

Este é o firmware alvo principal do workspace e da skill.

| Entidade | Caminho | Papel | Status |
|----------|---------|-------|--------|
| PS4 Temp Monitor | `apps/PS4TempMonitor/` | Homebrew de monitor de temperatura | Build OK, erros documentados |
| OpenOrbis Toolchain | `tools/openorbis/` | Toolchain para build | Funcional (cmake, ninja, create-fself, PkgTool.Core) |
| GoldHEN Plugins SDK | `references/GoldHEN_Plugins_SDK-main/` | SDK PRX para desenvolvimento | Referência |
| GoldHEN Plugins Repository | `references/GoldHEN_Plugins_Repository-main/` | 15 plugins reais | Referência |
| libftps4 | `references/libftps4-master/` | Servidor FTP para PS4 | Referência |
| PS4 Cheats Manager | `research/pack_doc_extracted/Ferramentas/PS4 Cheats Manager/` | Homebrew (PKG criptografado) | Apenas metadados |
| Apollo Save Tool | `research/pack_doc_extracted/Ferramentas/Apollo Save Tool/` | Homebrew (PKG) | Dissecado |
| PS4 Temp Monitor (relatório de erros) | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` | Log de erros | Documentado |

**Pré-requisito operacional:** GoldHEN ativo no FW 14.00. Para alguns homebrews (ex.: OneFamily daemon), versão mínima específica do GoldHEN é necessária.

---

## FW 9.00 (referência apenas)

| Entidade | Caminho | Papel |
|----------|---------|-------|
| ps4libdoc 9.00 | `references/ps4libdoc-9.00/` | Símbolos/NIDs por módulo |
| ps4libdoc doc | `references/ps4libdoc-doc/` | Documentação do ps4libdoc |

> O ps4libdoc cobre FW 9.00, não o FW 14.00 alvo. Usar como referência cruzada apenas.

---

## Outros firmwares / não especificados

| Entidade | Caminho | Firmware | Observação |
|----------|---------|----------|------------|
| OneFamily v1.2.3 | `research/pkg_extracts/OneFamily_source/` | Não especificado no fonte | Requer GoldHEN com versão mínima |
| Afterglow exploit | `references/CSSFontFace-Afterglow-6.xx-main/` | WebKit 6.00-6.72 | Exploit de navegador, não homebrew PS4 nativo |
| Netflix PKG | `research/pack_doc_extracted/Streaming/Netflix/` | Oficial Sony | Criptografado, FW não especificado no acervo |
| YouTube PKG | `research/pack_doc_extracted/Streaming/YouTube/` | Oficial Sony | Criptografado, FW não especificado no acervo |

---

*Atualizar este índice sempre que um documento de `knowledge/` for criado ou seu firmware de compatibilidade for confirmado.*
