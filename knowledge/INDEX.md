# Índice da Base de Conhecimento — PS4-DHW

Índice de todos os documentos em `PS4-DHW/knowledge/`. Os caminhos são relativos à raiz da skill (`PS4-DHW/`).

> Regra: todo link aponta para um arquivo real em `PS4-DHW/`. Não inventar links. Nenhum documento aponta para fora do workspace.

---

## 1. Arquitetura e internos do sistema

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Arquitetura do sistema PS4 | `knowledge/PS4_ARCHITECTURE.md` | Orbis OS, memória, syscalls, layout do sistema | CONFIRMADO |
| Estruturas internas do sistema | `knowledge/SYSTEM_INTERNALS.md` | Scene2D, framebuffer, memória direta, NIDs, estruturas de dados | CONFIRMADO |

## 2. Análise de entidades do acervo

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Análise de aplicações | `knowledge/APPLICATION_ANALYSIS.md` | 8 aplicações homebrew, dependências, confiabilidade | CONFIRMADO |
| Análise de pacotes (PKG) | `knowledge/PACKAGE_ANALYSIS.md` | Estrutura, metadados, criptografia, extração de PKGs | CONFIRMADO |
| Sistemas de renderização | `knowledge/RENDERING_SYSTEMS.md` | Scene2D, fonte 5x7, PNG, pipeline de framebuffer | CONFIRMADO |

## 3. Métodos e referência técnica

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Métodos de desenvolvimento e RE | `knowledge/DEVELOPMENT_METHODS.md` | Metodologias de RE, análise de binário, extração de PKG | CONFIRMADO |
| Glossário técnico | `knowledge/TECHNICAL_GLOSSARY.md` | NID, SPRX, PRX, fSELF, PARAM.SFO, SELF/ELF, etc. | CONFIRMADO |

## 4. Jailbreak (nova categoria — Agentes 1, 2, 3)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Afterglow Exploit | `knowledge/jailbreak/afterglow-exploit.md` | /dev/apm UaF kernel exploit, FW 12.00–14.02 | ALTA |
| PS4JB Exploit Chain | `knowledge/jailbreak/ps4jb-chain.md` | Full chain exploit FW 6.72/7.02 (sleirsgoevy) | ALTA |
| PS4JB Offline | `knowledge/jailbreak/ps4jb-darkmoddervc.md` | Offline full chain FW 6.72–9.00 (DarkModderVC) | PARCIAL |
| Arquitetura de Cadeia de Exploit | `knowledge/jailbreak/exploit-chain-architecture.md` | 3 camadas: userland → kernel → payload HEN | ALTA |
| Tabela de Compatibilidade FW × Método | `knowledge/jailbreak/firmware-compat-table.md` | Firmware 1.76–14.02 × método de jailbreak | ALTA → MÉDIA |
| Histórico de Exploits | `knowledge/jailbreak/historical-exploits.md` | Cronologia 2015–2026 (CTurt, SpecterDev, Afterglow, etc.) | ALTA → MÉDIA |
| Ferramentas e Exploit Hosts | `knowledge/jailbreak/tools-and-hosts.md` | WebKitty, pOOBs4, ps4debug, portas de rede | MÉDIA-ALTA |

## 5. GoldHEN (nova categoria — Agentes 2, 3)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Catálogo de Releases | `knowledge/goldhen/releases-catalog.md` | 34 releases v1.0 → v2.4b19 | ALTA |
| Funcionalidades | `knowledge/goldhen/functionalities.md` | 26 funcionalidades do GoldHEN | ALTA |
| Plugins Oficiais | `knowledge/goldhen/plugins-detailed.md` | 8 plugins oficiais (AFR, Button Swap, etc.) | ALTA |
| SDK de Plugins — Cabeçalhos | `knowledge/goldhen/sdk-headers-detailed.md` | GoldHEN.h, Detour.h, Patcher.h, Syscall.h, comandos SDK | CONFIRMADO |
| Tabela de Compatibilidade FW | `knowledge/goldhen/firmware-compat-table.md` | GoldHEN × firmware 5.05–14.04 | ALTA |
| Camadas de Arquitetura | `knowledge/goldhen/architecture-layers.md` | Nativos × GoldHEN × aplicações externas | ALTA |

## 6. Payloads (expansão — Agente 2)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| AnyController.elf | `knowledge/payloads/anycontroller.md` | Bridge USB → controle virtual PS4 (x86-64) | PARCIAL |
| Arquitetura de Payloads | `knowledge/payloads/payload-architecture.md` | Modelo de 3 componentes, constantes, regras de linkage | ALTA |
| Catálogo de Projetos de Payload | `knowledge/payloads/payload-projects-catalog.md` | 11 projetos de payload (GoldHEN, Mira, ps4debug, elfldr, etc.) | ALTA |
| Sistemas de Carregamento | `knowledge/payloads/loading-systems.md` | WebKit+lua, GoldHEN BinLoader 9090, PPPwn, injeção direta | ALTA |

