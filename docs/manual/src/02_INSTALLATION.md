# 2. Installation

## 2.1 What you need

An Ultimate 64 (Elite, Elite II) with firmware 3.15a or later, with an REU
enabled (16 MB is best: the RAM disk, songs and the line editor's history
use it). Upic Lite graphics (MODE 1, 2, 4, 5, 6 with square pixels)
need a 64 MHz machine (Ultimate 64 Elite II, C64 Ultimate).

The **Commodore 64 Ultimate** is not fully supported yet: U64 BBC BASIC
relies on features of the Ultimate 64 firmware 3.15a, which Commodore has
not yet released in a C64 Ultimate firmware update.

**Which cartridge file for which firmware:**

| Your machine | Start this file |
|---|---|
| Ultimate 64, firmware **3.16 or newer** | `u64bbc-tmb.crt` |
| Ultimate 64, firmware **3.15 / 3.15a** | `u64bbc-tmb-fw315.crt` |
| Commodore 64 Ultimate | `u64bbc-tmb-fw315.crt` |

The two files hold the same program. Only the cartridge's type number
differs: firmware 3.16 gave the TwoMegabyter cartridge the number 88, and 87
is now another cartridge (Magic Desk Plus). **With the wrong file BASIC does
not start (a blank screen, or the Ultimate refuses the file): reset, and
start the other one.** Nothing is damaged by it. After updating your Ultimate from 3.15 to 3.16,
change to `u64bbc-tmb.crt`, also where you set it as the cartridge that
starts at power-on. The Ultimate's menu shows the firmware version at the top.

## 2.2 The cartridges

| File | Type | For |
|---|---|---|
| `u64bbc-tmb.crt` | Protovision TwoMegabyter (CRT type 88) | the Ultimate 64 with firmware 3.16 or later: the Command Interface, REU, Ultimate Audio and turbo all usable |
| `u64bbc-tmb-fw315.crt` | the same as CRT type 87 | firmware 3.15 / 3.15a and the Commodore 64 Ultimate |
| `u64bbc-ef.crt` | EasyFlash, subtype 1 | VICE, and as a fallback (no Ultimate Audio; the firmware moves the Command Interface to `$DE1C`) |

Copy the `.cfg` with the same name next to the `.crt`. Started from the
Ultimate's file browser, the cartridge loads it: the Command Interface,
the REU, the Ultimate Audio mapping and the U64 turbo registers are
switched on, and 8 UltiSIDs are set up for sound (UltiSID 1 at `$D400`,
UltiSID 2 at `$D420`, each split four ways). The settings are loaded
into memory only, not saved to flash. Started another way, `*SID SETUP`
sets up the SIDs.

## 2.3 Installing with make deploy

From a PC with the source (chapter 3), `make deploy` puts the
cartridges, their `.cfg` files and all demos on the Ultimate over FTP:

```
/<drive>/idi8b/u64bbcbasic/           the cartridges and .cfg files
/<drive>/idi8b/u64bbcbasic/demos/     classics, music, net, sound, ...
```

The Ultimates' addresses and drives come from `.env` in the source
folder (`ULTIP1 = 192.168.1.148`, `ULTDRV1 = SD`; a second Ultimate as
`ULTIP2`, `ULTDRV2`). By hand: copy the same files with the Ultimate's
FTP server or a USB stick.

## 2.4 Starting

Select the cartridge file for your firmware (section 2.1) in the
Ultimate's file browser and run it. The
machine starts in the C64 text screen at BBC BASIC's prompt:

```
U64 BBC BASIC 1.0.1
BASIC 3.10 (C)1983 Acorn
CPU turbo (maximum)
>
```

The demos: `*DIR` into a demo folder and `CHAIN` a program, e.g.

```
*DIR /SD/idi8b/u64bbcbasic/demos/music
CHAIN "MUSIC"
```
