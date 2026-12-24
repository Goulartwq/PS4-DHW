# Métodos de Desenvolvimento e Reverse Engineering

Documento de referência sobre as metodologias de RE, análise de binário e extração de PKG aplicadas no workspace.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Métodos de Desenvolvimento e Reverse Engineering PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `docs/reverse-engineering/`, `scripts/`, `logs/analysis/` |
| Fonte / autor | OpenCode Superpowers Agent (leitura estática de relatórios de RE e scripts do workspace) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta as metodologias usadas para engenharia reversa, análise de aplicações, pacotes, bibliotecas e sistemas de renderização no workspace. Baseado nos 7 arquivos de `docs/reverse-engineering/` (inventário, arquitetura, aplicações, pacotes/libs, UI/rendering, relatório consolidado, README) e nos 5 relatórios de `logs/analysis/`.

---

## 3. Funcionamento documentado

### 3.1 Metodologia de RE aplicada

Conforme `docs/reverse-engineering/README.md` e `06-consolidated-report.md`:

1. **Leitura estática apenas**: nenhum arquivo fora de `docs/reverse-engineering/` foi modificado, deletado ou sobrescrito
2. **Nenhum binário desconhecido executado**
3. **Toda afirmação cita caminhos** e, quando aplicável, números de linha dos documentos de origem
4. **Estados de confiabilidade**: CONFIRMADO, PARCIAL, NÃO VERIFICADO, HIPÓTESE, DESCONHECIDO

### 3.2 Análise de aplicações

- Leitura estática de `apps/` para identificar homebrews
- Documentação de Title ID, Content ID, syscalls usadas, formato de saída
- Identificação de conflitos (Title ID, `eboot.bin` duplicado, `uroot/` equivocado)

### 3.3 Análise de pacotes e bibliotecas

- Contagem de 65 PKGs via `find`
- Identificação de 173 PRX/SPRX
- Catalogação de 4 SDKs (OpenOrbis, GoldHEN Plugins SDK, libftps4, ps4libdoc)
- OpenSSL 1.1.1w como biblioteca de compatibilidade para PkgTool.Core
- 5 scripts Python de análise, patch e empacotamento

### 3.4 Análise de UI/rendering

- Engenharia reversa da classe Scene2D (`apps/_common/graphics.h`, `graphics.cpp`)
- Documentação de framebuffer, fonte 5x7, PNG, pipeline de rendering
- Identificação de `GRAPHICS_USES_FONT` definido mas não usado
- Identificação de `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C)

### 3.5 Relatórios de análise (`logs/analysis/`)

5 relatórios de dissecção:
1. OneFamily
2. Cheats Manager
3. Erros PS4TempMonitor
4. Apollo Save Tool
5. Apollo Temperatura

---

## 4. Requisitos

- Apenas leitura de arquivos existentes no workspace
- Nenhuma dependência externa além do sistema de arquivos Linux
- Nenhum binário ou script desconhecido executado

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | Sem documentação oficial da Sony no acervo; sem execução de binários |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/01-workspace-inventory.md` — inventário recursivo
- `docs/reverse-engineering/02-workspace-architecture.mmd` — diagrama de arquitetura
- `docs/reverse-engineering/03-applications.md` — análise de aplicações
- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de pacotes/libs
- `docs/reverse-engineering/05-ui-rendering.md` — UI/rendering
- `docs/reverse-engineering/06-consolidated-report.md` — relatório consolidado (19 estados E1-E19)
- `docs/reverse-engineering/README.md` — índice do diretório RE
- `logs/analysis/` — 5 relatórios de dissecção
- `scripts/` — 5 utilitários Python

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todas as metodologias são documentadas nos próprios arquivos de `docs/reverse-engineering/`, com regras explícitas (leitura apenas, sem execução de binários, citações de caminhos e linhas).

---

## 8. Observações

- O relatório consolidado (`06-consolidated-report.md`) aplica 19 estados de confiabilidade (E1-E19) a afirmações do workspace.
- Hipóteses não são auto-promovidas a conhecimento confirmado (regra do plano de integração).
- Conteúdo fictício não é inserido; todos os dados vêm do acervo ou relatórios existentes.

---

## 9. Pendências

- [ ] Documentar syscalls específicas do Orbis OS
- [ ] Criar guia passo a passo de engenharia reversa para novos artefatos
- [ ] Adicionar exemplos de uso dos scripts em `scripts/`

---