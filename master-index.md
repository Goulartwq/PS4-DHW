# Índice Mestre — PS4-DHW

Índice navegável de toda a skill PS4-DHW (PlayStation 4 Documentation & Homebrew).

---

## 📖 Documentos da skill (metadados e templates)

| Documento | Caminho | Descrição |
|-----------|---------|-----------|
| Manual operacional | `PS4-DHW/SKILL.md` | O que a skill faz, como usar, regras de ouro |
| Índice mestre | `PS4-DHW/master-index.md` | Este arquivo |
| Template de documento | `PS4-DHW/templates/document-template.md` | Modelo obrigatório com 9 seções |
| Metadados da skill | `PS4-DHW/metadata/skill-info.md` | Nome, versão, propósito, autor |
| Estados de confiabilidade | `PS4-DHW/metadata/reliability-states.md` | 5 estados: CONFIRMADO, PARCIAL, NÃO VERIFICADO, HIPÓTESE, DESCONHECIDO |

---

## 📚 Base de conhecimento (knowledge/)

### homebrew/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| PS4 Temp Monitor | `knowledge/homebrew/ps4tempmonitor.md` | Homebrew de monitor de temperatura (FW 14.00/GoldHEN) | PARCIAL |
| OneFamily v1.2.3 | `knowledge/homebrew/onefamily.md` | Homebrew duplo (daemon C + companion C++) | CONFIRMADO |
| PS4 Cheats Manager | `knowledge/homebrew/ps4-cheats-manager.md` | Gerenciador de trapas (PKG criptografado) | PARCIAL |
| Apollo Save Tool | `knowledge/homebrew/apollo-save-tool.md` | Ferramenta de backup/save (PKG) | PARCIAL |
| PS4 Kit — kit-test | `knowledge/homebrew/ps4-kit-kit-test.md` | Sample de teste do runtime (CPU, I/O, GPU) no console | CONFIRMADO |
| PS4 Kit — d3d9-test | `knowledge/homebrew/ps4-kit-d3d9-test.md` | Sample cliente D3D9-on-Vulkan (quad texturizado, clear cíclico) | CONFIRMADO |
| PS4 Kit — mic-test | `knowledge/homebrew/ps4-kit-mic-test.md` | Sample de teste de microfone (sceAudioInOpen, gravação WAV) | CONFIRMADO |

### libs/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| GoldHEN Plugins SDK | `knowledge/libs/goldhen-sdk.md` | SDK PRX (Detour, Patcher, Syscall, GoldHEN.h) | CONFIRMADO |
| ps4libdoc 9.00 | `knowledge/libs/ps4libdoc.md` | Símbolos/NIDs por módulo (FW 9.00) | PARCIAL |
| libftps4 | `knowledge/libs/libftps4.md` | Servidor FTP para PS4 | CONFIRMADO |

### formats/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| PKG PS4 | `knowledge/formats/pkg.md` | Contêiner de pacote PS4 (magic `CNT`) | CONFIRMADO |
| SELF / ELF | `knowledge/formats/self-elf.md` | Executável assinado do PS4 | CONFIRMADO |
| SPRX / PRX | `knowledge/formats/sprx.md` | Módulo/biblioteca PS4 | PARCIAL |
| PARAM.SFO | `knowledge/formats/param-sfo.md` | Metadados do título (TITLE, TITLE_ID…) | CONFIRMADO |
| xavatar | `knowledge/formats/xavatar.md` | Formato nativo de avatar PS4 | DESCONHECIDO |

### payloads/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| AnyController.elf | `knowledge/payloads/anycontroller.md` | Bridge USB → controle virtual PS4 (x86-64) | PARCIAL |
| Arquitetura de Payloads | `knowledge/payloads/payload-architecture.md` | Modelo de 3 componentes, constantes, regras de linkage | ALTA |
| Catálogo de Projetos de Payload | `knowledge/payloads/payload-projects-catalog.md` | 11 projetos de payload (GoldHEN, Mira, ps4debug, elfldr, etc.) | ALTA |
| Sistemas de Carregamento | `knowledge/payloads/loading-systems.md` | WebKit+lua, GoldHEN BinLoader 9090, PPPwn, injeção direta | ALTA |

