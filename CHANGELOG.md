# Changelog — PS4-DHW

Registro de atualizações contínuas da skill PS4-DHW. Toda nova descoberta, alteração de documento ou correção deve ser registrada aqui.

> Formato: cada entrada tem Data, Fonte, Tecnologia, Descrição, Evidência, Confiança e Aplicabilidade.


---

## [2026-12-27] — Ligação shadPS4 profunda e referências cruzadas PS4 Kit

- **Data:** 2026-12-27
- **Fonte:** research-lab/01_CODIGO_EMULADOR/ (shadPS4 v0.22.0); PS4-KIT-RESEARCH/ (documentos de componente); indexes/cross-references.md
- **Tecnologia:** PS4, shadPS4, PS4 Kit, engenharia reversa
- **Descrição:** Criado `deep-research/27_Ligacao_shadPS4_Pesquisa_Profunda.md` ligando os subsistemas do shadPS4 (core, video_core, shader_recompiler, common, imgui, input, shadnet) aos documentos do PS4-DHW (arquitetura, rendering, system internals, file transfer, RE do PS4 Kit). Adicionadas referências cruzadas do PS4 Kit em `indexes/cross-references.md` (PKG packaging, toolchain, dlmalloc, FTP tools). Atualizado `master-index.md` com nova seção deep-research/.
- **Evidência:** PS4-DHW/deep-research/27_Ligacao_shadPS4_Pesquisa_Profunda.md; PS4-DHW/indexes/cross-references.md; PS4-DHW/master-index.md
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** PS4 homebrew development, engenharia reversa, emulação

---

## [2026-12-26] — Crédito do repositório ps4-kit adicionado ao README

- **Data:** 2026-12-26
- **Fonte:** https://github.com/iHaiDeeZ/ps4-kit/tree/main/
- **Tecnologia:** PS4, ps4-kit
- **Descrição:** Adicionado crédito do repositório GitHub do ps4-kit na seção "Créditos e ferramentas usadas" do README.md, abaixo do OpenOrbis PS4 Toolchain, com descrição dos componentes do kit (runtime, GPU, scripts, samples, testes).
- **Evidência:** PS4-DHW/README.md (seção 🏆 Créditos e ferramentas usadas)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** PS4 homebrew development

---

## [2026-12-26] — README atualizado com informações úteis do PS4 Kit (GPU e DNS)

- **Data:** 2026-12-26
- **Fonte:** PS4-KIT-RESEARCH/ESTUDO_UNIFICADO.md; leitura direta de ps4-kit-main/
- **Tecnologia:** PS4, Vulkan, Direct3D 12/9, DNS, OpenOrbis
- **Descrição:** Adicionada seção "Pesquisa integrada — PS4 Kit" ao README.md com informações úteis para desenvolvedores: componentes GPU (Vulkan WSI, D3D12 via vkd3d, D3D9-on-Vulkan, D3DCompile, 37 patches Mesa), DNS e rede (ps4_dns.h, ps4_net.cpp, dns_test), toolchain sem SDK Sony, dlmalloc, FTP, empacotamento PKG e samples.
- **Evidência:** PS4-DHW/README.md (seção 🔬 Pesquisa integrada — PS4 Kit)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** PS4 homebrew development

---

## [2026-12-26] — Integração do PS4 Kit (pesquisa de engenharia reversa) na skill PS4-DHW

- **Data:** 2026-12-26
- **Fonte:** PS4-KIT-RESEARCH/ (ESTUDO_UNIFICADO.md, 8 documentos de componente); /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/ (leitura direta de 171 arquivos)
- **Tecnologia:** PS4, OpenOrbis, clang 21, libc++ 21, RADV, vkd3d, dlmalloc, LibOrbisPkg, GoldHEN FTP
- **Descrição:** Integração da pesquisa do PS4 Kit na skill PS4-DHW: criação de 8 documentos seguindo o template de 9 seções (ps4-kit toolchain, dlmalloc heap allocator, ferramentas de transferência FTP, empacotamento PKG, engenharia reversa dos componentes GPU, samples kit-test/d3d9-test/mic-test). Atualização do master-index.md e CHANGELOG.md.
- **Evidência:** PS4-DHW/knowledge/tools/ps4-kit-toolchain.md; PS4-DHW/knowledge/tools/ps4-kit-dlmalloc.md; PS4-DHW/knowledge/filetransfer/ps4-kit-ftp-tools.md; PS4-DHW/knowledge/formats/ps4-kit-pkg-packaging.md; PS4-DHW/research/ps4-kit-reverse-engineering.md; PS4-DHW/knowledge/homebrew/ps4-kit-kit-test.md; PS4-DHW/knowledge/homebrew/ps4-kit-d3d9-test.md; PS4-DHW/knowledge/homebrew/ps4-kit-mic-test.md
- **Confiança:** CONFIRMADO (leitura direta do código-fonte); HIPÓTESE (ganho de performance do patch 0036 Mesa não medido; valores de tick/look do scheduler PS4 não verificados)
- **Aplicabilidade:** PS4 (qualquer firmware com suporte a homebrew), host Linux x86_64, OpenOrbis toolchain

