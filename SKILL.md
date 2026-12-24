# PS4-DHW — PlayStation 4 Documentation & Homebrew

Skill modular, reutilizável e de código aberto (OpenCode) que cria uma infraestrutura de conhecimento **buscável e verificável** para o ecossistema PS4, organizada como um **roteador inteligente** que direciona o usuário para os módulos operacionais relevantes, sem conter toda a documentação nele.

> **Alvo do projeto:** PlayStation 4 Slim, firmware 14.00, desbloqueio GoldHEN. Host: Linux x86_64 (CachyOS). Toolchain: OpenOrbis PS4 Toolchain (`tools/openorbis`).
> **Raiz do workspace:** `/home/matheus/Projetos/Ps4 Development`
> **Local da skill:** `PS4-DHW/` (nada fora dela é modificado).

---

## 1. O que esta skill faz

A PS4-DHW organiza, cataloga e cross-referencia todo o acervo de homebrew, bibliotecas, SDKs, formatos de arquivo, payloads, firmware, ferramentas e documentação do workspace em arquivos Markdown locais. É uma base de conhecimento **offline, leve e não destrutiva**:

- **Não modifica nada** em `apps/`, `references/`, `research/` ou `tools/`.
- **Não executa** binários ou scripts desconhecidos.
- **Não faz dedup automática** — duplicatas são catalogadas, nunca apagadas.
- **Não inventa conteúdo** — todo dado vem de leitura estática de arquivos existentes ou de relatórios de análise já produzidos.
- **SKILL.md é um roteador, não um repositório** — aponta para os módulos certos, não contém toda a documentação.

---

## 2. Como usar esta skill como roteador inteligente

O SKILL.md funciona em 7 passos. Siga esta ordem para qualquer consulta ou tarefa:

### Passo 1 — Identificar o objetivo

Pergunte ao usuário (ou determine pelo contexto): o que ele quer fazer?

| Objetivo do usuário | Módulo relevante |
|---------------------|------------------|
| Criar um homebrew do zero | `workflows/create-homebrew.md` |
| Criar e validar um PKG | `workflows/create-package.md` |
| Compilar um projeto | `workflows/compile-project.md` |
| Depurar uma aplicação | `workflows/debug-application.md` |
| Analisar um pacote existente | `workflows/analyze-package.md` |
| Integrar com GoldHEN | `workflows/integrate-goldhen.md` |
| Validar um build | `workflows/validate-build.md` |
| Consultar arquitetura do sistema | `knowledge/PS4_ARCHITECTURE.md` |
| Consultar estruturas internas | `knowledge/SYSTEM_INTERNALS.md` |
| Consultar aplicações do acervo | `knowledge/APPLICATION_ANALYSIS.md` |
| Consultar pacotes PKG | `knowledge/PACKAGE_ANALYSIS.md` |
| Consultar sistemas de renderização | `knowledge/RENDERING_SYSTEMS.md` |
| Consultar métodos de RE | `knowledge/DEVELOPMENT_METHODS.md` |
| Consultar glossário técnico | `knowledge/TECHNICAL_GLOSSARY.md` |
| Consultar toolchains | `compilation/toolchains.md` |
| Consultar sistemas de build | `compilation/build-systems.md` |
| Consultar dependências | `compilation/dependencies.md` |
| Consultar fluxo de compilação | `compilation/compilation-workflow.md` |
| Consultar linkagem | `compilation/linking.md` |
| Consultar Orbis Tool | `tools/orbis-tool.md` |
| Consultar GoldHEN | `tools/goldhen.md` |
| Consultar SDKs | `tools/sdk.md` |
| Consultar ferramentas de depuração | `tools/debugging-tools.md` |
| Configurar ambiente | `tools/development-environment.md` |
| Consultar documentação oficial | `research/official-documentation.md` |
| Consultar metodologias de RE | `research/reverse-engineering.md` |
| Consultar bibliotecas de compatibilidade | `research/libraries.md` |
| Consultar frameworks | `research/frameworks.md` |
| Consultar compatibilidade de firmware | `research/compatibility.md` |
| Resolver erro de compilação | `troubleshooting/compilation-errors.md` |
| Resolver erro de empacotamento | `troubleshooting/package-errors.md` |
| Resolver erro de runtime | `troubleshooting/runtime-errors.md` |
| Resolver erro de compatibilidade | `troubleshooting/compatibility-errors.md` |
| Erros comuns (geral) | `troubleshooting/common-errors.md` |
| Estrutura de projeto | `development/project-structure.md` |
| Ciclo de vida da aplicação | `development/application-lifecycle.md` |
| Desenvolvimento frontend | `development/frontend-development.md` |
| Desenvolvimento backend | `development/backend-development.md` |
| Criação de pacotes | `development/package-development.md` |
| Integração de componentes | `development/integration.md` |
| Exemplos de PKG | `packages/examples/ps4tempmonitor-pkg.md` |
| Índice de knowledge | `knowledge/INDEX.md` |
| Índice mestre da skill | `master-index.md` |

