# Outros Mecanismos de Transferência de Arquivos PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Outros Mecanismos de Transferência de Arquivos PS4 |
| Tipo | referência / transferência |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-05-ftp-bgft-file-transfer.md` (seção 5) |
| Fonte / autor | Vários (ezRemote, PS4PackageLink, Sony, cena PS4) |
| Licença | Varia por ferramenta |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Além do FTP e do BGFT, o PlayStation 4 suporta diversos outros mecanismos de transferência de arquivos: SFTP, SMB, NFS, WebDAV, HTTP/HTTPS, USB (exFAT/FAT32) e Extended Storage. Este documento cataloga esses mecanismos alternativos documentados pelo Agente 5.

---

## 3. Funcionamento documentado

**Mecanismos alternativos:**

| Mecanismo | Descrição | Confiança |
|-----------|-----------|-----------|
| SFTP | Cliente apenas via ezRemote | PARCIAL |
| SMB | Compartilhamento de arquivos de rede | PARCIAL |
| NFS | Sistema de arquivos de rede | PARCIAL |
| WebDAV | HTTP-based file transfer | PARCIAL |
| HTTP/HTTPS | Transferência via web | PARCIAL |
| USB | exFAT/FAT32, montado em `/mnt/usb0-7` | CONFIRMADO |
| Extended Storage | `/ext_hdd` (HD externo) | CONFIRMADO |
| Remote PKG Installer | Porta 12800, instalação remota de PKG | ALTA |
| ps4upload | Endpoints REST de transferência | ALTA |
| PS4PackageLink | HTTP do PC → BGFT no PS4 | ALTA |

**Mountpoints de armazenamento:**
- `/mnt/usb0-7` — dispositivos USB (exFAT/FAT32).
- `/ext_hdd` — Extended Storage (HD externo).

**Partições do PS4:**
- Documentadas em `https://www.psdevwiki.com/ps4/Partitions`.

---

## 4. Requisitos

- Para USB: dispositivo formatado em exFAT ou FAT32.
- Para Extended Storage: HD externo formatado e configurado no PS4.
- Para rede: console e cliente na mesma rede local.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | Mecanismos de rede (SMB, NFS, WebDAV) têm suporte limitado via homebrew |
| Incompatibilidades | Alguns mecanismos requerem firmware específico ou homebrew adicional |

---

## 6. Referências

- `research-lab/reports/agente-05-ftp-bgft-file-transfer.md` — seção 5 (outros mecanismos)
- `https://www.psdevwiki.com/ps4/Partitions` — partições e mountpoints do PS4
- `https://github.com/cy33hc/ps4-ezremote-client` — ezRemote (múltiplos protocolos)
- `https://manuals.playstation.net/document/gb/ps4/settings/nw_test.html` — Teste de Conexão (Sony)

---

## 7. Confiabilidade

**Estado:** ALTA → PARCIAL

**Justificativa:** USB e Extended Storage são CONFIRMADO (documentação Sony e comportamento padrão do PS4). Mecanismos de rede alternativos (SMB, NFS, WebDAV) são PARCIAL (suporte via homebrew ezRemote, não documentação oficial direta no workspace).

---

## 8. Observações

- O Agente 5 documenta 55 URLs de fontes consultadas para transferência de arquivos.
- A comparação FTP vs BGFT é um ponto chave: FTP é protocolo de rede; BGFT é serviço de sistema local.

---

## 9. Pendências

- [ ] Testar montagem de USB exFAT em FW 14.00
- [ ] Documentar procedimento de instalação de PKG via USB

---