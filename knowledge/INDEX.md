# Índice da Base de Conhecimento — PS4-DHW

Índice de todos os documentos em `PS4-DHW/knowledge/`. Os caminhos são relativos à raiz da skill (`PS4-DHW/`).

> Regra: todo link aponta para um arquivo real em `PS4-DHW/`. Não inventar links. Nenhum documento aponta para fora do workspace.

---

## 1. Arquitetura e internos do sistema

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Arquitetura do sistema PS4 | `knowledge/PS4_ARCHITECTURE.md` | Orbis OS, memória, syscalls, layout do sistema | CONFIRMADO |
| Estruturas internas do sistema | `knowledge/SYSTEM_INTERNALS.md` | Scene2D, framebuffer, memória direta, NIDs, estruturas de dados | CONFIRMADO |

## 2. Análise de entidades do acervo

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Análise de aplicações | `knowledge/APPLICATION_ANALYSIS.md` | 8 aplicações homebrew, dependências, confiabilidade | CONFIRMADO |
| Análise de pacotes (PKG) | `knowledge/PACKAGE_ANALYSIS.md` | Estrutura, metadados, criptografia, extração de PKGs | CONFIRMADO |
| Sistemas de renderização | `knowledge/RENDERING_SYSTEMS.md` | Scene2D, fonte 5x7, PNG, pipeline de framebuffer | CONFIRMADO |

## 3. Métodos e referência técnica

| Documento | Caminho | Descrição | Confiabilidade |
|-----------|---------|-----------|----------------|
| Métodos de desenvolvimento e RE | `knowledge/DEVELOPMENT_METHODS.md` | Metodologias de RE, análise de binário, extração de PKG | CONFIRMADO |
| Glossário técnico | `knowledge/TECHNICAL_GLOSSARY.md` | NID, SPRX, PRX, fSELF, PARAM.SFO, SELF/ELF, etc. | CONFIRMADO |

---

## 2. Como usar este índice

- Cada documento acima segue o template obrigatório em `templates/document-template.md` (9 seções).
- Estados de confiabilidade definidos em `metadata/reliability-states.md`.
- Links entre documentos usam o formato `[[caminho]]`.
- Para navegar do índice mestre, use `master-index.md`.
- Para consultas operacionais (criar homebrew, compilar, empacotar, depurar), use `SKILL.md` como roteador inteligente.

---
*Última atualização: 2026-12-24. Fonte: docs/reverse-engineering/ (01-06), PS4-DHW/knowledge/ existentes, logs/analysis/.