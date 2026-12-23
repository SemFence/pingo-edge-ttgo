# pingo-ptbr-edge na TTGO

O **pingo-ptbr-edge**, a edição do pingo-ptbr para microcontrolador, gerando voz em português do Brasil dentro de um ESP32. A página instala o firmware pela USB, manda o texto e recebe o áudio.

**Abrir: https://semfence.github.io/pingo-edge-ttgo/** (Chrome ou Edge, no computador)

1. Ligue uma **TTGO T-Display V1** (ESP32, tela de 135×240) na USB e clique em **Conectar**.
2. Clique em **Instalar firmware**. Isso substitui o programa que está na placa.
3. Escreva e clique em **Gerar na placa**.

A placa gera a 1,12× o tempo real (66,1 s de áudio em 59,2 s). O modelo é o [pingo-ptbr-edge](https://huggingface.co/semfence/pingo-ptbr-edge), com 379.814 parâmetros; o WER e os detalhes estão na página dele.

Tudo está em `index.html`: firmware, fonemizador e dicionário. Licenças em [THIRD_PARTY.md](THIRD_PARTY.md).
