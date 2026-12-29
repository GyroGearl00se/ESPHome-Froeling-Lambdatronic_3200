# ESPHome-Froeling-Lambdatronic_3200

![Dashboard - AllInOne](docs/ha_dashboard_aio.png)
![Dashboard - Kessel](docs/ha_dashboard_kessel.png)
![Dashboard - Heizkörper](docs/ha_dashboard_heizkoerper.png)
![Dashboard - Boiler 01](docs/ha_dashboard_boiler01.png)
![Dashboard - Puffer 01](docs/ha_dashboard_puffer01.png)
![Dashboard - Austragung](docs/ha_dashboard_austragung.png)
![Dashboard - Zirkulationspumpe](docs/ha_dashboard_zirk-pumpe.png)
![Dashboard - Pellet-Tankbuch](docs/ha_dashboard_tankbuch.png)
![Dashboard - Wartung & Service](docs/ha_dashboard_wartung.png)

## ESPHome RS232 to TTL - ESP32 - Read & Control Fröling / Lambdatronic 3200

Tested with Fröling **SP Dual 20** and **P4 Pellet** (Lambdatronic 3200, V 50.04 B 05.19). Should also work for other Fröling models equipped with the Lambdatronic 3200 control unit via **COM2 (Modbus RTU)**. Feedback appreciated!  
The official Fröling Modbus communication protocol documentation (V 50.04 B 05.19) is included in this repository (`B1200522_ModBus Lambdatronic 3200_50-04_05-19_de.pdf`).

### Parts

Wemos D1 Mini ESP32:  
<https://www.amazon.de/dp/product/B08BTRQNB3>

MAX3232 DB9 RS232 TTL converter:  
<https://www.amazon.de/gp/product/B0BNQ41QKQ>

![wiring diagram](docs/wemos-rs3232-ttl.png)

| Wemos | GPIO17 | GPIO16 | GND | 3V3 (3.3V) |
|---|---|---|---|---|
| MAX3232 | TX | RX | GND | VCC |

Connect an RS232 (DB9) cable between the "MAX3232 DB9 RS232 TTL converter" and your boiler's mainboard (**COM2**).

> **Note:** Also works on Ethernet boards such as ESP32-S3-ETH (adjust `esp32:`, `ethernet:`, and `uart:` pins accordingly).

### Boiler Settings

- Click on the user icon
- Enter code `-7`
- `Settings > General Settings > MODBUS Settings > Modbus Protokoll RTU (1)`
- `Settings > General Settings > MODBUS Settings > use Modbus Protokoll 2014 -> yes`
- `Settings > General Settings > MODBUS Settings > Use COM2 as MODBUS Interface -> yes`

### ESPHome (v3.0 – Sub-Devices)

> **Minimum ESPHome version:** `2026.10.0` (tested with `2026.12.3`, uses `turnaround_time`, parameterized `packages` with `vars`, and ESPHome Sub-Devices with `relation: via`).
>
> **Update-Hinweis von v2.x auf v3.0:** Alle Sensor-`id`s und `name`s bleiben unverändert – beim normalen OTA-Update bleiben bestehende `entity_id`s, Dashboards und Langzeitstatistiken erhalten (die ESPHome-Integration in HA dabei **nicht** löschen, vorher kurz HA-Backup machen). Wer auf dem alten Stand ohne Sub-Devices bleiben möchte, kann in `froeling.yaml` einfach `ref: v2.0-stable` eintragen.

The configuration is modularized into individual remote package YAML files so you only include the components installed on your heating system.  
Just flash `froeling.yaml` to your ESP32 (edit `api`, `ota`, `wifi`, and remove/comment out unused files).

