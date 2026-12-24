# Glossário Técnico PS4

Glossário de termos técnicos usados no ecossistema de homebrew PS4, com definições baseadas em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Glossário Técnico PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/knowledge/` (vários documentos), `docs/reverse-engineering/` |
| Fonte / autor | OpenCode Superpowers Agent (compilação de termos dos documentos existentes) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Compila termos técnicos essenciais para desenvolvimento, análise, compilação, empacotamento e depuração de homebrew PS4. Cada termo inclui definição, contexto de uso e referência para onde é documentado no workspace.

---

## 3. Funcionamento documentado

### 3.1 Termos do glossário

| Termo | Definição | Contexto / Referência |
|-------|-----------|----------------------|
| **NID** | Name ID — identificador de função usado pelo sistema de símbolos do Orbis OS para resolver chamadas de biblioteca | `docs/reverse-engineering/04-packages-libraries.md`, syscalls libkernel |
| **SPRX** | Módulo de biblioteca carregável do PS4 (equivalente a .dll/.so) | `docs/reverse-engineering/04-packages-libraries.md`, `PS4-DHW/knowledge/formats/sprx.md` |
| **PRX** | Módulo de execução do PS4 (formato de módulo do kernel/sistema) | `docs/reverse-engineering/04-packages-libraries.md` |
| **fSELF** | Fake-signed SELF — executável assinado com chave falsa para homebrew | `docs/reverse-engineering/03-applications.md`, `apps/PS4TempMonitor/` |
| **SELF / ELF** | Formato de executável assinado do PS4 | `PS4-DHW/knowledge/formats/self-elf.md` |
| **PARAM.SFO** | Formato de metadados do título (TITLE, TITLE_ID, etc.) | `PS4-DHW/knowledge/formats/param-sfo.md` |
| **PKG** | Contêiner de pacote PS4 (magic `CNT`) | `PS4-DHW/knowledge/formats/pkg.md`, `docs/reverse-engineering/04-packages-libraries.md` |
| **eboot.bin** | Executável principal do homebrew (SELF/ELF) | `apps/PS4TempMonitor/dist/eboot.bin` |
| **Orbis OS** | Sistema operacional base do PlayStation 4 | `docs/reverse-engineering/02-workspace-architecture.mmd` |
| **GoldHEN** | Desbloqueio (jailbreak) do PS4 FW 14.00 | `docs/reverse-engineering/01-workspace-inventory.md`, `AGENTS.md` |
| **OpenOrbis** | Toolchain PS4 (clang, lld, cmake, ninja, create-fself, PkgTool.Core) | `PS4-DHW/knowledge/tools/openorbis.md` |
| **PkgTool.Core** | Empacotador de PKG (depende de libssl 1.1) | `PS4-DHW/knowledge/tools/pkgtool-core.md` |
| **Scene2D** | Classe de renderização 2D direta no framebuffer | `apps/_common/graphics.h`, `apps/_common/graphics.cpp` |
| **Framebuffer** | Memória de vídeo mapeada para renderização direta | `apps/_common/graphics.cpp` |
| **CONFIRMADO / PARCIAL / NÃO VERIFICADO / HIPÓTESE / DESCONHECIDO** | 5 estados de confiabilidade da skill | `PS4-DHW/metadata/reliability-states.md` |
| **Title ID** | Identificador único do título (ex.: BREW00083, BREW99999, CUSA17416) | `docs/reverse-engineering/03-applications.md` |
| **Content ID** | Identificador de conteúdo do título | `apps/PS4TempMonitor/sce_sys/param.sfo` |
| **libSceFios2.prx** | Biblioteca do sistema LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes) | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C |
| **Right.sprx** | Módulo de direitos do sistema | `PS4-DHW/indexes/cross-references.md` |

### 3.2 NIDs de syscalls do Orbis OS (catalogados)

Conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` (seção 2.6), as funções de temperatura existem nos stubs `libkernel.so` / `libkernel_sys.so` e no JSON `ps4libdoc-9.00`:

