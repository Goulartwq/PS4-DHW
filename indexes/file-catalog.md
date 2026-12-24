# Catálogo de Arquivos — PS4-DHW

Catálogo de arquivos-chave do acervo do workspace. Os caminhos são relativos à raiz do workspace (`/home/matheus/Projetos/Ps4 Development`). **Nenhum arquivo foi modificado, movido ou apagado** durante este catálogo.

> SHA-256: hashes não foram calculados automaticamente nesta versão inicial (evitar execução de comandos pesados sobre árvores grandes). Preencher à medida que os documentos de `knowledge/` forem sendo escritos, conforme disponibilidade.

---

## 1. Documentos raiz (workspace)

| Arquivo | Caminho | Tamanho | Papel |
|---------|---------|---------|-------|
| AGENTS.md | `AGENTS.md` | — | Contexto para agentes (toolchain, mapas, convenções) |
| README.md | `README.md` | — | Visão geral e build rápido |
| DOSSIER_PS4_HOMEBREW.md | `DOSSIER_PS4_HOMEBREW.md` | ~54 KB | Documento consolidado mega detalhado do workspace |
| DOCUMENTACAO_CONSOLIDADA_PS4_HOMEBREW.md | `DOCUMENTACAO_CONSOLIDADA_PS4_HOMEBREW.md` | ~44 KB | Documentação consolidada |
| .gitignore | `.gitignore` | — | Git ignore (workspace não é git repo) |

---

## 2. apps/ — Código-fonte dos projetos

| Arquivo | Caminho | Papel |
|---------|---------|-------|
| PS4TempMonitor (app) | `apps/PS4TempMonitor/` | Homebrew de monitor de temperatura (CPU/SoC), FW 14.00/GoldHEN |
| Código principal | `apps/PS4TempMonitor/src/main.cpp` | Código C++ do monitor de temperatura |
| Build script | `apps/PS4TempMonitor/build.sh` | Script de build com OpenOrbis + PkgTool.Core |
| Makefile | `apps/PS4TempMonitor/Makefile` | Makefile do projeto |
| Eboot (raiz) | `apps/PS4TempMonitor/eboot.bin` | Executável PS4 (artefato de build) |
| Eboot (dist) | `apps/PS4TempMonitor/dist/eboot.bin` | Executável PS4 na dist |
| PKG (dist) | `apps/PS4TempMonitor/dist/IV0000-BREW00083_00-PS4TEMP000000000.pkg` | Pacote PS4 gerado pelo build |
| Ícone (dist) | `apps/PS4TempMonitor/dist/icon0.png` | Ícone do app |
| _control_test | `apps/_control_test/` | PKG gráfico de teste (`GRAPHICSEX`) |
| PKG do teste | `apps/_control_test/IV0000-BREW00082_00-GRAPHICSEX000000.pkg` | ~6,6 MB, PKG de teste gráfico |

---

## 3. scripts/ — Utilitários

| Arquivo | Caminho | Papel |
|---------|---------|-------|
| make_fself_py3.py | `scripts/make_fself_py3.py` | Cria fself (Python 3) |
| parse_apollo_pkg.py | `scripts/parse_apollo_pkg.py` | Parser de PKG do Apollo |
| parse_psarc.py | `scripts/parse_psarc.py` | Parser de PSARC |
| fix_elf_for_ps4.py | `scripts/fix_elf_for_ps4.py` | Corrige ELF para PS4 |
| check_template.py | `scripts/check_template.py` | Verifica conformidade de template |

---

## 4. logs/analysis/ — Relatórios de dissecção

