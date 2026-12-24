# Ambiente de Desenvolvimento PS4

Documento de referência sobre configuração do ambiente de desenvolvimento: variáveis de ambiente, caminhos, LD_LIBRARY_PATH, DOTNET, e requisitos do host.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Ambiente de Desenvolvimento PS4 |
| Tipo | guia de configuração |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/tools/development-environment.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `AGENTS.md`, `apps/PS4TempMonitor/build.sh`, `docs/reverse-engineering/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta a configuração do ambiente de desenvolvimento para homebrew PS4: variáveis de ambiente, caminhos da toolchain, LD_LIBRARY_PATH para libssl 1.1, e requisitos do host Linux.

---

## 3. Funcionamento documentado

### 3.1 Variáveis de ambiente

Conforme `AGENTS.md` e `apps/PS4TempMonitor/build.sh`:

| Variável | Valor exemplo | Propósito |
|----------|---------------|-----------|
| `OO_PS4_TOOLCHAIN` | `/home/matheus/Projetos/Ps4 Development/tools/openorbis` | Caminho para a toolchain OpenOrbis |
| `LD_LIBRARY_PATH` | Inclui `tools/libssl11/lib` | Para PkgTool.Core encontrar libssl 1.1 |

### 3.2 Configuração de ambiente (exemplo)

```bash
export OO_PS4_TOOLCHAIN="/home/matheus/Projetos/Ps4 Development/tools/openorbis"
export LD_LIBRARY_PATH="$LD_LIBRARY_PATH:/home/matheus/Projetos/Ps4 Development/tools/libssl11/lib"
```

### 3.3 Requisitos do host

| Requisito | Valor | Fonte |
|-----------|-------|-------|
| Sistema operacional | Linux x86_64 (CachyOS) | `AGENTS.md` |
| Toolchain | OpenOrbis PS4 Toolchain | `tools/openorbis/` |
| libssl 1.1 | Para PkgTool.Core | `tools/libssl11/lib` |
| Build system | cmake, ninja | OpenOrbis toolchain |

### 3.4 Build do PS4TempMonitor (referência)

Conforme `apps/PS4TempMonitor/build.sh`:

1. Exporta `OO_PS4_TOOLCHAIN` e `LD_LIBRARY_PATH`
2. Executa compilação com OpenOrbis toolchain
3. Gera `dist/eboot.bin`
4. Se PkgTool.Core estiver funcional, gera `.pkg`

---

## 4. Requisitos

- Host: Linux x86_64
- Toolchain: OpenOrbis PS4 Toolchain (`tools/openorbis/`)
- libssl 1.1: `tools/libssl11/lib` (para PkgTool.Core)
- Variáveis de ambiente: `OO_PS4_TOOLCHAIN`, `LD_LIBRARY_PATH`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | `LD_LIBRARY_PATH` deve incluir `tools/libssl11/lib` para PkgTool.Core |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `AGENTS.md` — convenções de build e variáveis de ambiente do workspace
- `apps/PS4TempMonitor/build.sh` — script de build com export de variáveis
- `tools/openorbis/` — OpenOrbis PS4 Toolchain
- `tools/libssl11/lib` — libssl 1.1 para PkgTool.Core
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário da toolchain
- `docs/reverse-engineering/02-workspace-architecture.mmd` — pipeline de build

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Variáveis de ambiente (`OO_PS4_TOOLCHAIN`, `LD_LIBRARY_PATH`) confirmadas em `AGENTS.md` e `apps/PS4TempMonitor/build.sh`. Caminhos da toolchain e libssl 1.1 confirmados na estrutura de diretórios do workspace.

---

## 8. Observações

- O `build.sh` do PS4TempMonitor já exporta `LD_LIBRARY_PATH` quando `tools/libssl11/lib` existe (conforme AGENTS.md).
- Solução para libssl 1.1 registrada em `logs/analysis/log_erros_ps4tempmonitor_20261223.txt`.
- Workspace não é um repositório git.

---

## 9. Pendências

- [ ] Documentar instruções de instalação da toolchain OpenOrbis
- [ ] Documentar configuração completa do ambiente (IDE, editor, etc.)
- [ ] Verificar se .NET runtime é necessário para PkgTool.Core
- [ ] Criar script de configuração automática do ambiente

---