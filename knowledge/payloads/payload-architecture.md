# Arquitetura de Payloads PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Arquitetura de Payloads PS4 |
| Tipo | referência / arquitetura |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-02-payload-research.md` (seções 3–4) |
| Fonte / autor | Agente 2 — Payload Research (síntese de GoldHEN, Mira, ps4debug, elfldr, etc.) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

A **arquitetura de payloads PS4** é composta por três componentes sequenciais: (1) installer/bootstrap, (2) kernel module/elf, e (3) userland daemon (debugger.bin). Este modelo é comum a payloads como ps4debug, Mira, GoldHEN e outros. O documento detalha constantes de memória, regras de linkage, formatos suportados e sistemas de carregamento.

---

## 3. Funcionamento documentado

**Arquitetura de 3 componentes:**

| Componente | Função |
|------------|--------|
| Installer | Bootstrap inicial, prepara o ambiente para o payload |
| Kernel module/elf | Executa no kernel, aplica patches, habilita debug/syscalls |
| Userland daemon | Executa em userland, fornece interface (ex.: debugger.bin para ps4debug) |

**Constantes de memória:**
- `PAYLOAD_BASE` = 0x926200000
- `PAYLOAD_SIZE` = 0x400000

**Portas de rede:**
- 744, 755, 1010 (ps4debug)
- 9090 (GoldHEN BinLoader)
- 9020, 9021 (elfldr, remote_lua_loader)
- 9026 (WebKit + lua loader)
- 2121 (GoldHEN FTP)
- 3232 (GoldHEN Klog)
- 12800 (Remote Package Installer)

**Regras de linkage:**
- Proibido linkar `libkernel.so` (app-world).
- Daemon-world permitido: `libkernel_web.sprx`, `libSceLibcInternal.sprx`, `libSceNet.sprx`, `libSceSystemService.sprx`.

**Formatos suportados:**
- ELF
- Binário cru / shellcode
- Payload embutido (.incbin)
- Payload em PKG

**Sistemas de carregamento:**
- WebKit + lua loader (porta 9026)
- GoldHEN BinLoader (porta 9090)
- PPPwn
- Injeção direta em processo

---

## 4. Requisitos

- Exploit de entrada já executado (WebKit, Afterglow, PPPwn, etc.).
- Payload compatível com o firmware do console.
- Para ps4debug: portas 744/755/1010 disponíveis.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Varia por payload (5.05 até 14.02) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN) |
| Limitações conhecidas | Não é persistente; regras de linkage restritas |
| Incompatibilidades | Payloads para um firmware podem não funcionar em outro |

---

## 6. Referências

- `research-lab/reports/agente-02-payload-research.md` — seções 3–4 (arquitetura, constantes, linkage)
- `https://github.com/GoldHEN/GoldHEN` — GoldHEN payload
- `https://github.com/kiwidoggie/mira-project` — Mira Project
- `https://github.com/GoldHEN/ps4debug` — ps4debug debugger
- `https://github.com/Pharaoh2k/ps4debug-NG` — ps4debug-NG
- `https://github.com/ps4-payload-dev/elfldr` — ELF loader
- `https://github.com/ps4-payload-dev/sdk` — SDK de payloads
- `https://github.com/shahrilnet/remote_lua_loader` — lua loader / bin_loader

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** A arquitetura de 3 componentes, constantes de memória e regras de linkage são confirmadas pelo Agente 2 com base em múltiplos repositórios de payloads (GoldHEN, Mira, ps4debug, elfldr, ps4-payload-sdk).

---

## 8. Observações

- O documento existente `PS4-DHW/knowledge/payloads/anycontroller.md` cobre AnyController.elf especificamente. Este documento é uma visão geral da arquitetura de payloads.
- Não há contradição entre os documentos.
- A divergência entre FW 14.00 do workspace e release notes públicas (até 11.00) é marcada como HIPÓTESE/NÃO VERIFICADO.

---

## 9. Pendências

- [ ] Documentar fluxo completo de carregamento para cada payload específico
- [ ] Verificar execução de payloads em FW 14.00 (via GoldHEN v2.4b18.13)

---