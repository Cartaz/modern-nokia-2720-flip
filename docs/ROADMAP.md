# Roadmap di Sviluppo — Linux Mainline 7.0 + `lk2nd` + postmarketOS su Nokia 2720 Flip (`nokia-beatles`)

Obiettivo: portare il **Nokia 2720 Flip (`TA-1175`, `nokia-beatles`)** da **Linux 3.10.49 + KaiOS 2.5.2.2** a **Linux 7.0 mainline (`msm8916-mainline`) + `lk2nd` + postmarketOS / Alpine Linux**, sfruttando la stretta parentela hardware con il **Nokia 8110 4G (`nokia-argon`)** già supportato upstream.

---

## Fase 0 — Ricognizione Hardware & Dump ADB (COMPLETATA)

- [x] Verifica accesso EDL (`05c6:9008`) e ADB (`05c6:9039`).
- [x] Rimozione media personali residui sullo storage interno (`IMG_0001.jpg`, `VID_0002.3gp`).
- [x] Dump completo senza download:
  - `.config` del kernel stock (`Linux 3.10.49`)
  - Tabella GPT delle 33 partizioni eMMC (`partitions.txt`)
  - GPIO TLMM, pinmux, pinctrl handles/maps, `memblock` e indirizzi WCNSS PIL (`0x8d500000`)
  - Info pannelli SPI (`gc9305_second` interno + esterno), sensore Hall, tastiera a matrice 6×4, keylayouts, audio `skub`, PM8909
  - Verifica stato eFuse: `oem_efuse=non-efuse,boot1:nolock`
- [x] Creazione repository GitHub con documentazione e dump sanitizzati.

---

## Fase 1 — Backup Completo EDL & Estrazione DTB Stock *(prossimo step appena disponibile Wi-Fi/traffico dati)*

> **Vincolo attuale**: in pausa fino a disponibilità di connessione senza limiti di giga (richiede il download di `bkerler/edl` + firehose loader `2720.mbn` + `dtc`).

- [ ] Installare `bkerler/edl` (o `qdl`) e recuperare il firehose loader `2720.mbn` (HWID `0x000940e100420050`).
- [ ] Eseguire in locale (in `dumps/edl-backup/`, escluso da Git) il **backup completo** di tutte le partizioni critiche e di sistema:
  - `gpt` (`PrimaryGPT` / `BackupGPT`), `modemst1`, `modemst2`, `fsg`, `fsc`, `ssd`, `persist`, `traceability`, `tunning`, `simlock`, `hwcfg`, `devinfo`, `sec`, `keystore`, `config`
  - `aboot`, `sbl1`, `rpm`, `tz`, `modem`, `splash`, **`boot`**, **`recovery`**, `oem`, `system`
- [ ] Scompattare `boot.img` stock (header, kernel `zImage`, `ramdisk`, appended DTB / `dt.img`).
- [ ] Decompilare il **DTB stock** con `dtc -I dtb -O dts` per ricavare i dettagli ancora mancanti:
  - Sequenze di inizializzazione SPI esatte dei pannelli `gc9305_second` (interno ed esterno) + GPIO reset/DC/CS del pannello esterno
  - Matrice esatta `linux,keymap` (riga/colonna → keycode) di `matrix_keypad`
  - Mappa completa `reserved-memory` (`mpss`, `mba`, `tz`, `rmtfs`, `wcnss`, `splash`)
  - Pin CD della microSD (`7864900.sdhci`), regolatori display/backlight/tastiera e configurazione `hall_sensor1`
  - `qcom,msm-id` e `qcom,board-id` esatti letti da `aboot`
- [ ] Estrarre da `modem` (`VFAT`) e `persist` i firmware binari locali necessari a `msm-firmware-loader` (WCNSS, MBA, MPSS, `WCNSS_qcom_wlan_nv.bin`).

Vedi dettagli operativi in [`EDL_DUMP_GUIDE.md`](EDL_DUMP_GUIDE.md).

---

## Fase 2 — Bring-up di `lk2nd` (Bootloader Secondario + Fastboot)

