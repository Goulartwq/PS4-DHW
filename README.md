# PS4-DHW — PlayStation 4 Homebrew Development Agent

Agente especializado em desenvolvimento homebrew para PlayStation 4. Ajuda você a criar, compilar, analisar e depurar homebrews, payloads, temas, PKGs e integrações com jailbreak (GoldHEN e outros).

<div align="left">
  <a href="https://github.com/Goulartwq/PS4-DHW/releases"><img src="https://img.shields.io/badge/version-0.5%20beta-yellow.svg?style=for-the-badge" alt="Versão"></a>
  <a href="https://github.com/Goulartwq/PS4-DHW/releases"><img src="https://img.shields.io/badge/fase-beta-green.svg?style=for-the-badge" alt="Fase"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green.svg?style=for-the-badge" alt="Licença"></a>
  <a href="https://github.com/Goulartwq/PS4-DHW"><img src="https://img.shields.io/badge/console-PS4-blue.svg?style=for-the-badge" alt="Console"></a>
  <a href="https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain"><img src="https://img.shields.io/badge/toolchain-OpenOrbis-darkblue.svg?style=for-the-badge" alt="Toolchain"></a>
</div>

---

## 📖 Sobre

A **PS4-DHW** é um **agente de desenvolvimento homebrew PS4**, não apenas uma base de documentação estática. Ela organiza, cataloga e cross-referencia conhecimento sobre homebrew, bibliotecas, SDKs, formatos de arquivo, payloads, firmware, ferramentas e documentação — e aplica esse conhecimento na prática para ajudar você a criar e entregar homebrews funcionais.

Homebrew são aplicações criadas por desenvolvedores independentes para rodar em consoles, fora do ecossistema oficial da Sony.

---

## 🎯 O que o agente ajuda a fazer

| Especialidade | O que o agente faz |
|---------------|-------------------|
| **Desenvolvimento de homebrew** | Criação do zero: planejamento de Title ID, estrutura, código, build, metadados, empacotamento |
| **Criação de aplicações** | Ciclo de vida: inicialização, renderização, input, áudio, encerramento |
| **Desenvolvimento de payloads** | ELF, ponte USB → controle virtual, integração com jailbreak |
| **Texturas, shaders e UI/graphics** | Scene2D, framebuffer, fontes, PNG, recursos visuais |
| **Criação e validação de PKG** | Metadados PARAM.SFO, ícone, assinatura, empacotamento, integridade |
| **Compilação** | Toolchain OpenOrbis, clang/lld, ld.lld, geração de eboot.bin SELF/ELF |
| **Orbis Tool** | Toolchain OpenOrbis, create-fself, ferramentas de empacotamento |
| **Integração com jailbreak** | SDK de plugins, Detour, Patcher, Syscall, plugins, syscalls |
| **Engenharia reversa (RE)** | Análise estática de aplicações, pacotes PKG, bibliotecas PRX/SPRX, SDKs |
| **Análise de bibliotecas e pacotes** | PRX/SPRX, símbolos/NIDs, compatibilidade, extração, validação |
| **Depuração (debugging)** | Identificação de problemas, análise de binários, scripts, relatórios |
| **Pesquisa aplicada** | Documentação oficial, headers, símbolos/NIDs, frameworks, compatibilidade de firmware |

---

## 🔬 Pesquisa integrada — PS4 Kit

Estudo de engenharia reversa do **PS4 Kit** (`ps4-kit-main`), toolchain homebrew para PS4 sem uso do SDK oficial da Sony. Informações úteis para desenvolvedores:

### GPU (gráficos)
| Componente | O que faz | Status |
|------------|-----------|--------|
| **Vulkan WSI** (`ps4_vk_wsi.cpp`) | Ponte entre Vulkan (RADV da Mesa) e o sistema de vídeo VideoOut do PS4; swapchain em memória host-visible; flip sincronizado com GPU | CONFIRMADO |
| **Direct3D 12** (`ps4_d3d12.c`) | D3D12 via vkd3d; DXGI factory limitada a swap chains; present via blit Vulkan para imagem VideoOut | CONFIRMADO |
| **Direct3D 9-on-Vulkan** (`ps4_d3d9.cpp`) | Camada seed D3D9 sobre Vulkan; Clear, Present, DrawPrimitiveUP (UI/2D), SetRenderState, SetTransform | CONFIRMADO (seed) |
| **D3DCompile** (`ps4_d3dcompile.c`) | Shaders HLSL compilados no PC com `d3dcompiler_47`; bytecode cacheado no console (`<key>.dxbc`) | CONFIRMADO |
| **Patches Mesa (37)** | Inclui patch 0036: raster setup corrigido para 8 render backends (GPU Liverpool), não 4 como Bonaire | CONFIRMADO |

