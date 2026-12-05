# Blake Stone 64: Aliens of Gold

Porte não oficial do **Blake Stone: Aliens of Gold** (Apogee / JAM Productions)
para o Nintendo 64, feito com o [libdragon](https://github.com/DragonMinded/libdragon)
a partir do [BStone](https://github.com/bibendovsky/bstone). Por P.E.M Games.
Usa o mesmo motor do [Blake Stone 64: Planet Strike](https://github.com/PauloFelizardo/PlanetStrike-64).

> **Este projeto não contém o jogo.** Você precisa dos arquivos `.BS6` da sua
> própria cópia da versão completa do Blake Stone: Aliens of Gold. A ROM é
> montada no seu computador.

## Recursos

- Jogo completo do Aliens of Gold, com música AdLib e efeitos sonoros
- Analógico com giro proporcional e D-pad
- Saves no cartão SD do flashcart (10 slots), separados dos do Planet Strike
- Rumble Pak
- Tela de abertura identificando o projeto como jogo de fã

## O que você precisa

- Windows 10 ou 11 com [Python 3](https://www.python.org)
- Os 12 arquivos `.BS6` da **versão completa** do Blake Stone: Aliens of Gold
  (1.0, 2.0, 2.1 ou 3.0): `AUDIOHED`, `AUDIOT`, `EANIM`, `GANIM`, `IANIM`,
  `MAPHEAD`, `MAPTEMP`, `SANIM`, `VGADICT`, `VGAGRAPH`, `VGAHEAD`, `VSWAP`.
  A versão shareware (`.BS1`) e o Planet Strike (`.VSI`) não servem.
- Nintendo 64 com **Expansion Pak** e um flashcart com cartão SD
  (EverDrive 64, ED64 Plus, SummerCart64...)

## Como montar a ROM

1. Baixe o `AliensOfGold64-1.0.0.zip` em [Releases](../../releases) e descompacte.
2. Copie os arquivos `.BS6` do jogo para a pasta `jogo\`.
3. Dê dois cliques em `MONTAR_ROM.bat` e espere o "OK" (poucos segundos).
4. A ROM fica em `saida\bstone64-aog.z64`.

O script confere cada arquivo (SHA-1) e identifica a versão antes de montar a ROM.
Os controles e os menus estão no `MANUAL.txt` dentro do zip.

## Licença

O código do BStone e das alterações para N64 é GPL-2.0 ou posterior. O motor
compilado inclui o xBRZ (GPL-3), então o programa é distribuído sob a **GPL-3**.
O código-fonte completo vai na pasta `codigo-fonte` do zip, com um `Makefile`
que compila os dois jogos do zero (`make GAME=aog` para este; veja
`codigo-fonte/COMO-COMPILAR.txt`). As licenças dos componentes estão em
`LICENCAS-TERCEIROS.txt`.

Blake Stone: Aliens of Gold © 1993 Apogee Entertainment, desenvolvido pela
JAM Productions. Projeto de fã, gratuito, sem fins comerciais e não afiliado
à Apogee, JAM Productions ou Nintendo.
