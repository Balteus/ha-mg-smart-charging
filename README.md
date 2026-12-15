# HA MG Smart Charging

A Home Assistant package and dashboard (**MG Charging**) to simplify charging your MG EV:
- **Configurable Charge Limit (20%–100%, 5% steps)** with automatic charging stop when the target State of Charge (SoC) is reached.
- **100% Override Toggle** to temporarily bypass the charge limit for full charges.
- **Average AC Charging Power Learning** after completed sessions to estimate remaining charging time and finish time accurately, even before live power is reported.
- **Daily & Monthly Consumption Overview** tracking daily charged energy, driven distance, average outdoor temperature, and `kWh/100km` across a 30-day and 12-month rolling history (optionally separating battery-sourced vs. grid-sourced preheat energy when [ha-mg-smart-preheat](https://github.com/Balteus/ha-mg-smart-preheat) is installed, so only battery-sourced preheat is deducted from driving consumption).
- **Clean Charging Dashboard** with a full-width top status bar (outdoor temp, SoC, BMS range + real-consumption-based range estimate `(~XXX km)`, symbol-only target state), live battery & charging metrics, dual-Y 30-day chart (`kWh/100km` vs. `°C`), responsive mobile log placement, and a one-time **Sensors & Notification** + **Multi-Day Undo** footer.

> [!TIP]
> **Central Installation (Recommended):** You can install and automatically keep **MG Smart Charging**, **[MG Smart Preheat](https://github.com/Balteus/ha-mg-smart-preheat)**, and the combined **MG Cockpit** dashboard up to date from one place using the **[HA MG Smart Suite](https://github.com/Balteus/ha-mg-smart-suite)** Home Assistant Add-on.

## Related Projects

- **[HA MG Smart Suite](https://github.com/Balteus/ha-mg-smart-suite)** *(Recommended)* – Central Home Assistant OS / Supervised Add-on for one-click installation, configuration, and automatic updates of **MG Smart Charging**, **MG Smart Preheat**, and the combined 5-tab **MG Cockpit** dashboard.
- **[HA MG Smart Preheat](https://github.com/Balteus/ha-mg-smart-preheat)** – Weather-aware frost detection, dynamic departure timer, cabin heating & defrost, and preheat energy tracking (automatically syncs weather/notification settings and shares preheat energy data with MG Smart Charging).

## Screenshots

<p align="center">
  <img src="docs/dashboard.png" alt="MG Charging Dashboard" width="800" valign="top">
</p>
<p align="center">
  <img src="docs/chargestats.png" alt="Consumption & Temperature Overview" width="420" valign="top">
</p>
<p align="center">
  <img src="docs/settings.png" alt="Consumption & Temperature Overview" width="420" valign="top">
</p>

## Prerequisites

1. A working MG / SAIC iSMART integration in Home Assistant (e.g., `sensor.<prefix>_state_of_charge`, `switch.<prefix>_charging`).
2. [`apexcharts-card`](https://github.com/RomRider/apexcharts-card) (via HACS) for the combined dual-Y-axis Consumption vs. Temperature chart.
3. *(Standalone / Manual only)* Home Assistant packages enabled in `configuration.yaml` *(configured automatically when using **HA MG Smart Suite**)*:
   ```yaml
   homeassistant:
     packages: !include_dir_named packages
   ```

## Installation

### Option 1: Central Installation via HA MG Smart Suite (Recommended)

If you run **Home Assistant OS** or **Home Assistant Supervised**, the easiest way to install and automatically update **MG Smart Charging** (optionally alongside **[MG Smart Preheat](https://github.com/Balteus/ha-mg-smart-preheat)** and the combined **MG Cockpit** dashboard) is centrally via the **[HA MG Smart Suite](https://github.com/Balteus/ha-mg-smart-suite)** Add-on:

1. Open **[HA MG Smart Suite](https://github.com/Balteus/ha-mg-smart-suite)** and add the Add-on repository to Home Assistant.
2. Install **MG Smart Suite**, choose your language (`en` / `de`) and desired modules (`enable_charging`, `enable_preheat`, `enable_cockpit`), and start the add-on.
3. Enable **Auto update** so future updates to all selected modules are applied automatically.

### Option 2: Standalone / Manual Installation (Container, Core, or Custom Setup)

1. Copy `deploy.env.example` to `deploy.env`:
   ```bash
   cp deploy.env.example deploy.env
   ```
2. Edit `deploy.env` and set your `MG_PREFIX` (for example `mg_mg4_ev_urban`), target paths (`HA_PACKAGES_DIR`, optional `HA_DASHBOARDS_DIR`), optional `WALLBOX_SWITCH`, and `LANGUAGE` (`en` or `de`).
   All entity IDs (`input_number.mg_charge_limit`, `binary_sensor.mg_charge_limit_armed`, etc.) remain identical across languages—only UI labels, dropdown options (`input_select.mg_charging_temp_source`, `input_select.mg_charging_restore_slot`), dashboard text, and log/notification messages are localized (and cross-language 2-way sync with `ha-mg-smart-preheat` works even when one module uses `en` and the other `de`). To switch languages later, simply change `LANGUAGE` in `deploy.env`, re-run the deploy script, and re-select any `input_select` options if needed.
3. Run the deployment script:
   - **Windows (PowerShell):**
     ```powershell
     .\scripts\deploy.ps1
     ```
   - **Linux / macOS:**
     ```bash
     ./scripts/deploy.sh
     ```
4. Restart Home Assistant (or reload Automations, Template Entities, and Input Helpers).

## Dashboard Setup (Standalone / Manual)

*(Skip this section if you installed via **HA MG Smart Suite** — the add-on registers the dashboard automatically when `manage_configuration_yaml` is enabled.)*

Home Assistant does not automatically register YAML files placed in `dashboards/`. Choose one of these two options:

- **Option A: UI / Storage Dashboard (Recommended, editable in UI)**
  1. Leave `HA_DASHBOARDS_DIR=` empty in `deploy.env` so `deploy.ps1` copies the rendered YAML to your clipboard (or copy it from `build/mg_smart_charging_dashboard.yaml`).
  2. In Home Assistant, go to **Settings → Dashboards → Add Dashboard → New dashboard from scratch** (e.g., `MG Charging`).
  3. Open the new dashboard, click the **Edit (pencil)** icon → **⋮ (three dots) → Raw configuration editor**, paste the YAML, and save.

- **Option B: YAML-Mode Dashboard (via `configuration.yaml`)**
  1. Set `HA_DASHBOARDS_DIR` to your Home Assistant `dashboards` folder and run the deploy script.
  2. Register it in `configuration.yaml` and restart Home Assistant:
     ```yaml
     lovelace:
       mode: storage
       dashboards:
         mg-charging:
           mode: yaml
           title: MG Charging
           icon: mdi:ev-station
           show_in_sidebar: true
           filename: dashboards/mg_smart_charging_dashboard.yaml
     ```

## Included Entities

### Helpers & Sensors
- `input_number.mg_charge_limit` – Target charge limit (`20%` to `100%`, step `5%`).
- `input_boolean.mg_charge_full_100` – Temporary override to charge to `100%`.
- `input_boolean.mg_auto_start_charging` – Automatically start charging when the cable is plugged in (seeded to `on` if uninitialized; persists custom changes across restarts).
- `input_number.mg_default_charging_power` – Learned average AC charging power (`kW`, default `7.5`).
- `input_number.mg_stale_data_timeout` – Timeout (`min`, default `25`) before active charging telemetry is flagged as stale.
- `input_datetime.mg_expected_finish_time` – Dynamically calculated target completion time used as a safety fallback if telemetry goes stale.
- `input_select.mg_charging_temp_source` & `input_select.mg_charging_restore_slot` – Select outdoor temperature source rule (`Custom first`, `Weather first`, `Coldest`, `Average`, 2-way synced with Preheat) and choose timestamped/daily setting snapshots (`sensor.mg_charging_settings_history`, up to 10 changes + 14 days) or Factory Defaults at the bottom of the dashboard (accompanied by a live Custom vs. Weather vs. Car temperature comparison card).
- `input_text.mg_charging_temp_sensor` & `input_text.mg_charging_weather_entity` – Optional custom outdoor temperature sensor and fallback weather entity (default `weather.forecast_home`), auto-synced with `ha-mg-smart-preheat` if installed.
- `input_boolean.mg_charging_always_use_temp_sensor` – Defaults to `off`: when the vehicle is away from Home (`sensor.mg_charging_location_zone` is `work` or `extern`), home temperature sensors (`mg_charging_temp_sensor` and `sensor.mg_preheat_outdoor_temp`) are skipped and the **Fallback Weather Entity** (`mg_charging_weather_entity`) takes priority (falling back to the vehicle's exterior temperature sensor). Enable (`on`) to always use custom sensor data regardless of location.
- `input_text.mg_charging_notify_service` – Optional Home Assistant notify service (e.g. `notify.mobile_app_phone`) for mobile push notifications on charging start, stop, and errors (also auto-synced with `ha-mg-smart-preheat` if installed).
- `binary_sensor.mg_charge_limit_armed` – Indicates whether the charge limit is currently armed.
- `binary_sensor.mg_charging_data_stale` – Turns `on` if charging is active but no SoC/power/duration updates arrive within `mg_stale_data_timeout`.
- `input_number.mg_charging_today_charged_kwh` & `input_number.mg_charging_last_day_kwh_per_100km` – Track daily charged energy (`kWh`) and last day's driving consumption (`kWh/100km`).
- `sensor.mg_charging_location_zone`, `sensor.mg_charging_outdoor_temp`, `sensor.mg_charging_daily_avg_temp`, `sensor.mg_charging_30d_history`, `sensor.mg_charging_12m_history`, & `sensor.mg_charging_settings_history` – Track vehicle location zone (`home`, `work`, `extern`, `unknown`), location-aware outdoor temperature, rolling 30-day / 12-month consumption history, and settings undo/daily snapshots.

### Script & Automations
- **Script `script.mg_smart_charging_start_charging`** – Checks if `switch.<prefix>_charging` is `unavailable`/`unknown` (and attempts `homeassistant.reload_config_entry`), wakes the vehicle via `button.<prefix>_update_vehicle_data` (plus optional `WALLBOX_SWITCH` cycle on retry), and attempts `switch.turn_on` up to 3 times. Logs to `logbook`/`system_log` and creates a persistent notification if starting fails.
- **Script `script.mg_smart_charging_stop_charging`** – Attempts to stop `switch.<prefix>_charging` up to 3 times (refreshing vehicle data after each attempt). If the vehicle still does not confirm stopping, it optionally turns off `WALLBOX_SWITCH` (if configured in `deploy.env`) and creates a persistent notification + error log entry.
- **MG Smart Charging: Auto-start charging on plug-in** – Calls `script.mg_smart_charging_start_charging` 10 seconds after `binary_sensor.<prefix>_charging_gun_state` becomes `on` (if auto-start is enabled and SoC is below `input_number.mg_charge_limit`, or `input_boolean.mg_charge_full_100` is `on`).
- **MG Smart Charging: Start charging when target raised** – Calls `script.mg_smart_charging_start_charging` when `input_boolean.mg_charge_full_100` is enabled or `input_number.mg_charge_limit` is changed while the cable is already plugged in and SoC is below the new target.
- **MG Smart Charging: Stop charging at target SoC** – Calls `script.mg_smart_charging_stop_charging` when `sensor.<prefix>_state_of_charge` reaches `input_number.mg_charge_limit` (if `input_boolean.mg_charge_full_100` is `off`).
- **MG Smart Charging: Update expected finish time** – Keeps `input_datetime.mg_expected_finish_time` updated while charging is active.
- **MG Smart Charging: Fallback stop on stale data** – Calls `script.mg_smart_charging_stop_charging` if `binary_sensor.mg_charging_data_stale` is `on` and `input_datetime.mg_expected_finish_time` is reached.
- **MG Smart Charging: Save average AC charging power** – Updates `input_number.mg_default_charging_power` after valid AC charging sessions (`>= 15 min`, `>= 1.0 kWh`, `1.5–11.0 kW`).
- **MG Smart Charging: Log stale charging data** – Writes a warning to `system_log` and `logbook` if no vehicle updates arrive within `input_number.mg_stale_data_timeout` while charging is active.
- **MG Smart Charging: Track daily charged energy** & **Log daily & monthly consumption** – Accumulate daily charged energy and record daily/monthly distance, temperature, preheat energy, and `kWh/100km` into `sensor.mg_charging_30d_history` and `sensor.mg_charging_12m_history`.
- **MG Smart Charging: Sync settings with Preheat** – Two-way sync for `temp_sensor`, `temp_source`, `weather_entity`, and `notify_service` with `ha-mg-smart-preheat` (no-op if Preheat is not installed).
- **MG Smart Charging: Track Settings & Multi-Day Undo** – Preserves customized parameters across restarts (5 s debounce snapshot) and provides one-click Undo, daily snapshot restore, and Factory Defaults.

## Notes & Limitations

- **Charge Limit Overshoot & Polling Interval:** Home Assistant only receives updated State of Charge values according to the **AC Charging Update Interval (in minutes)** configured on the SAIC device (often `10` minutes by default). If the target limit is reached between two polling updates—or if vehicle API updates are delayed—charging will continue until the next update arrives, so the actual SoC may slightly exceed the configured limit. Lowering the AC Charging Update Interval in the SAIC device settings improves cutoff accuracy.
- **Long Idle Polling Intervals & Plug-In Detection:** Plugging in the charging cable (or locking the car) does **not** push an automatic update from the vehicle to the SAIC cloud. If you set a very long idle **Update Interval** in `mg_saic` (e.g., `1440` minutes / 24h to protect the 12V battery), Home Assistant will not notice that the cable was plugged in—or even that the car started charging on its own—until the next idle poll (because the faster **AC Charging Update Interval** only activates once `mg_saic` knows charging is active). In that case, you have three options:
  - **Integrate Wallbox / Power Sensors:** Create a small automation that presses `button.<prefix>_update_vehicle_data` once when your wallbox reports a plugged-in state or active charging power (so the car is never woken up unnecessarily).
  - **Manual Refresh:** Press **Refresh Vehicle Data** (`button.<prefix>_update_vehicle_data`) in the dashboard after plugging in so HA picks up the plug/charging state and arms the SoC cutoff.
  - **Plug in within the Grace Period:** If you plug in right after driving, `mg_saic`'s **After Shutdown** / **Grace Period** polling usually detects the plug-in within a few minutes.

## Supported MG Models

This package works with any MG electric or plug-in hybrid vehicle connected via the Home Assistant **SAIC iSMART** (`mg_saic`) integration, including:

- **MG4 Electric / MG4 EV** (Standard, **MG4 Urban / MG4 Urban Premium / MG4 EV Urban**, Comfort, Luxury, Trophy, Extended Range, XPOWER; known in China/Asia as **MG Mulan** / **EH32**)
- **MG5 Electric / MG5 EV** (SW, Comfort, Luxury; known in Southeast Asia as **MG EP** / **MG EP Plus** / **MG ES**, and in China as **Roewe Ei5**)
- **MG ZS EV** (MK1 / MK2, Standard Range, Long Range, Facelift; known in China as **MG EZS**)
- **MG Marvel R Electric** (Comfort, Luxury, Performance; known in China as **Roewe Marvel R**)
- **MGS5 EV** (known in China as **MG ES5**)
- **MG Cyberster**
- **MG IM5 / MG IM6** *(where supported by SAIC iSMART)*
- **MG EHS / MG HS Plug-in Hybrid (PHEV)** *(depending on SAIC iSMART entity support)*

> **Related topics & keywords:** Home Assistant MG EV charging automation, MG4 charge limit 80% / Ladelimit / Ladegrenze, State of Charge (SoC) cutoff, AC charging time estimate, wallbox fallback control, SAIC iSMART (`mg_saic`).

## License

This project is licensed under the **GNU Affero General Public License v3.0 (AGPLv3)** – see the [LICENSE](LICENSE) file for details.
