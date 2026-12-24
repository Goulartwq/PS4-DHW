# Bibliotecas de Compatibilidade PS4

Documento de referência sobre bibliotecas de compatibilidade disponíveis no workspace: OpenSSL 1.1.1w, libSceFios2.prx, right.sprx, e outras bibliotecas do sistema.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Bibliotecas de Compatibilidade PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/research/libraries.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/04-packages-libraries.md`, `PS4-DHW/knowledge/libs/`, `tools/libssl11/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta as bibliotecas de compatibilidade disponíveis no workspace para desenvolvimento e empacotamento homebrew PS4: OpenSSL 1.1.1w (para PkgTool.Core), libSceFios2.prx, right.sprx, libc.prx, e outras bibliotecas do sistema.

---

## 3. Funcionamento documentado

### 3.1 OpenSSL 1.1.1w

Conforme `docs/reverse-engineering/04-packages-libraries.md` e `AGENTS.md`:

- Biblioteca de compatibilidade para PkgTool.Core
- Local: `tools/libssl11/lib`
- O `build.sh` já exporta `LD_LIBRARY_PATH` quando essa pasta existe
- Solução registrada em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`

### 3.2 Bibliotecas do sistema (runtime)

Conforme `docs/reverse-engineering/03-applications.md` e `04-packages-libraries.md`:

| Biblioteca | Propósito | Status no acervo |
|------------|-----------|-------------------|
| `libc.prx` | Biblioteca do sistema C | Presente (`sce_module/libc.prx`) |
| `libSceFios2.prx` | Biblioteca do sistema | LOCALIZADA (`apps/PS4TempMonitor/sce_module/libSceFios2.prx`, 52816 bytes) |
| `right.sprx` | Módulo de direitos | Presente (`sce_sys/about/right.sprx`) |

### 3.3 Outras bibliotecas de compatibilidade

Nenhuma outra biblioteca de compatibilidade identificada além de OpenSSL 1.1.1w no acervo.

---

## 4. Requisitos

- `libssl 1.1` em `tools/libssl11/lib` para PkgTool.Core
- `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | `libSceFios2.prx` não localizada; OpenSSL 1.1.1w é para build, não para runtime no console |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/04-packages-libraries.md` — OpenSSL 1.1.1w como biblioteca de compatibilidade
- `docs/reverse-engineering/03-applications.md` — bibliotecas do sistema (libc.prx, libSceFios2.prx, right.sprx)
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário de bibliotecas
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core (depende de libssl 1.1)
- `AGENTS.md` — LD_LIBRARY_PATH para libssl 1.1
- `tools/libssl11/lib` — libssl 1.1 local
- `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` — solução para libssl 1.1

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** OpenSSL 1.1.1w documentado em `docs/reverse-engineering/04-packages-libraries.md` e `AGENTS.md`. Bibliotecas do sistema (libc.prx, libSceFios2.prx, right.sprx) confirmadas em `03-applications.md`. `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).

---

## 8. Observações

- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C). Também presente em `tools/openorbis/samples/*/sce_module/libSceFios2.prx`.
- OpenSSL 1.1.1w está apenas em `tools/libssl11/lib` (host), não no console.
- `right.sprx` está presente em `apps/PS4TempMonitor/sce_sys/about/right.sprx`.

---

## 9. Pendências

- [ ] Localizar `libSceFios2.prx` — JÁ LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (remover desta lista)
- [ ] Documentar outras bibliotecas do sistema do Orbis OS
- [ ] Verificar se OpenSSL 1.1.1w é suficiente para PkgTool.Core (ou se .NET também é necessário)
- [ ] Criar lista completa de bibliotecas PRX/SPRX (173 identificadas no inventário)

---