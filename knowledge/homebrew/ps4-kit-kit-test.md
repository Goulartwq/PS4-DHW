# PS4 Kit — kit-test (Sample de Teste)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | kit-test |
| Tipo | homebrew / sample |
| Título ID | N/A |
| Content ID | N/A |
| Caminho no workspace | /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/samples/kit-test/ |
| Fonte / autor | ShiroKlein (ps4-kit-main) |
| Licença | MIT (Copyright 2026 ShiroKlein) |
| Data de auditoria | 2026-12-26 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Sample de teste do PS4 Kit no console. Mede o runtime, Mesa e o apresentador (presenter) do kit. Também serve como template para criar novos ports — basta copiar o diretório. Compilado com nada além do kit (`ps4_kit_app` + `ps4_kit_link_mesa`).

---

## 3. Funcionamento documentado

- `main.cpp`: chama `report("ps4-kit test v" KIT_TEST_VERSION)`, `run_cpu_tests()`, `run_io_tests()`, `run_gpu_tests()`, então reporta falhas (`== FAILED: N check(s) failed` ou `== ALL PASSED`).
- Resultados gravados em `/data/ps4-kit/kit-test.log` e no kernel log do console.
- A tela mostra os frames do teste de GPU, então fica verde quando todas as verificações passaram ou vermelho quando uma falhou, por 20 s; depois o app sai.
- `CMakeLists.txt`: inclui `${CMAKE_CURRENT_LIST_DIR}/../../ps4-kit.cmake`. Define `KIT_TEST_VERSION "00.00"`. Gera SPIR-V para os shaders do teste (quad.vert, quad.frag, quad2.frag, quad_vb.vert, quad_ubo.frag) como arrays C via glslangValidator (host tools em `$HOME/ps4kit-build/host-tools/bin`).

---

## 4. Requisitos

- Console PS4 com suporte a homebrew (GoldHEN)
- Host tools: glslangValidator (para compilar shaders SPIR-V)
- Mesa linkada estaticamente (via ps4-kit.cmake)
- Diretório de staging com eboot.bin e sce_sys/icon0.png para empacotamento .pkg

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Tipo de aplicação | Sample/teste (não um jogo completo) |
| GPU testada | Via Vulkan/WKit (RADV + ps4_vk_wsi) |
| Alvo | x86_64-pc-freebsd12-elf |
| Template para novos ports | Sim (documentado como "o menor port completo") |
| Incompatibilidades | Requer host tools (glslangValidator) para build dos shaders |

---

## 6. Referências

- `ps4-kit-main/samples/kit-test/main.cpp` — lógica principal do teste
- `ps4-kit-main/samples/kit-test/CMakeLists.txt` — build do sample com geração de SPIR-V
- `ps4-kit-main/ps4-kit.cmake` — CMake principal usado pelo sample
- `ps4-kit-main/samples/kit-test/shaders/` — shaders SPIR-V de teste (quad.vert, quad.frag, etc.)

---

## 7. Confiabilidade

**Estado:** CONFIRMADO

**Justificativa:** Todas as afirmações são verificadas por leitura direta de `main.cpp` e `CMakeLists.txt` em `ps4-kit-main/samples/kit-test/`.

---

## 8. Observações

- O sample testa CPU, I/O e GPU separadamente (run_cpu_tests, run_io_tests, run_gpu_tests).
- É usado como template para novos ports — copiar o diretório é o caminho recomendado.
- Versão mostrada na tela: definida por `KIT_TEST_VERSION` (padrão "00.00").
- Nenhum arquivo original do ps4-kit-main foi modificado durante esta pesquisa.

---

## 9. Pendências

- [ ] Ler arquivos adicionais do kit-test (report.cpp, bench_cpu.*, headers de shader)
- [ ] Documentar resultados reais de execução no console
- [ ] Validar uso como template para um novo port do zero

---

*Fim do template. Não remover as seções acima.*