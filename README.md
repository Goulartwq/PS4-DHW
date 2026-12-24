# PS4-DHW

<div align="center">

# 🎮 PS4-DHW — PlayStation 4 Homebrew Development Agent

**Agente especializado em desenvolvimento homebrew para PlayStation 4**  
Auxilia ativamente na **criação, desenvolvimento, compilação, análise e depuração** de homebrews, payloads, temas, PKGs e integrações com GoldHEN.

[![Versão](https://img.shields.io/badge/version-3.0.0-blue.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW/releases)
[![Fase](https://img.shields.io/badge/fase-FASE%203-brightgreen.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW)
[![Licença](https://img.shields.io/badge/license-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Console](https://img.shields.io/badge/console-PS4%20Slim-black.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW)
[![Firmware](https://img.shields.io/badge/firmware-14.00-purple.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW)
[![Toolchain](https://img.shields.io/badge/toolchain-OpenOrbis-orange.svg?style=for-the-badge)](https://github.com/Goulartwq/PS4-DHW)

</div>

---

## 📖 Sobre

A **PS4-DHW** é um **agente de desenvolvimento homebrew PS4**, não apenas uma base de documentação estática. Ela organiza, cataloga e cross-referencia todo o acervo de homebrew, bibliotecas, SDKs, formatos de arquivo, payloads, firmware, ferramentas e documentação do workspace — e, mais importante, **aplica esse conhecimento na prática** para ajudar você a criar e entregar homebrews funcionais.

### 🎯 Alvo do projeto

| Campo | Valor |
|-------|-------|
| **Console** | PlayStation 4 Slim |
| **Firmware** | 14.00 |
| **Desbloqueio** | GoldHEN |
| **Host** | Linux x86_64 (CachyOS) |
| **Toolchain** | OpenOrbis PS4 Toolchain (`clang`/`lld` → `x86_64-pc-freebsd12-elf`) |
| **Licença** | MIT |
| **Local do agente** | `PS4-DHW/` (nada fora dela é modificado) |

### 🛠️ O que o agente ajuda a fazer

| Especialidade | O que o agente faz |
|---------------|-------------------|
| **Desenvolvimento de homebrew** | Criação do zero: planejamento de Title ID, estrutura, código, build, metadados, empacotamento |
| **Criação de aplicações** | Ciclo de vida: inicialização, renderização, input, áudio, encerramento |
| **Desenvolvimento de payloads** | ELF, ponte USB → controle virtual, integração com GoldHEN |
| **Texturas, shaders e UI/graphics** | Scene2D, framebuffer, fontes, PNG, recursos visuais |
| **Criação e validação de PKG** | Metadados PARAM.SFO, ícone, assinatura create-fself, PkgTool.Core, integridade |
| **Compilação** | Ambiente OpenOrbis, clang/lld, ld.lld, geração de eboot.bin SELF/ELF |
| **Orbis Tool** | Toolchain OpenOrbis, create-fself, PkgTool.Core |
| **Integração com GoldHEN** | SDK Plugins, Detour, Patcher, Syscall, GoldHEN.h, plugins PRX, syscalls Orbis OS |
| **Engenharia reversa (RE)** | Análise estática de aplicações, pacotes PKG, bibliotecas PRX/SPRX, SDKs |
| **Análise de bibliotecas e pacotes** | PRX/SPRX, símbolos/NIDs, compatibilidade, extração, validação |
| **Depuração (debugging)** | Identificação de problemas, análise de binários, scripts Python, relatórios de dissecção |
| **Pesquisa aplicada** | Documentação oficial, headers orbis/*.h, ps4libdoc, frameworks, compatibilidade de firmware |

---

## 🗺️ Como usar este agente

O agente opera em **modos de atuação**, um para cada objetivo. Escolha o modo no `SKILL.md`:

| O que você quer fazer | Modo / Documento |
|-----------------------|------------------|
| Criar um homebrew do zero | `workflows/create-homebrew.md` |
| Criar e validar um PKG | `workflows/create-package.md` |
| Compilar um projeto | `workflows/compile-project.md` |
| Depurar uma aplicação | `workflows/debug-application.md` |
| Analisar um pacote existente | `workflows/analyze-package.md` |
| Integrar com GoldHEN | `workflows/integrate-goldhen.md` |
| Validar um build | `workflows/validate-build.md` |

Passos gerais:
1. **Identificar o objetivo** — o que você quer fazer?
2. **Verificar requisitos** — console, firmware, toolchain, variáveis de ambiente.
3. **Planejar com o documento de atuação** — siga os passos numerados.
4. **Executar** — criar código, build, PKG (apenas leitura e criação).
5. **Validar contra evidências** — cite caminhos reais e números de linha.
6. **Atualizar o CHANGELOG** — registre toda nova descoberta.
7. **Concluir** — confirme com evidências.

---

## 📁 Estrutura de diretórios

```
PS4-DHW/
├── SKILL.md                    # Agente de desenvolvimento homebrew (ponto de entrada)
├── CHANGELOG.md                # Registro de atualizações contínuas
├── README.md                   # Este arquivo
├── LICENSE                     # Licença MIT
├── master-index.md             # Índice mestre navegável
├── knowledge/                  # Base de conhecimento
├── development/                # Guias de desenvolvimento
├── packages/                   # Documentos de pacotes PKG
├── compilation/                # Documentos de compilação
├── tools/                      # Documentos de ferramentas
├── research/                   # Pesquisa e documentação de referência
├── workflows/                  # 7 workflows operacionais (modos de atuação)
├── troubleshooting/            # Guias de solução de problemas
├── references/                 # Links para documentos RE existentes
├── indexes/                    # Índices de busca e referência cruzada
├── templates/                  # Template padrão de documento (9 seções)
├── logs/                       # Logs de auditoria
└── metadata/                   # Metadados do agente
```

---

## 🚀 Começando rápido

### Pré-requisitos

- [ ] Console: PS4 Slim, FW 14.00, GoldHEN ativo
- [ ] Host: Linux x86_64, toolchain OpenOrbis configurada
- [ ] `OO_PS4_TOOLCHAIN` definido
- [ ] `LD_LIBRARY_PATH` inclui `tools/libssl11/lib` (se usar PkgTool.Core)
- [ ] Nenhum binário desconhecido será executado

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
7. **O agente assiste na criação:** não se limita a rotear; guia o usuário em cada etapa até o entregável.
8. **Hipóteses não são auto-promovidas:** conhecimento confirmado exige evidência direta.

---

## 📊 Estados de confiabilidade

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
- **SKILL.md (agente):** https://github.com/Goulartwq/PS4-DHW/blob/main/SKILL.md
- **CHANGELOG.md:** https://github.com/Goulartwq/PS4-DHW/blob/main/CHANGELOG.md
- **Licença:** MIT — veja o arquivo `LICENSE`

---

## 📅 Última atualização

*2026-12-24 — Agente ativo para desenvolvimento homebrew PS4 — FW 14.00, GoldHEN, OpenOrbis, Linux x86_64.*

---

<div align="center">

**Feito com ❤️ para o ecossistema PS4 homebrew**

</div>