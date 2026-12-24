# PS4-DHW

<div align="center">

# 🎮 PS4-DHW — PlayStation 4 Documentation & Homebrew

**Skill modular, reutilizável e de código aberto (OpenCode)**  
Base de conhecimento **buscável e verificável** para o ecossistema PS4 homebrew.

[![Versão](https://img.shields.io/badge/version-2.0.0-blue.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW/releases)
[![Licença](https://img.shields.io/badge/license-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Status](https://img.shields.io/badge/status-FASE%202-brightgreen.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW)
[![Console](https://img.shields.io/badge/console-PS4%20Slim-black.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW)
[![Firmware](https://img.shields.io/badge/firmware-14.00-purple.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW)
[![Toolchain](https://img.shields.io/badge/toolchain-OpenOrbis-orange.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW)

</div>

---

## 📖 Sobre

A **PS4-DHW** é uma infraestrutura de conhecimento organizada como um **roteador inteligente**. Ela não contém toda a documentação dentro de si mesma — em vez disso, aponta para os módulos operacionais certos de acordo com o que você quer fazer.

É **offline, leve e não destrutiva**: lê arquivos estáticos do seu workspace local e nunca executa binários ou scripts desconhecidos.

### 🎯 Alvo do projeto

| Campo | Valor |
|-------|-------|
| **Console** | PlayStation 4 Slim |
| **Firmware** | 14.00 |
| **Desbloqueio** | GoldHEN |
| **Host** | Linux x86_64 (CachyOS) |
| **Toolchain** | OpenOrbis PS4 Toolchain (`clang`/`lld` → `x86_64-pc-freebsd12-elf`) |
| **Licença** | MIT |
| **Local da skill** | `PS4-DHW/` (nada fora dela é modificado) |

---

## 🗺️ Como usar este repositório (roteador inteligente)

O `SKILL.md` funciona em **7 passos**. Siga esta ordem para qualquer consulta:

1. **Identificar o objetivo** — o que você quer fazer?
2. **Verificar requisitos** — console, firmware, toolchain, variáveis de ambiente.
3. **Planejar com workflows** — use os documentos de `workflows/`.
4. **Executar** — apenas leitura e criação de documentação.
5. **Validar contra evidências** — cite caminhos reais e números de linha.
6. **Atualizar o CHANGELOG** — registre toda nova descoberta.
7. **Concluir** — confirme com evidências.

### Tabela de objetivos → módulos

| O que você quer fazer | Módulo relevante |
|-----------------------|------------------|
| Criar um homebrew do zero | `workflows/create-homebrew.md` |
| Criar e validar um PKG | `workflows/create-package.md` |
| Compilar um projeto | `workflows/compile-project.md` |
| Depurar uma aplicação | `workflows/debug-application.md` |
| Analisar um pacote existente | `workflows/analyze-package.md` |
| Integrar com GoldHEN | `workflows/integrate-goldhen.md` |
| Validar um build | `workflows/validate-build.md` |
| Consultar arquitetura do sistema | `knowledge/PS4_ARCHITECTURE.md` |
| Consultar glossário técnico | `knowledge/TECHNICAL_GLOSSARY.md` |
| Resolver erro de compilação | `troubleshooting/compilation-errors.md` |
| Resolver erro de empacotamento | `troubleshooting/package-errors.md` |
| Estrutura de projeto | `development/project-structure.md` |

---

## 📁 Estrutura de diretórios

```
PS4-DHW/
├── SKILL.md                    # Roteador inteligente (ponto de entrada)
├── CHANGELOG.md                # Registro de atualizações contínuas
├── README.md                   # Este arquivo
├── LICENSE                     # Licença MIT
├── master-index.md             # Índice mestre navegável
├── knowledge/                  # Base de conhecimento
│   ├── INDEX.md
│   ├── PS4_ARCHITECTURE.md
│   ├── SYSTEM_INTERNALS.md
│   ├── APPLICATION_ANALYSIS.md
│   ├── PACKAGE_ANALYSIS.md
│   ├── RENDERING_SYSTEMS.md
│   ├── DEVELOPMENT_METHODS.md
│   ├── TECHNICAL_GLOSSARY.md
│   ├── firmware/fw1400.md
│   ├── formats/                # param-sfo, pkg, self-elf, sprx, xavatar
│   ├── homebrew/               # apollo-save-tool, onefamily, ps4-cheats-manager, ps4tempmonitor
│   ├── libs/                   # goldhen-sdk, libftps4, ps4libdoc
│   ├── payloads/               # anycontroller
│   └── tools/                  # openorbis, pkgtool-core
├── development/                # Guias de desenvolvimento
├── packages/                   # Documentos de pacotes PKG
├── compilation/                # Documentos de compilação
├── tools/                      # Documentos de ferramentas
├── research/                   # Pesquisa e documentação de referência
├── workflows/                  # 7 workflows operacionais
├── troubleshooting/            # Guias de solução de problemas
├── references/                 # Links para documentos RE existentes
├── indexes/                    # Índices de busca e referência cruzada
├── templates/                  # Template padrão de documento (9 seções)
├── logs/                       # Logs de auditoria
└── metadata/                   # Metadados da skill
```

---

## 🚀 Começando rápido

### Pré-requisitos

- [ ] Console: PS4 Slim, FW 14.00, GoldHEN ativo
- [ ] Host: Linux x86_64, toolchain OpenOrbis configurada
- [ ] `OO_PS4_TOOLCHAIN` definido
- [ ] `LD_LIBRARY_PATH` inclui `tools/libssl11/lib` (se usar PkgTool.Core)
- [ ] Nenhum binário desconhecido será executado

### Exemplo: criar e validar um PKG

```bash
cd "/home/matheus/Projetos/Ps4 Development/PS4-DHW"
# Siga o workflow de criação de pacote
cat workflows/create-package.md
```

### Exemplo: compilar o app existente

```bash
cd "apps/PS4TempMonitor"
export OO_PS4_TOOLCHAIN="/home/matheus/Projetos/Ps4 Development/tools/openorbis"
./build.sh
```

Saída esperada: `apps/PS4TempMonitor/dist/eboot.bin` (e `.pkg` via PkgTool.Core).

---

## 🛡️ Regras de ouro (nunca quebrar)

1. **Não modificar originais:** nada em `apps/`, `references/`, `research/` ou `tools/` é alterado.
2. **Não executar o desconhecido:** binários e scripts do acervo não são executados; apenas lidos estaticamente.
3. **Sem dedup automática:** arquivos duplicados são listados com hash, nunca removidos.
4. **Sem conteúdo fictício:** não se inventa função, API, hash ou comportamento que não esteja em um artefato existente.
5. **Um documento por entidade:** cada homebrew, lib, formato, payload, firmware ou tool ganha seu próprio arquivo.
6. **Cada doc usa o template:** as 9 seções são obrigatórias.
7. **SKILL.md é roteador, não repositório:** não contém toda a documentação; aponta para os módulos certos.
8. **Hipóteses não são auto-promovidas:** conhecimento confirmado exige evidência direta.

---

## 📊 Estados de confiabilidade

Definidos em `metadata/reliability-states.md`:

| Estado | Significado |
|--------|-------------|
| `CONFIRMADO` | Verificado diretamente contra um artefato real do acervo |
| `PARCIAL` | Parte verificada, parte ausente ou inacessível |
| `NÃO VERIFICADO` | Não há evidência direta no acervo |
| `HIPÓTESE` | Inferência não comprovada |
| `DESCONHECIDO` | Sem informação suficiente |

---

## 📝 Template obrigatório para novos documentos

Todo documento novo deve seguir o template em `templates/document-template.md` com exatamente estas 9 seções:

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

## 🔗 Links úteis

- **Repositório GitHub:** https://github.com/Goulartwq/PS4-DHW
- **SKILL.md (roteador):** https://github.com/Goulartwq/PS4-DHW/blob/main/SKILL.md
- **CHANGELOG.md:** https://github.com/Goulartwq/PS4-DHW/blob/main/CHANGELOG.md
- **Licença:** MIT — veja o arquivo `LICENSE`

---

## 📅 Última atualização

*2026-12-24 — Workspace não é um repositório git no momento. Inicialize com `git init` para versionar.*

---

<div align="center">

**Feito com ❤️ para o ecossistema PS4 homebrew**

</div>