### Passo 2 — Verificar requisitos

Antes de prosseguir, confirme:

- [ ] Console: PS4 Slim, FW 14.00, GoldHEN ativo
- [ ] Host: Linux x86_64, toolchain OpenOrbis configurada
- [ ] `OO_PS4_TOOLCHAIN` definido
- [ ] `LD_LIBRARY_PATH` inclui `tools/libssl11/lib` (se usar PkgTool.Core)
- [ ] Nenhum binário desconhecido será executado

### Passo 3 — Planejar com base nos workflows

Use o documento de `workflows/` correspondente ao objetivo. Cada workflow tem:

- Passos numerados com ações, comandos e referências
- Requisitos necessários
- Compatibilidade e limitações conhecidas
- Links para documentos de `knowledge/`, `compilation/`, `packages/`, `tools/`

### Passo 4 — Executar (apenas leitura e criação de documentação)

Ações permitidas:
- Ler arquivos existentes no workspace (não executar binários desconhecidos)
- Criar novos documentos em `PS4-DHW/` (seguindo o template de 9 seções)
- Atualizar índices (`master-index.md`, `indexes/cross-references.md`)
- Registrar sessão em `logs/audit-YYYYMMDD.md`

Ações proibidas:
- Modificar arquivos em `apps/`, `references/`, `research/` ou `tools/`
- Executar binários ou scripts desconhecidos
- Fazer dedup automática
- Inserir conteúdo fictício

### Passo 5 — Validar contra evidências

Toda afirmação deve ser verificável:
- Cite caminhos de arquivos reais no workspace
- Quando aplicável, cite números de linha
- Use estados de confiabilidade (`CONFIRMADO`, `PARCIAL`, `NÃO VERIFICADO`, `HIPÓTESE`, `DESCONHECIDO`)
- Hipóteses não são auto-promovidas a conhecimento confirmado

### Passo 6 — Atualizar o CHANGELOG

Registre toda nova descoberta ou alteração em `CHANGELOG.md` com:
- Data
- Fonte (caminho do arquivo ou relatório)
- Tecnologia
- Descrição
- Evidência (caminho + linha)
- Nível de confiança
- Aplicabilidade

### Passo 7 — Concluir

Confirme ao usuário que a tarefa foi concluída com evidências. Não use palavras como "deveria", "provavelmente", "parece" sem verificação.

---

## 3. Estrutura de diretórios da skill

