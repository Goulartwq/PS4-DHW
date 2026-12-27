# PS4 Kit Toolchain

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | ps4-kit Toolchain |
| Tipo | tool |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/toolchain/ |
| Fonte / autor | ShiroKlein (ps4-kit-main) |
| Licença | MIT (Copyright 2026 ShiroKlein) |
| Data de auditoria | 2026-12-26 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Sistema de build completo para aplicações homebrew do PlayStation 4 que não utiliza o SDK oficial da Sony. Compila para alvo `x86_64-pc-freebsd12-elf` usando clang 21 + libc++ 21 com a flag `-march=btver2` (processador AMD Jaguar da APU do PS4). Inclui CMake principal, wrappers de compilador, script de link, construção de sysroot, overlay de libc e substituição do malloc do OpenOrbis.

---

## 3. Funcionamento documentado

- `ps4-kit.cmake`: arquivo principal de inclusão CDefine etapas de build da aplicação e empacotamento do `eboot.bin`, com integração com Mesa (link_mesa).
- `toolchain/bin/ps4-cc` e `ps4-c++`: wrappers do compilador C/C++ para autotools/meson que invocam clang com as flags do alvo PS4.
- `toolchain/ps4-kit-toolchain.cmake`: define clang 21 + libc++ 21, target `x86_64-pc-freebsd12-elf`, `-march=btver2`.
- `toolchain/env.sh`: exporta `PS4_KIT`, `PSB`, `OPENORBIS`, `PS4_SYSROOT` e o wrapper `ps4_cmake()`.
- `toolchain/ps4-link.x`: script de link (cópia do OpenOrbis link.x da PSChrome) com correções de seções de construtores. Gerencia `.text`, `.rodata`, `.init_array`, `.fini_array`, `.data`.
- Scripts de sysroot: `patch-crt1.sh`, `prepare-sysroot.sh`, `ucontext-overlay.sh`.
- `toolchain/runtime/ps4_malloc.c`: substituição do malloc do OpenOrbis que dimensiona o heap com base na memória disponível e falha limpo (NULL + ENOMEM) em vez de travar.

---

## 4. Requisitos

- Host: Linux x86_64
- Toolchain: clang 21, libc++ 21, lld linker
- Variáveis de ambiente: `PS4_KIT`, `PSB`, `OPENORBIS`, `PS4_SYSROOT` (definidas via `toolchain/env.sh`)
- Nenhum binário desconhecido é executado; apenas leitura estática dos fontes

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Alvo | x86_64-pc-freebsd12-elf |
| Arquitetura | AMD Jaguar (`-march=btver2`) |
| SDK oficial da Sony | Não utilizado |
| Limite de heap do OpenOrbis original | ~2.5 GB fixo, trava em FW 12.00/13.52; ps4-malloc substitui com falha limpa |
| Incompatibilidades | struct dirent, fcntl, socket, event, poll, endian corrigidos via `toolchain/libc-overlay/` |

---

## 6. Referências

- `ps4-kit-main/ps4-kit.cmake` — CMake principal de build e empacotamento
- `ps4-kit-main/toolchain/ps4-kit-toolchain.cmake` — definição da toolchain clang 21 + libc++ 21
- `ps4-kit-main/toolchain/env.sh` — variáveis de ambiente e wrapper ps4_cmake()
- `ps4-kit-main/toolchain/bin/ps4-cc`, `ps4-c++` — wrappers de compilador
- `ps4-kit-main/toolchain/ps4-link.x` — script de link com correções de construtores
- `ps4-kit-main/toolchain/libc-overlay/` — headers de correção (dirent, fcntl, socket, event, poll, endian, elf)
- `ps4-kit-main/toolchain/runtime/ps4_malloc.c` — substituição do malloc do OpenOrbis

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todas as afirmações são verificadas por leitura direta dos arquivos-fonte em `ps4-kit-main/toolchain/`, incluindo `ps4-kit.cmake`, `ps4-kit-toolchain.cmake`, `env.sh`, `ps4-link.x`, `ps4-cc`, `ps4-c++`, scripts de sysroot, headers do libc-overlay e `ps4_malloc.c`.

---

## 8. Observações

- O kit foi formado pela fusão de 12 ports diferentes (Sonic, Resonance, March33, SMW, SSBU, Vita3K, Conker, xemu-ps4, G-Diffuser-PS4, entre outros), com histórico documentado em `docs/merge-notes/`.
- O `ps4-link.x` é uma cópia do OpenOrbis link.x (PSChrome) com correções de seções de construtores.
- Nenhum arquivo original do ps4-kit-main foi modificado durante esta pesquisa.

---

## 9. Pendências

- [ ] Verificar comportamento exato do `ps4_malloc.c` em diferentes versões de firmware PS4
- [ ] Documentar integração completa com Mesa (link_mesa) no ps4-kit.cmake
- [ ] Validar build de exemplo completo com a toolchain do kit

--- 

*Fim do template. Não remover as seções acima.*