### firmware/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| Firmware 14.00 | `knowledge/firmware/fw1400.md` | FW do console alvo (PS4 Slim, GoldHEN) | CONFIRMADO |

### tools/

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| OpenOrbis Toolchain | `knowledge/tools/openorbis.md` | Toolchain PS4 (clang, lld, cmake, ninja, create-fself, PkgTool.Core) | CONFIRMADO |
| PkgTool.Core | `knowledge/tools/pkgtool-core.md` | Empacotador de PKG (depende de libssl 1.1) | CONFIRMADO |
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
| PS4 Kit Toolchain | `knowledge/tools/ps4-kit-toolchain.md` | Toolchain PS4 sem SDK oficial (clang 21, libc++ 21, -march=btver2, sysroot, libc overlay) | CONFIRMADO |
| PS4 Kit dlmalloc | `knowledge/tools/ps4-kit-dlmalloc.md` | Heap allocator dlmalloc 2.8.6 com API mspace, substitui sceLibcMspace da Sony | CONFIRMADO |

### jailbreak/ (nova categoria)

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| Afterglow Exploit | `knowledge/jailbreak/afterglow-exploit.md` | /dev/apm UaF kernel exploit, FW 12.00–14.02 | ALTA |
| PS4JB Exploit Chain | `knowledge/jailbreak/ps4jb-chain.md` | Full chain exploit FW 6.72/7.02 (sleirsgoevy) | ALTA |
| PS4JB Offline | `knowledge/jailbreak/ps4jb-darkmoddervc.md` | Offline full chain FW 6.72–9.00 (DarkModderVC) | PARCIAL |
| Arquitetura de Cadeia de Exploit | `knowledge/jailbreak/exploit-chain-architecture.md` | 3 camadas: userland → kernel → payload HEN | ALTA |
| Tabela de Compatibilidade FW × Método | `knowledge/jailbreak/firmware-compat-table.md` | Firmware 1.76–14.02 × método de jailbreak | ALTA → MÉDIA |
| Histórico de Exploits | `knowledge/jailbreak/historical-exploits.md` | Cronologia 2015–2026 (CTurt, SpecterDev, Afterglow, etc.) | ALTA → MÉDIA |
| Ferramentas e Exploit Hosts | `knowledge/jailbreak/tools-and-hosts.md` | WebKitty, pOOBs4, ps4debug, portas de rede | MÉDIA-ALTA |

### goldhen/ (nova categoria)

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| Catálogo de Releases | `knowledge/goldhen/releases-catalog.md` | 34 releases v1.0 → v2.4b19 | ALTA |
| Funcionalidades | `knowledge/goldhen/functionalities.md` | 26 funcionalidades do GoldHEN | ALTA |
| Plugins Oficiais | `knowledge/goldhen/plugins-detailed.md` | 8 plugins oficiais (AFR, Button Swap, etc.) | ALTA |
| SDK de Plugins — Cabeçalhos | `knowledge/goldhen/sdk-headers-detailed.md` | GoldHEN.h, Detour.h, Patcher.h, Syscall.h, comandos SDK | CONFIRMADO |
| Tabela de Compatibilidade FW | `knowledge/goldhen/firmware-compat-table.md` | GoldHEN × firmware 5.05–14.04 | ALTA |
| Camadas de Arquitetura | `knowledge/goldhen/architecture-layers.md` | Nativos × GoldHEN × aplicações externas | ALTA |

### pkg/ (nova categoria)

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| Header PKG Detalhado | `knowledge/pkg/pkg-header-detailed.md` | Header 0x5A0 bytes, magic 0x7FCNT, campos offset 0x00–0xFF0 | ALTA |
| Tabela de Entradas PKG | `knowledge/pkg/pkg-entry-table.md` | Entradas 0x20 bytes, IDs (PARAM_SFO 0x1000, etc.) | ALTA |
| Estrutura PFS | `knowledge/pkg/pfs-structure.md` | PlayStation File System dentro do PKG | ALTA |
| PARAM.SFO Detalhado | `knowledge/pkg/param-sfo-detailed.md` | Magic \x00PSF, entrada 16 bytes, regras de consistência | ALTA |
| Validadores de PKG | `knowledge/pkg/pkg-validators.md` | LibOrbisPkg, Orbis verify, ps4-pkg-validator, etc. | ALTA |
| PS4 Kit PKG Packaging | `knowledge/formats/ps4-kit-pkg-packaging.md` | make-pkg.sh e build-pkgtool.sh (empacotamento .pkg, correções LibOrbisPkg) | CONFIRMADO |

