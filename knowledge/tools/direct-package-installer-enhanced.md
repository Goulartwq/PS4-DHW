# DirectPackageInstaller-Enhanced — Instalador Remoto de PKG PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | DirectPackageInstaller-Enhanced |
| Tipo | Ferramenta PC-side (PC/phone) para enviar PKGs diretamente ao PS4 |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/direct-package-installer-enhanced.md` |
| Fonte / autor | ReSo7200 (github.com/ReSo7200/DirectPackageInstaller-Enhanced) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (README do repositório verificado) |

## 2. Descrição

DirectPackageInstaller-Enhanced é uma ferramenta que envia URLs diretas de PKG para o PS4. Permite enviar pacotes, mover jogos entre armazenamento interno e estendido, fazer backup de saves, copiar screenshots, ativar patches de jogo e instalar homebrew — tudo a partir de um PC ou telefone, sem precisar de USB.

## 3. Funcionamento documentado

### 3.1 Funcionalidades principais

| Funcionalidade | Detalhe |
|----------------|---------|
| Enviar PKGs | Envia URLs diretas de PKG para o PS4 |
| Mover jogos | Transfere entre system storage e extended storage |
| Backup de saves | Faz backup de saves do console |
| Copiar screenshots | Copia capturas de tela do PS4 |
| Ativar patches | Liga/desliga patches de jogo |
| Instalar homebrew | Instala pacotes homebrew diretamente |
| Interface | PC ou telefone (web/mobile) |

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Console | PS4 jailbreakado |
| Rede | LAN local entre PC/telefone e PS4 |
| Interface | Navegador web (PC ou telefone) |

## 5. Compatibilidade

| Componente | Versão | Status |
|------------|--------|--------|
| Console | PS4 jailbreakado | Suportado |
| Interface | PC / telefone | Suportado |

## 6. Referências

- `[[knowledge/tools/direct-package-installer-enhanced.md]]` ← este documento
- https://github.com/ReSo7200/DirectPackageInstaller-Enhanced (código-fonte, README)

## 7. Confiabilidade

**CONFIRMADO** — README do repositório verificado. Funcionalidades principais confirmadas.

## 8. Observações

- Alternativa ao PS4 Package Link e FPKGi+ para instalação remota
- Funciona via URLs diretas de PKG (não precisa de biblioteca local)
- Suporta operações além de instalação (backup, screenshots, patches)

## 9. Pendências

- Verificar release mais recente e detalhes de implementação
- Documentar protocolo de comunicação com o PS4
- Testar compatibilidade com diferentes firmwares
