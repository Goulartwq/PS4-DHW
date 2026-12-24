# libftps4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | libftps4 |
| Tipo | lib |
| Caminho no workspace | `references/libftps4-master/` |
| Fonte / autor | Cena PS4 (servidor FTP para PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Servidor FTP para PlayStation 4. Permite transferência de arquivos entre o host (Linux) e o console PS4 via rede. Usado no workspace para instalação de homebrews (ex.: PS4TempMonitor instalado via FTP em `/data/pkg/`).

## 3. Funcionamento documentado

- Servidor FTP rodando no PS4 (via homebrew/plugin).
- Conexão a partir do host Linux para upload/download de arquivos.
- Caminho de instalação típico no console: `/data/pkg/` (para PKGs via Package Installer do GoldHEN).

Não há documentação detalhada de comandos ou configuração no acervo além da menção ao uso para instalação via FTP.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 com GoldHEN e servidor FTP rodando |
| Rede | Host e console na mesma rede |
| Ferramenta do host | Cliente FTP (ex.: `ftp`, `lftp`, FileZilla) |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW com GoldHEN (workspace: FW 14.00) |
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | Nenhuma documentada no acervo |
| Incompatibilidades | Nenhuma conhecida |

## 6. Referências

- `references/libftps4-master/` — código-fonte do servidor FTP
- `DOSSIER_PS4_HOMEBREW.md` — menção à instalação via FTP (`/data/pkg/`)

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** A pasta `references/libftps4-master/` existe no acervo; o uso de FTP para instalação de homebrew (PS4TempMonitor via `/data/pkg/`) está documentado no DOSSIER e no log de erros.

## 8. Observações

- O libftps4 é um dos meios de instalar homebrews no console desbloqueado.
- Não há documentação de configuração (usuário, senha, porta) no acervo.

## 9. Pendências

- [ ] Documentar comandos e configuração do libftps4 a partir do código-fonte
- [ ] Confirmar porta e credenciais padrão usadas no workspace
