# pingo-ptbr-edge no ESP32

O **pingo-ptbr-edge**, a edição do pingo-ptbr para microcontrolador, gerando voz em português do Brasil dentro de um ESP32. A página instala ou atualiza o firmware pela USB, manda o texto e recebe o áudio.

**Abrir: https://semfence.github.io/pingo-edge-ttgo/** (Chrome ou Edge, no computador)

1. Ligue a placa na USB, escolha o modelo dela na lista e clique em **Conectar**. Se não souber o modelo, deixe em "Detectar o chip sozinho".
2. Clique em **Instalar firmware**. Isso substitui o programa que está na placa. A página lê o chip antes de gravar e não grava nada se ele for diferente do escolhido.
3. Escreva e clique em **Gerar na placa**.

## Placas

| Placa | Firmware | Situação |
|---|---|---|
| TTGO T-Display V1 (ESP32 com tela) | 0.1.0 | testada na placa: 1,12× o tempo real (66,1 s de áudio em 59,2 s) |
| ESP32 comum, ESP32-S3, ESP32-C3 | 0.2.0 | funcionou no emulador da Espressif, ainda não numa placa de verdade |
| ESP32-S2, C5, C6, C61, H2, P4 | 0.2.0 | compilado, ainda não testado |

- C3, C5, C6, C61, H2 e S2 não têm ponto flutuante no chip e devem gerar mais devagar que a fala. Neles, o som toca quando fica pronto. Eles usam uma versão do modelo com contas inteiras, que teve WER de 0,76% (voz feminina) e 1,00% (masculina) nas mesmas 200 frases em que a da TTGO teve 0,81% e 1,05%.
- O ESP32-S2 precisa da porta UART: a USB nativa dele não serve.
- ESP8266 e ESP32-C2 não têm RAM suficiente. A placa precisa de pelo menos 2 MB de flash.
- Se a placa não entrar no modo de gravação, segure BOOT, aperte e solte RESET, solte BOOT e conecte de novo.

Testou numa placa da lista? Conte em [Issues](https://github.com/SemFence/pingo-edge-ttgo/issues).

O modelo é o [pingo-ptbr-edge](https://huggingface.co/semfence/pingo-ptbr-edge), com 379.814 parâmetros. `index.html` leva a página, o fonemizador e o dicionário; `firmware/` tem o que é gravado em cada placa, baixado só na hora de instalar. 

Livre para uso não comercial; uso comercial só com autorização por escrito da [SemFence](https://semfence.com). Licenças em [THIRD_PARTY.md](THIRD_PARTY.md).
