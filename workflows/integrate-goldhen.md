# Workflow: Integrar com GoldHEN

Workflow passo a passo para integrar um homebrew PS4 com o GoldHEN: uso do SDK de plugins, syscalls, hooks, e detour/patcher.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Workflow: Integrar com GoldHEN |
| Tipo | workflow operacional |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/workflows/integrate-goldhen.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/tools/goldhen.md`, `PS4-DHW/tools/sdk.md`, `references/GoldHEN_Plugins_SDK-main/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Workflow passo a passo para integrar um homebrew PS4 com o GoldHEN: uso do GoldHEN Plugins SDK (Detour, Patcher, Syscall, GoldHEN.h), desenvolvimento de plugins PRX, e integração com syscalls do Orbis OS.

---

## 3. Funcionamento documentado

### Passos do workflow

### Passo 1: Configurar o SDK GoldHEN

| Ação | Detalhe | Referência |
|------|---------|------------|
| Localizar o SDK | `references/GoldHEN_Plugins_SDK-main/` | `tools/goldhen.md` |
| Revisar headers | GoldHEN.h, Detour, Patcher, Syscall | `tools/sdk.md` |
| Confirmar firmware | FW 14.00 (console alvo) | `research/compatibility.md` |

### Passo 2: Desenvolver o plugin PRX

| Ação | Detalhe | Referência |
|------|---------|------------|
| Escrever código do plugin | C/C++ com GoldHEN SDK | `tools/goldhen.md` |
| Compilar com OpenOrbis | clang/lld para PRX | `compilation/toolchains.md` |
| Gerar .sprx de saída | Módulo carregável | `knowledge/formats/sprx.md` |

### Passo 3: Integrar syscalls e hooks

| Ação | Detalhe | Referência |
|------|---------|------------|
| Usar Detour | Interceptar syscalls | `tools/goldhen.md` |
| Usar Patcher | Aplicar patches em tempo real | `tools/goldhen.md` |
| Usar Syscall | Chamar syscalls do Orbis OS | `tools/goldhen.md` |

### Passo 4: Testar com GoldHEN ativo

| Ação | Detalhe | Referência |
|------|---------|------------|
| Carregar plugin via GoldHEN | Console com GoldHEN ativo | `tools/goldhen.md` |
| Verificar funcionamento | Observar comportamento do plugin | `workflows/debug-application.md` |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00, GoldHEN ativo
- GoldHEN Plugins SDK: `references/GoldHEN_Plugins_SDK-main/`
- Toolchain OpenOrbis para compilação de PRX

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Nenhuma documentação oficial do GoldHEN além do SDK; 15 plugins reais como referência |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `PS4-DHW/tools/goldhen.md` — GoldHEN: arquitetura, funcionalidades, integração
- `PS4-DHW/tools/sdk.md` — GoldHEN Plugins SDK, libftps4, ps4libdoc
- `PS4-DHW/libs/goldhen-sdk.md` — GoldHEN Plugins SDK (Detour, Patcher, Syscall, GoldHEN.h)
- `references/GoldHEN_Plugins_SDK-main/` — SDK PRX
- `references/GoldHEN_Plugins_Repository-main/` — 15 plugins reais
- `PS4-DHW/compilation/` — toolchains, build de PRX
- `PS4-DHW/knowledge/formats/sprx.md` — formato SPRX/PRX

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** GoldHEN como desbloqueio FW 14.00 confirmado em `AGENTS.md` e `docs/reverse-engineering/01-workspace-inventory.md`. SDK e plugins repository confirmados no mesmo inventário. Estados de confiabilidade do SDK: CONFIRMADO (conforme `master-index.md`).

---

## 8. Observações

- Nenhuma documentação oficial do GoldHEN (além do SDK e plugins) está no acervo.
- 15 plugins reais estão disponíveis em `references/GoldHEN_Plugins_Repository-main/` como exemplos.
- Detour, Patcher, Syscall e GoldHEN.h são os componentes principais do SDK.

---

## 9. Pendências

- [ ] Documentar exemplo de plugin GoldHEN completo
- [ ] Listar os 15 plugins do repository com descrições

---

*Validado end-to-end: todos os caminhos referenciados existem no workspace (verificado em 2026-12-24).*