```
PS4-DHW/
├── SKILL.md                    # Este roteador inteligente (ponto de entrada)
├── CHANGELOG.md                # Registro de atualizações contínuas
├── master-index.md             # Índice mestre navegável
├── knowledge/                  # Base de conhecimento (documentos de referência)
│   ├── INDEX.md                # Índice de todos os documentos de knowledge
│   ├── PS4_ARCHITECTURE.md     # Arquitetura do sistema PS4 (Orbis OS)
│   ├── SYSTEM_INTERNALS.md     # Estruturas internas (Scene2D, framebuffer, NIDs)
│   ├── APPLICATION_ANALYSIS.md # Análise de aplicações (8 apps, confiabilidade)
│   ├── PACKAGE_ANALYSIS.md     # Análise de pacotes PKG
│   ├── RENDERING_SYSTEMS.md    # Sistemas de renderização (Scene2D, fonte, PNG)
│   ├── DEVELOPMENT_METHODS.md  # Métodos de RE e desenvolvimento
│   └── TECHNICAL_GLOSSARY.md   # Glossário técnico
├── development/                # Guias de desenvolvimento
│   ├── homebrew-development.md
│   ├── project-structure.md
│   ├── application-lifecycle.md
│   ├── frontend-development.md
│   ├── backend-development.md
│   ├── package-development.md
│   └── integration.md
├── packages/                   # Documentos de pacotes PKG
│   ├── package-structure.md
│   ├── package-metadata.md
│   ├── package-resources.md
│   ├── packaging-workflow.md
│   ├── validation.md
│   └── examples/
│       └── ps4tempmonitor-pkg.md
├── compilation/                # Documentos de compilação
│   ├── toolchains.md
│   ├── build-systems.md
│   ├── dependencies.md
│   ├── compilation-workflow.md
│   ├── linking.md
│   └── troubleshooting.md
├── tools/                      # Documentos de ferramentas
│   ├── orbis-tool.md
│   ├── goldhen.md
│   ├── sdk.md
│   ├── debugging-tools.md
│   └── development-environment.md
├── research/                   # Pesquisa e documentação de referência
│   ├── official-documentation.md
│   ├── reverse-engineering.md
│   ├── libraries.md
│   ├── frameworks.md
│   └── compatibility.md
├── workflows/                  # Workflows operacionais passo a passo
│   ├── create-homebrew.md
│   ├── create-package.md
│   ├── compile-project.md
│   ├── debug-application.md
│   ├── analyze-package.md
│   ├── integrate-goldhen.md
│   └── validate-build.md
├── troubleshooting/            # Guias de solução de problemas
│   ├── common-errors.md
│   ├── compilation-errors.md
│   ├── package-errors.md
│   ├── runtime-errors.md
│   └── compatibility-errors.md
├── references/                 # Links para documentos RE existentes (sem cópia)
│   ├── architecture/index.md
│   ├── packages/index.md
│   ├── applications/index.md
│   ├── diagrams/index.md
│   └── reverse-engineering/index.md
├── indexes/                    # Índices de busca e referência cruzada
│   ├── file-catalog.md
│   ├── cross-references.md
│   └── by-firmware.md
├── templates/                  # Templates padronizados
│   └── document-template.md
├── logs/                       # Logs de auditoria
│   ├── audit-20261224.md
│   └── integration-ledger.md
└── metadata/                   # Metadados da skill
    ├── skill-info.md
    └── reliability-states.md
```

> **Regra:** documentos originais de RE ficam em `docs/reverse-engineering/` (somente leitura). A skill referencia esses documentos via `references/` e `knowledge/`, sem copiá-los.

---

## 4. Template obrigatório para novos documentos

Todo documento novo em `knowledge/`, `development/`, `packages/`, `compilation/`, `tools/`, `research/`, `workflows/` ou `troubleshooting/` deve seguir o template em `templates/document-template.md` com exatamente estas 9 seções:

1. **Identificação** — nome, tipo, título ID, content ID, caminho, fonte, licença, data, auditor por.
2. **Descrição** — o que é, para que serve.
3. **Funcionamento documentado** — como funciona, fluxo, APIs/syscalls, estruturas de memória.
4. **Requisitos** — firmware, GoldHEN, dependências, permissões.
5. **Compatibilidade** — firmware suportado, console testado, limitações, incompatibilidades.
6. **Referências** — caminhos no workspace que servem de fonte.
7. **Confiabilidade** — estado (CONFIRMADO/PARC/NÃO_VERIF/HIPÓ/DESCON) + justificativa.
8. **Observações** — notas, conflitos, duplicatas.
9. **Pendências** — o que falta verificar ou documentar.

---

## 5. Estados de confiabilidade

Definidos em `metadata/reliability-states.md`:

| Estado | Significado |
|--------|-------------|
| `CONFIRMADO` | Verificado diretamente contra um artefato real do acervo |
| `PARCIAL` | Parte verificada, parte ausente ou inacessível |
| `NÃO VERIFICADO` | Não há evidência direta no acervo |
| `HIPÓTESE` | Inferência não comprovada |
| `DESCONHECIDO` | Sem informação suficiente |

---

## 6. Regras de ouro (nunca quebrar)

