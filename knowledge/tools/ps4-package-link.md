# PS4 Package Link — Instalador Remoto de PKG via LAN

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4 Package Link |
| Tipo | Aplicativo homebrew PS4 + companion Windows para instalação remota de PKG |
| Título ID | BREW05001 |
| Content ID | IV0000-BREW05001_00-PS4PACKAGELINK00 |
| Versão | 0.6.4 |
| Caminho no skill | `knowledge/tools/ps4-package-link.md` |
| Fonte / autor | Ninedark9 (github.com/Ninedark9/PS4PackageLink) |
| Licença | Não informada (projeto independente, não afiliado à Sony) |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (README do repositório verificado) |

## 2. Descrição

PS4 Package Link é um aplicativo homebrew nativo para PS4 com um companion para Windows que permite gerenciar e instalar arquivos PKG autorizados sobre a rede local (LAN). O PC atua como uma biblioteca local de PKGs; o usuário navega pelo console e envia o pacote selecionado para o serviço de download/instalação do PS4 (BGFT/AppInstUtil), sem precisar copiar para USB primeiro.

## 3. Funcionamento documentado

### 3.1 Arquitetura

```
Local PKG / Arquivo / URL → PC Companion → Biblioteca Local → HTTP via LAN → PS4 Package Link → Registra tarefa → PS4 BGFT → Download / Instalação
```

O PC Companion serve dados do pacote sobre HTTP. O app PS4 lê a biblioteca do companion, cria uma tarefa BGFT usando metadados/JSON de referência, e o PS4 baixa os dados diretamente do PC.

### 3.2 Partes do release

| Parte | Detalhe |
|-------|---------|
| PS4 Package Link | Aplicativo PS4 (PKG em português e inglês) |
| PC Companion | Aplicação Windows (Python 3 + Tkinter) |

### 3.3 Funcionalidades do app PS4

- Navegar pela biblioteca de pacotes hospedada pelo PC Companion
- Conectar ao PC via IPv4 e porta configuráveis
- Iniciar downloads através do pipeline BGFT/AppInstUtil do PS4
- Exibir progresso de transferência
- Teclado numérico na tela para IP/porta
- Configurações persistentes em `/data/ps4-package-link/config.txt`
- Navegação nativa com controle
- Versões em polonês e inglês
- Usa a categoria mini-app (`gde`), coexistindo com um jogo em execução em configurações suportadas

### 3.4 Funcionalidades do PC Companion

- Biblioteca local de PKGs com metadados, ícones, versões, tamanhos e tipos de pacote
- **Add PKG…** para `.pkg` extraído normalmente
- **Add Game…** para jogos distribuídos como múltiplos arquivos ou arquivos compactados
- Enfileirar pacote selecionado para o PS4
- Baixar PKG de URL direto para a biblioteca local
- Catálogo opcional `apps.json` para pequenos homebrews/apps
- Activity Console sempre visível
- Suporte a HTTP Range / `206 Partial Content` para transferências PS4
- Ocultar pacote da lista sem deletar
- Deletar permanentemente PKG da biblioteca com confirmação
- Restaurar entradas ocultas

### 3.5 Formato apps.json

```json
{
  "version": 1,
  "apps": [
    {
      "id": "my-homebrew",
      "name": "My Homebrew",
      "category": "Homebrew",
      "pkg_url": "https://exemplo.com/MyHomebrew.pkg",
      "image": "https://exemplo.com/MyHomebrew.png",
      "filename": "MyHomebrew.pkg",
      "description": "Descrição opcional"
    }
  ]
}
```

### 3.6 Controles do app PS4

| Controle | Ação |
|----------|------|
| L1 / R1 | Mudar aba |
| D-Pad | Navegar listas/configurações |
| X | Selecionar / conectar / instalar / abrir teclado |
| Square | Atualizar biblioteca ou salvar configurações |
| Circle | Voltar à tela de conexão |

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| PS4 | Jailbreakado com GoldHEN; mesma rede local que o PC |
| PC (Windows) | Windows 10/11, Python 3 com Tkinter, opcional 7-Zip para arquivos .rar/.7z/multipart |
| Rede | LAN local (não expor porta HTTP do companion à internet pública) |
| Armazenamento | Espaço livre suficiente no PS4 para o pacote |

## 5. Compatibilidade

| Componente | Versão | Status |
|------------|--------|--------|
| PS4 Package Link | 0.6.4 | Atual (última verificada) |
| GoldHEN | Qualquer versão funcional | Necessário para ambiente jailbreakado |
| Windows | 10/11 | Suportado para PC Companion |

## 6. Referências

- `[[knowledge/tools/ps4-package-link.md]]` ← este documento
- https://github.com/Ninedark9/PS4PackageLink (código-fonte, README, releases, PKGs)
- https://github.com/OpenOrbis/OpenOrbis-PS4-Toolchain (ferramenta de build base)
- https://github.com/flatz/ps4_remote_pkg_installer (referência)
- https://github.com/LightningMods/PS4-Store (referência)

## 7. Confiabilidade

**CONFIRMADO** — README completo do repositório GitHub verificado. Funcionalidades, requisitos, arquitetura de rede e controles confirmados diretamente na documentação oficial.

## 8. Observações

- O PC Companion deve permanecer disponível durante a transferência ativa do PS4
- Não desinstala automaticamente uma aplicação existente antes de instalar outro pacote
- Estado de tarefa BGFT não é reconstruído após reiniciar o app; usar a UI de download/notificação do PS4
- Não inclui jogos comerciais, não bypassa licenças/DRM, não requer credenciais PSN
- Título ID: BREW05001; Content ID: IV0000-BREW05001_00-PS4PACKAGELINK00

## 9. Pendências

- Verificar se novas versões foram lançadas após 0.6.4
- Testar integração com diferentes versões de GoldHEN e firmware
- Documentar exemplos de arquivos apps.json públicos
