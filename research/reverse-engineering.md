# Reverse Engineering PS4 — Metodologias Aplicadas

Documento de referência sobre metodologias de engenharia reversa aplicadas no workspace: análise de aplicações, pacotes, bibliotecas, UI/rendering, e relatório consolidado.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Reverse Engineering PS4 — Metodologias Aplicadas |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/research/reverse-engineering.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/`, `logs/analysis/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta as metodologias de engenharia reversa aplicadas no workspace: análise estática de aplicações homebrew, pacotes PKG, bibliotecas PRX/SPRX, SDKs, e sistemas de renderização. Baseado nos 7 arquivos de `docs/reverse-engineering/` e nos 5 relatórios de `logs/analysis/`.

---

## 3. Funcionamento documentado

### 3.1 Regras de RE aplicadas

Conforme `docs/reverse-engineering/README.md`:

1. **Leitura estática apenas**: nenhum arquivo fora de `docs/reverse-engineering/` foi modificado, deletado ou sobrescrito
2. **Nenhum binário desconhecido executado**
3. **Toda afirmação cita caminhos** e, quando aplicável, números de linha dos documentos de origem
4. **Estados de confiabilidade**: CONFIRMADO, PARCIAL, NÃO VERIFICADO, HIPÓTESE, DESCONHECIDO

### 3.2 Arquivos de RE produzidos

| Arquivo | Conteúdo | Agente |
|---------|----------|--------|
| `01-workspace-inventory.md` | Inventário recursivo (467 apps, 65 PKGs, 173 PRX/SPRX) | RE Agent |
| `02-workspace-architecture.mmd` | Diagrama Mermaid: layout + pipeline de build | RE Agent |
| `03-applications.md` | Análise de 8 aplicações com confiabilidade | RE Agent 2 |
| `04-packages-libraries.md` | Catálogo: 65 PKGs, 173 PRX/SPRX, 4 SDKs, OpenSSL, 5 scripts | RE Agent |
| `05-ui-rendering.md` | Scene2D, framebuffer, fonte 5x7, PNG, pipeline | RE Agent |
| `06-consolidated-report.md` | Matriz cruzada, 19 estados E1-E19, problemas, evidências | RE Agent 5 |
| `README.md` | Índice do diretório | RE Agent 5 |

### 3.3 Relatórios de dissecção (`logs/analysis/`)

| Relatório | Assunto | Propósito |
|-----------|---------|-----------|
| OneFamily | Análise de homebrew duplo | Dissecção de aplicação |
| Cheats Manager | Análise de PKG criptografado | Análise de package |
| Erros PS4TempMonitor | Log de erros de build | Diagnóstico de compilação |
| Apollo Save Tool | Análise de PKG | Dissecção de package |
| Apollo Temperatura | Análise de temperatura | Análise específica |

### 3.4 Conflitos identificados (RE)

| ID | Conflito | Onde documentado |
|----|----------|------------------|
| C1 | Title ID: Makefile `BREW99999` vs `param.sfo` `BREW00083` | `03-applications.md:46-57`, `06-consolidated-report.md:4.1` |
| C2 | `extracted/uroot/` é LAPY20006 (PS4 Temperature), não Apollo | DOSSIER seção 10.3, `03-applications.md:448-471` |
| C3 | `eboot.bin` duplicado (raiz vs dist) | `01-workspace-inventory.md:53-54` |
| C4 | Múltiplos temas `TITLE_ID` `CUSA17416` (Persona 5 Royal) | `DOSSEI_PACK_DOC.md` |
| C5 | Imagens similares (`circle_loading`, `trp_gold`) entre Cheat Manager e Apollo | Ambos os docs de knowledge |

### 3.5 Hipóteses vs conhecimento confirmado

- Hipóteses não são auto-promovidas a conhecimento confirmado (regra do plano de integração).
- Cada afirmação recebe um selo de confiabilidade com justificativa baseada em evidências.

---

## 4. Requisitos

- Apenas leitura de arquivos existentes no workspace
- Nenhum binário ou script desconhecido executado
- Estados de confiabilidade definidos em `metadata/reliability-states.md`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 (console alvo) |
| Console testado | PS4 Slim |
| Limitações conhecidas | Sem documentação oficial da Sony; sem execução de binários |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `docs/reverse-engineering/README.md` — índice do diretório RE
- `docs/reverse-engineering/01-workspace-inventory.md` — inventário recursivo
- `docs/reverse-engineering/02-workspace-architecture.mmd` — diagrama de arquitetura
- `docs/reverse-engineering/03-applications.md` — análise de aplicações
- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de pacotes/libs
- `docs/reverse-engineering/05-ui-rendering.md` — UI/rendering
- `docs/reverse-engineering/06-consolidated-report.md` — relatório consolidado (E1-E19)
- `logs/analysis/` — 5 relatórios de dissecção
- `PS4-DHW/knowledge/DEVELOPMENT_METHODS.md` — métodos de RE

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Todas as metodologias são documentadas nos próprios arquivos de `docs/reverse-engineering/` com regras explícicas (leitura apenas, sem execução de binários, citações de caminhos e linhas). 19 estados de confiabilidade (E1-E19) aplicados em `06-consolidated-report.md`.

---

## 8. Observações

- O relatório consolidado aplica 19 estados (E1-E19) a afirmações do workspace.
- Conflitos C1-C5 documentados com caminhos e números de linha.
- Conteúdo fictício não é inserido; todos os dados vêm do acervo ou relatórios existentes.

---

## 9. Pendências

- [ ] Documentar syscalls específicas do Orbis OS usadas em cada aplicação
- [ ] Criar guia passo a passo de engenharia reversa para novos artefatos
- [ ] Documentar uso dos 5 scripts de RE em `scripts/`
- [ ] Expandir catálogo de NIDs de syscalls

---