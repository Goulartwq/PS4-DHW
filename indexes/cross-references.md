# Referências Cruzadas — PS4-DHW

Matriz que conecta cada homebrew às libs/SDKs, formatos, payloads, firmware, ferramentas e documentos que utiliza. Links internos usam o formato `[[caminho]]`.

> Regra: todo link aponta para um arquivo real em `PS4-DHW/` ou no workspace. Não inventar links.

---

## 1. Por homebrew (entidade → dependências)

### PS4 Temp Monitor (`[[knowledge/homebrew/ps4tempmonitor.md]]`)

| Liga | Alvo | Tipo da liga | Observação |
|------|------|--------------|------------|
| Usa SDK | `[[knowledge/tools/openorbis.md]]` | build | Toolchain OpenOrbis para compilar |
| Empacota com | `[[knowledge/tools/pkgtool-core.md]]` | build | Gera `.pkg` via `PkgTool.Core` |
| Depende de libs do sistema | `[[knowledge/formats/sprx.md]]` | runtime | `libc.prx`, `libSceFios2.prx`, `right.sprx` |
| Formato de saída | `[[knowledge/formats/self-elf.md]]` | build | `eboot.bin` (SELF/ELF) |
| Metadados | `[[knowledge/formats/param-sfo.md]]` | build | `PARAM_SFO` com `TITLE_ID=BREW00083` |
| Firmware alvo | `[[knowledge/firmware/fw1400.md]]` | compatibilidade | FW 14.00 / GoldHEN |
| Relatórios | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` | evidência | Erros de build/execução |
| Código | `apps/PS4TempMonitor/src/main.cpp` | evidência | Fonte C++ do app |

### OneFamily v1.2.3 (`[[knowledge/homebrew/onefamily.md]]`)

| Liga | Alvo | Tipo da liga | Observação |
|------|------|--------------|------------|
| Fonte | `research/pkg_extracts/OneFamily_source/OneFamily-1.2.3/` | evidência | Código-fonte completo (MIT) |
| Daemon | C | componente | Daemon em C para PS4 jailbreak |
| Companion | C++ | componente | Aplicação companheira |
| GoldHEN | `[[knowledge/firmware/fw1400.md]]` | compatibilidade | Requer versão mínima específica do GoldHEN |
| Relatório | `logs/analysis/dissecacao_onefamily_detalhada.txt` | evidência | Dissecção detalhada de toda a base |

### PS4 Cheats Manager (`[[knowledge/homebrew/ps4-cheats-manager.md]]`)

| Liga | Alvo | Tipo da liga | Observação |
|------|------|--------------|------------|
| PKG | `pkg_extracts/PS4_Cheat_Manager/IV0000-CHTM00777_00-PS4CHEATSMANAGER.pkg` | evidência | ~18,31 MB, PKG tipo 1, Scenario #0 |
| Content ID | `IV0000-CHTM00777_00-PS4CHEATSMANAGER` | identificação | Título: PS4 Cheats Manager |
| Formato | `[[knowledge/formats/pkg.md]]` | formato | PKG PS4 (magic `CNT`) |
| Relatório | `logs/analysis/dissecacao_ps4_cheat_manager_detalhado.txt` | evidência | Dissecção por header/strings (PKG criptografado) |
| Compartilha assets | `[[knowledge/homebrew/apollo-save-tool.md]]` | semelhança | Imagens similares (`circle_loading`, `trp_gold`) — possível mesma base |

### Apollo Save Tool (`[[knowledge/homebrew/apollo-save-tool.md]]`)

| Liga | Alvo | Tipo da liga | Observação |
|------|------|--------------|------------|
| PKG | `pkg_extracts/Apollo/IV0000-APOL00004_00-APOLLO0000000PS4.pkg` | evidência | ~21,75 MB, Content ID `IV0000-APOL00004_00-APOLLO0000000PS4` |
| Título ID | `APOL00004` | identificação | Tipo: aplicativo |
| Relatório | `logs/analysis/relatorio_apollo_save_tool.md` | evidência | Dissecção completa do PKG |
| Relatório | `logs/analysis/relatorio_apollo_temperatura_monitor.md` | evidência | Análise do Apollo + app temperatura |
| Conflito | `logs/analysis/dissecacao_ps4_cheat_manager_detalhado.txt` | semelhança | Imagens similares com Cheat Manager |
| Conflito identificado | `DOSSIER_PS4_HOMEBREW.md` seção 10.3 | evidência | `extracted/uroot/` é LAPY20006 (PS4 Temperature), não Apollo |

---

## 2. Por formato (formato → entidades que o usam)

### PKG PS4 (`[[knowledge/formats/pkg.md]]`)

Usado por:
- `[[knowledge/homebrew/ps4tempmonitor.md]]` (saída de build)
- `[[knowledge/homebrew/ps4-cheats-manager.md]]` (entrada, criptografado)
- `[[knowledge/homebrew/apollo-save-tool.md]]` (entrada)
- Todos os 21 PKGs do GOLDHEN PACK V1 (`research/pack_doc_extracted/`)
- PKG do teste gráfico (`apps/_control_test/`)
- `[[knowledge/formats/ps4-kit-pkg-packaging.md]]` (empacotamento via make-pkg.sh / build-pkgtool.sh do PS4 Kit)

### PS4 Kit PKG Packaging (`[[knowledge/formats/ps4-kit-pkg-packaging.md]]`)

Usado por:
- Samples do PS4 Kit (`knowledge/homebrew/ps4-kit-kit-test.md`, `ps4-kit-d3d9-test.md`, `ps4-kit-mic-test.md`) — empacotamento de homebrews em `.pkg` fake do PS4
- Ferramentas de upload (`knowledge/filetransfer/ps4-kit-ftp-tools.md`) — envio de PKG via FTP porta 2121

### PARAM.SFO (`[[knowledge/formats/param-sfo.md]]`)

Presente em:
- Todo PKG do acervo (índice 9 do PKG)
- Temas do GOLDHEN PACK V1 (diferenciam `_1.pkg` de `_2.pkg`)
- `apps/PS4TempMonitor/dist/` (metadados do app)

### SELF / ELF (`[[knowledge/formats/self-elf.md]]`)

- `apps/PS4TempMonitor/dist/eboot.bin`
- `research/pack_doc_extracted/Payloads/AnyController.elf` (payload)

### SPRX / PRX (`[[knowledge/formats/sprx.md]]`)

- `libc.prx` — compartilhado por múltiplos apps
- `libSceFios2.prx` — dependência do PS4TempMonitor
- `right.sprx` do OneFamily (menciona OpenOrbis)

### xavatar (`[[knowledge/formats/xavatar.md]]`)

- `research/pack_doc_extracted/Avatares/` (~347 avatares, formato não documentado localmente)

---

## 3. Por firmware (firmware → entidades compatíveis)

### FW 14.00 (`[[knowledge/firmware/fw1400.md]]`)

Entidades compatíveis/testadas:
- `[[knowledge/homebrew/ps4tempmonitor.md]]` — alvo principal
- GoldHEN ativo (pré-requisito)

### FW 9.00

- `[[knowledge/libs/ps4libdoc.md]]` — símbolos/NIDs por módulo (referência apenas)

---

## 4. Por tool (tool → entidades que a usam)

### OpenOrbis Toolchain (`[[knowledge/tools/openorbis.md]]`)

Usado para build de:
- `[[knowledge/homebrew/ps4tempmonitor.md]]` (clang, lld, cmake, ninja, create-fself, create-gp4, pkg_build)

### PkgTool.Core (`[[knowledge/tools/pkgtool-core.md]]`)

Usado para:
- Empacotamento `.pkg` do PS4TempMonitor (depende de `tools/libssl11/lib`)

### PS4 Kit Toolchain (`[[knowledge/tools/ps4-kit-toolchain.md]]`)

Usado para:
- Build de homebrews PS4 sem SDK oficial da Sony (clang 21, libc++ 21, `-march=btver2`, sysroot, libc overlay)
- Compilação dos samples PS4 Kit (kit-test, d3d9-test, mic-test)

### PS4 Kit dlmalloc (`[[knowledge/tools/ps4-kit-dlmalloc.md]]`)

Usado para:
- Alocação de heap nos homebrews do PS4 Kit (dlmalloc 2.8.6 com API mspace, substitui sceLibcMspace da Sony)

### PS4 Kit FTP Tools (`[[knowledge/filetransfer/ps4-kit-ftp-tools.md]]`)

Usado para:
- Upload de PKGs para o console via FTP (porta 2121)
- Captura de crashlog, profile e diagnóstico de ambiente (upload.sh, crashlog.sh, profile.sh, diag-env.sh, klog-capture.py)

---

## 5. Conflitos e duplicatas documentados

| Conflito | Envolve | Documentado em |
|----------|---------|----------------|
| `extracted/uroot/` é LAPY20006, não Apollo | Apollo Save Tool vs. PS4 Temperature | `DOSSIER_PS4_HOMEBREW.md` seção 10.3 |
| Imagens similares (`circle_loading`, `trp_gold`) | Cheat Manager vs. Apollo Save Tool | Observação em ambos os docs |
| Múltiplos temas com `TITLE_ID` `CUSA17416` | Temas Persona 5 Royal (Makoto, Futaba, Goro, Haru, Justine&Caroline, Kasumi, Lavenza) | `DOSSEI_PACK_DOC.md` |
| `eboot.bin` duplicado (raiz vs. dist) | PS4TempMonitor | Artefato de build (esperado) |

---

*Este índice é atualizado a cada novo documento adicionado em `knowledge/`.*
