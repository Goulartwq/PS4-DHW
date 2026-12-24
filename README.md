# PS4-DHW — PlayStation 4 Documentation & Homebrew

Skill modular, reutilizável e de código aberto (OpenCode) que cria uma infraestrutura de conhecimento **buscável e verificável** para o ecossistema PS4 homebrew, organizada como um **roteador inteligente** que direciona o usuário para os módulos operacionais relevantes, sem conter toda a documentação nele.

> **Alvo do projeto:** PlayStation 4 Slim, firmware 14.00, desbloqueio GoldHEN.
> **Host:** Linux x86_64.
> **Toolchain:** OpenOrbis PS4 Toolchain (`tools/openorbis`).
> **Local da skill:** `PS4-DHW/` (nada fora dela é modificado).

---

## O que esta skill faz

A PS4-DHW organiza, cataloga e cross-referencia todo o acervo de homebrew, bibliotecas, SDKs, formatos de arquivo, payloads, firmware, ferramentas e documentação do workspace em arquivos Markdown locais. É uma base de conhecimento **offline, leve e não destrutiva**:

- **Não modifica nada** em `apps/`, `references/`, `research/` ou `tools/`.
- **Não executa** binários ou scripts desconhecidos.
- **Não faz dedup automática** — duplicatas são catalogadas, nunca apagadas.
- **Não inventa conteúdo** — todo dado vem de leitura estática de arquivos existentes ou de relatórios de análise já produzidos.
- **SKILL.md é um roteador, não um repositório** — aponta para os módulos certos, não contém toda a documentação.

---

## Começando rápido

### 1. Como usar o roteador inteligente

O `SKILL.md` é o ponto de entrada. Ele funciona em 7 passos:

1. **Identificar o objetivo** — tabela mapeando objetivo do usuário → módulo relevante
2. **Verificar requisitos** — checklist (console FW 14.00, GoldHEN, toolchain, variáveis de ambiente)
3. **Planejar com workflows** — cada workflow tem passos numerados, requisitos, referências
4. **Executar** — apenas leitura e criação de documentação
5. **Validar contra evidências** — caminhos reais, números de linha, estados de confiabilidade
6. **Atualizar CHANGELOG** — registro de toda nova descoberta com data, fonte, evidência, confiança
7. **Concluir** — confirmação com evidências

### 2. Módulos principais

| Módulo | Conteúdo |
|--------|----------|
| `SKILL.md` | Roteador inteligente (ponto de entrada) |
| `CHANGELOG.md` | Registro de atualizações contínuas |
| `knowledge/` | Base de referência (arquitetura, sistema, aplicações, pacotes, renderização, métodos, glossário) |
| `development/` | Guias de desenvolvimento (homebrew, estrutura, ciclo de vida, frontend, backend, pacotes, integração) |
| `packages/` | Documentos de pacotes PKG (estrutura, metadados, recursos, fluxo de empacotamento, validação, exemplo) |
| `compilation/` | Documentos de compilação (toolchains, build systems, dependências, fluxo, linkagem, troubleshooting) |
| `tools/` | Documentos de ferramentas (Orbis Tool, GoldHEN, SDK, debugging, ambiente de desenvolvimento) |
| `research/` | Pesquisa (documentação oficial, RE, bibliotecas, frameworks, compatibilidade) |
| `workflows/` | Workflows operacionais passo a passo (7 workflows) |
| `troubleshooting/` | Guias de solução de problemas (comuns, compilação, empacotamento, runtime, compatibilidade) |
| `references/` | Links para documentos RE existentes (sem cópia) |
| `indexes/` | Índices de busca e referência cruzada |
| `templates/` | Template padrão de documento (9 seções) |
| `metadata/` | Metadados da skill (info, estados de confiabilidade) |
| `logs/` | Logs de auditoria e ledger de integração |

---

## Estados de confiabilidade

Definidos em `metadata/reliability-states.md`:

| Estado | Significado |
|--------|-------------|
| `CONFIRMADO` | Verificado diretamente contra um artefato real do acervo |
| `PARCIAL` | Parte verificada, parte ausente ou inacessível |
| `NÃO VERIFICADO` | Não há evidência direta no acervo |
| `HIPÓTESE` | Inferência não comprovada |
| `DESCONHECIDO` | Sem informação suficiente |

---

## Regras de ouro (nunca quebrar)

1. **Não modificar originais:** nada em `apps/`, `references/`, `research/` ou `tools/` é alterado, movido ou apagado.
2. **Não executar o desconhecido:** binários e scripts do acervo não são executados; apenas lidos estaticamente.
3. **Sem dedup automática:** arquivos duplicados são listados com hash, nunca removidos.
4. **Sem conteúdo fictício:** não se inventa função, API, hash ou comportamento que não esteja em um artefato ou relatório existente.
5. **Um documento por entidade:** cada homebrew, lib, formato, payload, firmware ou tool ganha seu próprio arquivo.
6. **Cada doc usa o template:** as 9 seções são obrigatórias, mesmo que a resposta seja "Não informado".
7. **SKILL.md é roteador, não repositório:** não contém toda a documentação; aponta para os módulos certos.
8. **Hipóteses não são auto-promovidas:** conhecimento confirmado exige evidência direta.

---

## Estrutura de diretórios

```
PS4-DHW/
├── SKILL.md                    # Roteador inteligente (ponto de entrada)
├── CHANGELOG.md                # Registro de atualizações contínuas
├── README.md                   # Este arquivo
├── LICENSE                     # Licença do projeto
├── master-index.md             # Índice mestre navegável
├── knowledge/                  # Base de conhecimento (documentos de referência)
├── development/                # Guias de desenvolvimento
├── packages/                   # Documentos de pacotes PKG
├── compilation/                # Documentos de compilação
├── tools/                      # Documentos de ferramentas
├── research/                   # Pesquisa e documentação de referência
├── workflows/                  # Workflows operacionais passo a passo
├── troubleshooting/            # Guias de solução de problemas
├── references/                 # Links para documentos RE existentes (sem cópia)
├── indexes/                    # Índices de busca e referência cruzada
├── templates/                  # Templates padronizados
├── logs/                       # Logs de auditoria
└── metadata/                   # Metadados da skill
```

---

## Contexto do workspace

Este é parte de um workspace maior de desenvolvimento PS4. Veja o `README.md` na raiz do workspace para informações sobre `apps/`, `scripts/`, `tools/`, `references/`, `research/` e `logs/`.

- **Console alvo:** PS4 Slim, FW 14.00, GoldHEN
- **Toolchain:** OpenOrbis PS4 Toolchain (clang/lld target `x86_64-pc-freebsd12-elf`)
- **Build esperado:** `apps/PS4TempMonitor/dist/eboot.bin` (e `.pkg` via PkgTool.Core)

---

## Licença

Este projeto está sob a licença MIT. Veja o arquivo `LICENSE` para mais detalhes.

---

*Última atualização: 2026-12-24. Workspace não é um repositório git — inicialize com `git init` para versionar.*