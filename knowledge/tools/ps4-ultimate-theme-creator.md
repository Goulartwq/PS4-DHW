# PS4 Ultimate Theme Creator — Criador de Temas Personalizados PS4

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | PS4 Ultimate Theme Creator |
| Tipo | Ferramenta de criação de temas PS4 (aplicativo web local) |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no skill | `knowledge/tools/ps4-ultimate-theme-creator.md` |
| Fonte / autor | Imxnxl (github.com/Imxnxl/PS4-Ultimate-Theme-Creator) |
| Licença | MIT (código); binários de empacotamento são proprietários Sony e não distribuídos |
| Data de auditoria | 2026-12-24 |
| Auditoria por | PS4-DHW Autonomous Research Lab (Agente 6 / Tools Discovery) |
| Confiabilidade | CONFIRMADO (código-fonte público, README e documentação técnica verificados) |

## 2. Descrição

PS4 Ultimate Theme Creator é um aplicativo web local que cria temas personalizados para PS4 — backgrounds, ícones, cenas RAF animadas, música e efeitos sonoros — e os empacota em um `.pkg` instalável. Tudo roda no navegador contra um servidor local na própria máquina. Nada é enviado para qualquer servidor externo.

## 3. Funcionamento documentado

### 3.1 Requisitos de sistema

| Requisito | Detalhe |
|-----------|---------|
| Python | 3.10+ (instala fastapi, uvicorn, python-multipart, numpy) |
| ffmpeg + ffprobe | Precisam estar no PATH (decode de vídeo/áudio) |
| Ferramentas de empacotamento | Não incluídas (proprietárias Sony): `orbis-pub-cmd.exe`, `ext/sc.exe`, `ext/di.exe`, `ext/libatrac9.dll`, opcional `at9tool.exe` |
| Windows | As ferramentas de empacotamento são `.exe` de 32 bits |

### 3.2 Funcionalidades por aba

| Aba | O que customiza | Slots |
|-----|----------------|-------|
| Background | Imagem estática (home, menu topo, thumbnail, ícone) ou animada (vídeo/gif → RAF scene) | 4 |
| Icons | Ícone de função (128×128 + 152×152 glow) e de conteúdo (512×512) | 9 + 10 |
| Sounds | Música do menu → `.at9` · efeitos → `.vag` | 1 + 3 |
| Preview | Mock-up das telas do console com suas imagens | — |
| Package | Empacota tudo em `.pkg` | — |

**23 slots independentes de imagem.** O único obrigatório é o background da home; os demais copiam dele quando deixados vazios.

### 3.3 Formato de saída do tema

```
Image0/
  theme.xml                              descritor
  texture/
    background/homescreen.png            1920×1080  (apenas sem cena animada)
    background/functionscreen.png        1920×1080
    preview.png                          740×416    thumbnail da lista
    function_icon/<nome>.png             128×128
    function_icon/<nome>_glow.png        152×152
    content_icon/<nome>.png              512×512
  scene/background.raf/                  background animado (opcional)
    NN.dds                               DXT1a
    plane.mdx                            plano compartilhado
    index.xml                            cena
  sound/bgm_home.at9                     música do menu (opcional)
  sound/se_{decide,cursor,cancel}.vag    efeitos sonoros (opcional)
Sc0/  param.sfo · icon0.png 512×512 · pic1.png
```

### 3.4 Regras verificadas em console real

| Regra | O que acontece se quebrada |
|-------|---------------------------|
| `volume_type=pkg_ps4_theme` + `IRO_TAG=2` + `CATEGORY=ac` | Sem `IRO_TAG`: instala como app com botão Start e lança CE-37695-0. Com `CATEGORY=gd`: aparece em Temas mas o console trava (CE-36329-3) |
| `theme.xml` na raiz, com `format-version` e `themecolor` | O console trava ao aplicar o tema |
| `background.raf/`: ≤ 6 MiB de `.dds` e ≤ 48 frames | Instala, mas falha ao aplicar com CE-38196-7 \"data corrupted\" |
| `wait` da cena em segundos com decimais | `wait=\"2\"` são 2 segundos por frame, não 200 ms |
| `.at9` a 144 kbps com loop (`-wholeloop`) | A 168 kbps e sem chunk `smpl` fica silencioso |
| `<homebgm-enable>` True apenas quando `sound/bgm_home.at9` existe | True sem música faz o console tocar a dele |
| Passcode de 32 zeros | Encripta o pacote e não é armazenado dentro dele |

Resolução vs frames da animação (DXT1 é taxa fixa): 13 frames em 1280×720, 24 em 960×540, 48 em 640×360.

## 4. Requisitos

| Requisito | Detalhe |
|-----------|---------|
| Host | Qualquer sistema que rode Python 3.10+ e ffmpeg |
| Navegador | Para acessar `http://127.0.0.1:8000` |
| Ferramentas de empacotamento | Necessárias apenas para gerar o `.pkg` final (não para criar/exportar assets) |

## 5. Compatibilidade

| Componente | Detalhe |
|------------|---------|
| Console alvo | PS4 com jailbreak (para instalar o `.pkg` gerado) |
| Formato de tema | Tema PS4 oficial (param.sfo, ícones, texturas RAF, áudio ATRAC9/VAG) |
| Ferramentas empacotamento | `orbis-pub-cmd.exe` + `sc.exe`, `di.exe`, `libatrac9.dll` (de \"PS4 Fake PKG Tools 3.87 Patched V7\"); `at9tool.exe` opcional |

## 6. Referências

- `[[knowledge/tools/ps4-ultimate-theme-creator.md]]` ← este documento
- https://github.com/Imxnxl/PS4-Ultimate-Theme-Creator (código-fonte, README, documentação técnica)
- https://github.com/Imxnxl/PS4-Ultimate-Theme-Creator/tree/main/tests (10 suites de teste)
- https://github.com/Imxnxl (perfil do autor)

## 7. Confiabilidade

**CONFIRMADO** — Código-fonte público, README e documentação técnica detalhada verificados. Regras de formato e limitações foram verificadas em console real segundo o autor.

## 8. Observações

- O frontend não tem build step: edite `app/static/*` e recarregue
- Código licenciado MIT; binários de empacotamento são software proprietário Sony e não são distribuídos com o projeto
- Workspace limpa sozinho (uploads e saídas temporárias)
- 10 suítes de teste incluídas (DXT1a, HTTP, slots, tema, PKG, áudio, conversão, UI)
- O app roda sem as ferramentas de empacotamento (desabilita a aba Package mas permite criar assets)

## 9. Pendências

- Verificar se novas versões foram lançadas após o commit inicial (3 commits no repositório)
- Documentar fontes alternativas para as ferramentas de empacotamento proprietárias
- Testar tema gerado em console PS4 real
