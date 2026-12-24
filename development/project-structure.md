# Estrutura de Projeto Homebrew PS4

Guia de organização de diretórios para projetos homebrew PS4: `apps/`, `src/`, `sce_sys/`, `sce_module/`, e convenções de nomes.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Estrutura de Projeto Homebrew PS4 |
| Tipo | guia de desenvolvimento |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/development/project-structure.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `apps/PS4TempMonitor/`, `docs/reverse-engineering/02-workspace-architecture.mmd`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta a organização recomendada de diretórios e arquivos para um projeto homebrew PS4, com base na estrutura observada em `apps/PS4TempMonitor/` e no diagrama de arquitetura do workspace.

---

## 3. Funcionamento documentado

### 3.1 Estrutura recomendada

```
<nome-do-projeto>/
├── Makefile ou CMakeLists.txt       # Sistema de build
├── build.sh                         # Script de build (opcional)
├── src/                             # Código-fonte
│   ├── main.cpp                     # Entry point
│   └── ...                          # Outros fontes
├── sce_sys/                         # Metadados do título (obrigatório para PKG)
│   ├── param.sfo                    # TITLE_ID, CONTENT_ID, metadados
│   ├── icon0.png                    # Ícone do título (512x512)
│   └── about/                       # Arquivos adicionais
│       └── right.sprx               # Módulo de direitos (se aplicável)
└── dist/                            # Saída de build (eboot.bin, .pkg)
    ├── eboot.bin                    # Executável SELF/ELF
    └── <nome>.pkg                   # Pacote empacotado
```

### 3.2 Exemplo: PS4TempMonitor

Conforme `docs/reverse-engineering/02-workspace-architecture.mmd` e `03-applications.md`:

```
apps/PS4TempMonitor/
├── src/
│   └── main.cpp                     # 220 linhas, entry point, UI 2D 1920x1080
├── sce_sys/
│   ├── param.sfo                    # 10 entradas, TITLE_ID=BREW00083
│   ├── icon0.png                    # 512x512 RGB
│   └── about/
│       └── right.sprx
├── Makefile                         # TITLE_ID=BREW99999 (conflito C1)
├── build.sh                         # Script de build
└── dist/
    └── eboot.bin                    # Saída de build
```

### 3.3 Componentes obrigatórios

| Componente | Caminho | Obrigatório | Descrição |
|------------|---------|-------------|-----------|
| Código-fonte | `src/` | Sim | main.cpp e outros fontes |
| Metadados | `sce_sys/param.sfo` | Sim | TITLE_ID, CONTENT_ID |
| Ícone | `sce_sys/icon0.png` | Sim (para PKG) | Ícone do título |
| Build script | `Makefile` / `CMakeLists.txt` | Sim | Sistema de build |
| Saída | `dist/eboot.bin` | Sim | Executável SELF/ELF |

### 3.4 Componentes opcionais

| Componente | Caminho | Descrição |
|------------|---------|-----------|
| Módulo de direitos | `sce_sys/about/right.sprx` | Módulo de direitos do sistema |
| Script de build | `build.sh` | Automação do build |
| Código compartilhado | `apps/_common/` | Scene2D, gráficos compartilhados |

---

## 4. Requisitos

- `sce_sys/param.sfo` deve conter `TITLE_ID` válido
- `sce_sys/icon0.png` deve estar presente para empacotamento PKG
- Toolchain OpenOrbis configurada no host

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | Conflito C1 entre Makefile e param.sfo no PS4TempMonitor |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `apps/PS4TempMonitor/` — estrutura de referência (Makefile, src/, sce_sys/, dist/)
- `apps/_common/` — código compartilhado (Scene2D)
- `docs/reverse-engineering/02-workspace-architecture.mmd` — diagrama de layout
- `docs/reverse-engineering/03-applications.md` — análise de aplicações
- `PS4-DHW/knowledge/formats/param-sfo.md` — formato PARAM.SFO
- `PS4-DHW/knowledge/formats/pkg.md` — formato PKG

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Estrutura verificada diretamente em `apps/PS4TempMonitor/` e documentada em `docs/reverse-engineering/02-workspace-architecture.mmd` e `03-applications.md`.

---

## 8. Observações

- Conflito C1: Makefile `BREW99999` vs `param.sfo` `BREW00083` — inconsistência na estrutura de referência.
- `eboot.bin` duplicado (raiz vs `dist`) — conflito C3 documentado.
- `apps/_common/` é compartilhado entre múltiplos projetos (Scene2D).

---

## 9. Pendências

- [ ] Padronizar convenção de nomes de diretórios
- [ ] Documentar estrutura de `sce_module/` para módulos de kernel
- [ ] Criar template de projeto mínimo (Hello World)
- [ ] Resolver conflito C1 no PS4TempMonitor (documentar, não corrigir originais)

---