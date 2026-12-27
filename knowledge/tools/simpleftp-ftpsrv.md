# SimpleFTP / ftpsrv (etaHEN) — Servidor FTP PS4/PS5

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | SimpleFTP / ftpsrv (etaHEN) |
| Tipo | Servidor FTP homebrew para PS4/PS5 |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/simpleftp-ftpsrv.md` |
| Fonte / autor | etaHEN (github.com/etaHEN/ftpsrv); BertNK/SimpleFTP-PS4 (fork independente) |
| Licença | Open source |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (código-fonte público, main_ps4.c verificado) |

## 2. Descrição

ftpsrv é um servidor FTP para PS4 e PS5 jailbreakados que aceita conexões na porta 2121. Permite transferência de arquivos entre o console e um PC usando qualquer cliente FTP padrão. É parte do ecossistema etaHEN e também usado como base por outras ferramentas (ex.: Scene-Collective ps4-hen-plugins).

## 3. Funcionamento documentado

### 3.1 Arquitetura

O servidor FTP roda como um processo/ELF no console. Escuta na porta TCP 2121. Qualquer cliente FTP (FileZilla, WinSCP, curl, etc.) pode se conectar ao IP do PS4 na porta 2121 para enviar/receber arquivos.

Fluxo de execução no PS4 (main_ps4.c):
1. Verifica se já há uma instância de ftpsrv rodando (`find_pid("ftpsrv.elf")`)
2. Se sim, mata o processo existente (`kill(SIGKILL)`)
3. Inicia novo servidor FTP na porta 2121
4. Notifica o usuário (notify_user)

### 3.2 Configuração

| Item | Valor |
|------|-------|
| Porta | 2121 (padrão) |
| Protocolo | FTP sobre TCP |
| Conexão | Rede local (LAN/Wi-Fi) |
| Autenticação | Geralmente sem senha (rede local confiável) |

### 3.3 Exemplo de uso

```
curl ftp://ps4:2121/
```

Conectar cliente FTP ao IP do PS4 na porta 2121 para navegar e transferir arquivos.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 ou PS5 jailbreakado |
| Loader | ELF/BIN loader ativo (ex.: GoldHEN BinLoader 9090, elfldr 9021) |
| Rede | LAN local entre PS4 e PC |
| Cliente FTP | Qualquer cliente FTP no PC (FileZilla, WinSCP, curl, etc.) |

## 5. Compatibilidade

| Componente | Versão | Status |
|------------|--------|--------|
| Console | PS4 / PS5 | Suportado |
| Porta | 2121 | Padrão (mesma do GoldHEN FTP) |
| Toolchain | OpenOrbis / orbisdev | Para compilar |

## 6. Referências

- `[[knowledge/tools/simpleftp-ftpsrv.md]]` ← este documento
- https://github.com/etaHEN/ftpsrv (código-fonte, main_ps4.c)
- https://github.com/ps-payload-dev/ftpsrv (FTP server ps-payload-dev, porta 2121)
- https://github.com/BertNK/SimpleFTP-PS4 (fork independente SimpleFTP)
- https://store.brewology.com/ps4/simpleftp/ (listagem Brewology)
- https://github.com/Scene-Collective/ps4-hen-plugins (usa ftpsrv como base)

## 7. Confiabilidade

**CONFIRMADO** — Código-fonte público (main_ps4.c) verificado. Porta 2121, comportamento de detecção de instância existente e notificação confirmados.

## 8. Observações

- Porta 2121 é a mesma usada pelo FTP integrado ao GoldHEN — não rodar ambos simultaneamente na mesma porta
- Usar apenas em rede local confiável (sem autenticação robusta documentada)
- Código em C, compilável com toolchain OpenOrbis

## 9. Pendências

- Verificar se há suporte a autenticação usuário/senha
- Documentar comportamento em PS5 (porta pode diferir)
- Testar com clientes FTP específicos (FileZilla, WinSCP)
