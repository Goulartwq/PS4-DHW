# GoldHEN — Tabela de Compatibilidade por Firmware

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHien — Tabela de Compatibilidade Firmware × Versão |
| Tipo | referência / tabela |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-03-goldhen-specialist.md` (seção 7) |
| Fonte / autor | GoldHEN (siSTRo) — repositório `GoldHEN/GoldHEN` |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Tabela de compatibilidade que mapeia cada versão do GoldHEN para os firmwares do PlayStation 4 que suporta. O console alvo do workspace é o PS4 Slim com firmware 14.00, que requer o GoldHEN v2.4b18.13 ou superior.

---

## 3. Funcionamento documentado

Cada release do GoldHEN adiciona suporte a firmwares específicos. O payload deve corresponder ao firmware do console; usar uma versão incompatível pode resultar em falha de carregamento ou comportamento inesperado.

---

## 4. Requisitos

- Versão do GoldHEN compatível com o firmware do console.
- Exploit de entrada compatível com o firmware.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 5.05 até 14.04 (varia por release) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN v2.4b18.13 + Afterglow) |
| Limitações conhecidas | Não é persistente; cada firmware requer release específica |
| Incompatibilidades | Firmwares acima de 14.04 não têm release confirmada |

**Tabela GoldHEN × Firmware:**

| GoldHEN | Firmware suportado | Fonte |
|---------|-------------------|-------|
| v1.0 → v2.3 | 5.05–11.00 | GitHub Releases |
| v2.4b18 | 5.05–11.00 | GitHub (pré-release) |
| v2.4b18.4 | 12.00, 12.02 | Ko-fi |
| v2.4b18.13 | 14.00 | Ko-fi / onejailbreak |
| v2.4b18.14 | 14.02 | Ko-fi |
| v2.4b19 | 14.04, 6.00–6.70 | Ko-fi / onejailbreak |
| v2.4b19.2 | 14.05 (hotfix) | fontes secundárias |

---

## 6. Referências

- `research-lab/reports/agente-03-goldhen-specialist.md` — seção 7 (tabela de compatibilidade)
- `https://github.com/GoldHEN/GoldHEN/releases` — releases e firmware por release
- `https://gamebrew.org/wiki/GoldHEN_PS4` — changelog completo com firmware suportado
- `https://onejailbreak.com/blog/goldhen-2-4b18-13-adds-ps4-14-00-support` — v2.4b18.13 (14.00)
- `https://onejailbreak.com/blog/goldhen-v2-4b19-adds-ps4-14-04-jailbreak-support` — v2.4b19 (14.04)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** A tabela para v1.0–v2.3 é confirmada diretamente nas Releases do GitHub. As versões v2.4b* são confirmadas via Ko-fi do autor e onejailbreak (fontes secundárias confiáveis).

---

## 8. Observações

- O console alvo do workspace (FW 14.00) requer v2.4b18.13 ou superior.
- Há uma diferença entre o Agente 1 (que menciona v2.4b18 no GitHub) e o Agente 3 (que distingue estáveis vs betas). Não é contradição real: contextos diferentes.

---

## 9. Pendências

- [ ] Confirmar suporte a FW 14.04/14.05 via fonte primária (release oficial do GoldHEN)
- [ ] Verificar se v2.4b18 está nas Releases do GitHub ou apenas como tag

---