- [ ] Clonare [`msm8916-mainline/lk2nd`](https://github.com/msm8916-mainline/lk2nd) e installare toolchain `arm-none-eabi-gcc`.
- [ ] Aggiungere il nodo `nokia-beatles` in `lk2nd/device/dts/msm8909/msm8905-qrd-skub.dts` (accanto a `nokia-argon`), includendo:
  - `compatible = "nokia,beatles"`
  - `lk2nd,dtb-files = "msm8905-nokia-beatles"`
  - Match del pannello SPI `gc9305_second` (o match alternativo via board/cmdline se il bootloader stock non espone il panel name in cmdline)
  - Tasti menu navigazione `lk2nd` (es. `volume-up` su GPIO 90 / `end_key` su GPIO 98)
- [ ] Compilare `lk2nd-msm8909.img`.
- [ ] **Test sicuro di avvio**:
  - Flashare `lk2nd` sulla partizione `boot` (o `recovery` per un primo test non invasivo!) tramite `edl w boot lk2nd-msm8909.img`.
  - Verificare che `aboot` accetti `lk2nd` senza errori di firma (favorito da `oem_efuse=non-efuse,boot1:nolock`).
  - Confermare la comparsa di **`fastboot devices`** e il boot menu su display / `fastboot oem`!
  - Verificare il ripristino immediato del `boot.img` stock via `fastboot` o `edl` (test del piano B).

---

## Fase 3 — Prima Accensione con Kernel Linux 7.0 Mainline

- [ ] Clonare [`msm8916-mainline/linux`](https://github.com/msm8916-mainline/linux) (branch `wip/msm8916/7.0`, o l'ultimo branch disponibile).
- [ ] Creare `arch/arm/boot/dts/qcom/qcom-msm8905-nokia-beatles.dts` partendo da `qcom-msm8905-nokia-argon.dts` e adattando:
  - `reserved-memory` dal DTB stock + `memblock`
  - `sdhc_1` (eMMC `7824900`) e `sdhc_2` (microSD `7864900`)
  - USB (`78d9000.usb` + `usb_hs_phy`)
  - `pstore` / `ramoops` (fondamentale per leggere i log `dmesg` in caso di panic senza UART saldata!)
- [ ] Compilare `zImage` + `qcom-msm8905-nokia-beatles.dtb` (ARM 32-bit `arm-linux-gnueabihf-`).
- [ ] Costruire una prima immagine `postmarketOS` (`device-qcom-msm8909`, UI `console` / `none`, rootfs su **microSD** o `userdata`) con `pmbootstrap`.
- [ ] **Milestone 1**: avviare **Linux 7.0** tramite `fastboot boot` (senza flash permanente) e collegarsi via **USB RNDIS + SSH (`ssh user@172.16.42.1`)**, verificando `uname -a` = `Linux 7.0.x armv7l`!

---

## Fase 4 — Bring-up Periferiche Core

Una volta dentro Linux 7.0 via SSH:

1. **Storage**: verificare accesso stabile a eMMC (`mmcblk0`) e microSD (`mmcblk1`) per dual-boot KaiOS (eMMC) + Linux 7.0 (microSD).
2. **Input**:
   - `matrix-keypad` su TLMM colonne `(1, 6, 7, 52, 56, 99)` e righe `(94, 95, 96, 97)` con keymap esatta dal DTB stock.
   - `gpio-keys`: `volume_up` (GPIO 90), `end_key` (GPIO 98), tasti PMIC (`pm8909_pon`).
   - `hall_sensor1` (GPIO 36) come `SW_LID` (`gpio-keys`) per rilevare apertura/chiusura dello sportellino!
3. **Display primario SPI (`gc9305`, 240×320)**:
   - Abilitare `blsp_spi5` (`78b9000.spi`, GPIO 16–19), `panel_switch_gpio` (GPIO 13), reset (GPIO 25), backlight (`pm8909` WLED/PWM).
   - Verificare/adattare il driver DRM Tiny / `panel-mipi-dbi` (o `gc9305` già usato su `nokia-argon`) per ottenere framebuffer `fbcon` e console Linux direttamente sullo schermo interno!
4. **LED & Alimentazione**:
   - `lcd-backlight`, `button-backlight`, torcia `SY7807` (GPIO 32), LED rosso.
   - Batteria `FIH1500` + ricarica USB + BMS `pm8909` + shutdown/reboot puliti.

---

## Fase 5 — Sistema Operativo Usabile & Periferiche Avanzate

- [ ] **Wi-Fi & Bluetooth**: WCNSS (`qcom,wcnss-pil` a `0x8d500000`, `wcn36xx`, firmware estratti da `/firmware` + `WCNSS_qcom_wlan_nv.bin`, BT via `hci_smd`/WCNSS).
- [ ] **Interfaccia utente per schermo 240×320 senza touch**:
  - Opzione 1: `fbcon` / `kmscon` + TUI custom leggera (Python/Rust/C, menu stile feature phone con T9/D-pad) — consumo RAM < 40 MB!
  - Opzione 2: micro-compositor Wayland (`cage` / `sway` / `bananarchy`-style) con navigazione da tastiera.
  - Gestione automatica `SW_LID` (chiusura flip → sospensione o passaggio al display esterno).
- [ ] **Display esterno SPI (`gc9305` 240×240)**:
  - Commutazione GPIO 13 (`panel_switch_gpio`) e secondo pannello SPI (orologio/notifiche a flip chiuso).
- [ ] **Audio**: `msm8909-skub` / `wcd` PDM su GPIO 59–64 + ALSA UCM (altoparlante, capsula auricolare, jack 3,5 mm, microfono).
- [ ] **Modem 4G LTE (`remoteproc` MPSS + ModemManager / oFono)**: obiettivo stretch per dati/SMS/chiamate su Linux mainline.

---

## Fase 6 — Pulizia & Upstreaming

- [ ] Ripulire e testare i commit DTS/patch su `lk2nd` e `msm8916-mainline/linux`.
- [ ] Aprire PR upstream per aggiungere `nokia-beatles` (Nokia 2720 Flip) a:
  1. `msm8916-mainline/lk2nd`
  2. `msm8916-mainline/linux` (`qcom-msm8905-nokia-beatles.dts`)
  3. `postmarketOS/pmaports` (supporto sotto `device-qcom-msm8909` + pagina wiki `Nokia 2720 Flip (nokia-beatles)`).
