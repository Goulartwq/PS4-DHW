# Ferramentas e Exploit Hosts para Jailbreak PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Ferramentas e Exploit Hosts para Jailbreak PS4 |
| Tipo | referência / catálogo |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-01-jailbreak-research.md` (descoberta 07: `discoveries/07-tools-and-hosts.md`) |
| Fonte / autor | Agente 1 — Jailbreak Research (síntese de WebKitty, pOOBs4, ps4debug, etc.) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Catálogo de ferramentas e hosts de exploit utilizados para entregar payloads de jailbreak ao PlayStation 4. Inclui exploit hosts (WebKitty, pOOBs4), ferramentas de debug (ps4debug), e as portas de rede utilizadas pelos servidores embutidos no GoldHEN e ferramentas relacionadas.

---

## 3. Funcionamento documentado

**Exploit hosts:**
- **WebKitty:** exploit host feature-rich para PS4, serve payloads via navegador.
- **pOOBs4:** exploit host e kernel exploit para FW 9.00, entrega via USB exFAT ou navegador.

**Ferramentas de debug e payload:**
- **ps4debug:** debugger para PS4, pode ser usado para injetar payloads e inspecir processos.
- **GoldHEN BinLoader:** carrega payloads via porta 9090.

**Portas de rede:**
- FTP: 2121 (GoldHEN)
- BinLoader: 9090 (GoldHEN)
- Klog: 3232 (GoldHEN)
- pOOBs4 launcher: 9020
- Mira loader: 127.0.0.1:9021

---

## 4. Requisitos

- Console com firmware compatível com o exploit host.
- Acesso à rede local (para hosts baseados em navegador) ou USB (para pOOBs4).
- Payload compatível (GoldHEN.bin, payload.bin, etc.).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 4.50–14.02 (varia por ferramenta) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN + Afterglow) |
| Limitações conhecidas | Cada host/exploit é específico a um intervalo de firmware |
| Incompatibilidades | WebKitty e pOOBs4 não suportam FW 14.00 diretamente (requerem Afterglow como estágio de kernel) |

---

## 6. Referências

- `research-lab/reports/agente-01-jailbreak-research.md` — descoberta 07
- `research-lab/discoveries/07-tools-and-hosts.md` — detalhes de cada ferramenta, portas, confiança
- `https://github.com/ArabPixel/WebKitty` — exploit host WebKitty
- `https://github.com/ChendoChap/pOOBs4` — pOOBs4 (FW 9.00)
- `https://github.com/GoldHEN/ps4debug` — ps4debug (integração com GoldHEN)
- `https://github.com/GoldHEN/GoldHEN` — portas FTP 2121, BinLoader 9090, Klog 3232

---

## 7. Confiabilidade

**Estado:** MÉDIA-ALTA

**Justificativa:** Ferramentas e portas são confirmadas por repositórios oficiais e documentação do GoldHEN. Algumas versões específicas e compatibilidade de firmware têm fontes secundárias, justificando PARCIAL em algumas entradas.

---

## 8. Observações

- O console alvo do workspace (FW 14.00) usa Afterglow como estágio de kernel, seguido por GoldHEN, que expõe as portas FTP 2121, BinLoader 9090 e Klog 3232.
- pOOBs4 é específico para FW 9.00 e não se aplica ao alvo FW 14.00.

---

## 9. Pendências

- [ ] Verificar quais exploit hosts funcionam com Afterglow em FW 14.00
- [ ] Documentar procedimento de uso do BinLoader (porta 9090) para carregar payloads personalizados

---