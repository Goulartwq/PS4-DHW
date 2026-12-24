# GoldHEN — Desbloqueio e Integração PS4

Documento de referência sobre o GoldHEN: arquitetura, funcionalidades, e integração com homebrews PS4 no firmware 14.00.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHEN — Desbloqueio PS4 FW 14.00 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/tools/goldhen.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/01-workspace-inventory.md`, `AGENTS.md`, `references/GoldHEN_Plugins_SDK-main/`, `references/GoldHEN_Plugins_Repository-main/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta o GoldHEN: desbloqueio (jailbreak) do PlayStation 4 Slim firmware 14.00, sua arquitetura, funcionalidades, SDK de plugins, e como homebrews se integram com ele.

---

## 3. Funcionamento documentado

### 3.1 GoldHEN no workspace

Conforme `docs/reverse-engineering/01-workspace-inventory.md` e `AGENTS.md`:

- Console alvo: PS4 Slim, firmware 14.00, desbloqueio GoldHEN
- GoldHEN Plugins SDK: `references/GoldHEN_Plugins_SDK-main/` — SDK PRX para desenvolvimento
- GoldHEN Plugins Repository: `references/GoldHEN_Plugins_Repository-main/` — 15 plugins reais

### 3.2 SDK de plugins GoldHEN

Conforme `PS4-DHW/knowledge/libs/goldhen-sdk.md`:

- SDK PRX para desenvolvimento de plugins
- Inclui: Detour, Patcher, Syscall, GoldHEN.h
- Estado de confiabilidade: CONFIRMADO

### 3.3 Funcionalidades do GoldHEN

| Funcionalidade | Descrição | Fonte |
|----------------|-----------|-------|
| Desbloqueio FW 14.00 | Jailbreak do console | `AGENTS.md`, `01-workspace-inventory.md` |
| SDK de plugins | Desenvolvimento de plugins PRX | `references/GoldHEN_Plugins_SDK-main/` |
| 15 plugins reais | Exemplos de plugins | `references/GoldHEN_Plugins_Repository-main/` |
| Syscall hooks | Interceptação de syscalls | SDK GoldHEN (Detour, Syscall) |
| Patcher | Aplicação de patches | SDK GoldHEN (Patcher) |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN instalado e ativo
- Para desenvolvimento de plugins: GoldHEN Plugins SDK

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Nenhuma documentação oficial do GoldHEN no acervo (apenas SDK e plugins de referência) |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (GoldHEN SDK, plugins repository)
- `AGENTS.md` — contexto do workspace (FW 14.00, GoldHEN)
- `PS4-DHW/knowledge/libs/goldhen-sdk.md` — GoldHEN Plugins SDK
- `references/GoldHEN_Plugins_SDK-main/` — SDK PRX (Detour, Patcher, Syscall, GoldHEN.h)
- `references/GoldHEN_Plugins_Repository-main/` — 15 plugins reais
- `PS4-DHW/indexes/by-firmware.md` — conteúdo por firmware (FW 14.00)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** GoldHEN como desbloqueio FW 14.00 confirmado em `AGENTS.md` e `01-workspace-inventory.md`. SDK e plugins repository confirmados no mesmo inventário. Estado de confiabilidade do SDK: CONFIRMADO (conforme `master-index.md`).

---

## 8. Observações

- Nenhuma documentação oficial do GoldHEN (além do SDK e plugins) está no acervo.
- O GoldHEN Plugins SDK inclui Detour, Patcher, Syscall e GoldHEN.h.
- 15 plugins reais estão disponíveis em `references/GoldHEN_Plugins_Repository-main/` como exemplos.

---

## 9. Pendências

- [ ] Documentar arquitetura detalhada do GoldHEN (payload, módulos, hooks)
- [ ] Documentar como criar um plugin GoldHEN (passo a passo)
- [ ] Listar os 15 plugins do repository com descrições
- [ ] Documentar integração de homebrews com GoldHEN (syscalls, hooks)

---