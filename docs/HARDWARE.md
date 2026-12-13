# Scheda Hardware & Firmware Stock — Nokia 2720 Flip (`nokia-beatles`)

Dati rilevati direttamente dal dispositivo tramite ADB e `debugfs` (dump sanitizzati in [`../hardware/`](../hardware/)).

---

## 1. Identificazione e Sistema Stock

- **Produttore / Modello**: HMD Global — Nokia 2720 Flip (`TA-1175`, codename `beatles`)
- **Codice FOTA**: `23BTS75IT00` (variante europea/italiana, dual-SIM `dsds`)
- **Sistema Operativo**: **KaiOS 2.5.2.2** (`B2G`, BuildID `20220427112957`, API Daemon `1.4.36`)
  - **Motore Gecko**: `48.0a2`
  - **Base Gonk / HAL**: Android `6.0.1` (`MMB29M`, SDK `23`)
  - **Firmware FIH**: `40.00.17.01` (`beatles-user`, `dev-keys`, compilato su `bjfih026` il 27 aprile 2022)
- **Kernel stock**: `Linux 3.10.49-g8801858442f #1 SMP PREEMPT Wed Apr 27 11:27:47 CST 2022 armv7l` (GCC 4.8, `QC_8905_3_10_49_SEC_1`)
- **Sicurezza stock**: SELinux `Enforcing`, `ro.secure=1`, `ro.debuggable=0`, `ro.adb.secure=0`
- **Stato eFuse / Bootloader**:
  - `/sys/devices/soc0/image_version`: `00:BOOT.BF.3.1.2.C2.2-00016`
  - `/sys/devices/soc0/oem_efuse`: **`non-efuse,boot1:nolock`**

---

## 2. SoC, CPU, RAM e Mappa Memoria (`memblock`)

- **SoC**: Qualcomm **MSM8905** (Snapdragon 205, piattaforma board `msm8909`, `hw_platform=QRD`, `platform_subtype=QRD`, `platform_subtype_id=0`, `platform_version=0x10000`, `soc_id=331`, `raw_id=148`, rev `2.0`, `build_id=8909A-DAASANAZA-40000000`)
- **CPU**: 2× ARMv7 Cortex-A7 (`CPU part 0xc07`, rev 5, `armv7l`, fino a `1267200` kHz, NEON/VFPv4/IDIV)
- **GPU**: Qualcomm Adreno 304 (`1c00000.qcom,kgsl-3d0`, firmware `a300_pfp.fw` / `a300_pm4.fw`)
- **Video DSP**: Venus (`1de0000.qcom,venus`, `1d00000.qcom,vidc`)
- **RAM**: 512 MB (`0x80000000`–`0x9fffffff`), ~400 MB disponibili al kernel (`MemTotal: 409248 kB`), zram `256 MB`

### Mappa memoria rilevata (`/sys/kernel/debug/memblock/*` e `dmesg`)

Regioni RAM usabili (`memblock/memory`):
- `0x80000000 .. 0x849fffff` (~74 MB)
- `0x84b00000 .. 0x87bfffff` (~49 MB)
- `0x8da00000 .. 0x9fffffff` (~294 MB)

Buchi / regioni riservate osservate:
- `0x84a00000 .. 0x84afffff` (1 MB — riservata firmware/TZ/RPM)
- `0x87c00000 .. 0x8d9fffff` (94 MB — area riservata sottosistemi Qualcomm):
  - `0x87ce0000`: `qcom,dsp_sharedmem`
  - `0x87cf0000`: `qcom,mdm_sharedmem`
  - `0x87d00000`: `qcom,smem`
  - `0x87e00000`: `qcom,qseecom`
  - `0x8d500000 .. 0x8d9fc000`: **`wcnss` (Pronto PIL)** confermato da `dmesg` (`subsys-pil-tz a21b000.qcom,pronto`)
- `memblock/reserved` aggiuntive dentro la RAM visibile: `0x8f800000..0x8fffffff` (8 MB), `0x9f3e6000..0x9fffffff` (~12 MB)

> **Nota porting**: confrontare questi range con `qcom-msm8905-nokia-argon.dts` e verificare gli indirizzi completi di `mpss`, `mba`, `tz`, `rmtfs` nel DTB estratto da `boot.img` in Fase 1.

---

## 3. Display (Doppio Schermo SPI)

Entrambi gli schermi sono pilotati via SPI dal controller **BLSP1 QUP5 (`78b9000.spi` / `spi5.0`, `mdss-spi-client`)** con switch hardware tramite GPIO:

