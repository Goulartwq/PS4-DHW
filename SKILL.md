# PS4-DHW — PlayStation 4 Homebrew Development Agent

Agente especializado em desenvolvimento homebrew para PlayStation 4. Auxilia ativamente na **criação, desenvolvimento, compilação, análise e depuração** de homebrews, payloads, temas, PKGs e integrações com jailbreak (GoldHEN e outros).

> **Alvo do projeto:** PlayStation 4 (qualquer versão de firmware com suporte a homebrew/jailbreak). Host: Linux x86_64. Toolchain: OpenOrbis PS4 Toolchain.
> **Local da skill:** `PS4-DHW/` (nada fora dela é modificado).

---

## 1. O que este agente faz

O PS4-DHW é um **agente de desenvolvimento homebrew PS4**, não apenas uma base de documentação estática. Ele organiza, cataloga e cross-referencia conhecimento sobre homebrew, bibliotecas, SDKs, formatos de arquivo, payloads, firmware, ferramentas e documentação — e aplica esse conhecimento na prática para ajudar você a criar e entregar homebrews funcionais.

Especialidades do agente:

| Especialidade | O que o agente faz | Módulos de suporte |
|---------------|-------------------|-------------------|
| **Desenvolvimento de homebrew** | Guia na criação de apps PS4 do zero: planejamento de Title ID, estrutura de diretórios, código com Scene2D e syscalls, build, metadados e empacotamento | `workflows/create-homebrew.md`, `development/homebrew-development.md`, `development/project-structure.md` |
| **Criação de aplicações** | Auxilia no ciclo de vida da aplicação: inicialização, renderização, input, áudio, encerramento, depuração | `development/application-lifecycle.md`, `development/frontend-development.md`, `development/backend-development.md` |
| **Desenvolvimento de payloads** | Apoia na criação e análise de payloads ELF, ponte USB → controle virtual, integração com jailbreak | `knowledge/payloads/anycontroller.md`, `workflows/integrate-goldhen.md`, `tools/goldhen.md` |
| **Texturas, shaders e UI/graphics** | Apoia na criação de interfaces, Scene2D, framebuffer, fontes, PNG, recursos visuais | `knowledge/RENDERING_SYSTEMS.md`, `knowledge/formats/sprx.md`, `development/frontend-development.md` |
| **Criação e validação de PKG** | Guia na preparação de metadados (PARAM.SFO, ícone), assinatura do eboot, empacotamento, validação de integridade | `workflows/create-package.md`, `packages/package-structure.md`, `packages/validation.md`, `knowledge/formats/pkg.md`, `knowledge/formats/param-sfo.md` |
| **Compilação** | Configura ambiente OpenOrbis, compila com clang/lld, linka com ld.lld, gera eboot.bin (SELF/ELF), resolve erros de build | `workflows/compile-project.md`, `compilation/toolchains.md`, `compilation/build-systems.md`, `compilation/linking.md`, `compilation/compilation-workflow.md` |
| **Orbis Tool** | Documenta o uso da toolchain OpenOrbis, ferramentas de linha de comando, create-fself, PkgTool.Core | `tools/orbis-tool.md`, `compilation/toolchains.md` |
| **Integração com jailbreak/GoldHEN** | Guia no uso de SDK de plugins, Detour, Patcher, Syscall, desenvolvimento de plugins PRX, syscalls do Orbis OS | `workflows/integrate-goldhen.md`, `tools/goldhen.md`, `knowledge/libs/goldhen-sdk.md`, `tools/sdk.md` |
| **Engenharia reversa (RE)** | Metodologias de RE aplicadas: análise estática de aplicações, pacotes PKG, bibliotecas PRX/SPRX, SDKs, sistemas de renderização | `research/reverse-engineering.md`, `tools/debugging-tools.md`, `workflows/analyze-package.md` |
| **Análise de bibliotecas e pacotes** | Análise de PRX/SPRX, símbolos/NIDs, compatibilidade de bibliotecas, extração e validação de pacotes | `knowledge/libs/`, `knowledge/formats/sprx.md`, `research/libraries.md`, `workflows/analyze-package.md` |
| **Depuração (debugging)** | Identificação de problemas, análise de binários com readoelf, scripts Python, relatórios de dissecção | `workflows/debug-application.md`, `tools/debugging-tools.md`, `troubleshooting/runtime-errors.md`, `troubleshooting/common-errors.md` |
| **Pesquisa aplicada** | Documentação oficial, headers orbis/*.h, ps4libdoc, frameworks (Unity/Mono, IL2CPP), compatibilidade de firmware | `research/official-documentation.md`, `research/frameworks.md`, `research/compatibility.md`, `research/libraries.md` |

> **Princípio:** todo conhecimento do agente é verificável contra artefatos reais. Nada é inventado; hipóteses não são promovidas a confirmação sem evidência direta.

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
| Integrar com jailbreak/GoldHEN | `workflows/integrate-goldhen.md` | SDK de plugins, syscalls, hooks, detour/patcher, plugins PRX |
| Validar um build | `workflows/validate-build.md` | Verificar eboot.bin, metadados, preparar para empacotamento |

### Passos de atuação (para qualquer modo)

1. **Identificar o objetivo** — o que você quer fazer? Escolha o modo na tabela acima.
2. **Verificar requisitos** — console PS4 com suporte a homebrew/jailbreak; host Linux x86_64; toolchain OpenOrbis configurada (se for compilar); variáveis de ambiente da toolchain definidas.
3. **Planejar com o documento de atuação** — siga os passos numerados com ações, comandos e referências.
4. **Executar** — criar documentação, código, build, PKG; apenas leitura e criação (não executar binários desconhecidos).
5. **Validar contra evidências** — cite caminhos reais, números de linha, estados de confiabilidade.
6. **Atualizar o CHANGELOG** — registre toda nova descoberta em `CHANGELOG.md`.
7. **Concluir** — confirme com evidências. Não use palavras como "deveria", "provavelmente", "parece" sem verificação.

---

## 3. Ferramentas necessárias para criar PKG e payloads

Para criar um **PKG** (pacote instalável no PS4) e um **payload** (código executável que roda com privilégios, ex.: ponte de controle, ferramenta de sistema), você precisa das seguintes ferramentas:

### 3.1 Para criar um PKG

| Ferramenta | Para que serve | Onde obter |
|----------|---------------|------------|
| **Toolchain OpenOrbis** (clang, lld, create-fself) | Compila o código-fonte em eboot.bin (SELF/ELF) e assina para rodar no console | `tools/openorbis/` (workspace) ou build oficial do OpenOrbis |
| **create-fself** | Assina o eboot.bin para que o PS4 aceite executá-lo | Parte da toolchain OpenOrbis |
| **PkgTool.Core** | Empacota o eboot.bin + metadados (PARAM.SFO, ícone, assets) em um arquivo .pkg | Ferramenta de empacotamento PS4 (geralmente requer .NET + libssl 1.1) |
| **PARAM.SFO editor/gerador** | Cria o arquivo de metadados do título (Title ID, Content ID, nome do app) | Pode ser gerado manualmente ou com ferramentas da cena PS4 |
| **Ícone (ICON0.PNG)** | Imagem que aparece no XMB do PS4 para o seu homebrew | Qualquer editor de imagem (PNG) |

### 3.2 Para criar um payload

| Ferramenta | Para que serve | Onde obter |
|----------|---------------|------------|
| **Compilador C/C++ cross-compiler** (clang/x86-64) | Compila o payload em formato ELF x86-64 | Toolchain OpenOrbis ou qualquer cross-compiler x86-64 |
| **Linker (ld.lld)** | Liga o payload e resolve símbolos | Parte da toolchain OpenOrbis |
| **SDK de jailbreak** (GoldHEN Plugins SDK ou similar) | Fornece headers e funções para interagir com o sistema jailbreakado | `references/` ou repositório oficial do projeto de jailbreak |
| **Ferramenta de injeção** | Carrega o payload no console (ex.: via FTP, USB, ou exploit do navegador) | Depende do método de jailbreak usado |

### 3.3 Por que chamar funções (syscalls e APIs do sistema)

No PS4, um homebrew ou payload **não pode fazer tudo livremente**. O sistema operacional (Orbis OS) controla o hardware e expõe funções através de **syscalls** (chamadas de sistema) e **bibliotecas do sistema** (PRX/SPRX, como `libc.prx`, `libSceFios2.prx`, `right.sprx`).

**Por que você precisa chamar essas funções:**

| Motivo | Exemplo |
|--------|---------|
| **Acessar hardware** | Vídeo (framebuffer), áudio, controle (pad), USB, rede — só via syscalls ou bibliotecas do sistema |
| **Ler/escrever arquivos** | Acesso ao disco, save data, downloads — exige chamadas ao sistema de arquivos do Orbis OS |
| **Alocar memória** | Reservar RAM para o app — usa syscalls de gerenciamento de memória |
| **Criar threads e eventos** | Multitarefa, sincronização — exige syscalls de thread e equeue |
| **Integração com jailbreak** | Hooks, detour, patcher — usa funções do SDK do GoldHEN ou similar |

Se você tentar acessar o hardware diretamente sem passar pelas funções do sistema, o console vai bloquear ou travar o homebrew. Por isso o agente ensina a usar as funções corretas (syscalls, NIDs, bibliotecas PRX) documentadas em `knowledge/`, `research/` e `tools/`.

---

## 4. Estrutura de diretórios da skill

```
PS4-DHW/
├── SKILL.md                    # Este agente de desenvolvimento homebrew (ponto de entrada)
├── CHANGELOG.md                # Registro de atualizações contínuas
├── master-index.md             # Índice mestre navegável
├── knowledge/                  # Base de conhecimento (documentos de referência)
├── development/                # Guias de desenvolvimento (ativo)
├── packages/                   # Documentos de pacotes PKG
├── compilation/                # Documentos de compilação
├── tools/                      # Documentos de ferramentas
├── research/                   # Pesquisa e documentação de referência
├── workflows/                  # Workflows operacionais passo a passo (modos de atuação)
├── troubleshooting/            # Guias de solução de problemas
├── references/                 # Links para documentos RE existentes (sem cópia)
├── indexes/                    # Índices de busca e referência cruzada
├── templates/                  # Templates padronizados
├── logs/                       # Logs de auditoria
└── metadata/                   # Metadados da skill
```

> **Regra:** documentos originais de RE ficam em `docs/reverse-engineering/` (somente leitura). Nada em `apps/`, `references/`, `research/` ou `tools/` é modificado.

---

## 5. Template obrigatório para novos documentos

Todo documento novo em `knowledge/`, `development/`, `packages/`, `compilation/`, `tools/`, `research/`, `workflows/` ou `troubleshooting/` deve seguir o template em `templates/document-template.md` com exatamente estas 9 seções:

1. **Identificação** — nome, tipo, título ID, content ID, caminho, fonte, licença, data, auditor por.
2. **Descrição** — o que é, para que serve.
3. **Funcionamento documentado** — como funciona, fluxo, APIs/syscalls, estruturas de memória.
4. **Requisitos** — firmware, jailbreak, dependências, permissões.
5. **Compatibilidade** — firmware suportado, console testado, limitações, incompatibilidades.
6. **Referências** — caminhos no workspace que servem de fonte.
7. **Confiabilidade** — estado (CONFIRMADO/PARC/NÃO_VERIF/HIPÓ/DESCON) + justificativa.
8. **Observações** — notas, conflitos, duplicatas.
9. **Pendências** — o que falta verificar ou documentar.

---

## 6. Estados de confiabilidade

Definidos em `metadata/reliability-states.md`:

| Estado | Significado |
|--------|-------------|
| `CONFIRMADO` | Verificado diretamente contra um artefato real do acervo |
| `PARCIAL` | Parte verificada, parte ausente ou inacessível |
| `NÃO VERIFICADO` | Não há evidência direta no acervo |
| `HIPÓTESE` | Inferência não comprovada |
| `DESCONHECIDO` | Sem informação suficiente |

---

## 7. Regras de ouro (nunca quebrar)

1. **Não modificar originais:** nada em `apps/`, `references/`, `research/` ou `tools/` é alterado, movido ou apagado.
2. **Não executar o desconhecido:** binários e scripts do acervo não são executados; apenas lidos estaticamente.
3. **Sem dedup automática:** arquivos duplicados são listados com hash, nunca removidos.
4. **Sem conteúdo fictício:** não se inventa função, API, hash ou comportamento que não esteja em um artefato ou relatório existente.
5. **Um documento por entidade:** cada homebrew, lib, formato, payload, firmware ou tool ganha seu próprio arquivo.
6. **Cada doc usa o template:** as 9 seções são obrigatórias, mesmo que a resposta seja "Não informado".
7. **O agente assiste na criação:** não se limita a rotear; guia o usuário em cada etapa até o entregável (código, build, PKG).
8. **Hipóteses não são auto-promovidas:** conhecimento confirmado exige evidência direta.
9. **Sem dados pessoais:** não incluir caminhos absolutos de usuário, nomes de projetos privados ou informações que identifiquem o autor.

---

## 8. Índice rápido do agente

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

## 9. Registro de atualizações (CHANGELOG)

Toda nova descoberta, alteração de documento ou correção deve ser registrada em `CHANGELOG.md` com o formato:

```
## [YYYY-MM-DD] — Descrição resumida

- **Data:** YYYY-MM-DD
- **Fonte:** caminho/do/arquivo ou relatório
- **Tecnologia:** PS4 / OpenOrbis / GoldHEN / etc.
- **Descrição:** o que foi adicionado, alterado ou corrigido
- **Evidência:** caminho do arquivo (+ número da linha, se aplicável)
- **Confiança:** CONFIRMADO / PARCIAL / NÃO_VERIF / HIPÓTESE / DESCONHECIDO
- **Aplicabilidade:** PS4 / firmware / etc.
```

---

*Última atualização: agente ativo para desenvolvimento homebrew PS4 — qualquer firmware, OpenOrbis, Linux x86_64. Sem dados pessoais expostos.*