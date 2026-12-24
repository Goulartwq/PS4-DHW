# TEMPLATE DE DOCUMENTO — PS4-DHW

Copie este arquivo para `knowledge/<categoria>/<nome-slug>.md` e preencha **todas** as 9 seções abaixo. Nenhuma seção pode ser omitida; se não houver informação, escreva "Não informado" ou "Não disponível no acervo".

> Estados de confiabilidade válidos: `CONFIRMADO`, `PARCIAL`, `NÃO VERIFICADO`, `HIPÓTESE`, `DESCONHECIDO` (definidos em `metadata/reliability-states.md`).

---

# <Título do documento>

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | <nome da entidade> |
| Tipo | <homebrew / lib / formato / payload / firmware / tool> |
| Título ID | <TITLE_ID, se aplicável; caso contrário "N/A"> |
| Content ID | <Content ID, se aplicável; caso contrário "N/A"> |
| Caminho no workspace | <caminho relativo à raiz, ex.: `apps/PS4TempMonitor/src/main.cpp`> |
| Fonte / autor | <projeto original, desenvolvedor, ou "workspace interno"> |
| Licença | <licença, se conhecida; caso contrário "Não informada"> |
| Data de auditoria | <YYYY-MM-DD> |
| Auditoria por | <nome ou "OpenCode Superpowers Agent"> |

---

## 2. Descrição

Resumo em português do que é esta entidade e para que serve. Deve ser compreensível sem ler o restante do documento.

---

## 3. Funcionamento documentado

Como a entidade funciona, baseado apenas em evidências do acervo (arquivos, relatórios de dissecção, SDKs). Incluir:
- Fluxo principal de execução.
- APIs e syscalls usadas (ex.: `sceKernelGetCpuTemperature`, `sceVideoOutOpen`, `scePadRead`).
- Estruturas de memória relevantes, se documentadas.
- Formato de arquivo e campos-chave, quando for um formato.

---

## 4. Requisitos

O que é necessário para que a entidade funcione ou seja usada:
- Firmware mínimo (ex.: FW 14.00).
- Desbloqueio (ex.: GoldHEN ativo).
- Dependências (PRX, libs, ferramentas de build).
- Permissões ou acesso ao console.

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | <ex.: FW 14.00; FW 9.00 para ps4libdoc> |
| Console testado | <ex.: PS4 Slim> |
| Limitações conhecidas | <ex.: leitura de temperatura via sysfs Linux, não nativa do PS4> |
| Incompatibilidades | <ex.: PKG criptografado, não extraível sem passcode> |

---

## 6. Referências

Lista de caminhos no workspace que servem de fonte para este documento:

- `caminho/para/arquivo1` — motivo da referência
- `caminho/para/arquivo2` — motivo da referência
- `logs/analysis/relatorio-xxx.md` — relatório de dissecção

---

## 7. Confiabilidade

**Estado:** `<CONFIRMADO \| PARCIAL \| NÃO VERIFICADO \| HIPÓTESE \| DESCONHECIDO>`

**Justificativa:** explicar por que este estado foi atribuído, com base em quais evidências.

---

## 8. Observações

Notas adicionais, conflitos identificados, duplicatas, curiosidades, e qualquer coisa que não coubesse nas seções acima.

---

## 9. Pendências

Lista do que ainda falta verificar ou documentar para esta entidade:

- [ ] item pendente 1
- [ ] item pendente 2

---

*Fim do template. Não remover as seções acima.*