| Framebuffer | Risoluzione | BPP | Pannello rilevato | Ruolo |
| --- | --- | --- | --- | --- |
| `fb0` (`qcom,mdss_spi.30`) | **240×320** (`virtual_size 240,640`) | 16 | `gc9305_second qvga command mode spi panel` | Display interno principale (`primary_panel=1`) |
| `fb1` (`qcom,mdss_spi_ext.31`) | **240×240** (`virtual_size 240,480`) | 16 | `gc9305_second qvga command mode spi ext panel` | Display esterno sul guscio (`primary_panel=0`) |

Dettagli pinout display ricavati da `debugfs/gpio`, `pinmux-pins` e `dmesg`:
- **Bus SPI5 (`78b9000.spi`)**: TLMM GPIO **16, 17, 18 (CS0), 19**
- **`panel_switch_gpio`**: TLMM **GPIO 13** (`gpio-924`, commuta display principale/esterno; `dmesg`: `open main panel ,sw=924`)
- **Primary panel RESET**: TLMM **GPIO 25** (`gpio-936`, confermato da `dmesg`: `mdss_spi_panel_reset, rst is 936`)
- **`panel_te_gpio` (TE)**: TLMM **GPIO 21** (`gpio-932`) e **GPIO 24** (`gpio-935`, mux `mdss-te-pin`)
- **External panel RESET**: gruppo pinctrl `mdss-ext-rst-pin` (GPIO esatto da confermare nel DTB estratto in Fase 1)

---

## 4. Mappa GPIO TLMM & Pinmux (Base TLMM = `911`)

Estratta da `/sys/kernel/debug/gpio` e `/sys/kernel/debug/pinctrl/1000000.pinctrl/pinmux-pins`:

| TLMM GPIO | Linux GPIO | Owner / Funzione | Note |
| --- | --- | --- | --- |
| **1, 6, 7, 52, 56, 99** | `912, 917, 918, 963, 967, 1010` | `matrix_keypad` (6 colonne) | `out lo` |
| **94, 95, 96, 97** | `1005, 1006, 1007, 1008` | `matrix_keypad` (4 righe) | `in hi`, IRQ `422..425` |
| **8, 9, 10, 11** | — | `78ba000.spi` (`spi0`, `ese`) | `spi0-active` / `cs0` |
| **13** | `924` | `panel_switch_gpio` | Switch LCD interno/esterno (`out lo`) |
| **16, 17, 18, 19** | — | `78b9000.spi` (`spi5`, LCD SPI) | MOSI/MISO/CS0/CLK |
| **21** | `932` | `panel_te_gpio` | Tearing Effect LCD (`in lo`) |
| **24** | `935` | `panel_te_gpio` (`qcom,mdss_spi.30`) | `mdss-te-pin`, IRQ `421` (`TE_GPIO`) |
| **25** | `936` | Primary LCD Reset | Confermato in `dmesg` (`rst is 936`) |
| **29, 30** | — | `78b7000.i2c` (`i2c-3`, camera) | `pmx_i2c_3` |
| **32** | — | `flashlight.68` | Driver LED **SY7807** (`SY7807_pins`) |
| **36** | `947` | `hall_sensor1_gpio` | Sensore Hall apertura/chiusura flip (`in hi`, IRQ `323`) |
| **40–44** | — | `a000000.qcom,wcnss-wlan` | WCNSS 5-wire (`wcnss_5wire_pins`) |
| **59–64** | — | `sound.72` | Codec audio PDM (`cdc-pdm-lines`) |
| **90** | `1001` | `volume_up` (`gpio_keys.71`) | `in hi`, IRQ `490` |
| **98** | `1009` | `end_key` (`gpio_keys.71`) | `in hi`, IRQ `491` (`tlmm_gpio_key`) |

---

## 5. Input, Bus, Alimentazione, Audio e Connettività

- **Dispositivi di input**:
  - `event0`: `matrix_keypad` (`gpio-matrix-keypad`, 6×4, layout in [`../hardware/keylayouts/matrix_keypad.kl`](../hardware/keylayouts/matrix_keypad.kl))
  - `event1`: `hall_sensor1` (`hall-switch`, stato flip in `/sys/devices/soc.0/hall_sensor1.73/hall_status`)
  - `event2`: `qpnp_pon` (`ENDCALL`/Power, `VOLUME_DOWN`, `DPAD_DOWN`)
  - `event3`: `gpio-keys` (`VOLUME_UP`, `END_KEY`, `ASSIST` / SOS)
  - `event4` / `event5`: `msm8909-skub-snd-card` Button Jack & Headset Jack
