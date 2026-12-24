# Erros de Compilação PS4

Guia de erros de compilação de homebrews PS4: causas, sintomas e soluções baseadas em evidências do workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Erros de Compilação PS4 |
| Tipo | guia de troubleshooting |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/troubleshooting/compilation-errors.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`, `PS4-DHW/compilation/troubleshooting.md`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta erros específicos de compilação de homebrews PS4: falhas de clang/lld, problemas de linkagem com ld.lld, erros de create-fself, e problemas com PkgTool.Core/libssl 1.1.

---

## 3. Funcionamento documentado

### 3.1 Erros de compilação conhecidos

Conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` (seção 1B) e `PS4-DHW/compilation/troubleshooting.md`:

| ID do erro | Descrição | Causa provável | Solução | Status | Referência |
|------------|-----------|----------------|---------|--------|------------|
| ERRO-BUILD-01 | PkgTool.Core falha por falta de OpenSSL 1.1 | `No usable version of libssl was found` — sistema host não tem libssl 1.1 no caminho padrão | Exportar `LD_LIBRARY_PATH="/tmp/opencode/ossl11/install/lib:$LD_LIBRARY_PATH"` e `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` | CONTORNADO | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:116-127` |
| ERRO-BUILD-02 | Caminhos com espaços sem aspas no shell | `/home/matheus/Projetos/Ps4 Development` contém espaço; executado sem aspas | Colocar caminhos entre aspas duplas ou usar script `.sh` com aspas corretas | IDENTIFICADO/EVITADO | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:129-140` |
| ERRO-BUILD-03 | Erro de compilação em `sceVideoOutDeleteFlipEvent` | Header OpenOrbis declara `void sceVideoOutDeleteFlipEvent();` sem parâmetros, mas código passa 2 argumentos | Remover chamadas `sceVideoOutDeleteFlipEvent(flipQueue, videoHandle);` de `src/main.cpp` | CORRIGIDO NO CÓDIGO (não recompilado) | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:142-156` |
| ERRO-BUILD-04 | Arquivo objeto antigo residual (`graphics.o`) sendo linkado | `ld.lld Ps4/x64/Debug/*.o` puxa `graphics.o` antigo para dentro do ELF (seção `.gcc_except_table._ZN3LogD2Ev` confirmada via `readelf -l`) | Limpar `Ps4/x64/Debug/` antes de recompilar ou usar diretório de build limpo seguindo o `Makefile` | ABERTO | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:158-173` |
| ERRO-BUILD-05 | Divergência entre Makefile e build_final.sh | Makefile usa `INTDIR=PS4TempMonitor/x64/Debug` e `-pie`; build_final.sh usa `Ps4/x64/Debug` e removeu `-pie` | Padronizar um único fluxo de build limpo seguindo o `Makefile` oficial | ABERTO | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:175-190` |
| ERRO-BUILD-06 | Módulo `sce_module/libSceFios2.prx` ausente | `sce_module/` contém apenas `libc.prx`; exemplo oficial `samples/graphics/sce_module/` tem ambos `libc.prx` + `libSceFios2.prx` | Copiar `libSceFios2.prx` do sample oficial para `sce_module/` e incluí-la no `pkg.gp4` | ABERTO (arquivo localizado em `apps/PS4TempMonitor/sce_module/libSceFios2.prx`) | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:192-205` |

### 3.2 Problemas conhecidos de compilação

| Problema | Descrição | Impacto | Solução |
|----------|-----------|---------|---------|
| `libssl 1.1` ausente | PkgTool.Core depende de libssl 1.1 | Falha no empacotamento .pkg | Configurar `LD_LIBRARY_PATH` com `tools/libssl11/lib` ou `/tmp/opencode/ossl11/install/lib` |
| `LD_LIBRARY_PATH` não configurado | Não inclui `tools/libssl11/lib` | PkgTool.Core não encontra libssl | Exportar `LD_LIBRARY_PATH` no build.sh |
| Conflito C1 (Title ID) | Makefile `BREW99999` vs `param.sfo` `BREW00083` | Metadados inconsistentes no PKG | Usar `BREW00083` como referência |
| Objeto residual no link | `graphics.o` antigo linkado via curinga `*.o` | Binário não determinístico, código obsoleto | Limpar diretório de build antes de compilar |
| Divergência `-pie` vs sem `-pie` | Makefile usa `-pie`; build_final.sh removeu | ELF ET_DYN vs ET_EXEC; create-fself não aceita ET_DYN | Usar `-pie` com `create-fself` oficial (não `make_fself_py3.py`) |

### 3.3 Status do build do PS4TempMonitor

Conforme `docs/reverse-engineering/01-workspace-inventory.md`:
- Build: "Build OK, erros documentados"
- Erros detalhados em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`

### 3.4 Erros de empacotamento relacionados (cross-reference)

| ID do erro | Descrição | Status | Referência |
|------------|-----------|--------|------------|
| ERRO-PKG-01 | `param.sfo` gerado manualmente causou Arithmetic Overflow no `PkgTool.Core` | RESOLVIDO | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:212-228` |
| ERRO-PKG-02 | `make_fself_py3.py` falhou com `ElfError` em ELF `ET_DYN` | CONTORNADO (usando `create-fself` oficial) | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:230-242` |
| ERRO-PKG-03 | Parser Python bugado deu falso positivo de eboot.bin corrompido | PARSER CORRIGIDO; retestar pendente | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:244-265` |
| ERRO-PKG-04 | PKG antigo residual dentro da pasta `src/` | ABERTO | `logs/analysis/log_erros_ps4tempmonitor_20261223.txt:267-277` |

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** O log de erros `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` foi lido integralmente (582 linhas). Todos os ERRO-BUILD-01 a ERRO-BUILD-06 foram preenchidos com causas, sintomas, soluções e status reais, com citações de linha do log. ERRO-PKG-01 a ERRO-PKG-04 também documentados na seção 3.4.

---

## 8. Observações

- O log de erros foi lido integralmente nesta sessão (passo opcional concluído).
- ERRO-BUILD-03 foi corrigido no código (remoção de `sceVideoOutDeleteFlipEvent`) mas ainda não recompilado.
- ERRO-BUILD-04 e ERRO-BUILD-05 permanecem abertos (precisam de limpeza de build e padronização).
- ERRO-BUILD-06: `libSceFios2.prx` foi LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` e nos samples do OpenOrbis (`tools/openorbis/samples/*/sce_module/libSceFios2.prx`). Não está mais ausente.

---

## 9. Pendências

- [ ] Recompilar PS4TempMonitor após correções em `src/main.cpp`
- [ ] Limpar `Ps4/x64/Debug/graphics.o` e `Ps4_fixed.elf` residuais
- [ ] Padronizar fluxo de build (Makefile vs build_final.sh)
- [ ] Remover PKG antigo residual em `src/`

---