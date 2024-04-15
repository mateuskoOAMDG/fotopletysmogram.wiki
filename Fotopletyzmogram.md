# Meranie tepu srdca
## Popis projektu
Tento projekt zahŕňa zhotovenie zariadenia a vývoj softvéru na meranie tepu srdca pomocou zaznamenania fotopletyzmogramu, časového grafu intenzity odrazeného svetla od prsta. 
![863ab29318f2a6f4ef03f3346b057152b07db50e](https://github.com/mateuskoOAMDG/fotopletysmogram/assets/148852957/f4873bf1-767a-44d4-be34-e7561a560129)

Ako senzor som použil **MAX30102** a mikrokontrolér **Raspberry Pi Pico**. Program preň je napísaný v prostredí Arduino IDE.
Raspberry Pi Pico odosiela údaje zo senzora cez USB do počítača. V počítači je spustený *program* napísaný v **Pythone**, ktorý vykresľuje z prijatých dát  fotopletyzmogram a umožňuje z neho určiť periódu srdcovej činnosti.

Zariadenie využívame na hodinách fyziky v Gymnáziu sv. Andreja v Ružomberku pri žiackom experimente v praktickom určovaní periódy a frekvencie činnosti srdca z časového diagramu - fotopletyzmogramu. 

Projekt obsahuje tieto časti:
* Schéma zapojenia senzora MAX30102 ku mikrokontroléru Raspberry Pi Pico
* Ovládací program pre Raspberry Pi Pico, napísaný v prostredí Arduino, ktorý meria a odosiela dáta zo senzora MAX30102 cez USB do počítača
* Program pre počítač v Pythone, ktorý vizualizuje namerané dáta a umožňuje ich spracovanie.
* 3D model krabičky pre zariadenie, ktorú možno vytlačiť na 3D tlačiarni

## Schéma zapojenia

Zapojenie je veľmi jednoduché. Štyrmi vodičmi prepojíme senzor MAX30102 s Raspberry Pi Pico takto:

![a9462c86ff770d523d8c6fc5083603f7e32b6cfe](https://github.com/mateuskoOAMDG/fotopletysmogram/assets/148852957/acda2432-a6f6-47b2-bb33-b10f51187531)

MAX30102 VCC <-> RPi 3V3

MAX30102 GND <-> Rpi GND

MAX30102 SDA <-> Rpi GP4

MAX30102 SCL <-> Rpi GP5

## Ovládací program pre Raspberry Pi Pico

Ovládací program pre Raspberry Pi Pico je vytvorený ako sketch v Arduino IDE. V priečinku `raspberry/` je zdrojový kód sketch-u. Pred skompilovaním treba nanštalovať do Arduino IDE "dosku" (podporu pre) Raspberry Pi Pico. 
Ja som použil v tomto projekte:

[https://github.com/earlephilhower/arduino-pico](https://github.com/earlephilhower/arduino-pico)

## Program na vizualizáciu dát pre počítač

Program na vizualizáciu a spracovanie dát je naprogramovaný v *Pythone* s využitím knižnice *pyserial*.
Na jeho spustenie ich musíte mať nainštalované v počítači. V zátvorke je verzia, pre ktorú bol program odladený:
* **Python** (3.10)[https://www.python.org/downloads/](https://www.python.org/downloads/)
* a knižnicu **pyserial** (3.5) [https://pypi.org/project/pyserial/](https://pypi.org/project/pyserial/)

![obrázok](https://github.com/mateuskoOAMDG/fotopletysmogram/assets/148852957/0e3aa2e2-7e9e-408b-a406-26f28f0b90ee)

## 3D model krabičky

Krabička sa skladá z dvoch častí, vrchej a spodnej. Spodná časť sa len "nacvakne" na vrchnú časť, nie sú potrebné skrutky ani lepenie častí.
Krabičku vytlačte na 3D tlačiarni. V priečinku `/3Dmodel` nájdete dva súbory: **PicoMax30100-V2-Top.stl** a **PicoMax30100-V2-Btm.stl**

![obrázok](https://github.com/mateuskoOAMDG/fotopletysmogram/assets/148852957/773f79c9-50bb-4203-b50b-8db0b2ba4393)

## Metodický materiál

V priečinku `/materials` nájdete návod na praktické cvičenie z fyziky, v ktorom sa meria pulz pomocou tohoto zariadenia.
 
## Verzia 1 ##
Sprístupnil som **Verziu 1**

Arduino skeč pre Raspberry Pi Pico: Fotopletysmogram_V1.ino

Program na zber dát a vizualizáciu: MeraniePulzuSrdca (1.2.2).py

Pôvodná verzia a **Verzia 1** nie sú navzájom kompatibilné. 

Pri použití *MeraniePulzuSrdca (1.2.2).py* je nevyhnutné do Raspberry nahrať *Fotopletysmogram_V1.ino*