1. **Não modificar originais:** nada em `apps/`, `references/`, `research/` ou `tools/` é alterado, movido ou apagado.
2. **Não executar o desconhecido:** binários e scripts do acervo não são executados; apenas lidos estaticamente.
3. **Sem dedup automática:** arquivos duplicados são listados com hash, nunca removidos.
4. **Sem conteúdo fictício:** não se inventa função, API, hash ou comportamento que não esteja em um artefato ou relatório existente.
5. **Um documento por entidade:** cada homebrew, lib, formato, payload, firmware ou tool ganha seu próprio arquivo.
6. **Cada doc usa o template:** as 9 seções são obrigatórias, mesmo que a resposta seja "Não informado".
7. **SKILL.md é roteador, não repositório:** não contém toda a documentação; aponta para os módulos certos.
8. **Hipóteses não são auto-promovidas:** conhecimento confirmado exige evidência direta.

---

## 7. Índice rápido da skill

- `SKILL.md` — este roteador inteligente (ponto de entrada)
- `CHANGELOG.md` — registro de atualizações contínuas
- `master-index.md` — índice mestre de todos os documentos
- `knowledge/INDEX.md` — índice da base de conhecimento
- `templates/document-template.md` — modelo de documento (9 seções)
- `metadata/skill-info.md` — metadados da skill
- `metadata/reliability-states.md` — estados de confiabilidade
- `indexes/file-catalog.md` — catálogo de arquivos
- `indexes/cross-references.md` — referências cruzadas
- `indexes/by-firmware.md` — por firmware
- `logs/audit-*.md` — logs de auditoria
- `logs/integration-ledger.md` — ledger de integração da skill
- `knowledge/`, `development/`, `packages/`, `compilation/`, `tools/`, `research/`, `workflows/`, `troubleshooting/` — módulos operacionais
- `references/` — links para documentos RE existentes (sem cópia)
- `docs/reverse-engineering/` — documentos de RE originais (somente leitura)

---

## 8. Registro de atualizações (CHANGELOG)

Toda nova descoberta, alteração de documento ou correção deve ser registrada em `CHANGELOG.md` com o formato:

```
## [YYYY-MM-DD] — Descrição resumida

- **Data:** YYYY-MM-DD
- **Fonte:** caminho/do/arquivo ou relatório
- **Tecnologia:** PS4 / OpenOrbis / GoldHEN / etc.
- **Descrição:** o que foi adicionado, alterado ou corrigido
- **Evidência:** caminho do arquivo (+ número da linha, se aplicável)
- **Confiança:** CONFIRMADO / PARCIAL / NÃO_VERIF / HIPÓTESE / DESCONHECIDO
- **Aplicabilidade:** FW 14.00 / PS4 Slim / etc.
```

---

## 9. Conflitos e lacunas conhecidos

### Conflitos documentados

| ID | Conflito | Onde documentado |
|----|----------|------------------|
| C1 | Title ID: Makefile `BREW99999` vs `param.sfo` `BREW00083` | `docs/reverse-engineering/03-applications.md:46-57`, `06-consolidated-report.md:4.1` |
| C2 | `extracted/uroot/` é LAPY20006 (PS4 Temperature), não Apollo | DOSSIER seção 10.3, `03-applications.md:448-471` |
| C3 | `eboot.bin` duplicado (raiz vs dist) | `01-workspace-inventory.md:53-54` |
| C4 | Múltiplos temas `TITLE_ID` `CUSA17416` (Persona 5 Royal) | `DOSSEI_PACK_DOC.md` |
| C5 | Imagens similares (`circle_loading`, `trp_gold`) entre Cheat Manager e Apollo | Docs de knowledge |

### Lacunas técnicas (pendentes)

| ID | Lacuna | Por que importa |
|----|--------|-----------------|
| L8 | NIDs de syscalls PS4 não catalogados como referência técnica | Necessário para desenvolvimento e depuração |
| L7 | Detalhes internos do `graphics.cpp` não integrados ao `knowledge/` | Necessário para compreensão completa do Scene2D |
| — | `libSceFios2.prx` LOCALIZADA em `apps/PS4TempMonitor/sce_module/libSceFios2.prx` (52816 bytes, conforme `logs/analysis/log_erros_ps4tempmonitor_20261223.txt` seção 1C) | Não afeta mais dependências de runtime |

---

*Última atualização: 2026-12-24. Workspace não é um repositório git.*