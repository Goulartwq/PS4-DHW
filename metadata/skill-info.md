# Metadados do Agente — PS4-DHW

## Identificação

| Campo | Valor |
|-------|-------|
| Nome do agente | PS4-DHW — PlayStation 4 Homebrew Development Agent |
| Versão | 3.0.0 (FASE 3 — Agente de Desenvolvimento Homebrew Ativo) |
| Tipo | OpenCode skill (agente de desenvolvimento homebrew + base de conhecimento) |
| Propósito | Agente especializado em desenvolvimento homebrew para PlayStation 4: auxilia ativamente na criação, desenvolvimento, compilação, análise e depuração de homebrews, payloads, temas, PKGs e integrações com GoldHEN. Não é apenas um roteador de documentação — é um ponto de entrada operacional que guia o usuário em cada etapa do ciclo de vida do homebrew. |
| Criado em | 2026-12-24 |
| Atualizado em | 2026-12-24 |
| Autor | OpenCode Superpowers Agent |
| Workspace | `/home/matheus/Projetos/Ps4 Development` |
| Local da skill | `PS4-DHW/` |
| Git repo | Sim (repositório local em `PS4-DHW/`, remote `git@github.com:Goulartwq/PS4-DHW.git`) |

## Especialidades do agente

- Desenvolvimento de homebrew (criação do zero, planejamento de Title ID, estrutura, código, build, metadados, empacotamento)
- Criação de aplicações PS4 (ciclo de vida: inicialização, renderização, input, áudio, encerramento)
- Desenvolvimento de payloads (ELF, ponte USB → controle virtual, integração com GoldHEN)
- Texturas, shaders e UI/graphics (Scene2D, framebuffer, fontes, PNG, recursos visuais)
- Criação e validação de PKG (metadados PARAM.SFO, ícone, assinatura create-fself, PkgTool.Core, integridade)
- Compilação (ambiente OpenOrbis, clang/lld, ld.lld, geração de eboot.bin SELF/ELF, erros de build)
- Orbis Tool (toolchain OpenOrbis, create-fself, PkgTool.Core)
- Integração com GoldHEN (SDK Plugins, Detour, Patcher, Syscall, GoldHEN.h, plugins PRX, syscalls Orbis OS)
- Engenharia reversa (RE) (análise estática de aplicações, pacotes PKG, bibliotecas PRX/SPRX, SDKs, renderização)
- Análise de bibliotecas e pacotes (PRX/SPRX, símbolos/NIDs, compatibilidade, extração, validação)
- Depuração (debugging) (identificação de problemas, análise de binários, scripts Python, relatórios de dissecção)
- Pesquisa aplicada (documentação oficial, headers orbis/*.h, ps4libdoc, frameworks, compatibilidade de firmware)

## Escopo

- **Inclui:** homebrew, libs/SDKs, formatos de arquivo, payloads, firmware, ferramentas, documentação existente no workspace; modos de atuação operacionais; workflows passo a passo; estados de confiabilidade; índices de referência cruzada.
- **Não inclui:** execução de binários desconhecidos, bancos de dados externos, serviços em nuvem, dedup automática, conteúdo fictício, modificação de arquivos originais em `apps/`, `references/`, `research/` ou `tools/`.
- **Alvo do console:** PS4 Slim, firmware 14.00, desbloqueio GoldHEN.
- **Host:** Linux x86_64 (CachyOS), toolchain OpenOrbis PS4 Toolchain (`clang`/`lld` → `x86_64-pc-freebsd12-elf`).

## Requisitos do agente

- Apenas leitura de arquivos existentes no workspace.
- Nenhuma dependência externa além do próprio sistema de arquivos Linux.
- Compatível com qualquer editor de Markdown e com ferramentas de busca local (grep, ripgrep).
- Variáveis de ambiente: `OO_PS4_TOOLCHAIN` definido; `LD_LIBRARY_PATH` inclui `tools/libssl11/lib` (se usar PkgTool.Core).

## Estado da FASE 3

Agente de desenvolvimento homebrew ativo. SKILL.md reescrito como ponto de entrada operacional com 12 especialidades mapeadas a módulos existentes, 7 modos de atuação (workflows), regras de ouro expandidas (incluindo "O agente assiste na criação"), e todas as seções anteriores preservadas (template de 9 seções, estados de confiabilidade, CHANGELOG, conflitos e lacunas conhecidas). metadata/skill-info.md atualizado para identidade de agente v3.0.0.