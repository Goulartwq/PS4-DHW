# Tabela de Compatibilidade — Firmware × Método de Jailbreak

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Tabela de Compatibilidade Firmware × Método de Jailbreak PS4 |
| Tipo | referência / tabela |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-01-jailbreak-research.md` (seção 5, descoberta 08: `discoveries/08-compat-table.md`) |
| Fonte / autor | Agente 1 — Jailbreak Research (síntese de GoldHEN, Afterglow, ps4jb, pOOBs4, etc.) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Tabela consolidada que mapeia cada versão de firmware do PlayStation 4 para o(s) método(s) de jailbreak público conhecido(s), com a respectiva fronteira pública mais recente. O console alvo do workspace é o PS4 Slim com firmware 14.00 e desbloqueio GoldHEN.

---

## 3. Funcionamento documentado

Cada linha da tabela associa um intervalo de firmware ao exploit/método disponível, ao payload HEN compatível e ao nível de confiança. A tabela cobre desde o primeiro exploit público (CTurt, FW 1.76) até o mais recente confirmado (Afterglow + GoldHEN, FW 14.02).

---

## 4. Requisitos

- Conhecimento da versão de firmware exata do console.
- Vetor de entrega compatível com o firmware (WebKit, USB, BD-JB, etc.).
- Payload HEN compatível (GoldHEN, Mira, etc.).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 1.76 até 14.02 (tabela completa abaixo) |
| Console testado | PS4 Slim, FW 14.00 (via Afterglow + GoldHEN v2.4b18.13) |
| Limitações conhecidas | 13.02+ sem exploit público além do Afterglow; 14.04+ sem jailbreak público verificado |
| Incompatibilidades | Firmwares acima de 14.02 não têm jailbreak público confirmado (exceto fontes secundárias não verificadas para 14.04/14.05) |

**Tabela consolidada (resumo):**

| Firmware | Método / Exploit | Payload HEN | Confiança |
|----------|-----------------|-------------|-----------|
| 1.76 | CTurt (dlclose overflow) | — | CONFIRMADO |
| 4.05–4.55 | SpecterDev / qwertyoruiop | — | CONFIRMADO |
| 5.05 | relapse + vue-after-free | Mira / GoldHEN | CONFIRMADO |
| 5.05–13.04 | relapse + vue-after-free | Mira / GoldHEN | CONFIRMADO |
| 6.72 | ps4jb (sleirsgoevy) | Mira | CONFIRMADO |
| 6.72–7.02 | ps4jb (sleirsgoevy) | Mira | CONFIRMADO |
| 7.02 | ps4jb / PS4JB (DarkModderVC) | Mira | CONFIRMADO |
| 7.55 | PS4JB (DarkModderVC) | — | PARCIAL |
| 9.00 | pOOBs4 / PS4JB (DarkModderVC) | — | CONFIRMADO |
| 10.x–11.x | ps4boot / PPPwn | — | PARCIAL |
| 12.00–14.02 | Afterglow (/dev/apm UaF) | GoldHEN | CONFIRMADO |
| 14.00 | Afterglow + GoldHEN v2.4b18.13 | GoldHEN | CONFIRMADO |
| 14.02 | Afterglow + GoldHien v2.4b18.14 | GoldHEN | CONFIRMADO |
| 14.04 | GoldHEN v2.4b19 (fontes secundárias) | GoldHEN | NÃO VERIFICADO |
| 14.05 | Fontes secundárias (YouTube/Reddit) | — | NÃO VERIFICADO |

---

## 6. Referências

- `research-lab/reports/agente-01-jailbreak-research.md` — seção 5 e descoberta 08
- `research-lab/discoveries/08-compat-table.md` — tabela detalhada por firmware
- `https://github.com/well0nez/afterglow-web` — Afterglow (12.00–14.02)
- `https://github.com/sleirsgoevy/ps4jb` — ps4jb (6.72, 7.02)
- `https://github.com/DarkModderVC/PS4JB` — PS4JB offline (6.72–9.00)
- `https://github.com/ChendoChap/pOOBs4` — pOOBs4 (9.00)
- `https://github.com/GoldHEN/GoldHEN` — GoldHEN HEN

---

## 7. Confiabilidade

**Estado:** ALTA → MÉDIA (varia por linha)

**Justificativa:** Linhas para firmwares 1.76–14.02 são CONFIRMADAS via fontes primárias (repositórios GitHub dos autores). Linhas para 14.04/14.05 são NÃO VERIFICADO (apenas fontes secundárias: YouTube, Reddit, sem confirmação em repositório oficial do GoldHEN).

---

## 8. Observações

- O Agente 1 resolveu uma aparente contradição entre GBAtemp (frontier 13.52) e fontes primárias (Afterglow 14.02), adotando 14.02 como fronteira pública confirmada.
- O console alvo do workspace (FW 14.00) é coberto por Afterglow + GoldHEN v2.4b18.13.

---

## 9. Pendências

- [ ] Verificar suporte a FW 14.04/14.05 via fonte primária (release do GoldHEN ou Afterglow)
- [ ] Atualizar tabela quando novos exploits públicos forem lançados

---