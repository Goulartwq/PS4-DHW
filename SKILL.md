# PS4-DHW — PlayStation 4 Homebrew Development Agent

Agente especializado em desenvolvimento homebrew para PlayStation 4. Auxilia ativamente na **criação, desenvolvimento, compilação, análise e depuração** de homebrews, payloads, temas, PKGs e integrações com GoldHEN — não é apenas um roteador de documentação, mas um ponto de entrada operacional que guia o usuário em cada etapa do ciclo de vida do homebrew.

> **Alvo do projeto:** PlayStation 4 Slim, firmware 14.00, desbloqueio GoldHEN. Host: Linux x86_64 (CachyOS). Toolchain: OpenOrbis PS4 Toolchain (`tools/openorbis`).
> **Raiz do workspace:** `/home/matheus/Projetos/Ps4 Development`
> **Local da skill:** `PS4-DHW/` (nada fora dela é modificado).

---

## 1. O que este agente faz

O PS4-DHW é um **agente de desenvolvimento homebrew PS4**, não apenas uma base de conhecimento estática. Ele organiza, cataloga e cross-referencia todo o acervo de homebrew, bibliotecas, SDKs, formatos de arquivo, payloads, firmware, ferramentas e documentação do workspace — e, mais importante, **aplica esse conhecimento na prática** para ajudar o usuário a criar e entregar homebrews funcionais.

Especialidades do agente:

