# MF601STC_V02 (M9S-LCD) — Screenless OpenWrt Daily-Driver Setup & Field Notes

Personal configuration, test logs, and hardware findings from running [`akbar-npj/msm8916-openwrt#247`](https://github.com/akbar-npj/msm8916-openwrt/pull/247) (`feat/board-mf601stc-v02`, commit `9aae5b7e`) on a real **`MF601STC_V02`** (`M9S-LCD`) 4G LTE MiFi router — configured for **screenless/headless** daily-driver operation with the LCD removed for lower power draw and better battery life.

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
- **LCD (tested prior to headless conversion):** `ST7735S` 128×128 SPI3 + MPP4 backlight (`panel-mipi-dbi-spi` + `lcd-dashboard`) worked on first boot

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

### Assembled RF Survey, Thermals & Tuning

- **Active LTE metrics (`Tele2 RU 25020`, assembled with stock internal antenna):**
  - Band `B1` (`eutran-1`, EARFCN `100`): `RSSI -61 dBm`, `RSRP -89 dBm`, `RSRQ -11 dB`, `SNR +10.6 dB`
  - Assembled speedtest (`kemerovo.speedtest.ru`): `13.28 Mbit/s` down / **`19.8 Mbit/s` up (peak `46.25 Mbit/s`)**, idle `25 ms` (jitter `6 ms`) — [result](https://speedtest.ru/result/6b66ce18984fa44df03ce4153699b465)
- **Band survey (`B1..B41` tested, all bands restored for city-wide mobility):**
  - `B1` (`100`): `RSRP -89 dBm`, `RSRQ -12 dB`, `SNR +10.2 dB`
  - `B3` (`1475`): latched briefly at `100%` signal after restoring all bands
  - `B40` (`38952`): `RSRP -108 dBm`, `RSRQ -16 dB`, `SNR +2.6 dB`
  - `B7 / B8 / B20 / B38 / B41`: no cell at this location (kept enabled for mobility)
- **Why an external antenna isn't needed here:**
  - `MSM8916` is **LTE Cat 4** (no carrier aggregation, `150/50 Mbit/s` theoretical max). With `RSRP -89 dBm` / `SNR +10.6 dB`, upload already peaked at `46.25 Mbit/s` — download (`13–25 Mbit/s`) is limited by `B1` sector congestion on the tower, not weak reception. An external directional antenna only helps where `RSRP < -105 dBm` / `SNR < 3 dB` or to reach a less-congested `B3`/`B7` tower.
- **Thermals & system tuning (27 min uptime):**
  - `modem=45 °C`, `cpu=45 °C` (`cpu2-3=39 °C`, `pm8916=36.8 °C`)
  - Already active: `flow_offloading=1`, `tcp_congestion_control=bbr`, `default_qdisc=fq_codel`, `schedutil` (`800/800 MHz`), `wwan0` MTU `1500`, `0` RX/TX errors or drops across `244 MB` transferred.
  - Wi-Fi tuned for `RU`: `channel=6` (least crowded 2.4 GHz channel locally), `HT20`, `20 dBm`, `WPA2-PSK (CCMP)`, `multicast_to_unicast=1`.
  - Note: `apk update` works, but `apk-key-refresh` reports a `kernel vermagic mismatch` against the main feed — avoid blind `apk upgrade` / `kmod-*` upgrades until PR #247 merges into `main`.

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

### 3. Disable `qcom-carrier-autocfg` (fixes Tele2 RU `25020` reconnect loop) & enable CSFB voice calls
```sh
/etc/init.d/qcom-carrier-autocfg stop
/etc/init.d/qcom-carrier-autocfg disable
uci set network.modem.apn='internet.tele2.ru'
uci set network.modem.iptype='ipv4'
uci set network.modem.auth='none'
uci set network.modem.allowedmode='3g|4g'
uci set network.modem.preferredmode='4g'
uci commit network
ifup modem
```
- **Why `3g|4g` (`preferredmode='4g'`) matters:** the default `network.modem.allowedmode='4g'` blocks CSFB fallback, causing outgoing calls to drop immediately with `QMI protocol error (13): 'NoNetworkFound'`. With `allowedmode='3g|4g'` and `preferredmode='4g'`, **both incoming and outgoing calls work** (CSFB to 3G) while data stays on LTE.
- **VoLTE / IMS investigation (`2026-12-24`):**
  - Stock `modem.bin` contains **`MPSS.DPM.2.0.2.c1-00178-M8936FAAAANUZM-1_20161104_023832`** (same baseband generation as working `UFI003 MB V02` in `Docs/IMS_VOLTE.md`), and `qrtr-lookup` shows `QMI 770` (`IMS data service`) is present.
  - `qmicli -p -d /dev/wwan0qmi0 --ims-get-ims-services-enabled-setting` returning `QMI protocol error (31): 'InvalidServiceType'` was a false lead; the right query is `qmicli -d qrtr://0 --imsa-get-ims-registration-status`.
  - Stock EFS (`modemst1`/`modemst2`) lacks all 5 IMS items (`IMS_enable`, `ims_hybrid_enable`, `ims_operation_mode`, `qp_ims_reg_config`, `voice_domain_pref`).
  - Writing `IMS_enable=01`, `ims_hybrid_enable=01`, `voice_domain_pref=03` via `volte-setup apply` brings `IMSA` online (`QMI error (3): Internal` → `Status: 'not-registered'`, services `unavailable`).
  - Applied upstream issue `#250` fixes locally to `/usr/sbin/imsdcm` (pass `ip-type` from `fam` instead of hardcoded `ipv4v6`) and `/etc/ModemManager/connection.d/10-report-down` (exit early on `""|"--"` interface).
  - **Bug found in `S94ims-profile`:** calls `usleep`, which is not compiled into BusyBox (`usleep: applet not found`), so its 60 s wait exits immediately.
  - **Warning — do NOT activate `Commercial-Reliance` MCFG on `MF601STC_V02`:** loading and activating `generic/apac/reliance/commerci/mcfg_sw.mbn` (`F8:65:20:0A:37:94:52:73:8A:56:9B:AD:C1:3E:ED:9F:EB:5C:6C:F4`, `29816 B`) left OpenWrt Wi-Fi/USB unreachable after reboot. Recovered in `< 1 s` by restoring stock `modemst1.bin`, `modemst2.bin`, `fsg.bin`, and `fsc.bin` via `fastboot`.
  - **Official `Gen_3GPP` MCFG (`24772 B`) DOES work cleanly:** loading and activating `generic/common/row/gen_3gpp/mcfg_sw.mbn` (`Gen_3GPP`, `Version: 0x2010809`, `ID: 8B:A0:0E:FD:8D:33:CD:B1:9E:93:0D:19:4D:71:DF:56:70:64:AB:C9`) replaces the stripped stock `ROW_Generic_3GPP` (`8984 B`), boots cleanly with `S18mpss-retry` (attempt 3), and keeps LTE data working.
  - **After `Gen_3GPP` + `volte-setup apply` (`IMS_enable=01`, `ims_hybrid_enable=01`, `ims_operation_mode=02`, `voice_domain_pref=03` 1 byte, `qp_ims_reg_config` `405 B` APN=`ims`):**
    - `qrtr-lookup` publishes all 3 modem IMS services: `31` (Presence), `18` (Settings), `33` (Application/`IMSA`).
    - `qmicli --nas-get-system-info` confirms `Tele2 RU` broadcasts **`IMS voice support: 'yes'`**.
    - `IMSA` reports `Status: 'not-registered'` (`Technology: 'wwan'`), `UE to TAS service: 'available'`, and `initial bearer apn: ims` (`ipv4v6`).
    - The modem sends `msg 0x23` (with a link-local IPv6) to `imsdcm` (`QMI 770`) in hybrid mode, and stops doing so in internal mode (`ims_hybrid_enable=00`), confirming `ims_hybrid_enable=01` is required — but still does not send `msg 0x20` (start IMS PDN).
  - **Additional bug found in `diag_efs`:** files containing `0x7d` (e.g., `qp_ims_sip_extended_0_config`) suffer a 1-byte HDLC escaping shift on read-back/write (`MISMATCH`). Loading `Gen_3GPP` via PDC avoids this because the modem unpacks the MBN internally.
  - **Tele2 RU `apn=ims` & decoded modem F3 trace (`2026-12-24`):**
    - Manual `mmcli --create-bearer="apn=ims,ip-type=ipv4"` connects immediately on `wwan1` (`7.66.203.246/30`, `bytes rx: 25212`); even when requesting `ipv4v6`, Tele2 RU returns **IPv4 only** (confirming upstream issue `#250`).
    - Binary `0x79` (`ssid=51`) F3 decode (`diag_logtool cntl-enable-range /dev/rpmsg1 12000`, `9.4 MB` capture) revealed the exact internal failure:
      ```text
      qipcalliface.c:6916 | qipcalliface_update_E911_capability ECMP = 0, initRequired 1, sys_mode 512
      qpDplCallCtrl.c:5337 | qpDplCallCtrlCapReg: Register AppID=1, RATMask=512
      PDPHandler.cpp:595 | CPDPHandler::CanPDPActivated ProfileDeletionPending[0]
      PDPHandler.cpp:438 | CPDPHandler ===== EventPdpFailure entry state 1 reason 338
      ```
    - **Next step for full VoLTE:** switch WDS `profile3` (`ims`) from `ipv4-or-ipv6` to `ipv4` (`qmicli -p -d /dev/wwan0qmi0 --wds-modify-profile="3gpp,3,apn=ims,pdp-type=ipv4"`) and re-test `IMSA` / `msg 0x20`.
    - *Tip:* always run `diag_logtool cntl-disable /dev/rpmsg1` immediately after a wide `cntl-enable-range 12000` capture — leaving F3 open floods `rpmsg0` (~1.2 MB/s) and stalls SSH banner exchange until reboot.

### 4. Stability fixes (watchdog SSR & `steer`/`AmneziaWG` offloading)
```sh
uci set modem-watchdog.recovery.ssr_enabled='0'
uci commit modem-watchdog
uci set firewall.@defaults[0].flow_offloading='0'
uci commit firewall
```
- **Why `ssr_enabled='0'` matters:** when `modem-bearer-watchdog` triggers Stage 3 SSR (`4080000.remoteproc` restart) after a traffic stall, the modem can hit the intermittent `MPSS authentication failed: -19` error. Because the watchdog has no retry loop, `remoteproc0` stays `offline` until manually restarted (or rebooted).
- **Why `flow_offloading='0'` matters:** software flow offloading conflicts with `steer` / `AmneziaWG` policy-routing nftables rules.
- Also observed a one-off kernel Oops (`copy_mm` + `__slab_free`/`kfree`/`__fput`) at `uptime 18489s` on `6.12.112` — cleared after reboot.

### 5. Daily-driver optimizations (DNS, `TTL=64`, sysctl, disabled daemons)
- **DNS (`dnsmasq` for IPv4-only LTE):** `filter_aaaa='1'`, `cachesize='4096'`.
- **Tethering TTL/HL fix (`/etc/nftables.d/99-ttl64.nft`):**
  ```nft
  chain ttl64_postrouting {
  	type filter hook postrouting priority mangle; policy accept;
  	oifname "wwan*" ip ttl set 64
  	oifname "wwan*" ip6 hoplimit set 64
  }
  ```
- **Kernel `sysctl` (`/etc/sysctl.d/99-openmodem-tuning.conf`):** `rmem_max/wmem_max=2097152`, `rmem_default/wmem_default=262144`, `tcp_fastopen=3`, `vm.swappiness=20` (on top of `bbr` + `fq_codel`).
- **Disabled unused daemons:** `lcd-logo`, `modem-led-monitor`, `wifi-led-monitor`, `battery-led-monitor`, `himi-ok`, `f3cap`, `zerotier`, and the **Bluetooth stack** (`bluetoothd`, `btagent`, `bt-ssp-guard`, `bt-spp`, `hfp-ag`).
- **How to re-enable Bluetooth later:**
  ```sh
  for svc in bluetoothd btagent bt-ssp-guard bt-spp hfp-ag; do
    /etc/init.d/$svc enable && /etc/init.d/$svc start
  done
  ```

Without `qcom-carrier-autocfg` disabled, it logged `Modem profile 1 matches APN 'jionet' / PDP type 'ipv4v6'` and kept cycling the radio against `internet.tele2.ru` / `ipv4`.

### 6. Security checklist (set on device)
- Set a `root` password in LuCI (`http://192.168.8.1`) or via `passwd`.
- Enable WPA2-PSK on `default_radio0` (default image ships open `encryption='none'`).

---

## Optional Status LED Mod (Free LCD Pads)

With the LCD removed, the backlight and SPI3 pads on the display connector are free:

- **Linux-controlled LED without a resistor (`LEDA` → LED → `LEDK` / `PM8916 MPP4`):**
  - `MPP4` (`qcom,pm8916-mpp-led`) is a built-in constant-current sink in the PMIC, so a single LED can be wired directly between **`LEDA`** (anode, `~3.3–3.8 V`) and **`LEDK`** (`MPP4`, cathode) and controlled via `/sys/class/backlight/backlight-lcd/brightness` (start at `1` to keep current low; can be toggled, dimmed, or driven as a heartbeat/LTE/Wi-Fi indicator).
  - *To locate the pins:* enable backlight (`echo 4 > /sys/class/backlight/backlight-lcd/brightness`) and probe the two outer pads on the LCD connector (`LEDA` stays at `~3.3–3.8 V`; `LEDK` floats at `brightness=0` and sinks to `GND` when `brightness > 0`).
- **Simple always-on power LED:**
  - If wiring to a plain `2.8–3.3 V` rail → `GND` instead of `MPP4`, **always use a series resistor** (`470 Ω – 1 kΩ`).
- **Additional GPIOs free on the LCD connector:** `GPIO10` (CS), `GPIO23` (D/C), `GPIO25` (RESET) — usable as `1.8 V` `gpio-leds` (with a resistor; red/yellow LEDs or a transistor for blue/green/white).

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
   - Removing the upper plastic stoppers lets the panel sit higher so the full dashboard is visible (be careful with the flex ribbon when modifying the housing). After verifying LCD support, this unit was converted to headless operation with the LCD removed to save power/battery for daily use. A clear replacement window or a compact `lcd-dashboard` layout would avoid housing mods.

---

