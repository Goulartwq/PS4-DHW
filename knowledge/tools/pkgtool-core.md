# PkgTool.Core

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PkgTool.Core |
| Tipo | tool |
| Caminho no workspace | Parte do `tools/openorbis/` (empacotador PKG) |
| Fonte / autor | OpenOrbis (.NET) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

Ferramenta .NET para empacotamento de PKGs PS4. Usada no build do PS4TempMonitor para gerar o arquivo `.pkg` final a partir do `eboot.bin` e metadados. Depende de libssl 1.1 e de `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`.

## 3. Funcionamento documentado

- Recebe `eboot.bin` + metadados (PARAM_SFO, ícone, etc.) como entrada.
- Gera arquivo `.pkg` assinado para instalação no console.
- Requer `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib` (libssl 1.1).
- Requer `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` (variável .NET).
- O `build.sh` do PS4TempMonitor já exporta ambas quando `tools/libssl11/lib` existe.

Validação: `PkgTool.Core --help` OK; `pkg_build` OK quando `LD_LIBRARY_PATH` inclui `tools/libssl11/lib`.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| .NET runtime | Necessário para executar PkgTool.Core |
| libssl 1.1 | Em `tools/libssl11/lib` |
| Variável de ambiente | `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` |
| Variável de ambiente | `LD_LIBRARY_PATH` com `tools/libssl11/lib` |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware alvo | PKGs para instalação em FW com GoldHEN |
| Console testado | PS4 Slim, FW 14.00 (via build do PS4TempMonitor) |
| Limitações conhecidas | Indisponível sem .NET runtime; requer libssl 1.1 específica |
| Incompatibilidades | Nenhuma conhecida no acervo |

## 6. Referências

- `tools/openorbis/` — inclui PkgTool.Core
- `tools/libssl11/lib` — dependência libssl 1.1
- `apps/PS4TempMonitor/build.sh` — exporta `LD_LIBRARY_PATH` e `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1`
- `DOSSIER_PS4_HOMEBREW.md` seção 2.4 — libssl 1.1 para PkgTool.Core

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** `PkgTool.Core --help` OK e `pkg_build` OK (com `LD_LIBRARY_PATH` correto); build end-to-end do PS4TempMonitor gera o `.pkg` com sucesso.

## 8. Observações

- O `build.sh` do PS4TempMonitor já configura as variáveis de ambiente necessárias.
- A libssl 1.1 está em `tools/libssl11/` (não modificar, conforme convenção).

## 9. Pendências

- [ ] Verificar se .NET runtime está instalado no host
- [ ] Documentar formato do `.gp4` gerado pelo `create-gp4`
