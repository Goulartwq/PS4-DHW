# Catálogo de Releases do GoldHEN

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHEN — Catálogo de Releases |
| Tipo | referência / catálogo |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-03-goldhen-specialist.md` (seção 3, descobertas `agente-03-goldhen-releases.md`) |
| Fonte / autor | GoldHEN (siSTRo) — repositório `GoldHEN/GoldHEN` |
| Licença | Não informada (código-fonte privado do payload principal; SDK público MIT) |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Catálogo consolidado das releases do GoldHEN, do PS4 Homebrew Enabler desenvolvido por siSTRo. O catálogo abrange da v1.0 até a v2.4b19, distinguindo releases estáveis no GitHub de betas distribuídas via Ko-fi, com o firmware suportado por cada release.

---

## 3. Funcionamento documentado

O GoldHEN é um payload HEN (Homebrew Enabler) não persistente. Cada release adiciona suporte a novos firmwares, corrige bugs e introduz funcionalidades. O payload deve ser carregado na memória após um exploit de entrada (WebKit, Afterglow, PPPwn, etc.) e aplica patches de kernel/userspace para habilitar homebrew, debug, FTP, BinLoader, plugins, etc.

---

## 4. Requisitos

- Exploit de entrada compatível com o firmware (WebKit, Afterglow, PPPwn, BD-JB, etc.).
- Firmware suportado pela release do GoldHEN utilizada.
- Método de carregamento: navegador, BinLoader (porta 9090), PKG local (`/data/pkg`), ou USB.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | 5.05 até 14.04 (varia por release) |
| Console testado | PS4 Slim, FW 14.00 (via GoldHEN v2.4b18.13 + Afterglow) |
| Limitações conhecidas | Não é persistente (precisa ser recarregado a cada reboot); código-fonte do payload principal é privado |
| Incompatibilidades | Firmwares acima de 14.04 não têm release confirmada |

**Releases principais:**

| Release | Data | Firmware suportado | Canal |
|---------|------|-------------------|-------|
| v1.0 | — | 5.05 | GitHub |
| v2.0 | — | 5.05–11.00 | GitHub |
| v2.3 | 24/12/2023 | 5.05–11.00 | GitHub (última estável) |
| v2.4b18 | 28/10/2026 | 5.05–11.00 | GitHub (pré-release) |
| v2.4b18.4 | — | 12.00, 12.02 | Ko-fi |
| v2.4b18.13 | 03/11/2026 | 14.00 | Ko-fi |
| v2.4b18.14 | — | 14.02 | Ko-fi |
| v2.4b19 | 16/12/2026 | 14.04, 6.00–6.70 | Ko-fi / onejailbreak |
| v2.4b19.2 | — | 14.05 (hotfix) | fontes secundárias |

---

## 6. Referências

- `research-lab/reports/agente-03-goldhen-specialist.md` — seção 3 (releases) e `discoveries/agente-03-goldhen-releases.md`
- `https://github.com/GoldHEN/GoldHEN/releases` — releases oficiais no GitHub
- `https://github.com/GoldHEN/GoldHEN/releases?page=2` — releases antigas (v2.1.2 → v1.0)
- `https://gamebrew.org/wiki/GoldHEN_PS4` — changelog completo v1.0→v2.4b18.3
- `https://goldhen.github.io` — website oficial do GoldHEN
- `https://onejailbreak.com/blog/goldhen-v2-4b19-adds-ps4-14-04-jailbreak-support` — v2.4b19 (14.04)
- `https://onejailbreak.com/blog/goldhen-2-4b18-13-adds-ps4-14-00-support` — v2.4b18.13 (14.00)
- `https://ko-fi.com/s/4f03d81833` — v2.4b18.4 (12.00, 12.02)
- `https://ko-fi.com/s/e694c36022` — v2.4b18.13 (14.00)

---

## 7. Confiabilidade

**Estado:** ALTA

**Justificativa:** Releases v1.0–v2.3 confirmadas diretamente nas Releases do GitHub. Releases v2.4b* confirmadas via Ko-fi do autor e onejailbreak (fontes secundárias confiáveis, mas não espelhadas nas Releases do GitHub).

---

## 8. Observações

- Há uma distinção importante: releases estáveis estão no GitHub (última: v2.3, 24/12/2023), enquanto betas v2.4b* são distribuídas via Ko-fi do autor.
- O Agente 1 menciona v2.4b18 no GitHub como pré-release; o Agente 3 distingue releases estáveis vs betas. Não é contradição real, apenas contexto diferente.
- O console alvo do workspace (FW 14.00) requer v2.4b18.13 ou superior.

---

## 9. Pendências

- [ ] Verificar se v2.4b18 está realmente nas Releases do GitHub ou apenas como tag/pré-release
- [ ] Confirmar suporte a FW 14.04/14.05 via fonte primária (release do GoldHEN)

---