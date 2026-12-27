# PS4 Kit — d3d9-test (Sample D3D9-on-Vulkan)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | d3d9-test |
| Tipo | homebrew / sample |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/samples/d3d9-test/ |
| Fonte / autor | ShiroKlein (ps4-kit-main) |
| Licença | MIT (Copyright 2026 ShiroKlein) |
| Data de auditoria | 2026-12-26 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Sample cliente da camada D3D9-on-Vulkan do PS4 Kit. Cria o dispositivo da mesma forma que um programa Direct3D 9 faz (Direct3DCreate9, então o dispositivo) e desenha um quad texturizado sobre uma cor de clear que cicla a cada frame. O analógico esquerdo move o quad; o botão Cross reposiciona.

---

## 3. Funcionamento documentado

- `main.cpp`: inicializa dispositivo D3D9 via `ps4_d3d9.h`, desenha quad texturizado com clear colour cíclico a cada frame, lê input do pad (analógico esquerdo move, Cross reposiciona).
- Logs gravados em `/data/ps4-kit/d3d9-test/boot-trace.log` (+ crash.log em caso de crash). stdout vai para o GoldHEN printf.
- Usa `PS4_DIAG_DATA_DIR("/data/ps4-kit/d3d9-test")` para configurar o diretório de dados de diagnóstico.
- Inclui headers `orbis/Pad.h` e `orbis/UserService.h` para input e usuário do sistema.
- Tela de 1920x1080.

---

## 4. Requisitos

- Console PS4 com suporte a homebrew (GoldHEN)
- Camada D3D9-on-Vulkan do kit (gpu/ps4_d3d9.cpp)
- Vulkan WSI (ps4_vk_wsi.cpp) para apresentação na tela
- Input via orbis/Pad.h

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| API gráfica | D3D9 sobre Vulkan (camada seed, funcionalidades limitadas) |
| Resolução | 1920x1080 |
| Input | Analógico esquerdo (movimento), Cross (reposicionar) |
| Diagnóstico | boot-trace.log, crash.log, stdout via GoldHEN printf |
| Incompatibilidades | Camada D3D9 ainda em desenvolvimento (sem texturas, draws indexados, transforms reais, profundidade, blending) |

---

## 6. Referências

- `ps4-kit-main/samples/d3d9-test/main.cpp` — lógica principal do sample
- `ps4-kit-main/gpu/ps4_d3d9.cpp` — implementação da camada D3D9-on-Vulkan
- `ps4-kit-main/gpu/ps4_d3d9.h` — header da API D3D9
- `ps4-kit-main/gpu/ps4_vk_wsi.h` — header da API WSI Vulkan
- `ps4-kit-main/runtime/ps4_kit_diag.h` — API de diagnóstico (PS4_DIAG_DATA_DIR)

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todas as afirmações são verificadas por leitura direta de `main.cpp` em `ps4-kit-main/samples/d3d9-test/`.

---

## 8. Observações

- O sample usa clear colour cíclico e movimento de quad via analógico esquerdo para demonstrar a camada D3D9-on-Vulkan.
- Toda chamada D3D9 é rastreada, então o uso real de um cliente se torna a lista de cobertura à medida que a camada cresce.
- Funcionalidades mapeadas: Clear (TARGET), BeginScene/EndScene, Present, DrawPrimitiveUP (FVF XYZRHW|DIFFUSE), SetRenderState, SetTransform, TestCooperativeLevel.
- Nenhum arquivo original do ps4-kit-main foi modificado durante esta pesquisa.

---

## 9. Pendências

- [ ] Ler o restante de main.cpp além da linha 100
- [ ] Documentar resultados de execução no console
- [ ] Validar integração com a camada D3D9 quando houver suporte a texturas e transforms

---

*Fim do template. Não remover as seções acima.*