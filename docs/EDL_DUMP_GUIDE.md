# Guida Operativa Fase 1 — Dump Completo via EDL (`05c6:9008`) ed Estrazione DTB

Questa guida è pronta per quando avrai connessione Wi-Fi/traffico dati disponibile e potrai scaricare gli strumenti necessari.

> **Stato attuale (Fase 0)**: via ADB non-root (`uid=2000`, SELinux `Enforcing`) le partizioni raw `/dev/block/mmcblk0p*` non sono leggibili (`Permission denied`), quindi il dump raw della eMMC richiede la modalità **Qualcomm EDL (`05c6:9008`)**.

---

## 1. Strumenti da scaricare (solo quando sarai su Wi-Fi)

1. **`bkerler/edl`** (client Python open-source per Qualcomm Sahara/Firehose):
   - Repo: `https://github.com/bkerler/edl`
2. **Firehose loader per Nokia 2720 Flip (`2720.mbn`)**:
   - Disponibile tramite la community BananaHackers (`edl.bananahackers.net`), HWID `0x000940e100420050`.
   - Salvarlo in `dumps/loaders/2720.mbn` *(la cartella `dumps/` è già in `.gitignore`)*.
3. **Tool per analisi `boot.img` e DTB** (pacchetti leggeri Arch/CachyOS):
   - `dtc` (Device Tree Compiler)
   - `android-tools` (o `unpack_bootimg` / script Python)

---

## 2. Entrare in modalità EDL (`05c6:9008`)

1. Spegnere completamente il Nokia 2720 Flip (o rimuovere e reinserire la batteria).
2. Tenere premuti contemporaneamente **Volume Su + Volume Giù**.
3. Collegare il cavo USB al PC.
4. Verificare sul PC con `lsusb`:
   ```
   ID 05c6:9008 Qualcomm, Inc. Gobi Wireless Modem (QDL mode)
   ```
   *(Se `qcserial` aggancia `/dev/ttyUSB0`, assicurarsi che ModemManager non interferisca; `bkerler/edl` usa direttamente libusb e stacca automaticamente il driver kernel.)*

---

## 3. Regole di Sicurezza Prima di Qualsiasi Scrittura

- **MAI scrivere o cancellare** queste partizioni:
  - Bootchain & TZ: `sbl1`, `sbl1bak`, `aboot`, `abootbak`, `rpm`, `rpmbak`, `tz`, `tzbak`, `DDR`, `sec`
  - EFS / IMEI / Calibrazioni: `modemst1`, `modemst2`, `fsg`, `fsc`, `ssd`, `simlock`, `traceability`, `tunning`, `keystore`, `config`
- Fare **sempre** il dump in sola lettura prima di qualunque test di flash.
- Conservare una copia offline dei backup EFS/IMEI fuori dal PC (mai su GitHub!).

---

## 4. Comandi di Dump EDL (Sola Lettura)

Salvare tutto dentro `dumps/edl-backup/` (già ignorata da Git):

```bash
mkdir -p dumps/edl-backup
LOADER="dumps/loaders/2720.mbn"

# 1. Verifica connessione e lettura tabella GPT
edl printgpt --loader="$LOADER" | tee dumps/edl-backup/gpt.txt

# 2. Backup partizioni critiche di avvio e calibrazione (NON pubblicare MAI online!)
for part in traceability tunning modemst1 modemst2 fsc ssd sbl1 sbl1bak aboot abootbak rpm rpmbak tz tzbak misc splash keystore config simlock hwcfg devinfo DDR fsg sec persist oem; do
  edl r "$part" "dumps/edl-backup/${part}.img" --loader="$LOADER"
done

# 3. Backup partizioni operative principali (kernel, recovery, modem firmware, system)
edl r boot dumps/edl-backup/boot.img --loader="$LOADER"
edl r recovery dumps/edl-backup/recovery.img --loader="$LOADER"
edl r modem dumps/edl-backup/modem.img --loader="$LOADER"
edl r system dumps/edl-backup/system.img --loader="$LOADER"
```

*(Nota: `userdata` non serve backupparla perché contiene solo dati vecchi non necessari.)*

---

## 5. Estrarre e Decompilare il DTB Stock da `boot.img`

Una volta ottenuto `dumps/edl-backup/boot.img`:

```bash
mkdir -p dumps/boot-unpacked

# Estrarre kernel, ramdisk e dt.img/DTB da boot.img (header Android standard)
# (o tramite unpack_bootimg / python script)

# Individuare i DTB (magic 0xd00dfeed) dentro dt.img o in coda allo zImage e decompilarli:
dtc -I dtb -O dts -o dumps/boot-unpacked/stock.dts dumps/boot-unpacked/stock.dtb
```

Dal file `stock.dts` ricaveremo immediatamente:
1. `qcom,msm-id` e `qcom,board-id` per **`lk2nd`**
2. Sequenza init SPI esatta dei due pannelli **`gc9305_second`** + GPIO reset/DC/CS del display esterno
3. Matrice `linux,keymap` completa del tastierino (`matrix_keypad`)
4. Mappa completa `reserved-memory` per **Linux 7.0 mainline**
5. Pin CD microSD, regolatori e nodi PM8909