```yaml
packages:
  remote_package:
    url: https://github.com/GyroGearl00se/ESPHome-Froeling-Lambdatronic_3200
    ref: main
    refresh: 1d
    files:
      - kessel.yaml
      - austragung.yaml
      - boiler_01.yaml
      - puffer_01.yaml
      - zirkulationspumpe.yaml
      - solarthermie.yaml
      - fehlerpuffer.yaml
      # - path: drucksensor.yaml # Optional analog pressure sensor (see pin notes in drucksensor.yaml)
      #   vars:
      #     drucksensor_pin: GPIO34
      - path: heizkreise.yaml
        vars:
          hk: 1
      - path: heizkreise.yaml
        vars:
          hk: 2
      # Additional heating circuits (HK3 to HK18):
      # - path: heizkreise.yaml
      #   vars:
      #     hk: 3
```

#### Available Modules

| File | Description |
|---|---|
| `froeling.yaml` | Main configuration (ESP32, UART/Modbus RTU, outside temp, system & boiler states) |
| `kessel.yaml` | Boiler sensors, board temp, burner starts, operating hours (pellet/wood/part-load), state runtimes, SP Dual auto-ignition & pellet delay switches/numbers, status & fault helpers |
| `heizkreise.yaml` | **Generic heating circuit package for HK1–HK18** via `vars: { hk: 1..18 }` incl. operating mode `select` (Aus/Automatik/Extraheizen/Absenken/Dauerabsenken/Party + FRA alias handling) |
| `heizkreis01.yaml` / `heizkreis02.yaml` | Legacy packages for HK1/HK2 (kept for backwards compatibility) |
| `austragung.yaml` | Pellet bunker/hopper levels, total & resettable counters (kg & kWh), disable automatic feeding switch, minimum stock warning threshold |
| `boiler_01.yaml` | DHW tank temperatures (incl. solar reference), pump & target temperature settings |
| `puffer_01.yaml` | Buffer tank temperatures, charge level & buffer pump |
| `solarthermie.yaml` | Solar collector temperatures, pump, flow (`L/h`), daily & total yield (kWh) |
| `zirkulationspumpe.yaml` | Circulation pump return temperature, flow switch & speed |
| `fehlerpuffer.yaml` | Discrete safety inputs (door switch, STB, emergency stop, boiler release) + 5-register error buffer & active-fault binary sensor |
| `drucksensor.yaml` | Optional analog heating pressure sensor (ADC) with configurable `drucksensor_pin` (use ADC1 pins only; avoid GPIO16/17 on Wemos D1 Mini ESP32) |

### Home Assistant Dashboard & Optional Packages

- Dedicated Lovelace cards: <https://github.com/GyroGearl00se/lovelace-froeling-card>
- Modern All-in-One 2026 Dashboard (incl. Live Siegert Efficiency Gauge, Heating Curves, Tankbuch, Wartung & Push-Center): `ha_dashboard_2026.yaml`  
- Classic Floorplan dashboard & SVGs: `ha_dashboard.yaml` and `ha_dashboard/`
- Live O₂ / Siegert combustion chart (HTML): copy `www/froeling/siegert_o2_live.html` to `/config/www/froeling/siegert_o2_live.html` (embedded in `ha_dashboard_2026.yaml`)
- Modern Sections views for Logbooks, Maintenance & Push-Center:
  - `ha_dashboard/view_dashboard_tankbuch.yaml` (matches `docs/ha_dashboard_tankbuch.png`)
  - `ha_dashboard/view_dashboard_wartung.yaml` (matches `docs/ha_dashboard_wartung.png` + Push-Center)

#### Optional Home Assistant Packages (`packages/`)

This repository includes three restart-safe Home Assistant packages that require no external database:

1. **`packages/froeling_tankbuch.yaml` – Pellet Refill Logbook (`Pellet-Tankbuch`)**
   - Tracks every pellet delivery (date, kg, total price, supplier/note) with undo support
   - Automatically calculates current price (`€/t` and `€/kWh`), weighted average price (`€/t`), total delivered kg, total costs (`€`), and current silo stock value (`€`)
   - Automatically records the last counter reset date when the resettable pellet counter drops back to `0`