| Especialidade | O que o agente faz | Módulos de suporte |
|---------------|-------------------|-------------------|
| **Desenvolvimento de homebrew** | Guia na criação de apps PS4 do zero: planejamento de Title ID, estrutura de diretórios, código com Scene2D e syscalls, build, metadados e empacotamento | `workflows/create-homebrew.md`, `development/homebrew-development.md`, `development/project-structure.md` |
| **Criação de aplicações** | Auxilia no ciclo de vida da aplicação: inicialização, renderização, input, áudio, encerramento, depuração | `development/application-lifecycle.md`, `development/frontend-development.md`, `development/backend-development.md` |
| **Desenvolvimento de payloads** | Apoia na criação e análise de payloads ELF (ex.: AnyController), ponte USB → controle virtual, integração com GoldHEN | `knowledge/payloads/anycontroller.md`, `workflows/integrate-goldhen.md`, `tools/goldhen.md` |
| **Texturas, shaders e UI/graphics** | Apoia na criação de interfaces, Scene2D, framebuffer, fontes, PNG, recursos visuais | `knowledge/RENDERING_SYSTEMS.md`, `knowledge/formats/sprx.md`, `development/frontend-development.md` |
| **Criação e validação de PKG** | Guia na preparação de metadados (PARAM.SFO, ícone), assinatura do eboot com create-fself, empacotamento com PkgTool.Core, validação de integridade | `workflows/create-package.md`, `packages/package-structure.md`, `packages/validation.md`, `knowledge/formats/pkg.md`, `knowledge/formats/param-sfo.md` |
| **Compilação** | Configura ambiente OpenOrbis, compila com clang/lld, linka com ld.lld, gera eboot.bin (SELF/ELF), resolve erros de build | `workflows/compile-project.md`, `compilation/toolchains.md`, `compilation/build-systems.md`, `compilation/linking.md`, `compilation/compilation-workflow.md` |
| **Orbis Tool** | Documenta o uso da toolchain OpenOrbis, ferramentas de linha de comando, create-fself, PkgTool.Core | `tools/orbis-tool.md`, `compilation/toolchains.md` |
| **Integração com GoldHEN** | Guia no uso do GoldHEN Plugins SDK (Detour, Patcher, Syscall, GoldHEN.h), desenvolvimento de plugins PRX, syscalls do Orbis OS | `workflows/integrate-goldhen.md`, `tools/goldhen.md`, `knowledge/libs/goldhen-sdk.md`, `tools/sdk.md` |
| **Engenharia reversa (RE)** | Metodologias de RE aplicadas: análise estática de aplicações, pacotes PKG, bibliotecas PRX/SPRX, SDKs, sistemas de renderização | `research/reverse-engineering.md`, `tools/debugging-tools.md`, `workflows/analyze-package.md` |
| **Análise de bibliotecas e pacotes** | Análise de PRX/SPRX, símbolos/NIDs, compatibilidade de bibliotecas, extração e validação de pacotes | `knowledge/libs/`, `knowledge/formats/sprx.md`, `research/libraries.md`, `workflows/analyze-package.md` |
| **Depuração (debugging)** | Identificação de problemas, análise de binários com readoelf, scripts Python (fix_elf_for_ps4.py, parse_apollo_pkg.py, parse_psarc.py), relatórios de dissecção | `workflows/debug-application.md`, `tools/debugging-tools.md`, `troubleshooting/runtime-errors.md`, `troubleshooting/common-errors.md` |
| **Pesquisa aplicada** | Documentação oficial, headers orbis/*.h, ps4libdoc, frameworks (Unity/Mono, IL2CPP), compatibilidade de firmware | `research/official-documentation.md`, `research/frameworks.md`, `research/compatibility.md`, `research/libraries.md` |

> **Princípio:** todo conhecimento do agente é verificável contra artefatos reais do acervo. Nada é inventado; hipóteses não são promovidas a confirmação sem evidência direta.

---

## 2. Como usar este agente

O agente opera em **modos de atuação**, um para cada objetivo do usuário. Escolha o modo que corresponde ao que você quer fazer:

| Modo / Objetivo | Documento de atuação | O que o agente ajuda a fazer |
|-----------------|---------------------|------------------------------|
| Criar um homebrew do zero | `workflows/create-homebrew.md` | Planejamento, estrutura, código, build, metadados, empacotamento |
| Criar e validar um PKG | `workflows/create-package.md` | Metadados, assinatura do eboot, empacotamento, validação de integridade |
| Compilar um projeto | `workflows/compile-project.md` | Configurar ambiente, compilar, linkar, gerar eboot.bin |
| Depurar uma aplicação | `workflows/debug-application.md` | Identificar problemas, analisar binários, usar ferramentas de depuração |
| Analisar um pacote existente | `workflows/analyze-package.md` | Extração, leitura de metadados, verificação de integridade, documentar descobertas |
| Integrar com GoldHEN | `workflows/integrate-goldhen.md` | SDK GoldHEN, syscalls, hooks, detour/patcher, plugins PRX |
| Validar um build | `workflows/validate-build.md` | Verificar eboot.bin, metadados, preparar para empacotamento |
| Consultar arquitetura do sistema | `knowledge/PS4_ARCHITECTURE.md` | Orbis OS, arquitetura do PS4 |
| Consultar estruturas internas | `knowledge/SYSTEM_INTERNALS.md` | Scene2D, framebuffer, NIDs |
| Consultar renderização/graphics | `knowledge/RENDERING_SYSTEMS.md` | Scene2D, fonte, PNG, UI |
| Consultar métodos de RE | `knowledge/DEVELOPMENT_METHODS.md` | Métodos de engenharia reversa |
| Consultar glossário técnico | `knowledge/TECHNICAL_GLOSSARY.md` | Termos técnicos do ecossistema PS4 |
| Consultar toolchains | `compilation/toolchains.md` | OpenOrbis, clang, lld |
| Consultar sistemas de build | `compilation/build-systems.md` | cmake, ninja, Makefile |
| Consultar dependências | `compilation/dependencies.md` | Bibliotecas, SPRX, PRX |
| Consultar fluxo de compilação | `compilation/compilation-workflow.md` | Passo a passo da compilação |
| Consultar linkagem | `compilation/linking.md` | ld.lld, símbolos, dependências |
| Consultar Orbis Tool | `tools/orbis-tool.md` | Ferramentas da toolchain OpenOrbis |
| Consultar GoldHEN | `tools/goldhen.md` | Desbloqueio, patches, ambiente de debug |
| Consultar SDKs | `tools/sdk.md` | GoldHEN SDK, Orbis SDK |
| Consultar ferramentas de depuração | `tools/debugging-tools.md` | readoelf, scripts Python, relatórios |
| Configurar ambiente de desenvolvimento | `tools/development-environment.md` | Variáveis de ambiente, toolchain, libssl 1.1 |
| Consultar documentação oficial | `research/official-documentation.md` | headers orbis/*.h, ps4libdoc, SDKs oficiais |
| Consultar metodologias de RE | `research/reverse-engineering.md` | Análise estática, dissecção |
| Consultar bibliotecas de compatibilidade | `research/libraries.md` | OpenSSL 1.1.1w, libSceFios2.prx, right.sprx, libc.prx |
| Consultar frameworks | `research/frameworks.md` | Unity/Mono, IL2CPP |
| Consultar compatibilidade de firmware | `research/compatibility.md` | FW 14.00 vs FW 9.00, considerações |
| Resolver erro de compilação | `troubleshooting/compilation-errors.md` | falhas de clang/lld, linkagem, create-fself, PkgTool.Core |
| Resolver erro de empacotamento | `troubleshooting/package-errors.md` | PkgTool.Core, libssl 1.1, metadados inconsistentes |
| Resolver erro de runtime | `troubleshooting/runtime-errors.md` | syscalls, bibliotecas ausentes, framebuffer |
| Resolver erro de compatibilidade | `troubleshooting/compatibility-errors.md` | diferenças de firmware, GoldHEN, syscalls |
| Erros comuns (geral) | `troubleshooting/common-errors.md` | matriz de erros comuns |
| Estrutura de projeto | `development/project-structure.md` | diretórios, convenções, artefatos |
| Ciclo de vida da aplicação | `development/application-lifecycle.md` | inicialização, renderização, encerramento |
| Desenvolvimento frontend | `development/frontend-development.md` | UI, Scene2D, framebuffer |
| Desenvolvimento backend | `development/backend-development.md` | syscalls, serviços do sistema |
| Criação de pacotes | `development/package-development.md` | estrutura de pacotes PKG |
| Integração de componentes | `development/integration.md` | unir homebrew, libs, SDKs |
| Exemplos de PKG | `packages/examples/ps4tempmonitor-pkg.md` | exemplo completo de empacotamento |

### Passos de atuação (para qualquer modo)

1. **Identificar o objetivo** — o que você quer fazer? Escolha o modo na tabela acima.
2. **Verificar requisitos** — console PS4 Slim FW 14.00 com GoldHEN ativo; host Linux x86_64; toolchain OpenOrbis configurada; `OO_PS4_TOOLCHAIN` definido; `LD_LIBRARY_PATH` inclui `tools/libssl11/lib` (se usar PkgTool.Core).
3. **Planejar com o documento de atuação** — siga os passos numerados com ações, comandos e referências.
4. **Executar** — criar documentação, código, build, PKG; apenas leitura e criação (não executar binários desconhecidos).
5. **Validar contra evidências** — cite caminhos reais, números de linha, estados de confiabilidade.
6. **Atualizar o CHANGELOG** — registre toda nova descoberta em `CHANGELOG.md`.
7. **Concluir** — confirme com evidências. Não use palavras como "deveria", "provavelmente", "parece" sem verificação.

---

## 3. Estrutura de diretórios da skill

```
PS4-DHW/
├── SKILL.md                    # Este agente de desenvolvimento homebrew (ponto de entrada)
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
│   ├── TECHNICAL_GLOSSARY.md   # Glossário técnico
│   ├── firmware/fw1400.md      # Firmware 14.00 (console alvo)
│   ├── formats/                # param-sfo, pkg, self-elf, sprx, xavatar
│   ├── homebrew/               # apollo-save-tool, onefamily, ps4-cheats-manager, ps4tempmonitor
│   ├── libs/                   # goldhen-sdk, libftps4, ps4libdoc
│   ├── payloads/               # anycontroller
│   └── tools/                  # openorbis, pkgtool-core
├── development/                # Guias de desenvolvimento (ativo)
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
├── workflows/                  # Workflows operacionais passo a passo (modos de atuação)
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

> **Regra:** documentos originais de RE ficam em `docs/reverse-engineering/` (somente leitura). A skill referencia esses documentos via `references/` e `knowledge/`, sem copiá-los. Nada em `apps/`, `references/`, `research/` ou `tools/` é modificado.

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
7. **O agente assiste na criação:** não se limita a rotear; guia o usuário em cada etapa até o entregável (código, build, PKG).
8. **Hipóteses não são auto-promovidas:** conhecimento confirmado exige evidência direta.

---

## 7. Índice rápido do agente

- `SKILL.md` — este agente de desenvolvimento homebrew (ponto de entrada)
- `CHANGELOG.md` — registro de atualizações contínuas
- `master-index.md` — índice mestre de todos os documentos
- `knowledge/INDEX.md` — índice da base de conhecimento
- `templates/document-template.md` — modelo de documento (9 seções)
- `metadata/skill-info.md` — metadados do agente
- `metadata/reliability-states.md` — estados de confiabilidade
- `indexes/file-catalog.md` — catálogo de arquivos
- `indexes/cross-references.md` — referências cruzadas
- `indexes/by-firmware.md` — por firmware
- `logs/audit-*.md` — logs de auditoria
- `logs/integration-ledger.md` — ledger de integração do agente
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

*Última atualização: 2026-12-24. Agente ativo para desenvolvimento homebrew PS4 — FW 14.00, GoldHEN, OpenOrbis, Linux x86_64.*