---

## [2026-12-24] — Passos opcionais da FASE 2 concluídos (log de erros lido, libSceFios2.prx localizada, NIDs catalogados, workflows validados)

- **Data:** 2026-12-24
- **Fonte:** logs/analysis/log_erros_ps4tempmonitor_20261223.txt (lido integralmente, 582 linhas); apps/PS4TempMonitor/sce_module/libSceFios2.prx; Documentation/ps4libdoc-9.00/
- **Tecnologia:** PS4 Slim FW 14.00, OpenOrbis libkernel, PkgTool.Core, create-fself
- **Descrição:** Executados os 4 passos opcionais: (1) preenchidos todos os 6 ERRO-BUILD no compilation-errors.md com causas, sintomas, soluções e citações de linha; (2) libSceFios2.prx LOCALIZADA em apps/PS4TempMonitor/sce_module/libSceFios2.prx (52816 bytes) — 16 referências a "não localizada" corrigidas em knowledge/, development/, packages/, compilation/, research/, troubleshooting/, TECHNICAL_GLOSSARY e SKILL.md; (3) 3 NIDs de syscalls catalogados no TECHNICAL_GLOSSARY.md (sceKernelGetCpuTemperature, sceKernelGetSocSensorTemperature, sceKernelIccGetThermalAlert) + segmentos PT_SCE_*; (4) 7 workflows validados end-to-end — todos os 37 caminhos referenciados existem no workspace.
- **Evidência:** PS4-DHW/troubleshooting/compilation-errors.md (seções 3.1 e 3.4 completas); PS4-DHW/knowledge/TECHNICAL_GLOSSARY.md (seções 3.2 e 3.3); verificação de existência de 37 arquivos; ledger tarefas 59-63
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** FW 14.00, PS4 Slim, host Linux x86_64

---

- **Data:** 2026-12-24
- **Fonte:** Plano de integração aprovado pelo usuário; docs/reverse-engineering/ (01-06, README); PS4-DHW/knowledge/ existentes; logs/analysis/
- **Tecnologia:** PS4 Slim FW 14.00, GoldHEN, OpenOrbis PS4 Toolchain
- **Descrição:** Reescrita do SKILL.md como roteador inteligente; criação de ~54 novos documentos em knowledge/, development/, packages/, compilation/, tools/, research/, workflows/, troubleshooting/ e references/; criação do CHANGELOG.md e do integration-ledger.md
- **Evidência:** Todos os arquivos criados sob PS4-DHW/ (ver logs/integration-ledger.md)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** FW 14.00, PS4 Slim, host Linux x86_64

---

## [2026-12-24] — Criação da base de conhecimento (knowledge/)

- **Data:** 2026-12-24
- **Fonte:** docs/reverse-engineering/01-06.md, PS4-DHW/knowledge/ existentes
- **Tecnologia:** PS4, Orbis OS, Scene2D, PKG, SELF/ELF, SPRX/PRX
- **Descrição:** Criação de 8 documentos em knowledge/ (INDEX.md, PS4_ARCHITECTURE.md, SYSTEM_INTERNALS.md, APPLICATION_ANALYSIS.md, PACKAGE_ANALYSIS.md, RENDERING_SYSTEMS.md, DEVELOPMENT_METHODS.md, TECHNICAL_GLOSSARY.md)
- **Evidência:** PS4-DHW/knowledge/INDEX.md e os 7 documentos de referência
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** FW 14.00, PS4 Slim

---

## [2026-12-24] — Criação de guias de desenvolvimento (development/)

- **Data:** 2026-12-24
- **Fonte:** apps/PS4TempMonitor/, apps/_common/, docs/reverse-engineering/02-03.md, 05-ui-rendering.md
- **Tecnologia:** C/C++, clang/lld, Scene2D, syscalls libkernel, PARAM.SFO, PkgTool.Core
- **Descrição:** Criação de 7 documentos em development/ (homebrew-development, project-structure, application-lifecycle, frontend-development, backend-development, package-development, integration)
- **Evidência:** PS4-DHW/development/ (7 arquivos)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** FW 14.00, PS4 Slim

---

## [2026-12-24] — Criação de documentos de pacotes (packages/)

- **Data:** 2026-12-24
- **Fonte:** docs/reverse-engineering/04-packages-libraries.md, PS4-DHW/knowledge/formats/pkg.md, apps/PS4TempMonitor/
- **Tecnologia:** PKG (magic CNT), PARAM.SFO, PkgTool.Core, create-fself, libssl 1.1
- **Descrição:** Criação de 5 documentos + 1 exemplo em packages/ (package-structure, package-metadata, package-resources, packaging-workflow, validation, examples/ps4tempmonitor-pkg.md)
- **Evidência:** PS4-DHW/packages/ (6 arquivos)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** FW 14.00, PS4 Slim

---

## [2026-12-24] — Criação de documentos de compilação (compilation/)

