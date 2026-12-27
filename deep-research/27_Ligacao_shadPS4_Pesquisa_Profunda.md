# 27 — Ligação shadPS4: Pesquisa Profunda

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Ligação shadPS4 — Pesquisa Profunda do Emulador PS4 |
| Tipo | pesquisa / engenharia reversa / ligação inter-projetos |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `deep-research/27_Ligacao_shadPS4_Pesquisa_Profunda.md` |
| Fonte / autor | shadPS4 (projeto open source, emulador PS4 em C++); ligação compilada por OpenCode Superpowers Agent |
| Licença | shadPS4: licença do projeto upstream (ver `research-lab/01_CODIGO_EMULADOR/LICENSE`); documento: interno PS4-DHW |
| Data de auditoria | 2026-12-27 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Este documento estabelece a ligação entre a pesquisa profunda do emulador **shadPS4** (código-fonte em `research-lab/01_CODIGO_EMULADOR/`, versão v0.22.0) e a documentação do PS4-DHW em `knowledge/`, `research/` e `indexes/`. O shadPS4 é um emulador PS4 escrito em C++ que reimplementa o kernel (HLE), a GPU (Vulkan/WGSL), o recompilador de shaders, entrada, áudio e rede do console. O objetivo desta ligação é mapear subsistemas do shadPS4 para os documentos correspondentes do PS4-DHW, permitindo navegação bidirecional entre a implementação do emulador e a documentação de engenharia reversa local.

---

## 3. Funcionamento documentado

O shadPS4 (v0.22.0) está organizado nos seguintes subsistemas, cada um mapeado para documentos do PS4-DHW:

| Subsistema shadPS4 | Caminho em `research-lab/01_CODIGO_EMULADOR/` | Documento PS4-DHW correspondente | Relação |
|--------------------|-----------------------------------------------|----------------------------------|---------|
| Kernel + HLE | `core/` | `knowledge/PS4_ARCHITECTURE.md` | Implementação de syscalls, gerenciamento de processos, memória virtual |
| GPU / Vulkan | `video_core/` | `knowledge/RENDERING_SYSTEMS.md` | Renderização GNM/Vulkan, swapchain, apresentação |
| Recompilador de shaders | `shader_recompiler/` | `research/ps4-kit-reverse-engineering.md` | Compilação HLSL→SPIR-V, D3DCompile, patches Mesa |
| Comum / utilitários | `common/` | `knowledge/SYSTEM_INTERNALS.md` | Helpers, logging, estruturas compartilhadas |
| UI (ImGui) | `imgui/` | `knowledge/RENDERING_SYSTEMS.md` | Overlay e depuração na tela |
| Entrada | `input/` | `knowledge/SYSTEM_INTERNALS.md` | Gamepad, input do usuário |
| Rede | `shadnet/` | `knowledge/filetransfer/` | Comunicacao de rede do emulador |

Arquivos-chave do shadPS4 lidos durante a pesquisa profunda:
- `README.md` — visão geral do emulador e instruções de build
- `AGENTS.md` — metadados e guias para agentes de IA
- `CMakeLists.txt` — mapeamento completo de todos os subsistemas de build
- `src/emulator.h` — definição central do emulador
- `src/main.cpp` — ponto de entrada
- `documents/changelog.md` — histórico de versões
- `documents/Debugging/Debugging.md` — guias de depuração

---

## 4. Requisitos

- Acesso de leitura ao diretório `research-lab/01_CODIGO_EMULADOR/` (somente leitura, sem execução de binários)
- Conhecimento dos documentos PS4-DHW em `knowledge/` (arquitetura, rendering, system internals)
- Conhecimento do documento `research/ps4-kit-reverse-engineering.md` (componentes GPU do PS4 Kit)
- Nenhum binário do shadPS4 foi executado (análise estática somente leitura)

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Emulador | shadPS4 v0.22.0 (C++) |
| Plataforma de pesquisa | `research-lab/` (somente leitura) |
| Console alvo | PlayStation 4 (firmware 14.00 / GoldHEN) |
| Limitações conhecidas | Análise estática apenas; submodules (`externals/`, 46 entradas) mantidos intencionalmente não inspecionados; `02_DOWNLOADS/pending/` (14.836 arquivos) não inspecionado individualmente |
| Incompatibilidades | Nenhuma — este é um documento de ligação, não de execução |

---

## 6. Referências

- `research-lab/01_CODIGO_EMULADOR/` — código-fonte do shadPS4 v0.22.0 (subsistemas core, video_core, shader_recompiler, common, imgui, input, shadnet)
- `research-lab/README.md` — visão geral do research-lab
- `knowledge/PS4_ARCHITECTURE.md` — arquitetura do PS4 (kernel, syscalls, memória)
- `knowledge/RENDERING_SYSTEMS.md` — sistemas de renderização (GNM, Vulkan, GPU)
- `knowledge/SYSTEM_INTERNALS.md` — internos do sistema (memória, processos, entrada)
- `knowledge/filetransfer/` — mecanismos de transferência de arquivo (FTP, BGFT, etc.)
- `research/ps4-kit-reverse-engineering.md` — engenharia reversa dos componentes GPU do PS4 Kit (Vulkan WSI, D3D12, D3D9-on-Vulkan, patches Mesa)
- `research/unresolved/` — formatos não documentados (.sb, .xavatar, temas RAR criptografados)
- `indexes/cross-references.md` — matriz de dependências homebrew ↔ libs/SDKs/formats

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todos os caminhos de subsistema do shadPS4 listados na Seção 3 foram verificados por leitura direta do `CMakeLists.txt` e da árvore de diretórios em `research-lab/01_CODIGO_EMULADOR/`. Os documentos PS4-DHW referenciados existem no workspace e são acessíveis. A ligação é baseada em correspondência funcional entre subsistemas do emulador e tópicos de documentação local, não em execução de código.

---

## 8. Observações

- O shadPS4 utiliza 46 submódulos (`externals/`), mantidos intencionalmente não inspecionados nesta pesquisa.
- A pasta `02_DOWNLOADS/pending/` contém 14.836 arquivos de 23 projetos de terceiros, não inspecionados individualmente.
- A pasta `research-lab/06_ENGENHARIA_REVERSA/` contém planos mestres, relatórios de agentes 01-05 e base de conhecimento final.
- A pasta `research-lab/03_DESCOBRTAS/` contém descobertas: GoldHEN, PS4 Jailbreak, Afterglow, Mira, exploits, toolchains.
- Nenhum binário ou script do shadPS4 ou do research-lab foi executado (análise estática somente leitura).
- Esta ligação não modifica nenhum arquivo original do shadPS4 ou do research-lab.

---

## 9. Pendências

- [ ] Ler `documents/changelog.md` e `documents/Debugging/Debugging.md` do shadPS4 na íntegra
- [ ] Mapear cada syscall HLE do `core/` para documentos específicos em `knowledge/`
- [ ] Correlacionar patches Mesa do PS4 Kit (`research/ps4-kit-reverse-engineering.md`) com o driver Vulkan do shadPS4 (`video_core/`)
- [ ] Inspecionar `research-lab/06_ENGENHARIA_REVERSA/final-knowledge-base/` para extrair relatórios consolidados
- [ ] Adicionar entradas de cross-reference em `indexes/cross-references.md` para cada subsistema shadPS4

---
*Fim do documento 27 — Ligação shadPS4: Pesquisa Profunda.*