- **I2C**:
  - `i2c-2` (`78b6000.i2c`): `2-0028` (`nq-nci`)
  - `i2c-3` (`78b7000.i2c`): `3-0002` (`camera`), `3-0003` (`actuator`), `3-006d` (`eeprom`)
- **PMIC / Batteria / LED**:
  - PMIC **PM8909** via SPMI (`200f000.qcom,spmi`), regolatori `s1`, `s2`, `l1..l15`, `l17`, `l18`
  - Batteria `FIH1500` (1500 mAh, 4,4 V max design, BMS `qpnp_vmbms` + charger `qpnp_lbc`)
  - LED: `lcd-backlight` (0–255), `button-backlight` (0–40), `flashlight` / `torch-light0` (SY7807, GPIO 32), `red`
- **Audio**: `msm8909-skub-snd-card` (`msm8x16-asoc-wcd`, PDM su GPIO 59–64, configurazione `mixer_paths_qrd_skub.xml`)
- **Connettività**:
  - **Wi-Fi / BT / FM**: WCNSS Pronto (`a21b000.qcom,pronto`, IRIS reg `0x91100004`, NV bin 31719 byte, BT over SMD, `qcom,iris-fm`)
  - **Modem 4G LTE**: Qualcomm MSM8905 MSS (`4080000.qcom,mss`, dual-SIM: slot 0 GSM/WCDMA/LTE, slot 1 GSM/WCDMA)
  - **USB**: `78d9000.usb` (`msm_hsusb`, ChipIdea USB 2.0 OTG)
- **Storage**:
  - `mmc0` (`7824900.sdhci`): eMMC ~3,64 GiB (`3817472` blocchi da 1 KiB + `4 MiB` RPMB)
  - `mmc1` (`7864900.sdhci`): slot **microSD** esterno

---

## 6. Tabella Partizioni eMMC (`mmcblk0`)

Estratta da `/sys/block/mmcblk0/mmcblk0p*/uevent` (settori da 512 byte). File completo: [`../hardware/partitions.txt`](../hardware/partitions.txt).

| # | Nome | Start (settori) | Dimensione | Criticità |
| --- | --- | ---: | ---: | --- |
| 1 | `traceability` | 34 | 1 MiB | Backup obbligatorio (dati fabbrica) |
| 2 | `tunning` | 2082 | 3 MiB | Backup obbligatorio |
| 3–4 | `modemst1`, `modemst2` | 8226, 14370 | 3 MiB ×2 | **CRITICA EFS/IMEI — MAI SOVRASCRIVERE** |
| 5–6 | `fsc`, `ssd` | 20514, 20516 | 1 KiB, 8 KiB | **CRITICA — MAI SOVRASCRIVERE** |
| 7–8 | `sbl1`, `sbl1bak` | 20532, 21556 | 512 KiB ×2 | **CRITICA BOOTCHAIN — MAI TOCCARE** |
| 9–10 | `aboot`, `abootbak` | 22580, 24628 | 1 MiB ×2 | **CRITICA BOOTLOADER — MAI TOCCARE** |
| 11–14 | `rpm`/`bak`, `tz`/`bak` | 26676–30260 | 512 / 768 KiB ×2 | **CRITICA FIRMWARE — MAI TOCCARE** |
| 15–17 | `pad`, `misc`, `splash` | 31796–35892 | 1, 1, 10 MiB | Backup consigliato |
| 18–21 | `keystore`, `config`, `simlock`, `hwcfg` | 56372–68660 | 512 KiB – 5 MiB | **Backup obbligatorio — NON sovrascrivere** |
| 22 | `modem` | 131072 | 84 MiB | Firmware radio/WCNSS/Adreno (VFAT `/firmware`) |
| 23–26 | `devinfo`, `DDR`, `fsg`, `sec` | 303104–311360 | 1 MiB, 32 KiB, 3 MiB, 16 KiB | **`fsg`/`DDR`/`sec` CRITICHE — MAI TOCCARE** |
| 27 | **`boot`** | 311392 | **~25 MiB** (`25552 KiB`) | **Target per `lk2nd` (dopo backup!)** |
| 28 | **`recovery`** | 362496 | **25 MiB** (`25600 KiB`) | Target alternativo test / recovery |
| 29 | `persist` | 413696 | 32 MiB | Calibrazioni Wi-Fi/BT/sensori (**backup!**) |
| 30 | **`system`** | 479232 | **800 MiB** | OS stock KaiOS (oppure rootfs Linux) |
| 31 | `cache` | 2117632 | 200 MiB | Cache |
| 32 | `oem` | 2527232 | 2 MiB | Config OEM |
| 33 | **`userdata`** | 2621440 | **~2,39 GiB** | Dati utente / rootfs Linux alternativa |
