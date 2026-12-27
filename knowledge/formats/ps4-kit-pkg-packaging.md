# PS4 Kit — Empacotamento de PKG

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4 Kit PKG Packaging |
| Tipo | formato / tool |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/scripts/make-pkg.sh |
| Fonte / autor | ShiroKlein (ps4-kit-main), baseado em LibOrbisPkg |
| Licença | MIT (Copyright 2026 ShiroKlein); LibOrbisPkg com modificações |
| Data de auditoria | 2026-12-26 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Sistema de empacotamento de aplicações homebrew PS4 em formato .pkg (fake-PKG). Utiliza o `make-pkg.sh` para empacotar um diretório de staging contendo `eboot.bin` e `sce_sys/icon0.png`, e o `build-pkgtool.sh` para compilar uma versão corrigida do PkgTool do LibOrbisPkg com três correções específicas.

---

## 3. Funcionamento documentado

- `make-pkg.sh <stage-dir> <TITLE_ID> <title> <versão XX.YY> <content-label> <out-dir>`: empacota o diretório de staging em um .pkg. O stage deve conter `eboot.bin` e `sce_sys/icon0.png`; qualquer outro conteúdo (sce_module/, assets) é empacotado como está. Arquivos em `sce_module/` no stage vencem sobre cópias de amostra do OpenOrbis. Imprime o caminho do package como última linha.
- Variáveis de ambiente suportadas: `SFO_STYLE` (plain/retroarch/keep), `CONTENT_ID` (sobrescreve forma homebrew `IV0000-<TITLE_ID>_00-<label>`), `NO_RIGHT_SPRX=1` (deixa de fora `sce_sys/about/right.sprx`), `PKGTOOL` (linha de comando alternativa do PkgTool).
- `build-pkgtool.sh`: compila PkgTool a partir do fonte do LibOrbisPkg com três mudanças: (1) espaço sobrando para hashes de chunk do PlayGo (corrige erro "Playgo Chunk hash file was not allocated enough space" em packages >4 GB); (2) `PKG_EXTRA_CONTENT_FLAGS` OR'd nos content flags do header (ex.: PS2 Classics usam REMASTER 0x400000); (3) setores comprimidos (PFSC) inflados com loop (corrige corrupção silenciosa no .NET 6+). Precisa de .NET SDK (`DOTNET_ROOT`).

---

## 4. Requisitos

- Diretório de staging com `eboot.bin` (assinado com create-fself) e `sce_sys/icon0.png`
- LibOrbisPkg (ou PkgTool fixo compilado via build-pkgtool.sh)
- .NET SDK para build-pkgtool.sh (DOTNET_ROOT, padrão $PSB/tools/dotnet)
- Título ID válido para o PARAM.SFO

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Formato de saída | .pkg (fake-PKG instalável no PS4) |
| Estrutura esperada | eboot.bin + sce_sys/icon0.png + conteúdo opcional |
| PkgTool base | LibOrbisPkg com 3 correções (build-pkgtool.sh) |
| PlayGo chunk hashes | Corrigido para packages >4 GB |
| Content flags | PKG_EXTRA_CONTENT_FLAGS via ambiente |
| Setores PFSC | Inflados com loop (corrige corrupção no .NET 6+) |
| Incompatibilidades | PkgTool upstream sem as 3 correções pode falhar em packages grandes ou comprimidos |

---

## 6. Referências

- `ps4-kit-main/scripts/make-pkg.sh` — empacotamento de diretório de staging em .pkg
- `ps4-kit-main/scripts/build-pkgtool.sh` — compilação do PkgTool com 3 correções
- `ps4-kit-main/ps4-kit.cmake` — etapas de build e empacotamento eboot.bin
- `ps4-kit-main/toolchain/env.sh` — variáveis de ambiente da toolchain

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todas as afirmações são verificadas por leitura direta de `make-pkg.sh` (uso, variáveis de ambiente, estrutura de staging) e `build-pkgtool.sh` (três correções do LibOrbisPkg: hashes PlayGo >4 GB, content flags OR'd, inflação PFSC com loop).

---

## 8. Observações

- Arquivos em `sce_module/` no stage (ex.: libc.prx de um core) vencem sobre cópias de amostra do OpenOrbis.
- O `SFO_STYLE=keep` preserva o param.sfo do stage (ex.: identidade de PS2 Classic), substituindo apenas a identidade.
- O `CONTENT_ID` sobrescreve a forma homebrew padrão `IV0000-<TITLE_ID>_00-<label>`.
- Nenhum arquivo original do ps4-kit-main foi modificado durante esta pesquisa.

---

## 9. Pendências

- [ ] Documentar fluxo completo de assinatura do eboot.bin com create-fself antes do empacotamento
- [ ] Validar build-pkgtool.sh com diferentes versões do .NET SDK
- [ ] Documentar integração com `seed-build-tree.sh` para criação da árvore de build

---

*Fim do template. Não remover as seções acima.*