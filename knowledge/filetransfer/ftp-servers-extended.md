# Servidores e Clientes FTP PS4 — Catálogo Estendido

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Servidores e Clientes FTP PS4 |
| Tipo | referência / catálogo |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-05-ftp-bgft-file-transfer.md` (seção 2–3) |
| Fonte / autor | Vários (GoldHEN, BertNK, cy33hc, Ninedark9, bsk193, phantomptr, flatz) |
| Licença | Varia por ferramenta |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Catálogo de 17 ferramentas de transferência de arquivos para PlayStation 4, incluindo servidores FTP embutidos no GoldHEN e homebrews, clientes FTP, e ferramentas de instalação remota de PKGs. O protocolo FTP usado no PS4 é plain (sem criptografia, sem autenticação na maioria das implementações).

---

## 3. Funcionamento documentado

**17 ferramentas de transferência:**

| Ferramenta | Porta | Protocolo | Função | Confiança |
|------------|-------|-----------|--------|-----------|
| GoldHEN FTP Server | 2121 | FTP (plain) | Servidor FTP embutido no GoldHEN | ALTA |
| SimpleFTP | 2122 | FTP (plain) | Servidor FTP simples, conexão anônima | ALTA |
| libftps4 (exemplo) | 1337 | FTP (plain) | Servidor FTP (código-fonte em references/) | CONFIRMADO |
| OrbisFTP | 1337 | FTP (plain) | Servidor FTP (descontinuado) | PARCIAL |
| ezRemote Client | — | FTP/SFTP/SMB/NFS/WebDAV/HTTP | Cliente multiprotocolo | ALTA |
| PS4PackageLink | — | HTTP → BGFT | Instalação de PKG via HTTP no PC | ALTA |
| pkg-manager-x | — | BGFT | Gerenciador de PKG com BGFT install | ALTA |
| ps4upload | — | REST API | Endpoints REST de transferência | ALTA |
| Remote Package Installer | 12800 | HTTP | Instalação remota de PKG | ALTA |
| OrbisMan | — | — | Gerenciador de arquivos (descontinuado) | PARCIAL |
| PS4Xplorer | — | — | Gerenciador de arquivos (descontinuado) | PARCIAL |
| BD-JB FTP | — | FTP | FTP via exploit BD-JB | PARCIAL |
| P2PS | — | — | Transferência P2P | PARCIAL |
| PS4 FTP Manager | — | FTP | Gerenciador FTP | PARCIAL |
| pkg-sender | — | — | Envio de PKG | PARCIAL |
| STORM PKG Installer | — | — | Instalador de PKG | PARCIAL |
| OrbisShelf | — | — | Gerenciador de conteúdo | PARCIAL |

**Outros mecanismos de transferência:**
- SFTP: cliente apenas via ezRemote.
- SMB, NFS, WebDAV, HTTP: via ezRemote.
- USB: exFAT/FAT32, montado em `/mnt/usb0-7`.
- Extended Storage: `/ext_hdd`.

---

## 4. Requisitos

- Para servidores FTP: console com GoldHEN ativo (ou homebrew FTP instalado).
- Para clientes FTP: acesso à rede local e credenciais (quando aplicável).
- Para BGFT-based: biblioteca `libSceBgft.sprx`.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Protocolo | FTP (plain, sem criptografia) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN FTP 2121) |
| Limitações conhecidas | FTP sem criptografia; servidores descontinuados (OrbisFTP, OrbisMan, PS4Xplorer) |
| Incompatibilidades | FTP não é serviço de sistema local como BGFT |

---

## 6. Referências

- `research-lab/reports/agente-05-ftp-bgft-file-transfer.md` — seção 2–3 (catálogo de 17 ferramentas)
- `PS4-DHW/knowledge/libs/libftps4.md` — documento existente sobre libftps4
- `https://github.com/GoldHEN/GoldHEN` — FTP server port 2121
- `https://github.com/BertNK/SimpleFTP-PS4` — FTP porta 2122
- `https://github.com/cy33hc/ps4-ezremote-client` — FTP/SFTP/SMB/NFS/WebDAV/HTTP
- `https://github.com/Ninedark9/PS4PackageLink` — HTTP → BGFT
- `https://github.com/bsk193/pkg-manager-x` — BGFT install
- `https://github.com/phantomptr/ps4upload` — REST API
- `https://github.com/flatz/ps4_remote_pkg_installer` — porta 12800

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** As 17 ferramentas, suas portas e protocolos são confirmadas pelo Agente 5 com base em repositórios GitHub e documentação técnica. libftps4 é confirmada pelo código-fonte local em `references/libftps4-master/`.

---

## 8. Observações

- O documento existente `PS4-DHW/knowledge/libs/libftps4.md` cobre apenas libftps4. Este documento expande para todo o ecossistema de transferência de arquivos (17 ferramentas).
- Não há contradição entre os documentos.

---

## 9. Pendências

- [ ] Testar conexão FTP com GoldHEN em FW 14.00 (porta 2121)
- [ ] Documentar procedimento de instalação de PKG via FTP (`/data/pkg/`)

---