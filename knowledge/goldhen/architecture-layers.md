# GoldHEN — Camadas de Arquitetura

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHien — Camadas de Arquitetura |
| Tipo | referência / arquitetura |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-03-goldhen-specialist.md` (seção 8) |
| Fonte / autor | Agente 3 — GoldHEN Specialist (síntese de fontes oficiais) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O GoldHien distingue três camadas de recursos no ecossistema PS4: (1) recursos nativos do PS4, (2) recursos do GoldHEN, e (3) recursos de aplicações externas. Esta separação ajuda a entender o que é fornecido pelo sistema operacional Orbis, o que é adicionado pelo payload HEN, e o que vem de aplicações e plugins de terceiros.

---

## 3. Funcionamento documentado

**Camada 1 — Recursos nativos do PS4 (Orbis OS):**
- Syscalls do kernel Orbis (ex.: `sceKernelSendNotificationRequest`, `sceKernelOpen`, `sceKernelStat`).
- Bibliotecas do sistema (ex.: `libSceSysmodule`, `libSceLibcInternal`, `libSceNet`, `libSceSystemService`).
- APIs de vídeo, screenshot, gravação, Remote Play.
- Partições e mountpoints do sistema de arquivos.

**Camada 2 — Recursos do GoldHEN (payload HEN):**
- Patches de kernel/userspace (bypass de assinatura, NPDRM, debug).
- Servidor FTP (porta 2121).
- BinLoader (porta 9090).
- Klog (porta 3232).
- Remote Package Installer (porta 12800).
- Gerenciador de plugins (`/data/GoldHEN/plugins/`, `plugins.ini`).
- Comandos SDK (`sys_sdk_cmd`: VERSION, KLOG, JAILBREAK, etc.).
- Configuração (`config.ini`, `payloads.ini`).

**Camada 3 — Recursos de aplicações externas:**
- Plugins PRX (AFR, Button Swap, Force 1080p, etc.).
- Homebrews instalados via PKG/fPKG.
- Debuggers (ps4debug, ps4debug-NG).
- Ferramentas de transferência de arquivo (FTP clients, pkg-sender, etc.).
- Payloads de jailbreak (Afterglow, PPPwn, ps4jb).

---

## 4. Requisitos

- GoldHEN carregado na memória (camada 2 ativa).
- Para camada 3: aplicações compatíveis com o firmware e com o GoldHEN.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 5.05 até 14.04 (varia por release do GoldHEN) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN v2.4b18.13) |
| Limitações conhecidas | Aplicações externas devem ser compiladas para o firmware alvo |
| Incompatibilidades | Recursos da camada 2 requerem GoldHEN ativo; camada 3 depende do desenvolvedor de cada aplicação |

---

## 6. Referências

- `research-lab/reports/agente-03-goldhen-specialist.md` — seção 8 (camadas de arquitetura)
- `https://github.com/GoldHEN/GoldHEN` — repositório principal
- `https://github.com/GoldHEN/GoldHEN_Plugins_SDK` — SDK de plugins (camada 3)
- `https://github.com/GoldHEN/GoldHEN_Plugins_Repository` — plugins oficiais (camada 3)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** A distinção de três camadas é uma síntese do Agente 3 baseada em fontes oficiais do GoldHEN (README, SDK, repositório de plugins). A classificação de cada recurso em sua camada é consistente com a documentação oficial.

---

## 8. Observações

- Esta diferenciação é importante para desenvolvedores: saber o que vem do GoldHEN vs. o que é nativo do PS4 vs. o que é de terceiros evita dependências desnecessárias.
- O Agente 3 documentou essa separação explicitamente em seu relatório.

---

## 9. Pendências

- [ ] Documentar quais syscalls Orbis são mais usados por homebrews FW 14.00
- [ ] Criar diagrama visual das três camadas

---