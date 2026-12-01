ï»¿# robo4 ê¢â¬â robêÂ´ quadrêÂºpede com joelhos

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="48" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>


[![robo4 ê¢â¬â robêÂ´ quadrêÂºpede](guia/assets/banner.jpg)](https://linnoff88-dev.github.io/arckhe-/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O robo4 êÂ© um plano completo para construir, em casa, um pequeno robêÂ´ de quatro patas (uns 20 cm) que anda. Cada perna tem dois servos: um no quadril e outro no joelho, 8 no total. Quem controla tudo êÂ© um Arduino Uno com um Sensor Shield V5 encaixado por cima, onde os servos sêÂ£o plugados. O repositêÂ³rio traz a lista de peêÂ§as, os diagramas de fiaêÂ§êÂ£o, o passo a passo de montagem e calibraêÂ§êÂ£o, e o cêÂ³digo que jêÂ¡ compila para o Uno.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-/guia/**

Plano detalhado (decisêÂµes, peêÂ§as, pinos, problemas comuns): [PLANO.md](PLANO.md)

## O que tem aqui

| Caminho | ConteêÂºdo |
|---|---|
| `PLANO.md` | Plano de construêÂ§êÂ£o completo |
| `firmware/montagem/` | Sketch que pêÂµe os 8 servos em 90êÂ° para encaixar as pernas |
| `firmware/arckhe-robo4/` | Firmware: cinemêÂ¡tica inversa, trote, marcha lenta, giro, calibraêÂ§êÂ£o na EEPROM |
| `guia/assets/diagrama-*.svg` | Diagramas: fiaêÂ§êÂ£o, pinos, geometria da perna, calibraêÂ§êÂ£o, marcha (PT, `-en`, `-es`) |
| `guia/assets/*.jpg` | IlustraêÂ§êÂµes geradas por IA (kit, vista explodida, perna, fiaêÂ§êÂ£o, robêÂ´ montado) |
| `guia/` | PêÂ¡gina do guia em PT, `guia/en/` e `guia/es/` |
| `pecas/stl/` | PeêÂ§as para impressêÂ£o 3D (base, paredes, coxas, canelas, cantoneiras) e a mesa completa; gerador em `cad/gerar_stl.py` |

## Hardware em uma linha

Arduino Uno + Sensor Shield V5 êÂ· 8êâ MG90S nos pinos D2ê¢â¬âD9 êÂ· LiPo 2S ê¢â â UBEC 6 V/5 A no borne dos servos (jumper SEL fora) êÂ· LiPo no jack DC do Uno (plugue P4) êÂ· GND comum.

## O processo, do inêÂ­cio ao fim

Legenda: ê°Å¸Â§Â  vocêÂª (com o Nei) êÂ· ê¢Å¡â¢ê¯Â¸Â comando/script êÂ· ê°Å¸Â¤â `claude -p`

| # | Passo | Comando | Quem |
|---|---|---|---|
| 1 | Comprar as peêÂ§as da lista e carregar a LiPo | [PLANO.md ê¢â¬Âº Lista de peêÂ§as](PLANO.md#2-lista-de-peêÂ§as) | ê°Å¸Â§Â  |
| 2 | Instalar o compilador do Uno | `arduino-cli core install arduino:avr && arduino-cli lib install Servo` | ê¢Å¡â¢ê¯Â¸Â |
| 3 | Medir a saêÂ­da do UBEC (5ê¢â¬â6 V) antes de ligar servo | multêÂ­metro | ê°Å¸Â§Â  |
| 4 | Shield no Uno, jumper SEL fora, UBEC no borne, LiPo no jack DC | [diagrama de fiaêÂ§êÂ£o](guia/assets/diagrama-fiacao.svg) | ê°Å¸Â§Â  |
| 5 | PêÂ´r os 8 servos em 90êÂ° | `arduino-cli compile --fqbn arduino:avr:uno firmware/montagem && arduino-cli upload -p /dev/ttyACM0 --fqbn arduino:avr:uno firmware/montagem` | ê¢Å¡â¢ê¯Â¸Â |
| 5b | Cortar ou imprimir as peêÂ§as | [desenho com medidas](guia/assets/diagrama-pecas.svg) ou STL: `python cad/gerar_stl.py` ê¢â â [`pecas/stl/`](pecas/stl/) | ê°Å¸Â§Â  |
| 6 | Montar coxas na vertical e canelas em 90êÂ° | [diagrama de calibraêÂ§êÂ£o](guia/assets/diagrama-calibracao.svg) | ê°Å¸Â§Â  |
| 7 | Carregar o firmware | `arduino-cli compile --fqbn arduino:avr:uno firmware/robo4 && arduino-cli upload -p /dev/ttyACM0 --fqbn arduino:avr:uno firmware/robo4` | ê¢Å¡â¢ê¯Â¸Â |
| 8 | Calibrar pelo Monitor Serial (`m`, `o <perna> <junta> <graus>`, `p`, `g`) | `arduino-cli monitor -p /dev/ttyACM0 -c baudrate=9600` | ê°Å¸Â§Â  |
| 9 | Ficar em pêÂ© (`x`) e corrigir `SENTIDO[][]` se alguma perna dobrar errado | editar `firmware/arckhe-robo4/robo4.ino` e repetir o passo 7 | ê°Å¸Â§Â  |
| 10 | Marcha lenta (`c`), depois trote (`w s a d`) | Monitor Serial | ê°Å¸Â§Â  |
| 11 | Atualizar guia/diagramas e publicar | `git add -A && git commit && git push` (GitHub Pages via Actions) | ê°Å¸Â§Â  |

## Estado

O cêÂ³digo compila para `arduino:avr:uno` (38% da memêÂ³ria de programa, 19% da RAM). **Ainda nêÂ£o foi testado num robêÂ´ montado**: sinais dos servos, medidas L1/L2 e tempos de marcha sêÂ£o pontos de partida.

---

Feito por [ARCKHÉ AI](https://ARCKHÉ AI).

---

<div align="center">
  <img src="capa/logo.svg" alt="ARCKHÉ AI" height="32" />
  <p><strong>ARCKHÉ AI</strong></p>
</div>