- **Data:** 2026-12-24
- **Fonte:** docs/reverse-engineering/01-02.md, AGENTS.md, apps/PS4TempMonitor/build.sh, Makefile
- **Tecnologia:** OpenOrbis, clang/lld (target x86_64-pc-freebsd12-elf), ld.lld, CMake, Ninja, create-fself, PkgTool.Core, libssl 1.1
- **Descrição:** Criação de 6 documentos em compilation/ (toolchains, build-systems, dependencies, compilation-workflow, linking, troubleshooting)
- **Evidência:** PS4-DHW/compilation/ (6 arquivos)
- **Confiança:** CONFIRMADO (troubleshooting: PARCIAL — log de erros não lido integralmente)
- **Aplicabilidade:** FW 14.00, PS4 Slim, host Linux x86_64

---

## [2026-12-24] — Criação de documentos de ferramentas (tools/)

- **Data:** 2026-12-24
- **Fonte:** docs/reverse-engineering/01, 04-packages-libraries.md, references/GoldHEN_Plugins_SDK-main/, references/libftps4-master/, tools/libssl11/lib
- **Tecnologia:** Orbis Tool, GoldHEN SDK, libftps4, ps4libdoc, OpenSSL 1.1.1w, readoelf, fix_elf_for_ps4.py, parse_apollo_pkg.py, parse_psarc.py
- **Descrição:** Criação de 5 documentos em tools/ (orbis-tool, goldhen, sdk, debugging-tools, development-environment)
- **Evidência:** PS4-DHW/tools/ (5 arquivos)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** FW 14.00, PS4 Slim, host Linux x86_64

---

## [2026-12-24] — Criação de documentos de pesquisa (research/)

- **Data:** 2026-12-24
- **Fonte:** docs/reverse-engineering/04-packages-libraries.md, research/, references/
- **Tecnologia:** PS4, Orbis OS, Unity/Mono, IL2CPP, FW 9.00 vs FW 14.00
- **Descrição:** Criação de 5 documentos em research/ (official-documentation, reverse-engineering, libraries, frameworks, compatibility)
- **Evidência:** PS4-DHW/research/ (5 arquivos)
- **Confiança:** CONFIRMADO (official-documentation: PARCIAL — sem docs oficiais da Sony; frameworks: PARCIAL — Unity/IL2CPP não analisados em profundidade)
- **Aplicabilidade:** FW 14.00 (principal), FW 9.00 (referência limitada)

---

## [2026-12-24] — Criação de workflows operacionais (workflows/)

- **Data:** 2026-12-24
- **Fonte:** PS4-DHW/development/, compilation/, packages/, tools/, docs/reverse-engineering/
- **Tecnologia:** PS4, OpenOrbis, PkgTool.Core, GoldHEN SDK
- **Descrição:** Criação de 7 documentos em workflows/ (create-homebrew, create-package, compile-project, debug-application, analyze-package, integrate-goldhen, validate-build)
- **Evidência:** PS4-DHW/workflows/ (7 arquivos)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** FW 14.00, PS4 Slim

---

## [2026-12-24] — Criação de guias de troubleshooting (troubleshooting/)

- **Data:** 2026-12-24
- **Fonte:** docs/reverse-engineering/06-consolidated-report.md (conflitos C1-C5, E1-E19), logs/analysis/log_erros_ps4tempmonitor_20261223.txt
- **Tecnologia:** PS4, compilação, empacotamento, runtime, compatibilidade de firmware
- **Descrição:** Criação de 5 documentos em troubleshooting/ (common-errors, compilation-errors, package-errors, runtime-errors, compatibility-errors)
- **Evidência:** PS4-DHW/troubleshooting/ (5 arquivos)
- **Confiança:** CONFIRMADO (compilation-errors: PARCIAL — log de erros não lido integralmente; runtime-errors: PARCIAL — não executamos binários)
- **Aplicabilidade:** FW 14.00, PS4 Slim

---

## [2026-12-24] — Criação de referências (references/)

- **Data:** 2026-12-24
- **Fonte:** docs/reverse-engineering/ (01-06, README)
- **Tecnologia:** PS4, RE, arquitetura, pacotes, aplicações, diagramas
- **Descrição:** Criação de 5 pastas de referência com links para documentos RE existentes (architecture, packages, applications, diagrams, reverse-engineering)
- **Evidência:** PS4-DHW/references/ (5 pastas com index.md)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** FW 14.00, PS4 Slim

---

## [2026-12-24] — Reescrita do SKILL.md como roteador inteligente

- **Data:** 2026-12-24
- **Fonte:** Plano de integração aprovado pelo usuário
- **Tecnologia:** PS4-DHW skill, OpenCode
- **Descrição:** SKILL.md transformado de manual operacional em roteador inteligente com 7 passos (identificar objetivo, verificar requisitos, planejar com workflows, executar, validar contra evidências, atualizar CHANGELOG, concluir)
- **Evidência:** PS4-DHW/SKILL.md (reescrito)
- **Confiança:** CONFIRMADO
- **Aplicabilidade:** Todas as operações da skill PS4-DHW

---

*Fim do changelog. Adicionar novas entradas acima desta linha, na ordem cronológica inversa.*