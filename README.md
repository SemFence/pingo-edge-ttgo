# Pingo edge no ESP32

Voz gerada dentro de um ESP32, em **português do Brasil** e em **inglês**, sem internet. A página instala ou atualiza o firmware pela USB, manda o texto e recebe o áudio de 24 kHz. *English below.*

**Abrir: https://semfence.github.io/pingo-edge-ttgo/** (Chrome ou Edge, no computador)

1. Ligue a placa na USB, escolha o modelo dela na lista e clique em **Conectar**. Se não souber o modelo, deixe em "Detectar o chip sozinho".
2. Clique em **Instalar firmware** (ou **Atualizar firmware**, se ela já tiver uma versão antiga). Isso substitui o programa que está na placa. A página lê o chip antes de gravar e não grava nada se ele for diferente do escolhido.
3. Escolha o idioma, escreva e clique em **Gerar na placa**. Os dois idiomas ficam no mesmo firmware.

## Placas (firmware 1.0.0)

| Placa | Situação |
|---|---|
| TTGO T-Display V1 (ESP32 com tela) | testada na placa: 3,87 a 3,96× o tempo real no chip, primeiro som em 61 a 145 ms |
| ESP32-S3, ESP32-C3 | funcionou no emulador da Espressif, ainda não numa placa de verdade |
| ESP32 comum, S2, C5, C6, C61, H2, P4 | compilado, ainda não testado |

- C3, C5, C6, C61, H2 e S2 não têm ponto flutuante no chip e devem gerar mais devagar que a fala. Neles, o som toca quando fica pronto.
- O ESP32-S2 precisa da porta UART: a USB nativa dele não serve.
- ESP8266 e ESP32-C2 não têm RAM suficiente. A placa precisa de pelo menos 2 MB de flash.
- Se a placa não entrar no modo de gravação, segure BOOT, aperte e solte RESET, solte BOOT e conecte de novo.

Testou numa placa da lista? Conte em [Issues](https://github.com/SemFence/pingo-edge-ttgo/issues).

Modelos: [pingo-ptbr-edge](https://huggingface.co/semfence/pingo-ptbr-edge) (199.318 parâmetros) e [pingo-en-edge](https://huggingface.co/semfence/pingo-en-edge) (203.014). Código do firmware e da página: [`installer/`](https://github.com/SemFence/pingo-ptbr-edge/tree/main/installer).

Livre para uso não comercial; uso comercial só com autorização por escrito da [SemFence](https://semfence.com). Licenças em [THIRD_PARTY.md](THIRD_PARTY.md).

## In English

Speech made inside an ESP32, in **English** and **Brazilian Portuguese**, with no internet. Open **https://semfence.github.io/pingo-edge-ttgo/?lang=en** in Chrome or Edge on a computer, plug the board in, click **Connect** and **Install firmware** (this replaces the program on the board), then type and click **Speak on the board**.

Tested on a real TTGO T-Display V1: 3.87 to 3.96× real time on the chip. The ESP32-S3 and C3 worked in Espressif's emulator; the other chips are only compiled so far.

Free for noncommercial use; commercial use only with written permission from [SemFence](https://semfence.com).
