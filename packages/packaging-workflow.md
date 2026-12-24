# Fluxo de Empacotamento PKG PS4

Guia do fluxo de empacotamento: do código-fonte ao .pkg, passando por eboot.bin, create-fself e PkgTool.Core.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Fluxo de Empacotamento PKG PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/packages/packaging-workflow.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/02-workspace-architecture.mmd`, `PS4-DHW/knowledge/tools/pkgtool-core.md`, `PS4-DHW/knowledge/tools/openorbis.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta o fluxo completo de empacotamento de homebrews PS4: da compilação do código-fonte à geração do arquivo .pkg, incluindo create-fself para assinatura e PkgTool.Core para empacotamento.

---

## 3. Funcionamento documentado

### 3.1 Pipeline de build e empacotamento

Conforme `docs/reverse-engineering/02-workspace-architecture.mmd`:

```
source code (C/C++) → clang/clang++ (target x86_64-pc-freebsd12-elf) → ld.lld → eboot.bin (SELF/ELF) → create-fself → PkgTool.Core → .pkg
```

### 3.2 Etapas do fluxo

| Etapa | Ferramenta | Entrada | Saída | Descrição |
|-------|------------|---------|-------|-----------|
| 1. Compilação | clang/clang++ | .cpp, .h | .o | Compila código-fonte |
| 2. Linkagem | ld.lld | .o | eboot.bin | Linka objetos em executável |
| 3. Assinatura | create-fself | eboot.bin | eboot.bin (fself) | Assina/fake-sign o eboot |
| 4. Empacotamento | PkgTool.Core | eboot.bin + metadados | .pkg | Gera o pacote PKG |
| 5. Validação | (ferramentas do workspace) | .pkg | relatório | Valida integridade do PKG |

### 3.3 Dependências do fluxo

| Ferramenta | Dependências | Local no workspace |
|------------|--------------|---------------------|
| clang/clang++ | target `x86_64-pc-freebsd12-elf` | `tools/openorbis/` |
| ld.lld | (parte do OpenOrbis) | `tools/openorbis/` |
| create-fself | OpenOrbis toolchain | `tools/openorbis/` |
| PkgTool.Core | `libssl 1.1` | `tools/libssl11/lib` + `tools/openorbis/` |

### 3.4 Variáveis de ambiente

Conforme `AGENTS.md` e `build.sh` do PS4TempMonitor:
- `OO_PS4_TOOLCHAIN` — caminho para a toolchain OpenOrbis
- `LD_LIBRARY_PATH` — inclui `tools/libssl11/lib` quando existe

---

## 4. Requisitos

- Código-fonte compilável com OpenOrbis (clang/lld, target `x86_64-pc-freebsd12-elf`)
- `eboot.bin` válido gerado pelo build
- `sce_sys/param.sfo` com TITLE_ID e CONTENT_ID
- `sce_sys/icon0.png` para o ícone
- `PkgTool.Core` com `libssl 1.1` disponível
- `create-fself` para assinatura do eboot

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | `libssl 1.1` necessário para PkgTool.Core; `LD_LIBRARY_PATH` deve incluir `tools/libssl11/lib` |

---

## 6. Referências

- `docs/reverse-engineering/02-workspace-architecture.mmd` — diagrama do pipeline de build
- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de PKGs e ferramentas
- `PS4-DHW/knowledge/tools/openorbis.md` — OpenOrbis Toolchain
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core
- `apps/PS4TempMonitor/build.sh` — script de build de referência
- `apps/PS4TempMonitor/dist/` — saída de build (eboot.bin, .pkg)
- `AGENTS.md` — convenções de build do workspace

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Pipeline de build verificado em `docs/reverse-engineering/02-workspace-architecture.mmd` e `04-packages-libraries.md`. Dependências (libssl 1.1, PkgTool.Core, create-fself) confirmadas em `AGENTS.md` e `PS4-DHW/knowledge/tools/`.

---

## 8. Observações

- Conflito C1: Title ID inconsistente entre Makefile e param.sfo afeta metadados do PKG gerado.
- `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C).
- PkgTool.Core depende de `libssl 1.1`, disponível em `tools/libssl11/lib`.

---

## 9. Pendências

- [ ] Documentar flags exatas de clang/lld para build PS4
- [ ] Documentar comandos exatos de create-fself e PkgTool.Core
- [ ] Adicionar exemplo de script de build completo
- [ ] Documentar validação de integridade do .pkg gerado

---