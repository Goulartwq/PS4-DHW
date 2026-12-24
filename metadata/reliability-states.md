# Estados de Confiabilidade — PS4-DHW

Todo documento em `knowledge/` deve atribuir um estado de confiabilidade na seção **7. Confiabilidade**, com justificativa baseada em evidências do acervo.

## Os 5 estados

| Estado | Sigla sugerida | Significado | Critério de atribuição |
|--------|---------------|-------------|------------------------|
| `CONFIRMADO` | CONF | Verificado diretamente contra um artefato real do acervo | Hash SHA-256 conferido, leitura de header/magic, ou relatório de dissecção existente que confirma o dado |
| `PARCIAL` | PARC | Parte verificada, parte ausente ou inacessível | Só metadados acessíveis (ex.: PKG criptografado com só `PARAM_SFO` e `ICON0_PNG` lidos), ou fonte parcial disponível |
| `NÃO VERIFICADO` | NAO_VERIF | Não há evidência direta no acervo | Informação vinda de hear-say, documentação externa não conferida, ou suposição sem base em artefato local |
| `HIPÓTESE` | HIPÓ | Inferência não comprovada | Baseada em similaridade de nome, estrutura de arquivo ou comportamento observado em artefatos similares |
| `DESCONHECIDO` | DESCON | Sem informação suficiente | Formato não identificado, arquivo não legível, ou nenhuma referência no acervo |

## Regras de uso

1. Escolha **exatamente um** estado por documento (na seção 7).
2. Sempre acompanhe com uma **justificativa** curta, citando a evidência (arquivo, relatório, hash).
3. Não use `CONFIRMADO` se a única fonte for suposição; use `HIPÓTESE` ou `NÃO VERIFICADO`.
4. Quando houver conflito entre fontes, registre em **Observações** e escolha o estado mais conservador (o de menor confiabilidade entre os conflitantes).

## Exemplos de atribuição

| Situação | Estado correto | Justificativa exemplo |
|----------|---------------|----------------------|
| PKG com magic `CNT` lido e `PARAM_SFO` extraído | `CONFIRMADO` | "Magic `CNT` confirmado em `extracted/uroot/`; `PARAM_SFO` lido via `pkg_listentries`" |
| Tema RAR criptografado, só `PARAM_SFO` parcial acessível | `PARCIAL` | "Só `PARAM_SFO` e `ICON0_PNG` acessíveis; conteúdo do PKG criptografado sem passcode" |
| API `sceKernelGetCpuTemperature` mencionada como necessária, mas não testada no app | `NÃO VERIFICADO` | "API mencionada no DOSSIER como limitação real; não há chamada confirmada no binário" |
| Dois temas com mesmo `TITLE_ID` `CUSA17416` suspeitos de serem a mesma base | `HIPÓTESE` | "Mesmo TITLE_ID em múltiplos temas Persona 5 Royal; não confirmado que compartilham assets" |
| Arquivo `.sb` (GNM SCALE) sem documentação local | `DESCONHECIDO` | "Formato não documentado no acervo; estrutura não identificada" |