### filetransfer/ (nova categoria)

| Documento | Caminho | Entidade | Confiabilidade |
|-----------|---------|----------|----------------|
| API BGFT | `knowledge/filetransfer/bgft-api.md` | Structs e funções sceBgftService*, sub-tipos de tarefa | ALTA |
| Servidores FTP Estendidos | `knowledge/filetransfer/ftp-servers-extended.md` | 17 ferramentas FTP (GoldHEN 2121, SimpleFTP 2122, etc.) | ALTA |
| Outros Mecanismos | `knowledge/filetransfer/other-mechanisms.md` | SFTP, SMB, NFS, WebDAV, HTTP, USB, Extended Storage | ALTA → PARCIAL |
| PS4 Kit FTP Tools | `knowledge/filetransfer/ps4-kit-ftp-tools.md` | upload.sh, crashlog.sh, profile.sh, diag-env.sh, klog-capture.py (FTP porta 2121, GoldHEN TCP 3232) | CONFIRMADO |

### homebrew-analisados (Fase 2 — Agentes 01-05)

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

## 🔍 Índices de busca

| Índice | Caminho | Descrição |
|--------|---------|-----------|
| Catálogo de arquivos | `PS4-DHW/indexes/file-catalog.md` | Arquivos-chave do acervo com caminhos e hashes |
| Referências cruzadas | `PS4-DHW/indexes/cross-references.md` | Matriz homebrew ↔ libs/SDKs/formats/payloads/firmware/tools/docs |
| Por firmware | `PS4-DHW/indexes/by-firmware.md` | Conteúdo organizado por versão de firmware |

---

## 🪵 Logs de auditoria

| Log | Caminho | Data | Escopo |
|-----|---------|------|--------|
| Auditoria inicial | `PS4-DHW/logs/audit-20261224.md` | 24/12/2026 | Criação da skill e inventário FASE 1 |

---

## 🧪 Pesquisa não resolvida (research/)

| Item | Caminho | Descrição |
|------|---------|-----------|
| PS4 Kit — Engenharia Reversa GPU | `research/ps4-kit-reverse-engineering.md` | RE dos componentes GPU: Vulkan WSI, D3D12, D3D9-on-Vulkan, D3DCompile, patches Mesa (37), raster setup (patch 0036) | CONFIRMADO |
| Arquivos não identificados | `research/unresolved/` | Formatos não documentados (.sb, .xavatar, temas RAR criptografados…) |

---

## 🔬 Pesquisa profunda (deep-research/)

| Item | Caminho | Descrição |
|------|---------|-----------|
| Ligação shadPS4 — Pesquisa Profunda | `deep-research/27_Ligacao_shadPS4_Pesquisa_Profunda.md` | Ligação entre o emulador shadPS4 (`research-lab/01_CODIGO_EMULADOR/`, v0.22.0) e os documentos do PS4-DHW (arquitetura, rendering, system internals, file transfer, RE do PS4 Kit) | CONFIRMADO |

---

## ➕ Como navegar

- Comece por `SKILL.md` se quiser entender como a skill funciona.
- Use `master-index.md` para localizar qualquer documento.
- Cada documento em `knowledge/` segue o template de `templates/document-template.md`.
- Use `indexes/cross-references.md` para navegar de um homebrew para suas dependências.

---

*Última atualização: 2026-12-27. 44 documentos de ferramentas homebrew indexados (incluindo 8 novos do PS4 Kit integrados nesta sessão). Mais 15 projetos homebrew analisados pelos Agentes 01-05 (Fase 2) indexados nesta categoria. Ligação shadPS4 profunda adicionada em `deep-research/27_Ligacao_shadPS4_Pesquisa_Profunda.md`. Workspace não é um repositório git.*
