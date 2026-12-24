# Arquitetura do Sistema PS4 (Orbis OS)

Documento de referência técnica sobre a arquitetura do sistema PlayStation 4, baseada em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Arquitetura do sistema PS4 (Orbis OS) |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `docs/reverse-engineering/02-workspace-architecture.mmd`, `docs/reverse-engineering/01-workspace-inventory.md` |
| Fonte / autor | OpenCode Superpowers Agent (leitura estática de artefatos do workspace) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Descreve a arquitetura do sistema PlayStation 4 Slim (firmware 14.00, desbloqueio GoldHEN): layout do workspace, pipeline de build, camadas de software (Orbis OS, kernel, libs do sistema), e como os homebrews se encaixam nesse ecossistema. Baseado em leitura estática de `docs/reverse-engineering/` e do inventário do workspace.

---

## 3. Funcionamento documentado

### 3.1 Layout do workspace

O workspace está organizado em:

- `apps/` — código-fonte dos projetos homebrew (467 arquivos aprox., incluindo artefatos de build já gerados)
- `scripts/` — utilitários Python de análise, patch e empacotamento (5 arquivos)
- `tools/` — toolchains (OpenOrbis, CMake, Ninja, libssl 1.1) — 10.598 arquivos aprox.
- `references/` — repositórios clonados para consulta (GoldHEN Plugins SDK, GoldHEN Plugins Repository, libftps4, ps4libdoc, etc.) — somente leitura
- `research/` — PKGs extraídos e libs de compatibilidade — somente leitura
- `logs/` — logs e relatórios de análise
- `PS4-DHW/` — esta skill (somente gravação aqui)

### 3.2 Pipeline de build

Conforme documentado em `docs/reverse-engineering/02-workspace-architecture.mmd`:

```
source code (C/C++) → clang/clang++ (target x86_64-pc-freebsd12-elf) → ld.lld → eboot.bin (SELF/ELF) → create-fself → PkgTool.Core → .pkg
```

Dependências do pipeline:
- `clang`/`clang++` com target `x86_64-pc-freebsd12-elf`
- Linker `ld.lld`
- `create-fself` para assinatura/fake-sign do eboot
- `PkgTool.Core` para geração do `.pkg` (depende de `libssl 1.1`, disponível em `tools/libssl11/lib`)

### 3.3 Camadas de software

| Camada | Descrição | Fonte |
|--------|-----------|-------|
| Orbis OS | Sistema operacional base do PS4 | `docs/reverse-engineering/02-workspace-architecture.mmd` |
| Kernel libkernel | Syscalls do kernel (temperatura, vídeo, controle, memória) | `apps/PS4TempMonitor/src/main.cpp` |
| Vídeo | `sceVideoOutOpen` para framebuffer direto | `apps/_common/graphics.cpp` |
| Áudio | Não documentado no acervo | — |
| Controle | `scePadRead` para leitura de controle | `apps/PS4TempMonitor/src/main.cpp` |

---

## 4. Requisitos

- Console: PlayStation 4 Slim, firmware 14.00
- Desbloqueio: GoldHEN ativo
- Host: Linux x86_64, toolchain OpenOrbis PS4 Toolchain
- Para build: `cmake`, `ninja`, `clang`, `ld.lld`, `create-fself`, `PkgTool.Core`, `libssl 1.1`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo); FW 9.00 para ps4libdoc (referência apenas) |
| Console testado | PS4 Slim |
| Limitações conhecidas | Nenhuma documentação oficial da Sony no acervo; tudo baseado em RE e homebrew existente |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/01-workspace-inventory.md` — inventário recursivo do workspace
- `docs/reverse-engineering/02-workspace-architecture.mmd` — diagrama Mermaid do layout e pipeline de build
- `apps/PS4TempMonitor/src/main.cpp` — exemplo de uso de syscalls nativas
- `apps/_common/graphics.cpp` — implementação do Scene2D e framebuffer
- `tools/openorbis/` — toolchain OpenOrbis

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todas as afirmações são verificáveis diretamente nos arquivos de `docs/reverse-engineering/` e no inventário do workspace (`01-workspace-inventory.md`, `02-workspace-architecture.mmd`), lidos estaticamente.

---

## 8. Observações

- O workspace não é um repositório git.
- Não há documentação oficial da Sony no acervo; todo o conhecimento vem de homebrew existente e RE.
- O Title ID do PS4TempMonitor tem conflito: Makefile usa `BREW99999`, enquanto `param.sfo` e `README` usam `BREW00083` (documentado em `03-applications.md` e `06-consolidated-report.md`).

---

## 9. Pendências

- [ ] Documentar syscalls específicas do Orbis OS usadas por cada homebrew
- [ ] Mapear layout de memória completo do Orbis OS
- [ ] Verificar compatibilidade com outros modelos de PS4 (não apenas Slim)

---