# Sistemas de Carregamento de Payloads PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Sistemas de Carregamento de Payloads PS4 |
| Tipo | referência / carregamento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-02-payload-research.md` (seção 5) |
| Fonte / autor | Agente 2 — Payload Research (síntese de WebKit, GoldHEN BinLoader, PPPwn, etc.) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Os **sistemas de carregamento de payloads** são os métodos usados para entregar e executar um payload no PlayStation 4. Incluem WebKit + lua loader, GoldHEN BinLoader, PPPwn, e injeção direta em processo. Cada sistema tem suas próprias portas de rede, requisitos de firmware e limitações.

---

## 3. Funcionamento documentado

**Sistemas de carregamento:**

| Sistema | Porta | Descrição | Confiança |
|---------|-------|-----------|-----------|
| WebKit + lua loader | 9026 | Carregamento via navegador + script Lua, parse de PT_LOAD, mmap RWX | ALTA |
| GoldHEN BinLoader | 9090 | Carrega payloads ELF/bin via rede após GoldHEN ativo | ALTA |
| PPPwn | — | PPPoE kernel RCE, carrega payload em boot (<=11.00) | ALTA |
| Injeção direta em processo | — | Injeta payload em processo em execução | PARCIAL |
| USB (payload.bin / goldhen.bin) | — | Carrega payload de dispositivo USB | PARCIAL |
| PKG local (`/data/pkg/`) | — | Instala payload via PKG no console | PARCIAL |

**Fluxo de carregamento típico (GoldHEN):**
1. Exploit de entrada executa (WebKit, Afterglow, PPPwn).
2. GoldHEN é carregado na memória.
3. GoldHEN aplica patches (bypass de assinatura, debug, etc.).
4. Servidores de rede ficam ativos: FTP 2121, BinLoader 9090, Klog 3232.
5. Payloads adicionais podem ser carregados via BinLoader (9090) ou FTP (2121).

**remote_lua_loader / bin_loader.lua:**
- Carregador de payloads ELF/bin.
- Portas 9020/9021.
- Parse de PT_LOAD, mmap RWX.
- Arquitetura documentada em deepwiki (n0llptr/remote_lua_loader).

---

## 4. Requisitos

- Exploit de entrada já executado.
- Porta de rede disponível (para sistemas baseados em rede).
- Payload compatível com o firmware e com o método de carregamento.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Varia por sistema (WebKit: depende do exploit; PPPwn: <=11.00; BinLoader: depende do GoldHEN) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN + Afterglow) |
| Limitações conhecidas | Não é persistente; cada sistema é específico a um contexto |
| Incompatibilidades | PPPwn não funciona em FW 14.00 (apenas <=11.00) |

---

## 6. Referências

- `research-lab/reports/agente-02-payload-research.md` — seção 5 (sistemas de carregamento)
- `https://github.com/GoldHEN/GoldHEN` — BinLoader porta 9090
- `https://github.com/shahrilnet/remote_lua_loader` — lua loader / bin_loader
- `https://deepwiki.com/n0llptr/remote_lua_loader/5.3-elf-and-binary-loaders` — arquitetura bin_loader.lua
- `https://github.com/canariaslink/PPPwn-on-boot` — PPPwn on-boot payloads
- `https://speedy-away.github.io/ps4/loaders/` — ELF-loader BIN (WebKitty)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** Os sistemas de carregamento e suas portas são confirmados por repositórios oficiais (GoldHEN, remote_lua_loader, PPPwn-on-boot) e documentados pelo Agente 2.

---

## 8. Observações

- O console alvo do workspace (FW 14.00) usa Afterglow como exploit de entrada, seguido por GoldHEN, que expõe BinLoader na porta 9090.
- O WebKit + lua loader usa porta 9026 para carregamento de ELF via navegador.

---

## 9. Pendências

- [ ] Documentar procedimento de uso do BinLoader (porta 9090) para carregar payloads personalizados
- [ ] Verificar carregamento de ELF via WebKit + lua loader em FW 14.00

---