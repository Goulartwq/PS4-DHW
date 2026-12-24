# Metadados da Skill — PS4-DHW

## Identificação

| Campo | Valor |
|-------|-------|
| Nome da skill | PS4-DHW — PlayStation 4 Documentation & Homebrew |
| Versão | 2.0.0 (FASE 2 — Base Operacional Completa) |
| Tipo | OpenCode skill (knowledge infrastructure + roteador inteligente) |
| Propósito | Base de conhecimento buscável e verificável para o ecossistema PS4, local e offline, com roteador inteligente (SKILL.md) direcionando para módulos operacionais |
| Criado em | 2026-12-24 |
| Atualizado em | 2026-12-24 |
| Autor | OpenCode Superpowers Agent |
| Workspace | `/home/matheus/Projetos/Ps4 Development` |
| Local da skill | `PS4-DHW/` |
| Git repo | Não (workspace não é um repositório git) |

## Escopo

- **Inclui:** homebrew, libs/SDKs, formatos de arquivo, payloads, firmware, ferramentas, documentação existente no workspace.
- **Não inclui:** execução de binários desconhecidos, bancos de dados externos, serviços em nuvem, dedup automática, conteúdo fictício.
- **Alvo do console:** PS4 Slim, firmware 14.00, desbloqueio GoldHEN.
- **Host:** Linux x86_64 (CachyOS), toolchain OpenOrbis PS4 Toolchain.

## Requisitos da skill

- Apenas leitura de arquivos existentes no workspace.
- Nenhuma dependência externa além do próprio sistema de arquivos Linux.
- Compatível com qualquer editor de Markdown e com ferramentas de busca local (grep, ripgrep).

## Estado da FASE 2

Base operacional completa concluída. SKILL.md reescrito como roteador inteligente com 7 passos. ~54 novos documentos criados em knowledge/, development/, packages/, compilation/, tools/, research/, workflows/, troubleshooting/ e references/. CHANGELOG.md criado para registro de atualizações contínuas. integration-ledger.md mantém o registro de progresso. Todos os 10 testes conceituais passaram.
