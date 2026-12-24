# GoldHEN Plugins SDK

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHEN Plugins SDK |
| Tipo | lib / SDK |
| Caminho no workspace | `references/GoldHEN_Plugins_SDK-main/` |
| Fonte / autor | GoldHEN (cena PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

SDK de plugins para GoldHEN, o desbloqueio (jailbreak) do PS4 usado no workspace (FW 14.00). Fornece cabeçalhos e utilitários para desenvolver plugins que se integram ao GoldHEN, incluindo Detour, Patcher, Syscall e o cabeçalho principal `GoldHEN.h`.

## 3. Funcionamento documentado

Módulos do SDK:
- **Detour:** mecanismo de detour (redirecionamento de funções) para hook de APIs do sistema.
- **Patcher:** utilitários para aplicar patches em memória (kernel/userspace).
- **Syscall:** interface para syscalls do PS4.
- **GoldHEN.h:** cabeçalho principal com definições e protótipos.

O GoldHEN aplica patches que:
- Bypassam verificação de assinatura/PKG (permite instalar fpkg via Package Installer).
- Bypassam checagens de licença/NPDRM (permite executar sem RIF/licença oficial — "fake license" para homebrew).
- Habilitam ambiente de debug/homebrew, FTP, payloads etc.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 com GoldHEN instalado (FW 14.00 no workspace) |
| Toolchain | OpenOrbis PS4 Toolchain (clang, lld) para compilar plugins |
| Cabeçalho | `GoldHEN.h` e módulos Detour/Patcher/Syscall |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW com GoldHEN (workspace: FW 14.00) |
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | Plugins requerem versão específica do GoldHEN para algumas funções |
| Incompatibilidades | Plugins desenvolvidos para um FW podem não funcionar em outro |

## 6. Referências

- `references/GoldHEN_Plugins_SDK-main/` — SDK PRX (Detour, Patcher, Syscall, GoldHEN.h)
- `references/GoldHEN_Plugins_Repository-main/` — 15 plugins reais (afr, button_swap, game_patch, fliprate_remover, gamepad_helper, no_share_watermark, plugin_loader, frame_logger, force_1080p_display, force_30_fps, aio_fix_505, etc.)
- `DOSSIER_PS4_HOMEBREW.md` seção 7 — OpenOrbis: ferramentas, estrutura e fluxo de build
- `DOSSIER_PS4_HOMEBREW.md` seção 13 — Como o GoldHEN permite rodar homebrew

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** O SDK está clonado em `references/GoldHEN_Plugins_SDK-main/`; o repositório com 15 plugins reais está em `references/GoldHEN_Plugins_Repository-main/`; o funcionamento do GoldHEN (bypass de assinatura, licença, debug) está documentado no DOSSIER_PS4_HOMEBREW.md seção 13.

## 8. Observações

- O repositório de plugins contém 15 plugins reais que servem como referência de uso do SDK.
- "Fake license" no contexto GoldHEN não é criar um RIF Sony real, mas instalar fpkg assinado pela convenção da cena com patches de licença/assinatura ativos.

## 9. Pendências

- [ ] Listar as funções expostas por cada módulo do SDK (Detour, Patcher, Syscall)
- [ ] Documentar exemplo de plugin usando o SDK a partir do repositório de 15 plugins