| Arquivo | Caminho | Entidade analisada |
|---------|---------|-------------------|
| OneFamily | `logs/analysis/dissecacao_onefamily_detalhada.txt` | OneFamily v1.2.3 (daemon C + companion C++) |
| Cheat Manager | `logs/analysis/dissecacao_ps4_cheat_manager_detalhado.txt` | PS4 Cheats Manager (CHTM00777) |
| Erros PS4TempMonitor | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` | Erros de build/execução do PS4TempMonitor |
| Apollo Save Tool | `logs/analysis/relatorio_apollo_save_tool.md` | Apollo Save Tool (APOL00004) |
| Apollo Temperatura | `logs/analysis/relatorio_apollo_temperatura_monitor.md` | Apollo + app de temperatura |

---

## 5. research/pack_doc_extracted/ — GOLDHEN PACK V1 extraído

| Arquivo / Pasta | Caminho | Conteúdo |
|-----------------|---------|----------|
| Planejamento | `research/pack_doc_extracted/00_PLANEJAMENTO.md` | Planejamento da análise do pack |
| Dossiê do pack | `research/pack_doc_extracted/DOSSEI_PACK_DOC.md` | ~99 KB, dossiê completo do GOLDHEN PACK V1 |
| Avatares | `research/pack_doc_extracted/Avatares/` | Extra-Avatars-Anime (Unity/Mono, ~347 avatares `.xavatar`) |
| Ferramentas | `research/pack_doc_extracted/Ferramentas/` | 11 PKGs de ferramentas |
| Games | `research/pack_doc_extracted/Games/` | Mine Java (Minecraft Java PS4 com JDK 17) |
| Lojas | `research/pack_doc_extracted/Lojas/` | 4 PKGs de lojas |
| Payloads | `research/pack_doc_extracted/Payloads/` | `AnyController.elf` |
| Streaming | `research/pack_doc_extracted/Streaming/` | Netflix, YouTube (PKGs oficiais criptografados) |
| Temas | `research/pack_doc_extracted/Temas/` | 20 temas (18 RAR criptografados, 2 PKGs extraídos) |

### Ferramentas do pack (detalhe)

| Item | Caminho | Tipo |
|------|---------|------|
| Bluetooth Audio 2.7.5 | `research/pack_doc_extracted/Ferramentas/Bluetooth Audio/` | PKG |
| Elysium Installer | `research/pack_doc_extracted/Ferramentas/Elysium Installer/` | PKG |
| GNM SCALE | `research/pack_doc_extracted/Ferramentas/GNM SCALE/` | PKG |
| Apollo Save Tool | `research/pack_doc_extracted/Ferramentas/Apollo Save Tool/` | PKG |
| PS4 Cheats Manager | `research/pack_doc_extracted/Ferramentas/PS4 Cheats Manager/` | PKG |
| Moonlight DX 2.00 | `research/pack_doc_extracted/Ferramentas/Moonlight DX/` | PKG |
| PS4 FLTZ00003 | `research/pack_doc_extracted/Ferramentas/PS4 FLTZ00003/` | PKG |
| PS4 ITEM00001 (ItemzFlow) | `research/pack_doc_extracted/Ferramentas/PS4 ITEM00001/` | PKG |
| PS4 LAPY20009 (Xplorer 2.0) | `research/pack_doc_extracted/Ferramentas/PS4 LAPY20009/` | PKG oficial criptografado (não extraível) |
| PS4 LAPY20015 (Avatar Changer) | `research/pack_doc_extracted/Ferramentas/PS4 LAPY20015/` | PKG (Unity) |
| PS4 SAAT29385 (Toolset) | `research/pack_doc_extracted/Ferramentas/PS4 SAAT29385/` | PKG (Unity/IL2CPP) |

---

## 6. references/ — Repos clonados (somente leitura)

| Pasta | Caminho | Conteúdo |
|-------|---------|----------|
| GoldHEN Plugins SDK | `references/GoldHEN_Plugins_SDK-main/` | SDK PRX (Detour, Patcher, Syscall, GoldHEN.h) |
| GoldHEN Plugins Repository | `references/GoldHEN_Plugins_Repository-main/` | 15 plugins reais |
| libftps4 | `references/libftps4-master/` | Servidor FTP para PS4 |
| ps4libdoc 9.00 | `references/ps4libdoc-9.00/` | Símbolos/NIDs por módulo (FW 9.00) |
| ps4libdoc doc | `references/ps4libdoc-doc/` | Documentação do ps4libdoc |
| ps4_module_loader | `references/ps4_module_loader-master/` | Loader IDA para RE |
| github (curadoria) | `references/github-main/` | Curadoria do ecossistema (GoldHEN, jailbreak, payloads) |
| Afterglow exploit | `references/CSSFontFace-Afterglow-6.xx-main/` | Exploit WebKit 6.00-6.72 |

---

## 7. tools/ — Toolchains (não modificar)

| Pasta / Ferramenta | Caminho | Versão | Papel |
|--------------------|---------|--------|-------|
| OpenOrbis Toolchain | `tools/openorbis/` | v0.5.4 | Toolchain PS4 (clang, lld, cmake, ninja, create-fself, create-gp4, readoelf, pkg_build) |
| CMake | `tools/openorbis/.../cmake` | 3.31.4 | Sistema de build |
| Ninja | `tools/openorbis/.../ninja` | 1.12.1 | Build system |
| libssl 1.1 | `tools/libssl11/lib` | 1.1.1 | Dependência do PkgTool.Core |

---

## 8. Arquivos desconhecidos / não totalmente identificados

| Arquivo | Caminho | Por que é desconhecido |
|---------|---------|------------------------|
| Temas RAR criptografados (18) | `research/pack_doc_extracted/Temas/*/*.rar` | Precisam de passcode de PFS; só `PARAM_SFO` e `ICON0_PNG` parciais acessíveis |
| Netflix PKG | `research/pack_doc_extracted/Streaming/Netflix/` | PKG oficial Sony criptografado; só metadados |
| YouTube PKG | `research/pack_doc_extracted/Streaming/YouTube/` | PKG oficial Sony criptografado; só metadados |
| PS4 LAPY20009 | `research/pack_doc_extracted/Ferramentas/PS4 LAPY20009/` | PKG oficial Sony criptografado; não contém eboot |
| Arquivos `.sb` | `research/pack_doc_extracted/Ferramentas/GNM SCALE/` | Shaders/modelos binários GNM; formato não documentado localmente |
| Arquivos `.xavatar` | `research/pack_doc_extracted/Avatares/` | ~347 avatares; formato nativo PS4, estrutura não documentada localmente |

---

*Próximo passo: preencher hashes SHA-256 à medida que os documentos de `knowledge/` forem escritos.*