## 7. PKG / Pacotes (expansão — Agente 4)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Header PKG Detalhado | `knowledge/pkg/pkg-header-detailed.md` | Header 0x5A0 bytes, magic 0x7FCNT, campos offset 0x00–0xFF0 | ALTA |
| Tabela de Entradas PKG | `knowledge/pkg/pkg-entry-table.md` | Entradas 0x20 bytes, IDs (PARAM_SFO 0x1000, etc.) | ALTA |
| Estrutura PFS | `knowledge/pkg/pfs-structure.md` | PlayStation File System dentro do PKG | ALTA |
| PARAM.SFO Detalhado | `knowledge/pkg/param-sfo-detailed.md` | Magic \x00PSF, entrada 16 bytes, regras de consistência | ALTA |
| Validadores de PKG | `knowledge/pkg/pkg-validators.md` | LibOrbisPkg, Orbis verify, ps4-pkg-validator, etc. | ALTA |

## 8. File Transfer / FTP-BGFT (nova categoria — Agente 5)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| API BGFT | `knowledge/filetransfer/bgft-api.md` | Structs e funções sceBgftService*, sub-tipos de tarefa | ALTA |
| Servidores FTP Estendidos | `knowledge/filetransfer/ftp-servers-extended.md` | 17 ferramentas FTP (GoldHEN 2121, SimpleFTP 2122, etc.) | ALTA |
| Outros Mecanismos | `knowledge/filetransfer/other-mechanisms.md` | SFTP, SMB, NFS, WebDAV, HTTP, USB, Extended Storage | ALTA → PARCIAL |

## 9. Projetos homebrew analisados (Agentes 01-05, Fase 2)

| Projeto | Agente(s) | Foco | Tipo | Status |
|---------|-----------|------|------|--------|
| PS4DM-0.16.59 | 01, 04 | Estrutura PKG, fluxo download→instalação, syscalls, daemon | app-world + payload | Integrado |
| PS-Package-Pusher | 01, 02 | Cliente Windows PC → RPI 3.58 (porta 12801), Range >4GB | Cliente PC | Integrado |
| pkg-splitter / PKG Vault | 01 | Split PKG no PC, join no PS4 via framebuffer (sceVideoOut) | Web + app PS4 | Integrado |
| 4HENrs | 01, 02 | Toolkit Rust PKG dev (não assinado), Content ID, param.sfo | CLI PC | Integrado |
| ps4-plugins-manager | 01, 03 | Gerenciamento plugins.ini GoldHEN, Scene2D, framebuffer CPU | app PS4 | Integrado |
| remotePad-ng | 02, 04 | Plugin GoldHEN PRX, hooks scePad*/sceUserService*, WS :4263 | Plugin PRX | Integrado |
| orbisRPC | 02, 04 | Discord Rich Presence daemon, app.db SQLite, WSS Discord | Payload ELF | Integrado |
| ps-mtp-explorer | 02, 04 | Gerenciador MTP/USB, BearSSL, libarchive, libjbc | app PS4 (PKG) | Integrado |
| PlayfinPS4 | 03 | Cliente Jellyfin, NanoVG software renderer + GLES2 | app PS4 | Integrado |
| OrbisWeb | 03 | Navegador WPE WebKit 2.54.2, canvas Vita3K, DS4 como mouse | app PS4 | Integrado |
| KODI-for-PS4 | 03 | gnm-engine sceGnm + sceVideoOut, glshim GLES2 | Port (overlay) | Integrado |
| orbiscast | 04 | Captura H.264 (libSceAvcap), RTMP/RTMPS BearSSL, Web Studio :7520 | app + payload + plugin | Integrado |
| audio_libs | 05 | Bibliotecas estáticas .a host (não PS4) | Libs .a (host) | Integrado |
| Omni-Station | 05 | Frontend/launcher Qt C++, sem binários compilados | App (fonte apenas) | Integrado |
| fpPS4-trunk | 05 | Free Pascal/Lazarus, bindings Pascal às libs sce | App (fonte apenas) | Integrado |

> **Nota:** 15 projetos únicos, 22 relatórios (5 projetos analisados por mais de um agente com foco diferente). Cópias dos relatórios em `research-lab/reverse-engineering/final-knowledge-base/reports/`. Consolidação completa em `HOMEBREW-LEARNING-GUIDE.md`.

---

