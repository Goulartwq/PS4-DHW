# Erros de Compatibilidade PS4

Guia de erros de compatibilidade de firmware e versões para homebrews PS4: causas, sintomas e soluções baseadas em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Erros de Compatibilidade PS4 |
| Tipo | guia de troubleshooting |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/troubleshooting/compatibility-errors.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `PS4-DHW/research/compatibility.md`, `docs/reverse-engineering/`, `PS4-DHW/indexes/by-firmware.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta erros de compatibilidade de firmware e versões para homebrews PS4: diferenças entre FW 14.00 (console alvo) e FW 9.00 (ps4libdoc), incompatibilidades de GoldHEN, e limitações de syscalls entre versões.

---

## 3. Funcionamento documentado

### 3.1 Erros de compatibilidade conhecidos

| ID do erro | Descrição | Causa provável | Solução | Referência |
|------------|-----------|----------------|---------|------------|
| ERRO-FW-01 | Homebrew FW 14.00 não funciona em FW 9.00 | Syscalls/NIDs diferem entre firmwares | Compilar para o firmware alvo | `research/compatibility.md` |
| ERRO-FW-02 | ps4libdoc é para FW 9.00, não 14.00 | Símbolos/NIDs podem não corresponder | Usar como referência limitada | `knowledge/libs/ps4libdoc.md` |
| ERRO-FW-03 | GoldHEN específico do FW 14.00 | Desbloqueio não disponível em outros firmwares | Usar FW 14.00 com GoldHEN | `tools/goldhen.md` |

### 3.2 Problemas conhecidos de compatibilidade

| Problema | Descrição | Impacto | Solução |
|----------|-----------|---------|---------|
| Diferenças de syscalls FW 9.00 vs 14.00 | Syscalls e NIDs podem diferir | Homebrew pode não funcionar em outro firmware | Compilar para o firmware alvo específico |
| ps4libdoc limitado | Para FW 9.00, não FW 14.00 | Símbolos podem não corresponder | Usar apenas como referência |
| GoldHEN específico | Só FW 14.00 | Não pode executar homebrew em FW sem GoldHEN | Usar FW 14.00 com GoldHEN |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00, GoldHEN ativo
- Para referência de símbolos: ps4libdoc 9.00 (uso limitado)
- Documentação de syscalls do firmware alvo (não disponível oficialmente no acervo)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (principal); FW 9.00 (referência limitada via ps4libdoc) |
| Console testado | PS4 Slim |
| Limitações conhecidas | Sem documentação oficial de syscalls FW 14.00; ps4libdoc para FW 9.00 |
| Incompatibilidades | Homebrews FW 14.00 podem não funcionar em outros firmwares |

---

## 6. Referências

- `PS4-DHW/research/compatibility.md` — compatibilidade de firmware
- `PS4-DHW/indexes/by-firmware.md` — conteúdo organizado por firmware
- `PS4-DHW/knowledge/libs/ps4libdoc.md` — ps4libdoc 9.00 (FW 9.00)
- `PS4-DHW/knowledge/firmware/fw1400.md` — firmware 14.00
- `PS4-DHW/tools/goldhen.md` — GoldHEN (FW 14.00)
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário (FW 14.00)

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** FW 14.00 como console alvo confirmado em `AGENTS.md` e `docs/reverse-engineering/`. ps4libdoc para FW 9.00 confirmado em `PS4-DHW/knowledge/libs/ps4libdoc.md`. Conteúdo por firmware documentado em `PS4-DHW/indexes/by-firmware.md`.

---

## 8. Observações

- Nenhum homebrew do workspace é testado em firmware diferente de FW 14.00.
- ps4libdoc 9.00 fornece símbolos/NIDs mas para FW 9.00, limitando sua aplicabilidade a FW 14.00.
- GoldHEN é específico do FW 14.00.

---

## 9. Pendências

- [ ] Documentar diferenças de syscalls entre FW 9.00 e FW 14.00
- [ ] Criar guia de portabilidade de homebrews entre firmwares
- [ ] Verificar se ps4libdoc símbolos são compatíveis com FW 14.00 (hipótese)
- [ ] Adicionar mais cenários de incompatibilidade de firmware

---