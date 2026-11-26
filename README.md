# Hőmérséklet és gyorsulás beolvasása – Nexys A7

Verilog projekt a Digilent Nexys A7 (Artix-7) kártyára. A kártyán található ADT7420 hőmérőt (I2C) és ADXL362 gyorsulásmérőt (SPI) olvassa ki, az adatokat másodpercenként egyszer szöveges sorként elküldi UART-on, a hőmérsékletet a 7 szegmenses kijelzőn is megjeleníti, a kártya dőlését pedig LED sávon mutatja.

Példa a soros terminál kimenetére:

```
T=+25.3C X=+0.012g Y=-0.003g Z=+1.001g
```

## Fájlok

| Fájl | Szerep |
| --- | --- |
| `top.v` | Felső modul: vezérlő állapotgép, modulok összekötése, állapot-LED-ek |
| `adt7420_reader.v` | Hőmérő kiolvasása I2C-n (cím: 0x4B, hőmérséklet-regiszter: 0x00) |
| `adxl362_reader.v` | Gyorsulásmérő inicializálása és kiolvasása SPI-n (mód 0, SCLK = 1 MHz) |
| `sensor_formatter.v` | A nyers értékekből 40 karakteres szöveges sor építése |
| `uart_tx.v` | Soros adó, 115200 baud, 8N1 |
| `seg7_temp.v` | Hőmérséklet kijelzése a 7 szegmenses kijelzőn |
| `tilt_bar.v` | Gyorsulásérték átalakítása 9 LED-es dőlésjelzővé |
| `nexys_a7_sensor_uart.xdc` | Lábkiosztás és órajel-megkötés |
| `tick_gen.v` | Korábbi időalap-generátor, a végleges `top` nem használja |

## Működés

A `top` állapotgépe 10 Hz-cel (100 ms-onként) új mérést indít: előbb a hőmérőt, majd a gyorsulásmérőt olvassa ki. Minden tizedik mérés után a `sensor_formatter` egy szöveges sort küld a `uart_tx` modulnak, így a terminálon másodpercenként egy sor jelenik meg. Ha egy lépés 0,5 másodpercen belül nem fejeződik be, a LED4 jelzi az időtúllépést.

```
WAIT → WTEMP → WACC → (10. minta?) → WFMT → WAIT
              ↓ 0,5 s      ↓ 0,5 s
          időtúllépés → LED4, vissza a WAIT-be
```

### Mértékegységek

- **Hőmérséklet:** az ADT7420 13 bites alapmódjában a 16 bites regiszter értéke 128-cal osztva adja a hőmérsékletet °C-ban. A kimenet tizedfok pontosságú.
- **Gyorsulás:** az ADXL362 ±2 g tartományban 1 LSB = 1 mg, a 12 bites érték előjelesen kiterjesztve közvetlenül ezredg. A kimenet g-ben, három tizedesjeggyel jelenik meg.
- A szenzor a gravitációs gyorsulás vetületét méri a tengelyeken. Vízszintesen fekvő kártyánál Z ≈ +1 g, X és Y ≈ 0, ebből látszik a kártya dőlése.

## Használat

1. Hozz létre egy Vivado projektet az Artix-7 XC7A100T-1CSG324C eszközre (Nexys A7-100T), vagy az A7-50T megfelelőjére.
2. Add hozzá a `.v` fájlokat design source-ként, az `.xdc` fájlt constraints-ként. A felső modul a `top`.
3. Generálj bitstreamet, és töltsd le a kártyára.
4. Nyiss soros terminált (például PuTTY): **115200 baud, 8 adatbit, nincs paritás, 1 stopbit, flow control nélkül**. A COM port száma az Eszközkezelőben látszik.
5. Másodpercenként egy sornak kell megjelennie a hőmérséklettel és a három tengely értékével.

Reset: `CPU RESET` gomb (aktív alacsony).

## Kimenetek

### LED-ek

| LED | Jelentés |
| --- | --- |
| LED0 | Szívverés, villog, ha a rendszer él |
| LED1 | Hőmérséklet beolvasása sikeres |
| LED2 | Gyorsulásmérő beolvasása sikeres |
| LED3 | Ment már ki adat UART-on |
| LED4 | Időtúllépés volt egy beolvasásnál |
| LED5 | I2C protokollhiba a hőmérőnél |
| LED6 | A hőmérő olvasása lezárult (rövid impulzus) |
| LED7–LED15 | Dőlésjelző az Y tengelyből, a LED11 a közép |

### Dőlésjelző küszöbei (Y gyorsulás)

| Y gyorsulás (mg) | Világító LED-ek |
| --- | --- |
| -100 és 100 között | LED11 (közép) |
| ≥ 100, ≥ 250, ≥ 450, ≥ 700 | LED12, majd LED13, LED14, LED15 egymás után |
| ≤ -100, ≤ -250, ≤ -450, ≤ -700 | LED10, majd LED9, LED8, LED7 egymás után |

### 7 szegmenses kijelző

A hőmérséklet a jobb oldali digiteken jelenik meg tizedesponttal és `C` betűvel (például ` 25.3C`). Negatív érték esetén a számjegyektől balra egy `-` jel látszik.

## Lábkiosztás (kivonat)

| Jel | Láb | Megjegyzés |
| --- | --- | --- |
| `CLK100MHZ` | E3 | 100 MHz órajel |
| `CPU_RESETN` | C12 | Reset gomb |
| `TMP_SCL`, `TMP_SDA` | C14, C15 | ADT7420 I2C, az SDA-n felhúzás (PULLUP) |
| `ACL_MISO`, `ACL_MOSI`, `ACL_SCLK`, `ACL_CSN` | E15, F14, F15, D15 | ADXL362 SPI |
| `UART_RXD_OUT` | D4 | Az FPGA adója a USB-UART felé (nem a C4!) |

A teljes lábkiosztás az `nexys_a7_sensor_uart.xdc` fájlban található.

## Hibaelhárítás

- **A terminálban semmi nem jelenik meg:** ellenőrizd a baudrate-et és a COM portot, és hogy az XDC-ben a `UART_RXD_OUT` a D4 lábra van kötve.
- **A LED4 másodpercenként villog:** valamelyik szenzor nem válaszol, az olvasás időtúllépéssel ért véget.
- **A LED2 sosem világít:** a gyorsulásmérő nincs mérési módban, vagy az SPI vonalak nincsenek jól kötve.
- **A hőmérséklet 0 vagy hibás:** nézd meg a LED5-öt (I2C hiba) és az SDA felhúzást az XDC-ben.
- **Bitstream-hiba a hiányzó lábak miatt:** az XDC-nek tartalmaznia kell az összes kimenetet (`LED`, `SEG`, `DP`, `AN`), és a `tilt_bar.v`, `seg7_temp.v` fájlt hozzá kell adni a projekthez.

## Fejlesztés során talált hibák

1. A UART adóláb hiányzott az XDC-ből, ezért nem jött adat.
2. A gyorsulásmérő modul az egyórajeles start impulzust elvesztette, ezért időtúllépés lett.
3. Az SPI írás utolsó órajele nem jött létre, ezért a szenzor nem lépett mérési módba.
4. A formatter kézfogás nélkül küldött karaktereket, ezért minden második elveszett.

## Szerző

[Név] · [Neptun-kód]
