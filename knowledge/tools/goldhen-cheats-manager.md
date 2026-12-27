# GoldHEN Cheats Manager — Gerenciador de Cheats GoldHEN

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | GoldHEN Cheats Manager |
| Tipo | Aplicativo homebrew PS4 — gerenciador de arquivos de cheat GoldHEN |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/goldhen-cheats-manager.md` |
| Fonte / autor | GoldHEN (github.com/GoldHEN/GoldHEN_Cheat_Manager) |
| Licença | Open source (repositório GoldHEN) |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (código-fonte público, README e releases verificados) |

## 2. Descrição

GoldHEN Cheats Manager é um aplicativo homebrew simples para PS4 que gerencia arquivos de códigos de trapaça (cheat codes) do GoldHEN. Permite baixar, instalar e organizar cheats oficiais do repositório GoldHEN, para uso no menu de cheats integrado ao GoldHEN.

## 3. Funcionamento documentado

### 3.1 Funcionalidades principais

| Funcionalidade | Detalhe |
|----------------|---------|
| Baixar cheats | Baixa arquivos de cheat do repositório oficial GoldHEN |
| Gerenciar biblioteca | Lista cheats instalados, exibe informações de cada jogo |
| Suporte a repositórios oficiais | Usa os repositórios oficiais de cheats e patches customizados do GoldHEN |
| Integração com GoldHEN | Cheats instalados aparecem no menu de cheats do GoldHEN (overlay no jogo) |

### 3.2 Formato de arquivo de cheat

Os arquivos de cheat do GoldHEN seguem um formato específico com endereços de memória, valores e condições de ativação. São armazenados em `/data/GoldHEN/cheats/` (ou similar, conforme versão do GoldHEN).

### 3.3 Fontes de cheats

- Repositório oficial: `github.com/GoldHEN/GoldHEN_Cheat_Repository`
- Credits iniciais: PS4Trainer (mencionado no repositório)
- Plugins customizados também disponíveis via `GoldHEN_Plugins_Repository`

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 jailbreakado com GoldHEN |
| GoldHEN | Versão com suporte a menu de cheats (v2.3+) |
| Armazenamento | Armazenamento interno ou USB para arquivos de cheat |
| Rede | Para download de cheats do repositório oficial |

## 5. Compatibilidade

| Componente | Versão | Status |
|------------|--------|--------|
| GoldHEN | 2.3+ | Necessário para menu de cheats integrado |
| PS4 | Qualquer firmware com GoldHEN | Suportado |
| Formato | Arquivos de cheat GoldHEN | Suportado |

## 6. Referências

- `[[knowledge/tools/goldhen-cheats-manager.md]]` ← este documento
- https://github.com/GoldHEN/GoldHEN_Cheat_Manager (código-fonte, README)
- https://github.com/GoldHEN/GoldHEN_Cheat_Repository (repositório oficial de cheats)
- https://github.com/GoldHEN/GoldHEN_Plugins_Repository (plugins customizados)
- https://github.com/GoldHEN/GoldHEN (repositório principal GoldHEN)
- https://goldhen.net (site oficial GoldHEN)
- https://goldhen.github.io/GoldHEN/GoldHEN (documentação GoldHEN)

## 7. Confiabilidade

**CONFIRMADO** — Código-fonte público no GitHub GoldHEN, README e releases verificados. Funcionalidades confirmadas na documentação oficial.

## 8. Observações

- Não inclui cheats próprios; o usuário baixa do repositório oficial ou adiciona manualmente
- Funciona em conjunto com o menu de cheats integrado ao GoldHEN (overlay durante o jogo)
- Parte do ecossistema GoldHEN (manter versões compatíveis)

## 9. Pendências

- Verificar release mais recente do GoldHEN Cheats Manager
- Documentar formato exato dos arquivos de cheat GoldHEN
- Testar integração com GoldHEN v2.4b18+
