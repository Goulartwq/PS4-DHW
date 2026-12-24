# Exemplo: Pacote PKG do PS4 Temp Monitor

Exemplo concreto de pacote PKG baseado no PS4TempMonitor, com metadados, estrutura e fluxo de build.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Exemplo: Pacote PKG do PS4 Temp Monitor |
| Tipo | exemplo |
| Título ID | BREW00083 (param.sfo) / BREW99999 (Makefile — conflito C1) |
| Content ID | IV0000-BREW99999... (param.sfo) |
| Caminho no workspace | `PS4-DHW/packages/examples/ps4tempmonitor-pkg.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `apps/PS4TempMonitor/`, `docs/reverse-engineering/03-applications.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Exemplo concreto de pacote PKG do PS4TempMonitor: homebrew de monitor de temperatura para PS4 Slim FW 14.00 com GoldHEN. Documenta metadados, estrutura de arquivos, fluxo de build e conflitos conhecidos.

---

## 3. Funcionamento documentado

### 3.1 Metadados do PKG

| Campo | Valor | Fonte |
|-------|-------|-------|
| TITLE | PS4 Temp Monitor | `param.sfo` |
| TITLE_ID | BREW00083 | `param.sfo`, README, build.sh, main.cpp |
| TITLE_ID (Makefile) | BREW99999 | `Makefile` — conflito C1 |
| CONTENT_ID | IV0000-BREW99999... | `param.sfo` |
| CATEGORY | Não especificado | — |

### 3.2 Estrutura de arquivos

```
apps/PS4TempMonitor/
├── src/
│   └── main.cpp                    # 220 linhas, entry point, UI 2D 1920x1080
├── sce_sys/
│   ├── param.sfo                   # 10 entradas, TITLE_ID=BREW00083
│   ├── icon0.png                   # 512x512 RGB
│   └── about/
│       └── right.sprx              # Módulo de direitos
├── Makefile                        # TITLE_ID=BREW99999 (conflito C1)
├── build.sh                        # Script de build
└── dist/
    ├── eboot.bin                   # SELF/ELF (saída de build)
    └── <nome>.pkg                  # Pacote PKG (gerado por PkgTool.Core)
```

### 3.3 Fluxo de build e empacotamento

Conforme `docs/reverse-engineering/02-workspace-architecture.mmd`:

1. `clang/clang++` compila `src/main.cpp` (target `x86_64-pc-freebsd12-elf`)
2. `ld.lld` linka em `eboot.bin` (SELF/ELF)
3. `create-fself` assina/fake-signs o eboot
4. `PkgTool.Core` gera o `.pkg` (depende de `libssl 1.1`)
5. Saída: `dist/eboot.bin` e `dist/<nome>.pkg`

### 3.4 Dependências de runtime

| Dependência | Status | Observação |
|-------------|--------|------------|
| `libc.prx` | Referenciado | Biblioteca do sistema C |
| `libSceFios2.prx` | LOCALIZADA | `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme log de erros 20261223.txt seção 1C) |
| `right.sprx` | Presente | `sce_sys/about/right.sprx` |

---

## 4. Requisitos

- Console: PS4 Slim, FW 14.00
- Desbloqueio: GoldHEN ativo
- Host: Linux x86_64, toolchain OpenOrbis PS4 Toolchain
- `libssl 1.1` para PkgTool.Core (em `tools/libssl11/lib`)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Conflito C1 (Title ID), `GRAPHICS_USES_FONT` não usado |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `apps/PS4TempMonitor/src/main.cpp` — código fonte (220 linhas)
- `apps/PS4TempMonitor/sce_sys/param.sfo` — metadados (TITLE_ID=BREW00083)
- `apps/PS4TempMonitor/Makefile` — build (TITLE_ID=BREW99999, conflito C1)
- `apps/PS4TempMonitor/build.sh` — script de build
- `apps/PS4TempMonitor/dist/` — saída de build
- `docs/reverse-engineering/03-applications.md` — análise de aplicações
- `docs/reverse-engineering/06-consolidated-report.md` — conflitos E1-E19

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Metadados, estrutura e fluxo verificados diretamente em `apps/PS4TempMonitor/` e documentados em `docs/reverse-engineering/03-applications.md` e `06-consolidated-report.md`.

---

## 8. Observações

- Conflito C1: Makefile `BREW99999` vs `param.sfo` `BREW00083` — não resolvido.
- CONTENT_ID usa `BREW99999`, não `BREW00083` — possível inconsistência adicional.
- `eboot.bin` duplicado (raiz vs dist) — conflito C3.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).

---

## 9. Pendências

- [ ] Resolver conflito C1 (documentar, não corrigir originais)
- [ ] Localizar `libSceFios2.prx` — JÁ LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (remover desta lista)
- [ ] Documentar comando exato de PkgTool.Core para este PKG
- [ ] Validar integridade do .pkg gerado

---