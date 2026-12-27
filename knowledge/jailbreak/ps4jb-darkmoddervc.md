# PS4JB — Offline Full Chain (DarkModderVC)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4JB (DarkModderVC) |
| Tipo | exploit / full chain offline |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-01-jailbreak-research.md` (descoberta 03: `discoveries/03-ps4jb-darkmoddervc.md`) |
| Fonte / autor | DarkModderVC (repositório `DarkModderVC/PS4JB`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O **PS4JB (DarkModderVC)** é um *full chain exploit offline* para PlayStation 4. Diferente de exploits que exigem conexão contínua à rede ou um exploit host externo, esta variante pode ser executada de forma mais autônoma. Suporta firmwares 6.72, 7.02, 7.55 e 9.00. Não é persistente.

---

## 3. Funcionamento documentado

- Cadeia completa de exploit (userland + kernel) empacotada para execução offline.
- Suporta múltiplos firmwares: 6.72, 7.02, 7.55, 9.00.
- Pode ser usado como alternativa ao ps4jb original (sleirsgoevy) para firmwares onde este não é aplicável.

---

## 4. Requisitos

- Firmware PS4: 6.72, 7.02, 7.55 ou 9.00.
- Vetor de entrega compatível com o firmware alvo.
- Não requer conexão permanente à rede (caráter offline).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 6.72, 7.02, 7.55, 9.00 |
| Console testado | Não testado no workspace |
| Limitações conhecidas | Não suporta FW 14.00 (console alvo); não é persistente |
| Incompatibilidades | Firmware 14.00 não suportado |

---

## 6. Referências

- `research-lab/reports/agente-01-jailbreak-research.md` — seção de descobertas, item 03 (PS4JB DarkModderVC)
- `research-lab/discoveries/03-ps4jb-darkmoddervc.md` — detalhes do exploit offline, firmware, confiança
- `https://github.com/DarkModderVC/PS4JB` — repositório oficial

---

## 7. Confiabilidade

**Estado:** MÉDIA-ALTA (PARCIAL)

**Justificativa:** O repositório oficial existe e documenta os firmwares suportados, mas não há verificação direta de execução no workspace (sem hardware de teste para esses firmwares). Estado atribuído como PARCIAL conforme critério de confiabilidade da PS4-DHW.

---

## 8. Observações

- Não é aplicável ao console alvo do workspace (FW 14.00).
- Oferece suporte a FW 9.00, que também é coberto pelo pOOBs4 (outro exploit documentado pelo Agente 1).

---

## 9. Pendências

- [ ] Verificar execução em hardware real (FW 6.72/7.02/7.55/9.00, não aplicável ao alvo FW 14.00)
- [ ] Comparar com pOOBs4 para FW 9.00 (ambos suportam este firmware)

---