### DNS e rede
| Componente | O que faz | Status |
|------------|-----------|--------|
| **ps4_dns.h** | API de DNS direto no PS4; resolve nomes sem depender apenas do libSceNet | CONFIRMADO |
| **ps4_net.cpp** | libSceNet resolver + DNS direto + SMB/NFS sob `/net` via libsmb2/libnfs | CONFIRMADO |
| **dns_test** (`tests/dns/`) | Testa DNS em PC (Linux) com servidores próprios; boa base para testar resolução antes de levar ao console | CONFIRMADO |

### Outros destaques
- **Toolchain sem SDK Sony**: clang 21 + libc++ 21, target `x86_64-pc-freebsd12-elf`, `-march=btver2` (Jaguar)
- **dlmalloc**: substitui `sceLibcMspace` da Sony (~12.7 MiB de limite) com API mspace e blocking locks
- **FTP**: `upload.sh` envia `.pkg` para `/data/pkg` (porta 2121, GoldHEN); `crashlog.sh` e `profile.sh` baixam logs de diagnóstico
- **Empacotamento PKG**: `make-pkg.sh` + `build-pkgtool.sh` (3 correções do LibOrbisPkg para packages >4 GB e setores PFSC)
- **Samples**: `kit-test` (teste runtime/GPU), `d3d9-test` (quad texturizado D3D9), `mic-test` (teste de microfone)

Documentos detalhados em `knowledge/tools/`, `knowledge/filetransfer/`, `knowledge/formats/`, `knowledge/homebrew/` e `research/`.

---

## 🏆 Créditos e ferramentas usadas

Este projeto usa a **OpenOrbis PS4 Toolchain** para compilação de homebrews PS4:

- **OpenOrbis PS4 Toolchain** — https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain
  - Compilador (clang), linkador (lld), create-fself, create-gp4 e outras ferramentas essenciais para gerar executáveis PS4.

- **ps4-kit** — https://github.com/iHaiDeeZ/ps4-kit/tree/main/
  - Toolchain homebrew para PS4 sem uso do SDK oficial da Sony; inclui runtime (dlmalloc, stdio, rede/arquivos, diagnóstico), GPU (Vulkan WSI, D3D12 via vkd3d, D3D9-on-Vulkan, D3DCompile), scripts (empacotamento, upload, diagnóstico), samples (kit-test, d3d9-test, mic-test) e testes (dns, guard, heap, signals).

Crédito aos desenvolvedores do OpenOrbis e ao projeto ps4-kit (ShiroKlein / iHaiDeeZ) por disponibilizar essas ferramentas para a comunidade de homebrew PS4.

---

## 🗺️ Como usar este agente

O agente opera em **modos de atuação**, um para cada objetivo. Os documentos detalhados estão em `SKILL.md`:

| O que você quer fazer | Documento |
|-----------------------|-----------|
| Criar um homebrew do zero | `workflows/create-homebrew.md` |
| Criar e validar um PKG | `workflows/create-package.md` |
| Compilar um projeto | `workflows/compile-project.md` |
| Depurar uma aplicação | `workflows/debug-application.md` |
| Analisar um pacote existente | `workflows/analyze-package.md` |
| Integrar com jailbreak/GoldHEN | `workflows/integrate-goldhen.md` |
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
├── knowledge/                  # Base de conhecimento (homebrew, formatos, GoldHEN, libs, payloads…)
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

- Console PS4 (qualquer versão de firmware com suporte a homebrew/jailbreak)
- Host: Desktop de qualquer sistema ou distribuição com toolchain OpenOrbis PS4 Toolchain configurada
- Variável de ambiente da toolchain definida (ex.: `OO_PS4_TOOLCHAIN`)
- Nenhum binário desconhecido será executado

### Exemplo genérico de compilação

```bash
cd "seu-projeto-ps4"
export OO_PS4_TOOLCHAIN="caminho/para/tools/openorbis"
./build.sh
```

Saída esperada: `dist/eboot.bin` (e `.pkg` via ferramenta de empacotamento).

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
9. **Sem dados pessoais:** não incluir caminhos absolutos de usuário, nomes de projetos privados ou informações que identifiquem o autor.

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
4. **Requisitos** — firmware, jailbreak, dependências, permissões.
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
- **OpenOrbis PS4 Toolchain:** https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain
- **Licença:** MIT — veja o arquivo `LICENSE`

---

## 🌐 Idioma / Language

- [Português do Brasil](README.md)
- [English](README.en.md)

---

## 📅 Última atualização

*Versão 0.5 beta — agente ativo para desenvolvimento homebrew PS4 — qualquer firmware, OpenOrbis, qualquer desktop.*

---

<div align="center">

**Feito com ❤️ para o ecossistema PS4 homebrew**

</div>
