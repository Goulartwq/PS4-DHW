# OpenOrbis PS4 Toolchain

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | OpenOrbis PS4 Toolchain |
| Tipo | tool |
| Caminho no workspace | `tools/openorbis/` |
| Versão | v0.5.4 |
| Fonte / autor | OpenOrbis (cena PS4) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Toolchain de desenvolvimento para PlayStation 4. Inclui compilador `clang`/`clang++` com target `x86_64-pc-freebsd12-elf`, linker `ld.lld`, CMake, Ninja, e ferramentas de empacotamento (`create-fself`, `create-gp4`, `readoelf`, `pkg_build`). Usada para buildar o PS4TempMonitor e outros homebrews do workspace.

## 3. Funcionamento documentado

Fluxo de build (conforme `apps/PS4TempMonitor/build.sh`):
1. Definir `OO_PS4_TOOLCHAIN` para o caminho do OpenOrbis.
2. Exportar `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib` (quando existe) — necessário para `PkgTool.Core`.
3. Exportar `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` — necessário para `PkgTool.Core` (.NET).
4. Rodar `cmake` + `ninja` para compilar o código C++.
5. Rodar `create-fself` para gerar o `eboot.bin` assinado.
6. Rodar `create-gp4` para gerar o metadata do PKG.
7. Rodar `pkg_build` (via PkgTool.Core) para gerar o `.pkg`.

Validações práticas confirmadas:
- `cmake --version` OK (3.31.4)
- `ninja --version` OK (1.12.1)
- `create-fself --help` OK
- `create-gp4 --help` OK
- `readoelf` OK
- `PkgTool.Core --help` OK
- `pkg_build` OK (com `LD_LIBRARY_PATH` com libssl11)
- Build end-to-end `apps/PS4TempMonitor/build.sh` OK: gera `dist/eboot.bin` e `dist/*.pkg`
- Scripts Python: `py_compile` OK para os 5 scripts

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Host | Linux x86_64 (CachyOS no workspace) |
| Variável de ambiente | `OO_PS4_TOOLCHAIN` apontando para `tools/openorbis` |
| Dependência | libssl 1.1 em `tools/libssl11/lib` (para PkgTool.Core) |
| Variável .NET | `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware alvo | FW 14.00 (com GoldHEN) |
| Console testado | PS4 Slim, FW 14.00 |
| Limitações conhecidas | PkgTool.Core requer libssl 1.1 e .NET runtime; build só funciona com variáveis de ambiente corretas |
| Incompatibilidades | Toolchain é para FreeBSD ELF target, não produz binários nativos Linux |

## 6. Referências

- `tools/openorbis/` — toolchain instalada
- `tools/libssl11/lib` — dependência do PkgTool.Core
- `apps/PS4TempMonitor/build.sh` — script de build que usa o OpenOrbis
- `DOSSIER_PS4_HOMEBREW.md` seção 7 — OpenOrbis: ferramentas, estrutura e fluxo de build

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todas as ferramentas validadas (`cmake`, `ninja`, `create-fself`, `create-gp4`, `readoelf`, `PkgTool.Core`, `pkg_build`); build end-to-end do PS4TempMonitor funciona e gera `eboot.bin` e `.pkg`.

## 8. Observações

- O workspace não deve modificar nada em `tools/` (convenção do AGENTS.md).
- A libssl 1.1 é uma dependência externa do PkgTool.Core, incluída em `tools/libssl11/`.

## 9. Pendências

- [ ] Documentar flags específicas do `clang` para target PS4 (`x86_64-pc-freebsd12-elf`)
- [ ] Calcular hash SHA-256 das ferramentas principais (opcional)
