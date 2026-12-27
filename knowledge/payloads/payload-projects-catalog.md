# Catálogo de Projetos de Payload PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Catálogo de Projetos de Payload PS4 |
| Tipo | referência / catálogo |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-02-payload-research.md` (seção 2) |
| Fonte / autor | Agente 2 — Payload Research (catálogo de 11 projetos) |
| Licença | Varia por projeto |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Catálogo de 11 projetos de payload do ecossistema PlayStation 4, com versões, compatibilidade de firmware, portas de rede e nível de confiança. Inclui GoldHEN, Mira, ps4debug, elfldr, e outros.

---

## 3. Funcionamento documentado

**11 projetos de payload catalogados:**

| Projeto | Descrição | Firmware | Portas | Confiança |
|---------|-----------|----------|--------|-----------|
| GoldHEN | Homebrew Enabler (HEN) principal | 5.05–14.04 | 2121, 9090, 3232, 12800 | ALTA |
| Mira Project | Framework HEN/CFW | 5.05–11.00 | 9021 | ALTA |
| ps4debug | Debugger PS4 | 5.05–12.02 | 744, 755, 1010 | ALTA |
| ps4debug-NG | Reimplementação do ps4debug | 5.05–12.02 | 744 | ALTA |
| elfldr / elfldr-nxg | ELF loader (SPRX dinâmico) | — | 9020, 9021 | ALTA |
| ps4-payload-sdk | SDK de payloads, regras de linkage | — | — | ALTA |
| remote_lua_loader | Lua loader / bin_loader | — | 9020, 9021 | ALTA |
| orbisRPC | Daemon Discord Rich Presence | — | — | ALTA |
| PS4-HEN-Update-Blocker | Bloqueador de atualização de FW | — | — | MÉDIA |
| PPPwn-on-boot | Payloads PPPwn em boot | <=11.00 | — | ALTA |
| WebKitty ELF-loader | ELF-loader BIN via navegador | — | 9026 | MÉDIA |

---

## 4. Requisitos

- Exploit de entrada compatível com o firmware.
- Payload compilado para o firmware alvo.
- Método de carregamento (WebKit, BinLoader, PPPwn, USB, etc.).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 5.05–14.04 (varia por payload) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN) |
| Limitações conhecidas | Não é persistente; cada payload é específico a um intervalo de firmware |
| Incompatibilidades | ps4debug/ps4debug-NG suportam até FW 12.02 (não 14.00) |

---

## 6. Referências

- `research-lab/reports/agente-02-payload-research.md` — seção 2 (catálogo de 11 projetos)
- `https://github.com/GoldHEN/GoldHEN` — GoldHEN
- `https://github.com/kiwidoggie/mira-project` — Mira Project
- `https://github.com/GoldHEN/ps4debug` — ps4debug
- `https://github.com/Pharaoh2k/ps4debug-NG` — ps4debug-NG
- `https://github.com/ps4-payload-dev/elfldr` — elfldr
- `https://github.com/ps4-payload-dev/sdk` — SDK de payloads
- `https://github.com/shahrilnet/remote_lua_loader` — remote_lua_loader
- `https://github.com/SirHumza/orbisRPC` — orbisRPC
- `https://github.com/canariaslink/PPPwn-on-boot` — PPPwn-on-boot

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** Os 11 projetos e suas características (firmware, portas, função) são confirmados pelos repositórios oficiais no GitHub e documentados pelo Agente 2.

---

## 8. Observações

- ps4debug e ps4debug-NG suportam até FW 12.02, não FW 14.00 (console alvo do workspace).
- GoldHEN é o payload mais abrangente, suportando até FW 14.04 (v2.4b19).
- A divergência entre FW 14.00 do workspace e release notes públicas do GoldHEN (até 11.00 no GitHub) é resolvida: betas v2.4b* via Ko-fi suportam 14.00+.

---

## 9. Pendências

- [ ] Verificar se ps4debug-NG funciona em FW 14.00 (não suportado oficialmente)
- [ ] Documentar procedimento de carregamento de cada payload via GoldHEN BinLoader (9090)

---