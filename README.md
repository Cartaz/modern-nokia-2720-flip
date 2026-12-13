<img src="assets/icon.svg" width="64" height="64" alt="">

# Modern Nokia 2720 Flip (`nokia-beatles`)

Progetto sperimentale per portare un **kernel Linux mainline recente (Linux 7.0 via `msm8916-mainline`)**, il bootloader secondario **`lk2nd`** e una distribuzione Linux minimale (**postmarketOS / Alpine Linux**) sul **Nokia 2720 Flip (`TA-1175`, codename `beatles`)**, passando dallo stack stock **KaiOS 2.5.2.2 + Linux 3.10.49**.

## Riepilogo Dispositivo

| Campo | Valore rilevato |
| --- | --- |
| **Modello / Variante** | HMD Global Nokia 2720 Flip (`TA-1175`, FOTA `23BTS75IT00`) |
| **Codename** | `beatles` (`nokia-beatles`) |
| **SoC** | Qualcomm Snapdragon 205 (**MSM8905**, `soc_id=331`, rev `2.0`, board `msm8909` / QRD `skub`) |
| **CPU / Architettura** | Dual-core ARM Cortex-A7 @ 1,27 GHz (`armv7l`, 32-bit) |
| **GPU** | Qualcomm Adreno 304 (`kgsl-3d0`) |
| **PMIC** | Qualcomm **PM8909** (`pmic_model=65549`) |
| **RAM** | 512 MB fisici (~400 MB visibili al kernel, + 256 MB zram) |
| **Storage** | 4 GB eMMC (`7824900.sdhci`, 33 partizioni GPT) + slot **microSD** (`7864900.sdhci`) |
| **Display interno (`fb0`)** | 240×320, 16 bpp, pannello SPI **`gc9305_second`** (`78b9000.spi` / `spi5.0`) |
| **Display esterno (`fb1`)** | 240×240, 16 bpp, pannello SPI **`gc9305_second` ext** (switch via TLMM GPIO 13) |
| **Input** | Tastiera a matrice 6×4 (`matrix_keypad`), tasti GPIO (`volume_up`, `end_key`), PMIC (`qpnp_pon`), sensore Hall del flip (`hall_sensor1` su GPIO 36) |
| **OS stock** | **KaiOS 2.5.2.2** (Gecko `48.0a2`, Gonk Android 6.0.1 `MMB29M`, firmware `40.00.17.01`) |
| **Kernel stock** | **Linux `3.10.49-g8801858442f`** (GCC 4.8, build 27 aprile 2022) |
| **Stato eFuse / Boot** | `oem_efuse=non-efuse,boot1:nolock` (`BOOT.BF.3.1.2.C2.2-00016`) |

## Perché è fattibile

Il Nokia 2720 Flip condivide quasi l'intera base hardware con il **Nokia 8110 4G (`nokia-argon`)**, che ha già un Device Tree mainline attivo in [`msm8916-mainline/linux`](https://github.com/msm8916-mainline/linux) (branch `wip/msm8916/7.0`) e il supporto in [`lk2nd`](https://github.com/msm8916-mainline/lk2nd) su `msm8905-qrd-skub.dts`, oltre al pacchetto generico `device-qcom-msm8909` di **postmarketOS**.

In più, su questo dispositivo `/sys/kernel/debug/` è risultato accessibile già da ADB non-root, permettendo di mappare in anticipo **GPIO, pinmux, memblock, indirizzi WCNSS PIL, tabella partizioni GPT e `.config` del kernel**.

## Stato Avanzamento

- [x] **Fase 0 — Analisi hardware & dump ADB sanitizzato** (completata, senza dati personali e senza download)
- [ ] **Fase 1 — Backup completo partizioni via EDL (`05c6:9008`) & estrazione DTB stock da `boot.img`**
- [ ] **Fase 2 — Porting e boot di `lk2nd` su `nokia-beatles`**
- [ ] **Fase 3 — Boot kernel Linux 7.0 mainline (USB networking + SSH)**
- [ ] **Fase 4 — Bring-up periferiche core (eMMC/microSD, display SPI `gc9305`, tastierino, flip Hall, batteria/LED)**
- [ ] **Fase 5 — Rootfs postmarketOS / Alpine ottimizzata 240×320 + Wi-Fi / BT / Audio / Display esterno / Modem**
- [ ] **Fase 6 — Upstreaming DTS su `lk2nd`, `msm8916-mainline/linux` e `pmaports`**

## Struttura della Repository

- [`docs/HARDWARE.md`](docs/HARDWARE.md) — Scheda hardware completa, mappa partizioni, mappa memoria `memblock`, pinout GPIO/pinctrl e dettagli firmware stock.
- [`docs/ROADMAP.md`](docs/ROADMAP.md) — Roadmap tecnica dettagliata fase per fase verso Linux 7.0 + `lk2nd` + postmarketOS.
- [`docs/EDL_DUMP_GUIDE.md`](docs/EDL_DUMP_GUIDE.md) — Procedura sicura per il dump EDL completo delle partizioni e l'estrazione del DTB stock da `boot.img`.
- [`hardware/`](hardware/) — Dump sanitizzati estratti via ADB:
  - [`hardware/kernel-3.10.49.config`](hardware/kernel-3.10.49.config) — `.config` completa del kernel stock (`/proc/config.gz`).
  - [`hardware/partitions.txt`](hardware/partitions.txt) — Tabella completa delle 33 partizioni GPT della eMMC.
  - [`hardware/debugfs-gpio-pinctrl-memblock.txt`](hardware/debugfs-gpio-pinctrl-memblock.txt) — Mappa GPIO TLMM, pinmux, pinctrl handles/maps e `memblock`.
  - [`hardware/hardware-sysfs.txt`](hardware/hardware-sysfs.txt) — Dump sanitizzato di `/proc/*` e `/sys/*` (CPU, RAM, framebuffer, input, IRQ, I2C/SPI, LED, regolatori, termiche, audio).
  - [`hardware/build.prop`](hardware/build.prop), [`hardware/b2g-ini.txt`](hardware/b2g-ini.txt), [`hardware/getprop-sanitized.txt`](hardware/getprop-sanitized.txt) — Proprietà di sistema e metadati KaiOS/B2G sanitizzati.
  - [`hardware/keylayouts/`](hardware/keylayouts/) — Layout tasti Android/Gonk (`matrix_keypad.kl`, `gpio-keys.kl`, `qpnp_pon.kl`).

> **Nota privacy & sicurezza**: tutti i file nella directory `hardware/` sono stati ripuliti da seriali univoci, dati personali e identificativi di rete/SIM. I dump binari grezzi e i firmware proprietari restano esclusivamente in locale (`dumps/`, esclusa da Git via `.gitignore`).