| Syscall | NID (hex) | NID (decimal) | Encoded ID | Declaração no header | Fonte |
|---------|-----------|---------------|------------|---------------------|-------|
| `sceKernelGetCpuTemperature` | `AA22F87C539B0313` | 12259634348518212371 | `qiL4fFObAxM` | Não declarado (requer `extern "C"` manual) | `Documentation/ps4libdoc-9.00/system/common/lib/libkernel.sprx.json` |
| `sceKernelGetSocSensorTemperature` | `CF32B2BE810B7F82` | 14930192245965160322 | `zzKyvoELf4I` | Não declarado (requer `extern "C"` manual) | `Documentation/ps4libdoc-9.00/system/common/lib/libkernel.sprx.json` |
| `sceKernelIccGetThermalAlert` | `CC49A2EB3BDE8B69` | 14720475988242631529 | `zEmi6zvei2k` | Declarado como `void sceKernelIccGetThermalAlert();` | `Dependencies/openorbis/include/orbis/libkernel.h` |

Presença nos stubs OpenOrbis (`readelf -Ws`):
- `lib/libkernel.so`: contém todas as 3 funções
- `lib/libkernel_sys.so`: contém todas as 3 funções
- `include/orbis/libkernel.h`: declara apenas `sceKernelIccGetThermalAlert()`

### 3.3 Segmentos PT_SCE_* do formato SELF/ELF

Conforme `scripts/fix_elf_for_ps4.py` (linhas 66-67, 91-98, 154-224) e `docs/reverse-engineering/05-ui-rendering.md`:

| Segmento | Valor hex | Descrição |
|----------|-----------|-----------|
| `PT_SCE_DYNLIBDATA` | `0x61000000` | `.sce_dynlib_data` |
| `PT_SCE_PROCPARAM` | `0x61000001` | `.sce_process_param` (estrutura 0x50 bytes, magic `ORBI`, sdk_ver `0x45508101` = 4.50.8101) |
| `PT_SCE_RELA` | `0x60000000` | Relações de relocação |
| `PT_SCE_MODULE_PARAM` | `0x61000002` | Parâmetros de módulo |
| `PT_SCE_RELRO` | `0x61000010` | Relocation Read-Only |
| `PT_SCE_COMMENT` | `0x6FFFFF00` | Comentário |
| `PT_SCE_VERSION` | `0x6FFFFF01` | Versão |

Segmentos também encontrados no `eboot.bin` do PS4TempMonitor (`verify_eboot.py`, seção 2.5):
- `PT_LOAD`, `PT_DYNAMIC`, `PT_INTERP`, `PT_TLS`, `PT_SCE_DYNLIBDATA`, `PT_SCE_PROCPARAM`, `PT_SCE_RELRO`, `PT_GNU_EH_FRAME`

---

## 4. Requisitos

- Nenhum (documento de referência)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (contexto do glossário) |
| Console testado | N/A (referência teórica) |
| Limitações conhecidas | Nem todos os termos têm definição completa no acervo (ex.: NIDs específicos) |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `PS4-DHW/knowledge/formats/pkg.md` — PKG
- `PS4-DHW/knowledge/formats/self-elf.md` — SELF/ELF
- `PS4-DHW/knowledge/formats/sprx.md` — SPRX/PRX
- `PS4-DHW/knowledge/formats/param-sfo.md` — PARAM.SFO
- `PS4-DHW/knowledge/tools/openorbis.md` — OpenOrbis
- `PS4-DHW/knowledge/tools/pkgtool-core.md` — PkgTool.Core
- `PS4-DHW/metadata/reliability-states.md` — estados de confiabilidade
- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de pacotes/libs

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todos os termos são definidos com base em documentos existentes do workspace, com caminhos citados para verificação.

---

## 8. Observações

- Alguns termos (ex.: NIDs específicos de syscalls) não têm definição completa no acervo (lacuna L8).
- O glossário será expandido à medida que novos documentos forem criados.

---

## 9. Pendências

- [ ] Adicionar NIDs específicos de syscalls do Orbis OS
- [ ] Adicionar termos de formatação de tema (.xavatar, .sb)
- [ ] Adicionar termos de empacotamento (GP4, ENP, etc.)

---