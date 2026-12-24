# OneFamily v1.2.3

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | OneFamily |
| Tipo | homebrew |
| Versão | 1.2.3 (Hotfix - Profile Navigation & Controller Fixes) |
| Título ID | Não informado no dossiê |
| Content ID | Não informado no dossiê |
| Caminho no workspace | `research/pkg_extracts/OneFamily_source/OneFamily-1.2.3/` |
| Fonte / autor | https://github.com/ChiricoG/OneFamily |
| Licença | MIT |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

## 2. Descrição

OneFamily é um homebrew duplo para PlayStation 4 (jailbreak), composto por um daemon em C e uma aplicação companheira em C++. Estuda-se toda a base de código: cada função, estrutura de memória, arquivo, pasta, syscall, alocação de memória, correção de erro e metadado.

## 3. Funcionamento documentado

O dossiê de dissecção cobre:
- Cada função da base de código.
- Estruturas de memória e alocações.
- Cada arquivo e pasta do projeto.
- Syscalls usadas.
- Correções de erro implementadas (hotfix de navegação de perfil e controle).
- Metadados encontrados no artefato.

O projeto é dividido em duas partes: daemon (C) e companion (C++).

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Desbloqueio | GoldHEN ativo no console |
| Versão do GoldHEN | Para o daemon do OneFamily, é necessária uma versão mínima específica do GoldHEN |
| Firmware alvo | Não especificado no fonte; compatível com o ambiente GoldHEN do workspace (FW 14.00) |

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | Não especificado no acervo |
| Console testado | Não especificado no acervo |
| Limitações conhecidas | Não documentadas no acervo |
| Incompatibilidades | Não documentadas no acervo |

## 6. Referências

- `research/pkg_extracts/OneFamily_source/OneFamily-1.2.3/` — código-fonte completo (MIT)
- `logs/analysis/dissecacao_onefamily_detalhada.txt` — dissecção detalhada de toda a base (funções, memória, syscalls, correções, metadados)
- `DOSSIER_PS4_HOMEBREW.md` — documentação consolidada do workspace

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** O código-fonte completo está extraído em `research/pkg_extracts/OneFamily_source/OneFamily-1.2.3/` e a dissecção detalhada está em `logs/analysis/dissecacao_onefamily_detalhada.txt`, cobrindo funções, memória, syscalls e metadados. A licença MIT e a origem (GitHub ChiricoG/OneFamily) estão registradas.

## 8. Observações

- O dossiê estuda "TODA a base de código" do OneFamily, incluindo cada função, estrutura de memória, arquivo, pasta, syscall, alocação, correção de erro e metadado.
- É um homebrew duplo (daemon C + companion C++).

## 9. Pendências

- [ ] Catalogar syscalls específicas usadas pelo OneFamily
- [ ] Confirmar versão mínima do GoldHEN requerida pelo daemon
- [ ] Calcular hash SHA-256 dos arquivos-fonte extraídos
