# PS4-4PT (Advanced Packaging Tool) — Gerenciador de Repositórios PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4-4PT (PS4 Advanced Packaging Tool) |
| Tipo | Aplicativo homebrew PS4 (gerenciador de pacotes/repositórios) |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/ps4-4pt.md` |
| Fonte / autor | victorrjimenezz (github.com/victorrjimenezz/PS4-4PT) |
| Licença | Não informada (repositório arquivado) |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (README e documentação do repositório verificados; repositório arquivado em 08 jun 2023) |

## 2. Descrição

4PT (PS4 Advanced Packaging Tool) é um aplicativo homebrew para PS4 que permite baixar PKGs de repositórios ou URLs diretas sem precisar de um computador. Qualquer pessoa pode hospedar seu próprio repositório e compartilhar aplicativos/jogos. Foi desenvolvido para facilitar o acesso a homebrews PS4 diretamente do console.

O repositório foi **arquivado pelo proprietário em 08 de junho de 2023** e agora é somente leitura.

## 3. Funcionamento documentado

### 3.1 Funcionalidades principais

- Baixar PKGs de repositórios ou diretamente de uma URL
- Pausar/retomar downloads
- Adicionar/remover repositórios
- Buscar apps, filtrar por nome, repositório e tipo
- Ordenar apps alfabeticamente, por tamanho ou versão
- Instalar/desinstalar PKGs baixados
- Suporte a inglês, húngaro, italiano, espanhol e alemão
- Atualização automática do próprio app

### 3.2 Dependências de build

- OpenOrbis PS4 Toolchain
- Yaml-CPP

### 3.3 Reconhecimentos e referências técnicas

O autor agradeceu aos seguintes projetos pelos quais aprendeu técnicas específicas:

| Projeto | O que foi aprendido |
|---------|--------------------|
| Remote Package Installer (flatz) | Acesso HTTP nativo do PS4, obter ícone e versão de PKGs, instalar PKGs |
| PS4 Skeleton (Al Azif) | Ferramentas de jailbreak para privilégios de root, classe de notificações |
| Vita Album (joel16) | Namespace de teclado (IMEDialogs), transformação UTF8 ↔ UTF16 |
| PS4 Homebrew Store (LightningMods) | Método de dialog, acesso HTTP nativo do PS4, instalar PKGs |
| tiny-ps4-shell (John Törnblom) | Método de cópia de arquivos |
| OpenOrbis NET_HTTP Sample (Damián Parrino) | setSSLCallback para habilitar SSL |

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 jailbreakado |
| Toolchain | OpenOrbis PS4 Toolchain para compilar |
| Biblioteca | Yaml-CPP |
| Rede | Para baixar PKGs de repositórios/URLs |

## 5. Compatibilidade

| Componente | Status |
|------------|--------|
| Repositório | Arquivado (somente leitura desde 08 jun 2023) |
| Build | Requer OpenOrbis PS4 Toolchain + Yaml-CPP |
| Idiomas | Inglês, Húngaro, Italiano, Alemão, Espanhol |

## 6. Referências

- `[[knowledge/tools/ps4-4pt.md]]` ← este documento
- https://github.com/victorrjimenezz/PS4-4PT (código-fonte, README, TUTORIAL.md; arquivado)
- https://www.4pt-project.com (site oficial)
- https://github.com/victorrjimenezz/4PT-Repository (template de repositório)
- https://github.com/victorrjimenezz/4PT-REPO-GUI (GUI de repositório)
- https://github.com/flatz/ps4_remote_pkg_installer (referência técnica)
- https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain (toolchain de build)

## 7. Confiabilidade

**CONFIRMADO** — README e documentação do repositório verificados. Repositório arquivado (não recebe mais atualizações). Todas as funcionalidades e dependências confirmadas na documentação.

## 8. Observações

- Última atividade conhecida: arquivado em 08 de junho de 2023
- 238 commits no histórico
- 59 estrelas, 8 forks, 13 issues abertas no momento do arquivamento
- Versão 2.75 planejada no roadmap (não lançada devido ao arquivamento)
- Funciona como alternativa ao FPKGi+ e PS4 Package Link para gerenciamento de repositórios

## 9. Pendências

- Verificar se há forks ativos com atualizações pós-arquivamento
- Documentar formato de repositório 4PT (4PT-Repository)
- Testar compatibilidade com firmwares recentes (FW 14.00)
