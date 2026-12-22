# MF601STC_V02 (M9S-LCD) — Screenless OpenWrt Daily-Driver Setup & Field Notes

Personal configuration, test logs, photos, and hardware findings from running [`akbar-npj/msm8916-openwrt#247`](https://github.com/akbar-npj/msm8916-openwrt/pull/247) (`feat/board-mf601stc-v02`, commit `9aae5b7e`) on a real **`MF601STC_V02`** (`M9S-LCD`) 4G LTE MiFi router — later converted to **screenless/headless** operation after the LCD ribbon tore during housing modification.

Related hardware teardown & EDL (`05c6:9008`) guide: [`ArgynSys/MF601STC_V02-M9S-LCD`](https://github.com/ArgynSys/MF601STC_V02-M9S-LCD)

---

## Device & Firmware Under Test

- **PCB / Stock Android:** `MF601STC_V02` / `MF601STC_LCD_V03_ZX_DD_TN_N_241017`
- **Baseband:** `MF601S-EU 20230102` (stock `modem.*` + `mba.mbn` kept intact)
- **eMMC:** `7,634,944` × 512 B sectors (`0x748000`)
- **OpenWrt Build:** `board-build_mf601stc-v02_9aae5b7e.zip` (Actions run `50839267446`), kernel `6.12.112 #0 SMP PREEMPT aarch64`
- **Identity:** `mf601stc-v02,generic`, LAN `192.168.8.1/24` (`br-lan`: `usb0` + `phy0-ap0`)

---

## What Works

- **CPU / RAM / Storage:** 4/4 cores online (`200 / 400 / 800 MHz`), `382 MB` RAM (`~227 MB` free), `3.2 GB` `/overlay` (`~2%` used)
- **Wi-Fi (`WCN3620`):** `wcn36xx-mf601` (`ra_start_rate override -1`, powersave disabled), AP up
- **USB Gadget:** `1d6b:0104` Multifunction Composite Gadget (`usb0` / `enp0s20f0u4i2`), IPv6 link-local SSH works
- **LTE / Modem:** `Tele2 RU (25020, home)`, `LTE`, bands `B1/B3/B7/B8/B20/B38/B40/B41`, `SIM_EN` (`gpio24`) = `1`
- **Audio:** `msm8916-voice` ALSA card probes cleanly
- **LCD (prior to ribbon tear):** `ST7735S` 128×128 SPI3 + MPP4 backlight (`panel-mipi-dbi-spi` + `lcd-dashboard`) worked on first boot

---

## Speedtest Result (LTE, Tele2 RU)

Measured directly on the router using the static `aarch64` `qms_lib` CLI from [speedtest.ru](https://speedtest.ru/applications/linux) (installed at `/usr/local/bin/qms_lib`, symlinked to `/usr/bin/speedtest`):

| Metric | Result |
| --- | --- |
| Server | `Спидтест НСК1 - Новосибирск` (+3) |
| Idle Latency / Jitter | **`23 ms` / `4 ms`** |
| Download | **`22.8 Mbit/s`** (peak `25.28 Mbit/s`, `43.06 MB`) |
| Upload | **`18.92 Mbit/s`** (peak `40.24 Mbit/s`, `35.8 MB`) |
| Result Link | https://speedtest.ru/result/dd89c61b7d79b1f8921dd1a1f27bfecb |

---

## Screenless / Headless Daily-Driver Config

### 1. Disable LCD services (saves CPU & battery)
```sh
/etc/init.d/lcd-dashboard stop && /etc/init.d/lcd-dashboard disable
/etc/init.d/lcd-control stop && /etc/init.d/lcd-control disable
echo 0 > /sys/class/backlight/backlight-lcd/brightness
```

### 2. Fast `remoteproc0` retry loop (`S18mpss-retry`)
Workaround for the intermittent `MPSS authentication failed: -19` error on `4080000.remoteproc`. Copy [`configs/etc/init.d/mpss-retry`](configs/etc/init.d/mpss-retry) to `/etc/init.d/mpss-retry`:
```sh
chmod +x /etc/init.d/mpss-retry
/etc/init.d/mpss-retry enable
```
- Starts at `S18` (right after `rmtfs`) with no `sleep 3` delay between retries.
- Retries up to 30 times and exits immediately once `state == running`.
- Confirmed working across clean reboots with **100% stock MF601 `mba.mbn`**.

### 3. Disable `qcom-carrier-autocfg` (fixes Tele2 RU `25020` reconnect loop)
```sh
/etc/init.d/qcom-carrier-autocfg stop
/etc/init.d/qcom-carrier-autocfg disable
uci set network.modem.apn='internet.tele2.ru'
uci set network.modem.iptype='ipv4'
uci set network.modem.auth='none'
uci commit network
```
Without this, `qcom-carrier-autocfg` logged `Modem profile 1 matches APN 'jionet' / PDP type 'ipv4v6'` and kept cycling the radio against `internet.tele2.ru` / `ipv4`.

### 4. Security checklist (set on device)
- Set a `root` password in LuCI (`http://192.168.8.1`) or via `passwd`.
- Enable WPA2-PSK on `default_radio0` (default image ships open `encryption='none'`).

---

## Hardware & Software Findings (PR #247 Feedback)

1. **Intermittent `MPSS authentication failed: -19` on `4080000.remoteproc`:**
   - All 23 files (`mba.mbn` + `modem.mdt` + `modem.b00..b26`) in `/lib/firmware/` match stock `modem.bin` byte-for-byte.
   - `mpss@86800000` (`0x5500000` = `87040 KiB`) matches `modem.mdt` (`0xc0000000..0xc5500000`).
   - Both stock MF601 `mba.mbn` (`230,272 B`, `13c4056f...`) and a UZ801 `mba.mbn` (`234,176 B`, `f1740bb6...`) hit `-19` intermittently at boot and succeed on retry.
   - With `S18mpss-retry` (and stock `mba.mbn`), LTE boots cleanly on every reboot.

2. **Bootloader sets (`sbl1`/`rpm`/`tz`/`hyp`) cannot be mixed:**
   - All 4 stock (2024) + OpenWrt `lk2nd` → drops straight to EDL `05c6:9008` (no testpoint needed).
   - PR #247 `sbl1`/`rpm`/`hyp` (2018) + stock `tz` (2024) → hard hang / black screen before USB.
   - Full PR #247 `firmware.zip` set (2018) → boots cleanly into `lk2nd` and OpenWrt.

3. **Battery max voltage mismatch (`815060AR` is 4.35 V HV LiPo):**
   - DTS configures `4200000` (4.20 V), so at `4.215–4.247 V` sysfs reports:
     ```text
     POWER_SUPPLY_VOLTAGE_NOW=4247328
     POWER_SUPPLY_VOLTAGE_MAX_DESIGN=4200000
     POWER_SUPPLY_HEALTH=Over voltage
     POWER_SUPPLY_STATUS=Not charging
     ```

4. **CI artifact lacks `recovery.img`:**
   - `board-build_mf601stc-v02_9aae5b7e.zip` omits `recovery*.img`, so `flash.sh --mode migrate` aborts at `flash_recovery required` after writing GPT, bootloaders, `boot`, and `rootfs`.

5. **`generate_firmware.sh` auto-detect:**
   - `*mf601stc-v02*` is missing from the `case` block for automatic `EDL_KEY_GPIO=34`; pass `EDL_KEY_GPIO=34` explicitly on local builds.

6. **M9S-LCD housing bezel clips full 128×128 dashboard:**
   - The stock masked polycarbonate bezel cuts off the bottom ~20–25 px (`KEY: NONE` row).
   - Removing the upper plastic stoppers lets the panel sit higher so the full dashboard is visible — though note that prying/modding the panel risks tearing the flex ribbon (which is how this unit became screenless). A clear replacement window or a compact `lcd-dashboard` layout would avoid this.

---

## Photos

> All IMEI, MAC, SN, barcode, and QR code values on the PCB sticker have been redacted.

| `OpenWrt booting` splash | Stock bezel clipping bottom row (`KEY: NONE`) |
| --- | --- |
| ![OpenWrt booting](images/01_openwrt_booting.jpg?raw=true) | ![LCD clipped by stock bezel](images/02_lcd_clipped_stock_bezel.jpg?raw=true) |

| Removed masked bezel & stoppers | Cut upper stoppers inside housing |
| --- | --- |
| ![Bezel removed](images/03_bezel_removed_stoppers.jpg?raw=true) | ![Housing upper stoppers cut](images/04_housing_upper_stoppers_cut.jpg?raw=true) |

| Full 128×128 dashboard visible after mod | PCB back with LCD ON (sticker redacted) |
| --- | --- |
| ![LCD full after mod](images/05_lcd_full_after_mod.jpg?raw=true) | ![PCB LCD on redacted](images/06_pcb_lcd_on_redacted.jpg?raw=true) |
