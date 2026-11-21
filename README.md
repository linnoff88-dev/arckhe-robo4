# robo4 â€” robÃ´ quadrÃºpede com joelhos

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="48" />
  <p><strong>Arckhé AI</strong></p>
</div>


[![robo4 â€” robÃ´ quadrÃºpede](guia/assets/banner.jpg)](https://inematds.github.io/robo4/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O robo4 Ã© um plano completo para construir, em casa, um pequeno robÃ´ de quatro patas (uns 20 cm) que anda. Cada perna tem dois servos: um no quadril e outro no joelho, 8 no total. Quem controla tudo Ã© um Arduino Uno com um Sensor Shield V5 encaixado por cima, onde os servos sÃ£o plugados. O repositÃ³rio traz a lista de peÃ§as, os diagramas de fiaÃ§Ã£o, o passo a passo de montagem e calibraÃ§Ã£o, e o cÃ³digo que jÃ¡ compila para o Uno.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/robo4/guia/**

Plano detalhado (decisÃµes, peÃ§as, pinos, problemas comuns): [PLANO.md](PLANO.md)

## O que tem aqui

| Caminho | ConteÃºdo |
|---|---|
| `PLANO.md` | Plano de construÃ§Ã£o completo |
| `firmware/montagem/` | Sketch que pÃµe os 8 servos em 90Â° para encaixar as pernas |
| `firmware/robo4/` | Firmware: cinemÃ¡tica inversa, trote, marcha lenta, giro, calibraÃ§Ã£o na EEPROM |
| `guia/assets/diagrama-*.svg` | Diagramas: fiaÃ§Ã£o, pinos, geometria da perna, calibraÃ§Ã£o, marcha (PT, `-en`, `-es`) |
| `guia/assets/*.jpg` | IlustraÃ§Ãµes geradas por IA (kit, vista explodida, perna, fiaÃ§Ã£o, robÃ´ montado) |
| `guia/` | PÃ¡gina do guia em PT, `guia/en/` e `guia/es/` |
| `pecas/stl/` | PeÃ§as para impressÃ£o 3D (base, paredes, coxas, canelas, cantoneiras) e a mesa completa; gerador em `cad/gerar_stl.py` |

## Hardware em uma linha

Arduino Uno + Sensor Shield V5 Â· 8Ã— MG90S nos pinos D2â€“D9 Â· LiPo 2S â†’ UBEC 6 V/5 A no borne dos servos (jumper SEL fora) Â· LiPo no jack DC do Uno (plugue P4) Â· GND comum.

## O processo, do inÃ­cio ao fim

Legenda: ðŸ§  vocÃª (com o Nei) Â· âš™ï¸ comando/script Â· ðŸ¤– `claude -p`

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Comprar as peÃ§as da lista e carregar a LiPo | [PLANO.md â€º Lista de peÃ§as](PLANO.md#2-lista-de-peÃ§as) | ðŸ§  |
| 2 | Instalar o compilador do Uno | `arduino-cli core install arduino:avr && arduino-cli lib install Servo` | âš™ï¸ |
| 3 | Medir a saÃ­da do UBEC (5â€“6 V) antes de ligar servo | multÃ­metro | ðŸ§  |
| 4 | Shield no Uno, jumper SEL fora, UBEC no borne, LiPo no jack DC | [diagrama de fiaÃ§Ã£o](guia/assets/diagrama-fiacao.svg) | ðŸ§  |
| 5 | PÃ´r os 8 servos em 90Â° | `arduino-cli compile --fqbn arduino:avr:uno firmware/montagem && arduino-cli upload -p /dev/ttyACM0 --fqbn arduino:avr:uno firmware/montagem` | âš™ï¸ |
| 5b | Cortar ou imprimir as peÃ§as | [desenho com medidas](guia/assets/diagrama-pecas.svg) ou STL: `python cad/gerar_stl.py` â†’ [`pecas/stl/`](pecas/stl/) | ðŸ§  |
| 6 | Montar coxas na vertical e canelas em 90Â° | [diagrama de calibraÃ§Ã£o](guia/assets/diagrama-calibracao.svg) | ðŸ§  |
| 7 | Carregar o firmware | `arduino-cli compile --fqbn arduino:avr:uno firmware/robo4 && arduino-cli upload -p /dev/ttyACM0 --fqbn arduino:avr:uno firmware/robo4` | âš™ï¸ |
| 8 | Calibrar pelo Monitor Serial (`m`, `o <perna> <junta> <graus>`, `p`, `g`) | `arduino-cli monitor -p /dev/ttyACM0 -c baudrate=9600` | ðŸ§  |
| 9 | Ficar em pÃ© (`x`) e corrigir `SENTIDO[][]` se alguma perna dobrar errado | editar `firmware/robo4/robo4.ino` e repetir o passo 7 | ðŸ§  |
| 10 | Marcha lenta (`c`), depois trote (`w s a d`) | Monitor Serial | ðŸ§  |
| 11 | Atualizar guia/diagramas e publicar | `git add -A && git commit && git push` (GitHub Pages via Actions) | ðŸ§  |

## Estado

O cÃ³digo compila para `arduino:avr:uno` (38% da memÃ³ria de programa, 19% da RAM). **Ainda nÃ£o foi testado num robÃ´ montado**: sinais dos servos, medidas L1/L2 e tempos de marcha sÃ£o pontos de partida.

---

Feito por [INEMA.CLUB](https://inema.club).

---

<div align="center">
  <img src="capa/logo.svg" alt="Arckhé AI" height="32" />
  <p><strong>Arckhé AI</strong></p>
</div>