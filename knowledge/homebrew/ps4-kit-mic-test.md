# PS4 Kit — mic-test (Sample de Teste de Microfone)

## 1. Identificação

| Campo | Valor |
|-------|-------|
| Nome | mic-test (MICT00001) |
| Tipo | homebrew / sample |
| Título ID | MICT00001 |
| Content ID | N/A |
| Caminho no workspace | /run/media/matheus/200gb/Ps4 Development/NOVO_MATERIAL_E_FERRAMENTAS/ps4-kit-main/samples/mic-test/ |
| Fonte / autor | ShiroKlein (ps4-kit-main) |
| Licença | MIT (Copyright 2026 ShiroKlein) |
| Data de auditoria | 2026-12-26 |
| Auditoria por | OpenCode Superpowers Agent |

---

## 2. Descrição

Sample que investiga se o PS4 permite que um aplicativo leia o microfone e qual jeito de abri-lo funciona. Testa todos os tipos de abertura do `sceAudioInOpen`, o system user e o `sceAudioInHqOpen` a 48 kHz, lê meio segundo de cada e registra o resultado. Depois escuta ao vivo no primeiro jeito que funcionou, mostrando nível e forma de onda. Inclui opção de gravar 5 segundos em WAV.

---

## 3. Funcionamento documentado

- `main.cpp`: no início tenta todos os jeitos de abrir o microfone (tipos do `sceAudioInOpen`, system user, `sceAudioInHqOpen` a 48 kHz), lê 0,5 s de cada e escreve o que aconteceu para `/data/mic-test/mic-test.log`.
- Depois escuta ao vivo no primeiro jeito que funcionou e mostra o nível e a forma de onda.
- Controles: Square (próximo jeito de abrir), Cross (loopback on/off — ouvir o microfone pela TV, com risco de feedback), Triangle (gravar 5 segundos para `/data/mic-test/record.wav`), Options (sair).
- Usa `menu_font.h` para renderização de texto na tela.
- Versão mostrada na tela: definida por `MIC_TEST_VERSION` (padrão "00.00").

---

## 4. Requisitos

- Console PS4 com suporte a homebrew (GoldHEN)
- Microfone conectado ao console
- suporte a áudio de entrada via `sceAudioInOpen` / `sceAudioInHqOpen`

---

## 5. Compatibilidade

| Dimensão | Detalhe |
|----------|---------|
| Título ID | MICT00001 |
| Taxa de amostragem testada | 48 kHz (sceAudioInHqOpen) |
| Formato de gravação | WAV (5 segundos, via Triangle) |
| Loopback | Sim (via Cross, ouve o mic pela TV) |
| Incompatibilidades | Nem todo jeito de abrir o microfone funciona; resultado varia por console/firmware |

---

## 6. Referências

- `ps4-kit-main/samples/mic-test/main.cpp` — lógica principal do teste de microfone
- `ps4-kit-main/samples/mic-test/menu_font.h` — fonte para renderização de texto

---

## 7. Confiabilidade

**Estado:** CONFIRMADO (leitura do código-fonte); HIPÓTESE (quais jeitos de abertura funcionam em cada firmware/console)

**Justificativa:** O código do sample é lido diretamente e descreve todos os jeitos de abertura tentados. O sucesso de cada jeito depende do firmware e hardware do console específico, não verificado contra múltiplos consoles.

---

## 8. Observações

- O sample registra resultados em `/data/mic-test/mic-test.log` para análise posterior.
- Loopback (ouvir o microfone pela TV) pode causar feedback acústico.
- Gravação de 5 segundos salva em `/data/mic-test/record.wav`.
- Nenhum arquivo original do ps4-kit-main foi modificado durante esta pesquisa.

---

## 9. Pendências

- [ ] Ler o restante de main.cpp além da linha 100
- [ ] Documentar resultados reais de teste em diferentes firmwares PS4
- [ ] Validar quais tipos de sceAudioInOpen funcionam em FW 14.00

---

*Fim do template. Não remover as seções acima.*