2. **`packages/froeling_wartungsbuch.yaml` – Maintenance & Cleaning Logbook (`Wartungs- & Reinigungsbuch`)**
   - Tracks full cleaning/maintenance, cyclone separator emptying, pellet storage cleaning, chimney sweep, ash box emptying, and repairs
   - Automatically snapshots the current boiler operating hours (`sensor.froeling_betriebsstunden`) with each entry and tracks total maintenance costs (`€`)
   - Provides dedicated "last performed" sensors (date & days ago) for dashboard traffic-light badges
3. **`packages/froeling_push.yaml` – Push Notification Center (`Push-Alarme`)**
   - Automatically discovers all Home Assistant Companion App devices (`notify.mobile_app_...`) at startup into 3 restart-safe dropdowns directly in the dashboard + manual refresh & test push buttons
   - Sends critical alerts immediately (boiler fault + automatic clearance, optional heating pressure `< 1.0` / `> 2.5 bar`) and daytime-only maintenance hints (`08:00–21:00`: ash box, pellet reserve, HK1/HK2 mixer deviation)
   - Detailed German setup guide: [`packages/README.md`](packages/README.md)

##### Installation in Home Assistant

1. **Enable Packages** in your `/config/configuration.yaml` (if not already present):
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```
2. **Copy the desired package file(s)** from `packages/` into `/config/packages/`:
   - `/config/packages/froeling_tankbuch.yaml`
   - `/config/packages/froeling_wartungsbuch.yaml`
   - `/config/packages/froeling_push.yaml`
   *(Note: Check the `entity_id` references if your ESPHome device name differs from `froeling`.)*
3. **Restart Home Assistant** once so all `input_*` helpers, `script.*`, `automation.*`, and `template` sensors are created.
4. **Install the HACS Frontend Cards** used by the dashboard views:
   - `Mushroom Cards` (`lovelace-mushroom`)
   - `ApexCharts Card` (`apexcharts-card`) – for the pellet price & quantity chart
   - `Modern Circular Gauge` (`modern-circular-gauge`) – for the ash & maintenance gauges
   - `card-mod` – for styled history tables
5. **Import the Lovelace Dashboard Views** from `ha_dashboard/`:
   - `ha_dashboard/view_dashboard_tankbuch.yaml` – Pellet-Tankbuch (2-column Sections view)
   - `ha_dashboard/view_dashboard_wartung.yaml` – Wartung, Reinigungsbuch & Push-Center (3-column Sections view)
   - Open your Home Assistant dashboard → **Edit (`✏️`) → `+` (Add view) → `⋮` → Edit in YAML** and paste the view file completely.

### Home Assistant Energy Dashboard (Pellet Consumption & Cost Tracking)

You can track your pellet heating consumption and costs directly inside the official **Home Assistant Energy Dashboard** under **Gas** (in `kWh`):

1. Open **Settings → Dashboards → Energy**.
2. Under **Gas consumption**, click **Add gas source**.
3. Select the total pellet energy sensor **`sensor.froeling_pelletverbrauch_gesamt_kwh`** (unit: `kWh`, `device_class: energy`, `state_class: total_increasing`).
4. *(Optional, requires `packages/froeling_tankbuch.yaml`)* Select **"Use an entity with current price"** and choose **`sensor.froling_pelletpreis_aktuell_eur_kwh`** (`€/kWh`). Home Assistant will automatically calculate your daily, monthly, and yearly pellet heating costs based on your actual purchase prices!

#### Calorific Value (Energy Content / Heizwert)

All `kWh` and `€/kWh` calculations in `austragung.yaml` and `packages/froeling_tankbuch.yaml` use a calorific value of:

- **`4.8 kWh/kg`** (`4,800 kWh/t`) – standard average for **ENplus A1 wood pellets** (typical range: `4.6–5.0 kWh/kg`).

If your pellet supplier specifies a different energy content (e.g. `4.9 kWh/kg`), simply adjust the factor `4.8` in `austragung.yaml` (`Pelletverbrauch Gesamt (kWh)`) and `packages/froeling_tankbuch.yaml` (`ct_kwh` & `4800.0`).

### Live Combustion Efficiency & Siegert Formula (`Wirkungsgrad`)

The 2026 dashboard includes a live **Combustion Efficiency Gauge** and an interactive **O₂ / Siegert Live Curve** (`www/froeling/siegert_o2_live.html`) to monitor boiler efficiency in real time – calculated using the same **Siegert formula** that chimney sweeps (*Kaminkehrer*) use for official flue-gas measurements.

| Feuerungswirkungsgrad (Siegert Gauge) | Verbrennung & Wirkungsgrad (O₂ / Siegert Live Curve) |
|---|---|
| ![Feuerungswirkungsgrad (Siegert)](docs/ha_dashboard_siegert_gauge.png) | ![Verbrennung & Wirkungsgrad (O₂ / Siegert Live)](docs/ha_dashboard_siegert_live.png) |

#### How It Works (Siegert Formula for Wood Pellets)

Using the live flue-gas temperature $T_A$ (`sensor.froeling_abgastemperatur`) and residual oxygen $O_2$ (`sensor.froeling_restsauerstoffgehalt`), the theoretical $CO_2$ content, flue-gas loss $q_A$, and combustion efficiency $\eta$ are calculated as:

$$CO_2 = CO_{2,\max} \cdot \frac{21 - O_2}{21} \qquad (CO_{2,\max} = 20.2\,\%\text{ for wood pellets})$$

$$q_A = (T_A - T_L) \cdot \left(\frac{A_2}{CO_2} + B\right) \qquad \eta = 100\,\% - q_A$$

with standard Siegert constants for wood pellets: $A_2 = 0.65$, $B = 0.009$, and ambient air temperature $T_L = 20\,^\circ\text{C}$.

#### Reference Values for Pellet Operation

| Parameter | Optimal | Check / Notice | Warning |
|---|---|---|---|
| **Combustion Efficiency ($\eta$)** | **$\ge 90\,\%$** | $85\text{–}90\,\%$ | $< 85\,\%$ |
| **Flue-Gas Loss ($q_A$)** | **$\le 10\,\%$** | $10\text{–}15\,\%$ | $> 15\,\%$ |
| **Residual $O_2$ (Lambda)** | **$6\text{–}9\,\%$** | $9\text{–}12\,\%$ *(excess air)* | $< 5.5\,\%$ *(air shortage / CO risk)* or $> 12\,\%$ |
| **Flue-Gas Temperature ($T_A$)** | **$120\text{–}170\,^\circ\text{C}$** | $170\text{–}200\,^\circ\text{C}$ *(check heat exchanger cleaning)* | $> 200\,^\circ\text{C}$ |

- **Setup:** Copy `www/froeling/siegert_o2_live.html` to `/config/www/froeling/siegert_o2_live.html` in Home Assistant. It is embedded automatically in `ha_dashboard_2026.yaml` and visualizes the live operating point across the three combustion zones (*Luftmangel* / *Optimal* / *Überschussluft*).

### 3D Printed Case

I've designed a housing for a Wemos ESP32 & RS232 Adapter. The front section is a bit fragile – but other than that, it works quite well. At the bottom, you'll find round inlays where you could fit in some 3x10mm magnets to attach the case easily to the housing of your heating unit.

![3D_Print_Case_mounted.jpg](docs/3D_Print_Case_mounted.jpg)
(Picture without lid to give you a better idea)

![3D_Print_Case.gif animation](docs/3D_Print_Case.gif)
![3D_Print_Case.png](docs/3D_Print_Case.png)
![3D_Print_Case_slicer.png](docs/3D_Print_Case_slicer.png)

### Changelog

| Version | Date | Area | Changes |
|---|---|---|---|
| **v3.0.0** | 2026-12-30 | Sub-Devices & Packages | Added ESPHome Sub-Devices (`devices:` with `relation: via` + `device_id:`) across all modules without changing sensor IDs/names; adjusted Modbus timing (`send_wait_time: 1000ms`, `max_cmd_retries: 5`, `offline_skip_updates: 0`); added optional `Rechnungsnummer` + update button & stock-level line in Tankbuch; removed `tap_action: false` on SVG cards; fixed false recovery push on reconnect (`from: "on"`); added optional HA packages `froeling_puffer_zyklen.yaml`, `froeling_pellet_marktpreis.yaml`, `froeling_witterung.yaml` with auto-hiding conditional dashboard cards |
| **v2.0.2** | 2026-11-29 | Packages & Push-Center | Moved HA packages cleanly into `packages/` (`froeling_tankbuch.yaml`, `froeling_wartungsbuch.yaml`, `froeling_push.yaml`), completed Push-Center with free 3-device UI selection & 5 Fröling automations, synced all `README.md` paths & `view_dashboard_*.yaml` views |
| **v2.0.1** | 2026-11-28 | Dashboard Views (#58) | Added `ha_dashboard/view_dashboard_tankbuch.yaml` & `ha_dashboard/view_dashboard_wartung.yaml` (Sections views matching `docs/` screenshots, standard `froeling.yaml` entity IDs) |
| **v2.0** | 2026-11-27 | ESPHome Core | ESPHome `2026.10+` / `2026.11` compatibility: replaced `command_throttle` with `turnaround_time: 50ms`, added `refresh: 1d` and parameterized `packages` syntax in `froeling.yaml` |
| **v2.0** | 2026-11-27 | Heating Circuits | Added generic `heizkreise.yaml` for **HK1–HK18** via `vars: { hk: 1..18 }` incl. operating mode `select` (FRA alias mapping `6`/`11`/`12`) and overheat protection register mapping; updated legacy `heizkreis01.yaml` & `heizkreis02.yaml` |
| **v2.0** | 2026-11-27 | Boiler & SP Dual | Expanded `kessel.yaml` (board temp, calculated setpoint, control output, burner starts, pellet/heating/part-load/wood hours, current & max state runtime, `Automatisch Zünden` switch, log-wood pellet delay, boiler demand, fault & status group); verified Saugzug (`13`) vs. Sekundärluft (`12`) live on hardware |
| **v2.0** | 2026-11-27 | Safety & Errors | Added `fehlerpuffer.yaml` (door contact, STB, emergency stop, boiler release + single-request 5-register error buffer & `Fehler aktiv`) |
| **v2.0** | 2026-11-27 | Pellet Feeding | Expanded `austragung.yaml` (resettable total `kg`, total energy `kWh` at `4.8 kWh/kg` for HA Energy Dashboard under Gas, disable automatic feeding switch, minimum stock threshold) |
| **v2.0** | 2026-11-27 | Module Fixes | Fixed `S_WORD` signed temperatures, removed wrong `0.5` step on integer (`DEZ = 0`) temperature registers, fixed `solarthermie.yaml` unit (`l/h` → `L/h`) + total kWh sensor, added `Boiler 1 Temperatur Solarreferenz` (`boiler_01.yaml`), added `state_class` across sensors |
| **v2.0** | 2026-11-27 | Pressure Sensor | Added optional `drucksensor.yaml` (ADC heating pressure sensor with configurable `drucksensor_pin` and board-specific ADC1 pin notes) |
| **v2.0** | 2026-11-27 | HA Logbooks | Added Pellet Refill Logbook (incl. Energy Dashboard `€/kWh` price sensor) and Maintenance & Cleaning Logbook with screenshots and setup guide |
| **v1.0** | Initial | Initial Release | Modular ESPHome Modbus RTU (COM2) config for Fröling Lambdatronic 3200, SVG Floorplan dashboard (`ha_dashboard.yaml`), and 3D-printed Wemos + MAX3232 magnetic case |

### Contribution

Wrong/Missing data? Feel free to create an issue, join a discussion, or fork this repository and create a pull request with your fix.