## 10. Ferramentas (expansão — Agentes 6 e pesquisa adicional)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Catálogo Estendido de Ferramentas | `knowledge/tools/tools-catalog-extended.md` | 46 ferramentas em 13 categorias (Agente 6) | ALTA/PARC |
| nexHEN (HEN + toolbox) | `knowledge/tools/nexhen.md` | Homebrew Enabler PS4/PS5, 8 serviços de rede, toolbox nativa | CONFIRMADO |
| PlayStation Payload Center | `knowledge/tools/playstation-payload-center.md` | Envio de payloads PC→PS4/PS5 via TCP, catálogos JSON, SHA-256 | CONFIRMADO |
| FPKGi+ | `knowledge/tools/fpkgi-plus.md` | Navegador/downloader/instalador de PKG, 17 apps integrados, lista JSON | CONFIRMADO |
| PS4 Package Link | `knowledge/tools/ps4-package-link.md` | Instalação remota de PKG via LAN (PC companion + app PS4), BGFT | CONFIRMADO |
| PS4 Ultimate Theme Creator | `knowledge/tools/ps4-ultimate-theme-creator.md` | Criador de temas PS4 (web local), 23 slots de imagem, RAF scenes | CONFIRMADO |
| PS4-4PT (arquivado) | `knowledge/tools/ps4-4pt.md` | Gerenciador de repositórios PKG, arquivado em 08 jun 2023 | CONFIRMADO |
| GoldHEN Cheats Manager | `knowledge/tools/goldhen-cheats-manager.md` | Gerenciador de cheats GoldHEN, integração com menu de cheats | CONFIRMADO |
| SimpleFTP / ftpsrv (etaHEN) | `knowledge/tools/simpleftp-ftpsrv.md` | Servidor FTP porta 2121 para PS4/PS5 | CONFIRMADO |
| orbis (Antti/orbis) | `knowledge/tools/orbis-pkg-extractor.md` | Extrator/instalador de PKG em Rust (CLI), Windows/Linux/macOS | CONFIRMADO |
| elfldr (ps-payload-dev) | `knowledge/tools/elfldr.md` | ELF loader porta 9021 para PS4/PS5 | CONFIRMADO |
| DirectPackageInstaller-Enhanced | `knowledge/tools/direct-package-installer-enhanced.md` | Envio de PKG via URL direta, backup de saves, screenshots | CONFIRMADO |

---

## Formatos existentes (mantidos)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| PKG PS4 | `knowledge/formats/pkg.md` | Contêiner de pacote PS4 (magic `CNT`) | CONFIRMADO |
| SELF / ELF | `knowledge/formats/self-elf.md` | Executável assinado do PS4 | CONFIRMADO |
| SPRX / PRX | `knowledge/formats/sprx.md` | Módulo/biblioteca PS4 | PARCIAL |
| PARAM.SFO | `knowledge/formats/param-sfo.md` | Metadados do título (TITLE, TITLE_ID…) | CONFIRMADO |
| xavatar | `knowledge/formats/xavatar.md` | Formato nativo de avatar PS4 | DESCONHECIDO |

## Libs existentes (mantidos)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| GoldHEN Plugins SDK | `knowledge/libs/goldhen-sdk.md` | SDK PRX (Detour, Patcher, Syscall, GoldHEN.h) | CONFIRMADO |
| ps4libdoc 9.00 | `knowledge/libs/ps4libdoc.md` | Símbolos/NIDs por módulo (FW 9.00) | PARCIAL |
| libftps4 | `knowledge/libs/libftps4.md` | Servidor FTP para PS4 | CONFIRMADO |

## Tools existentes (mantidos)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| OpenOrbis Toolchain | `knowledge/tools/openorbis.md` | Toolchain PS4 (clang, lld, cmake, ninja, create-fself, PkgTool.Core) | CONFIRMADO |
| PkgTool.Core | `knowledge/tools/pkgtool-core.md` | Empacotador de PKG (depende de libssl 1.1) | CONFIRMADO |

## Firmware existente (mantido)

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Firmware 14.00 | `knowledge/firmware/fw1400.md` | FW do console alvo (PS4 Slim, GoldHEN) | CONFIRMADO |

---

---

## Como usar este índice

- Cada documento acima segue o template obrigatório em `templates/document-template.md` (9 seções).
- Estados de confiabilidade definidos em `metadata/reliability-states.md`.
- Links entre documentos usam o formato `[[caminho]]`.
- Para navegar do índice mestre, use `master-index.md`.
- Para consultas operacionais (criar homebrew, compilar, empacotar, depurar), use `SKILL.md` como roteador inteligente.

---

*Última atualização: 2026-12-24. Integração dos relatórios dos Agentes 1–9 pelo Agente 10 (Knowledge Architect). 25 novos documentos adicionados (categorias jailbreak/, goldhen/, pkg/, filetransfer/ e expansões em payloads/ e tools/). Mais 11 documentos de ferramentas homebrew integrados em knowledge/tools/ (nexHEN, PlayStation Payload Center, FPKGi+, PS4 Package Link, PS4 Ultimate Theme Creator, PS4-4PT, GoldHEN Cheats Manager, SimpleFTP/ftpsrv, orbis, elfldr, DirectPackageInstaller-Enhanced). Mais 15 projetos homebrew analisados pelos Agentes 01-05 (Fase 2) integrados nesta categoria, com relatórios consolidados em HOMEBREW-LEARNING-GUIDE.md.*