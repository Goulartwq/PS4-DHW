# Recursos do Pacote PKG PS4

Documento de referência sobre recursos de pacotes PKG: ícones, assets, right.sprx e arquivos adicionais.

---

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | Recursos do Pacote PKG PS4 |
| Tipo | referência técnica |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | `PS4-DHW/packages/package-resources.md` |
| Fonte / autor | OpenCode Superpowers Agent (baseado em `docs/reverse-engineering/03-applications.md`, `apps/PS4TempMonitor/sce_sys/`) |
| Licença | Não informada |
| Data de auditoria | 2026-12-24 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Documenta os recursos incluídos em pacotes PKG do PlayStation 4: ícones (ICON0.PNG), assets, módulos de direitos (right.sprx) e arquivos adicionais na pasta `about/`.

---

## 3. Funcionamento documentado

### 3.1 Recursos obrigatórios

| Recurso | Caminho | Descrição | Obrigatório |
|---------|---------|-----------|-------------|
| Ícone | `sce_sys/icon0.png` | Ícone do título (512x512 RGB) | Sim (para PKG) |
| Metadados | `sce_sys/param.sfo` | TITLE_ID, CONTENT_ID, metadados | Sim |

### 3.2 Recursos opcionais

| Recurso | Caminho | Descrição |
|---------|---------|-----------|
| Módulo de direitos | `sce_sys/about/right.sprx` | Módulo de direitos do sistema |
| Outros assets | `sce_sys/about/` | Arquivos adicionais do título |

### 3.3 Exemplo: PS4TempMonitor

Conforme `apps/PS4TempMonitor/sce_sys/`:

```
sce_sys/
├── param.sfo      # 10 entradas, TITLE_ID=BREW00083, CONTENT_ID=IV0000-BREW99999...
├── icon0.png      # 512x512 RGB
└── about/
    └── right.sprx # Módulo de direitos
```

### 3.4 right.sprx

- Referenciado pelo PS4TempMonitor como dependência de runtime
- Módulo de direitos do sistema (SPRX)
- Não detalhado no acervo além da referência

---

## 4. Requisitos

- `sce_sys/icon0.png` deve estar presente para empacotamento PKG
- `sce_sys/param.sfo` com TITLE_ID válido
- `right.sprx` opcional, se o título requer módulo de direitos

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Firmware suportado | FW 14.00 |
| Console testado | PS4 Slim |
| Limitações conhecidas | right.sprx referenciado mas não detalhado no acervo |
| Incompatibilidades | Nenhuma identificada |

---

## 6. Referências

- `apps/PS4TempMonitor/sce_sys/param.sfo` — metadados (10 entradas)
- `apps/PS4TempMonitor/sce_sys/icon0.png` — ícone (512x512 RGB)
- `apps/PS4TempMonitor/sce_sys/about/right.sprx` — módulo de direitos
- `docs/reverse-engineering/03-applications.md` — análise de aplicações
- `docs/reverse-engineering/04-packages-libraries.md` — catálogo de pacotes
- `PS4-DHW/knowledge/formats/param-sfo.md` — formato PARAM.SFO
- `PS4-DHW/knowledge/formats/sprx.md` — formato SPRX/PRX

---

## 7. Confiabilidade

**Estado:** `CONFIRMADO`

**Justificativa:** Recursos verificados diretamente em `apps/PS4TempMonitor/sce_sys/` (param.sfo, icon0.png, about/right.sprx) e documentados em `docs/reverse-engineering/03-applications.md`.

---

## 8. Observações

- `right.sprx` é referenciado mas seu conteúdo não é detalhado no acervo.
- Ícone `icon0.png` é 512x512 RGB (conforme `02-workspace-architecture.mmd`).
- Conflito C1: Title ID inconsistente entre Makefile e param.sfo afeta recursos do PKG.

---

## 9. Pendências

- [ ] Documentar formato detalhado de right.sprx
- [ ] Documentar requisitos de icon0.png (tamanho, formato, profundidade)
- [ ] Adicionar exemplo de recursos para novo homebrew
- [ ] Documentar outros tipos de assets (temas, avatares, sons)

---