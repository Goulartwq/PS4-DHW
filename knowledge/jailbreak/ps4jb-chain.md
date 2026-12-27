# PS4JB — Full Chain Exploit (sleirsgoevy)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | ps4jb |
| Tipo | exploit / full chain |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-01-jailbreak-research.md` (descoberta 02: `discoveries/02-ps4jb-sleirsgoevy.md`) |
| Fonte / autor | sleirsgoevy (repositório `sleirsgoevy/ps4jb`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

O **ps4jb** é um *full chain exploit* para PlayStation 4 desenvolvido por sleirsgoevy. Combina um exploit de WebKit (*bad_hoist*) com um exploit de kernel (TheFlow) e carrega o framework Mira HEN. Suporta firmwares 6.72 e 7.02. Não é persistente: deve ser executado a cada reinício.

---

## 3. Funcionamento documentado

- **Userland:** exploit de WebKit (*bad_hoist*) para execução inicial no contexto do navegador.
- **Kernel:** exploit de kernel por TheFlow para alcançar privilégios de kernel.
- **Payload:** Mira HEN (Homebrew Enabler) carregado após o exploit de kernel, habilitando homebrew, debug, FTP, BinLoader, etc.
- Cadeia completa: WebKit → kernel → Mira HEN → GoldHEN (opcional, como payload posterior).

---

## 4. Requisitos

- Firmware PS4: 6.72 ou 7.02.
- Navegador do PS4 (vetor de entrega WebKit).
- Acesso à rede para carregar o payload do exploit host.
- Desbloqueio: não requer desbloqueio prévio; o exploit próprio abre caminho.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 6.72, 7.02 |
| Console testado | Não testado no workspace (apenas documentação) |
| Limitações conhecidas | Não suporta FW 14.00 (console alvo do workspace); não é persistente |
| Incompatibilidades | Firmware 14.00 não suportado por este exploit |

---

## 6. Referências

- `research-lab/reports/agente-01-jailbreak-research.md` — seção de descobertas, item 02 (ps4jb sleirsgoevy)
- `research-lab/discoveries/02-ps4jb-sleirsgoevy.md` — detalhes do full chain, firmware, confiança
- `https://github.com/sleirsgoevy/ps4jb` — repositório oficial do ps4jb

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** O full chain exploit ps4jb, seus firmwares suportados (6.72, 7.02) e sua arquitetura (WebKit bad_hoist + kernel TheFlow + Mira HEN) são confirmados pelo repositório oficial do autor no GitHub.

---

## 8. Observações

- Não é aplicável ao console alvo do workspace (FW 14.00), mas é relevante para compreensão da evolução dos exploits PS4.
- O ps4jb é um dos exploits base que influenciam o design de cadeias posteriores (ex.: Afterglow para firmwares mais novos).

---

## 9. Pendências

- [ ] Verificar se ps4jb funciona em FW 6.72/7.02 no hardware real (não aplicável ao alvo FW 14.00)
- [ ] Documentar diferenças entre ps4jb e Afterglow para firmwares sobrepostos (se houver)

---