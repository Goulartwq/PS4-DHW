# Catálogo Estendido de Ferramentas PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Catálogo Estendido de Ferramentas PS4 |
| Tipo | referência / catálogo |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `research-lab/reports/agente-06-ps4-tools-discovery.md` (seções 2–4); `research-lab/documentation/catalogo-ferramentas.md` |
| Fonte / autor | Agente 6 — PS4 Tools Discovery (síntese de múltiplas fontes) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | Agente 10 — Knowledge Architect |

---

## 2. Descrição

Catálogo de 46 ferramentas do ecossistema PlayStation 4 organizadas em 13 categorias: Desenvolvimento/Toolchain, Compilação/Empacotamento, Gráficos/Texturas, Conversão de formato, Editores de arquivo, Depuração, Rede, Gerenciador de arquivo, Utilitários, Homebrew, Análise de aplicação. Inclui nível de confiança (CONFIRMADO/PARCIAL) e dependências entre ferramentas.

---

## 3. Funcionamento documentado

**Estatísticas do catálogo:**
- Total de ferramentas catalogadas: 46
- Categorias distintas: 13
- Ferramentas com confiança CONFIRMADO: 22
- Ferramentas com confiança PARCIAL: 24
- Ferramentas verificadas localmente no workspace: ~10 (OpenOrbis toolchain + 5 scripts Python)

**Categorias das ferramentas:**
1. Desenvolvimento/Toolchain
2. Compilação/Empacotamento
3. Gráficos/Texturas
4. Conversão de formato
5. Editores de arquivo
6. Depuração
7. Rede
8. Gerenciador de arquivo
9. Utilitários
10. Homebrew
11. Análise de aplicação
12. (mais categorias conforme catálogo completo)
13. (mais categorias conforme catálogo completo)

**Componentes Orbis Tool verificados localmente:**
- OpenOrbis toolchain (v0.5.4): clang, lld, cmake, ninja, create-fself, create-gp4, readoelf, PkgTool.Core
- libssl 1.1 (para PkgTool.Core)
- Scripts Python: fix_elf_for_ps4.py, parse_apollo_pkg.py, parse_psarc.py, make_fself_py3.py, check_template.py

**Fluxo de build Orbis confirmado end-to-end:**
```
OO_PS4_TOOLCHAIN → cmake/ninja → create-fself → create-gp4 → PkgTool.Core/pkg_build
```

---

## 4. Requisitos

- Variável de ambiente `OO_PS4_TOOLCHAIN` apontando para o OpenOrbis toolchain.
- `PATH` incluindo `bin/linux` da toolchain.
- `LD_LIBRARY_PATH` incluindo `tools/libssl11/lib` (libssl 1.1).
- `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=1` (para PkgTool.Core).
- `PS4_DEV` (quando aplicável).

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Host | Linux x86_64 (CachyOS), toolchain OpenOrbis PS4 Toolchain v0.5.4 |
| Console alvo | PS4 Slim, FW 14.00, GoldHEN |
| Limitações conhecidas | Muitas ferramentas listam versão como "—" ou "master"; .NET runtime pode não estar disponível no host |
| Incompatibilidades | orbisdev (`x86_64-scei-ps4`) × OpenOrbis (`x86_64-pc-freebsd12-elf`) — toolchains incompatíveis |

---

## 6. Referências

- `research-lab/reports/agente-06-ps4-tools-discovery.md` — relatório completo
- `research-lab/documentation/catalogo-ferramentas.md` — catálogo pesquisável completo
- `https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain` — OpenOrbis PS4 Toolchain
- `https://github.com/OpenOrbis/create-fself` — create-fself
- `https://github.com/OpenOrbis/readoelf` — readoelf
- `https://github.com/maxton/LibOrbisPkg` — LibOrbisPkg
- `https://github.com/Antti/orbis` — Orbis
- `https://github.com/orbisdev/PS4SDK` — orbisdev PS4SDK (target incompatível com OpenOrbis)

---

## 7. Confiabilidade

**Estado:** ALTA / PARCIAL

**Justificativa:** 22 ferramentas são CONFIRMADO (duas ou mais fontes, muitas verificadas localmente no workspace). 24 são PARCIAL (fonte única ou versão não especificada). Ferramentas verificadas localmente (~10) são CONFIRMADO contra artefato real do acervo.

---

## 8. Observações

- O documento existente `PS4-DHW/knowledge/tools/openorbis.md` cobre OpenOrbis. Este documento expande para todo o ecossistema (46 ferramentas, 13 categorias).
- Não há contradição entre os documentos.
- Lacuna: versões exatas de muitas ferramentas não estão disponíveis (tags/releases no GitHub).

---

## 9. Pendências

- [ ] Obter versões exatas (tags/releases) de todas as 46 ferramentas para reproduzibilidade
- [ ] Calcular hash SHA-256 das ferramentas principais (OpenOrbis, create-fself, readoelf, PkgTool.Core)

---