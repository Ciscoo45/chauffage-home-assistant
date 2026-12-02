# Ciscoo45 — Home Assistant Heating

**English** | [Français](README-fr.md) · [v1.50 changelog](CHANGELOG.md)

**Project version: v1.50** — Room-by-room electric heating management for Home Assistant: TPI regulation, weekday/weekend scheduling, presence, Boost, frost protection with optional humidity control, EDF Tempo and EcoWatt RTE demand response.

The project uses **dedicated blueprints**, YAML files organised by domain and reusable dashboard cards. Installation is manual: adapt the Melleray examples to your home's rooms, sensors, devices and occupants.

This version brings together the changes since v1.30, through the rollout of reusable cards in MELL-020. **v1.50** is the public project version; **MELL-xxx** references identify development deliveries, and each blueprint retains its own version.

[View Dashboard screenshots](#dashboard)

## Features

### Heating and scheduling

- **TPI regulation**: calculates a heating percentage from indoor/outdoor temperatures and the room's coefficients, then operates the heating over a cycle.
- **Off, Presence, Absence, Manual and Frost protection** modes; separate weekday/weekend schedules through Scheduler, with support for holidays, public holidays and working from home.
- One-off schedules and access to scheduling from the cards.
- Standard or inverted relays, pilot-wire control, several heaters controlled together and **Delta Dore X2D** radio heaters, depending on the configured equipment.
- Open-door/window detection, suspending heating after the configured delay and resuming it after closure.
- **Auto Absence** management for the whole home or based on a room's main occupant, with presence overrides.

Tune the TPI coefficients for each room; they are separate from the nominal wattage used for consumption estimates.

### Frost protection and humidity

Frost protection now has a **minimum temperature adjustable from 6 to 18 °C**. Its optional humidity control raises the setpoint when needed, using measured temperature and relative humidity.

| Setting | Behaviour |
| --- | --- |
| Minimum temperature | Room-specific lower bound for the frost-protection setpoint |
| Humidity control | Independent option, enabled per room |
| Maximum humidity | 40–80%, initially 55%, in steps of 5 percentage points |
| Do not exceed | Temperature ceiling adjustable from 8 to 20 °C |
| Calculated setpoint | Rounded up to the next tenth; applied every 30 minutes |
| Data freshness | Temperature: 12 hours; humidity: 24 hours |

The card shows current humidity and the settings only when relevant. The target icon's colour distinguishes an active correction, a reached ceiling and fallback when usable data is missing.

The calculation uses the Magnus relationship between temperature and relative humidity. Manual temperature settings retain 0.5 °C steps; the calculated result has 0.1 °C resolution, without claiming equivalent physical measurement accuracy. Setting changes and validity faults are handled without waiting for the next half-hour update.

Tempo and EcoWatt corrections can lower **the permitted ceiling**, without going below the frost-protection minimum. Example: an 18 °C ceiling, 12 °C minimum, Tempo −2 °C and EcoWatt −1 °C give an effective ceiling of 15 °C. A humidity setpoint of 14.4 °C remains at 14.4 °C; a 17 °C request is capped at 15 °C, without subtracting the reduction a second time.

The calculation uses values and timestamps available in HA. It does not force a battery-powered Zigbee sensor to wake up. An unchanged history value alone does not prove that radio communication has stopped. Heating can reduce **relative** humidity, but does not remove water from the air; the target may remain unattainable at the permitted ceiling.

### Boost and priorities

**Boost** temporarily applies its own setpoint, with a configurable duration and end behaviour. It can be started from the dashboard or a physical button. Notifications allow it to be stopped or extended. The “Stop” action and its episode checks have been corrected; an action from an old Boost must not affect a new Boost.

**Boost takes priority over Tempo, Auto Absence and EcoWatt reductions.** When it ends, any corrections that still apply resume. Existing opening protection and the global heating stop remain effective: Boost does not bypass them.

### EDF Tempo

- Displays today's and tomorrow's colours, the off-peak/peak period (HC/HP) and prices supplied by [API Couleur Tempo](https://www.api-couleur-tempo.fr/).
- Global and room-level controls, with configurable **peak-hour** reductions for White and Red days.
- Checks every **30 minutes**; validates the date of tomorrow's colour so that “Unknown” is displayed after midnight until the new information is available.
- Notifications for the next day as soon as its colour is known, with enablement and preferences **per person**: all colours, White and Red, or Red only.
- Choose between all of that person's devices and their devices only while they are home.
- Settings grouped in expandable sections, with mutually exclusive choices and global/individual controls.

### EcoWatt RTE demand response

The **MyEcoWatt by RTE** integration supplies the signals used by this project. EcoWatt describes national electricity-grid conditions; it is separate from EDF Tempo tariff colours.

| Signal | Behaviour |
| --- | --- |
| Green | Encourages consumption during a favourable period; no reduction |
| No signal | Normal operation, without an EcoWatt reduction |
| Orange | Configurable reduction; initial values: −1 °C, 1-hour limit |
| Red | Configurable reduction; initial values: −2 °C, 2-hour limit |

EcoWatt has its own blueprint. It applies its correction after Tempo, with global and room-level enablement, reductions in **0.5 °C** steps and an optional duration limit for each colour. An **Orange → Red** transition starts the Red period; a Boost does not reset demand-response durations.

The dashboard shows the current signal, upcoming periods in an expandable section, and received versus effective values. A selector lets you test **Auto, Green, No signal, Orange or Red**, with or without test notifications. If test notifications are disabled, the real RTE signal's notifications remain monitored. Tests use the same processing chain as the real signal and **actually affect setpoints**. Return to Auto after testing.

EcoWatt notifications are configurable per person and colour. Their removal is requested when the signal ends; the “Clear notification” action acknowledges the episode. Room icons reflect global and local enablement: when EcoWatt correction is disabled, they return to the Tempo display.

### Notifications and openings

A shared mechanism manages recipients and delivery to **Android phones/tablets, iPhones and iPads**, with transport options appropriate to each platform.

- Boost, heating suspension caused by an opening, and unavailable outdoor-temperature sources: notifications target the devices of people who are home.
- Tempo and EcoWatt: colour and presence preferences for each user.
- Protection against expired Boost actions, limited message validity and removal of old notifications where possible.
- One alert per physical opening, even when it affects several heaters. A mobile notification is sent after at least one minute open and confirmation of suspension in the states monitored by HA; its removal is requested on closure or when all associated heaters are switched to Off.
- Opening badges appear immediately when an associated room's heating mode is not Off, even if its relay is currently off during a TPI cycle: room, opening type and elapsed time, refreshed every 10 seconds. The background follows the theme; the outline changes from orange to red after one minute, with different shades for doors and windows.

The “Devices at home” choice filters by **the person's presence**, then targets the phones and tablets registered in that person's group. It does not locate each device separately.

A global count of relevant open contacts is available through `sensor.chauffage_ouvertures`. The supplied dashboard displays individual opening badges; it does not yet include a single “N openings” summary badge.

Tempo notifications are ordinary notifications; Boost, opening and EcoWatt notifications are tracked and their removal is requested when the corresponding situation ends. Persistence and silent removal behave differently on Android and iOS: the mobile operating system and connectivity can delay delivery or removal.

### Consolidated outdoor temperature

Sources are tried in this order: **OpenWeatherMap feels-like temperature → Météo-France feels-like temperature → local outdoor sensor → fixed fallback value (0 °C in the supplied configuration)**. Diagnostics show the selected source, and notifications report relevant outages. The configuration can be adapted to prioritise a well-positioned local sensor.

### Consumption, power and costs

- Estimates radiator energy consumption from nominal wattage and command state, with daily off-peak, peak and total kWh.
- Estimates the variable energy cost in euros using the Tempo prices applicable when energy is consumed, without repricing the entire day at the latest rate.
- The “Instantaneous heating power” line is calculated as **Σ(nominal wattage × TPI demand / 100)**. A 1,000 W heater at 15% contributes 150 W; a room in Off mode contributes 0 W.
- Clicking the watt value opens its history; existing counters are retained.

The power line represents **average requested power over the TPI cycle**, not an instantaneous electrical measurement. Energy and cost totals separately follow heater command states. Linky measures the whole home, not each of these radiators individually. These figures remain estimates, exclude standing charges and may be partial after installation or source unavailability. The new counters do not recalculate earlier history.

### Dashboards

Three presentations are available: **Simple**, **Advanced**, and **Heating Prog / Debug**. From the temperature table, a radiator icon opens that room's pop-up; you can switch presentation or move to the previous/next room. A long press opens the corresponding full page.

The 24-hour and 6-hour diagnostic charts display the **final setpoint**, after corrections, alongside measurements and heating demand. Cards retain schedules, batteries and controls specific to the installed equipment.

Reuse through **Decluttering Card** is now implemented throughout: 17 shared templates cover the Simple, Advanced and Prog variants, their components and pop-ups. In the Melleray export, YAML drops from 86,207 to 28,821 lines, with approximately 72% fewer bytes. This makes maintenance easier; no rendering-speed improvement has been measured, because the cards are still expanded and displayed in the browser.

## Dashboard

Screenshots from the Melleray installation, from the home overview to detailed settings. Displayed values are examples from this installation. Click an image to open it at its original size.

### 1. Main dashboard

[![Main dashboard](Images/Dashboard%20principal%20complet.png)](Images/Dashboard%20principal%20complet.png)

*Home overview: room temperatures and humidity, occupant presence, weather, EDF Tempo, EcoWatt RTE, Linky readings and heating consumption totals.*

### 2. Simple room card

[![Simple room card](Images/Carte%20simple.png)](Images/Carte%20simple.png)

*Room control popup for Bureau: operating mode, measured temperature, setpoint, heating demand, opening status, Tempo and Boost. Buttons and arrows switch between views and rooms.*

### 3. Advanced room card

[![Advanced room card](Images/Carte%20avanc%C3%A9.png)](Images/Carte%20avanc%C3%A9.png)

*The advanced view adds presence and heating states, daily energy consumption, sensor battery level, schedules and a temperature graph.*

### 4. Boost override

[![Boost override](Images/D%C3%A9rogation%20Boost.png)](Images/D%C3%A9rogation%20Boost.png)

*Set the temperature, duration and end-of-Boost behavior from the room’s expandable panel. Boost is switched off in this screenshot.*

### 5. Tempo and EcoWatt RTE adjustments

[![Tempo and EcoWatt RTE adjustments](Images/Auto-Tempo%20Auto-EcoWatt%20RTE.png)](Images/Auto-Tempo%20Auto-EcoWatt%20RTE.png)

*Separate panels group enable switches, temperature reductions and EcoWatt duration limits. Summary rows show current conditions and the setpoint after each adjustment.*

### 6. Auto Absence

[![Auto Absence](Images/Auto-Absence.png)](Images/Auto-Absence.png)

*Global and room-level controls, primary occupant selection and detected presence. The setpoint row compares the base value with the adjusted value.*

### 7. Frost protection and humidity control

[![Frost protection and humidity control](Images/Pilotage%20par%20humidit%C3%A9.png)](Images/Pilotage%20par%20humidit%C3%A9.png)

*The card combines the minimum temperature, measured humidity, maximum humidity target and heating temperature cap. The colored target icon indicates humidity-based setpoint adjustment.*

### 8. Prog card: schedules and history

[![Prog card: schedules and history](Images/Carte%20Prog.png)](Images/Carte%20Prog.png)

*The Prog view for Michel combines Scheduler, 24-hour and 6-hour charts, and the relay’s startup behavior. The charts compare indoor temperature, the final adjusted setpoint, heating demand and outdoor temperature.*

### 9. Editing schedules with Scheduler

[![Editing schedules with Scheduler](Images/Programmation%20Scheduler.png)](Images/Programmation%20Scheduler.png)

*Edit a day with several temperature periods, select repeating days and set the target temperature for each period.*

### 10. Diagnostics and testing dashboard

[![Diagnostics and testing dashboard](Images/Debug.png)](Images/Debug.png)

*Control view combining test cards, the main heating switch, Auto Absence management, presence overrides and EcoWatt controls. Received values and effective values are displayed separately.*

### 11. Energy: consumption and cost by tariff

[![Energy: consumption and cost by tariff](Images/Tableau%20Energie%2001.png)](Images/Tableau%20Energie%2001.png)

*Home Assistant Energy dashboard: whole-home Linky consumption broken down by Tempo color and off-peak/peak periods, with costs and daily device usage. This view requires the corresponding sources to be configured in HA’s Energy settings.*

### 12. Energy: device breakdown and flows

[![Energy: device breakdown and flows](Images/Tableau%20Energie%2002.png)](Images/Tableau%20Energie%2002.png)

*Daily breakdown, device consumption ranking and an energy flow diagram by floor and room. Heaters appear alongside other monitored loads; their consumption remains an estimate when calculated by this project.*

### 13. Installed Marketplace resources

[![Installed Marketplace resources](Images/Marketplace%20-%20Install%C3%A9.png)](Images/Marketplace%20-%20Install%C3%A9.png)

*Example of the cards and integrations installed in Melleray. Some entries are specific to this home; the Prerequisites section identifies those required by the project.*

## Prerequisites

### Home Assistant and equipment

The reference configuration uses **Home Assistant 2026.11**. Provide a temperature sensor for each zone, a humidity sensor if using that option, and a heating control compatible with the selected mode. Relays, contacts and sensors must already be integrated into HA; the reference installation uses ZHA, but it is not mandatory for all equipment.

User presence relies on `person` entities and the configured presence sources. Notifications require the Home Assistant Companion app on recipient devices and their associated notification services.

### Marketplace: cards and integrations

Since **Home Assistant 2026.11**, **Marketplace** is built into HA and replaces HACS. Open **Settings → Marketplace** to install the projects below; a separate HACS installation is no longer needed. See the [official Marketplace documentation](https://www.home-assistant.io/integrations/marketplace/).

To use **the full dashboard**, install these dashboard resources:

| Project | Purpose |
| --- | --- |
| [Button Card](https://github.com/custom-cards/button-card) **7 or newer** | Dynamic controls, states and icons; navigation |
| [Decluttering Card](https://github.com/custom-cards/decluttering-card) | Shared templates for heating cards and pop-ups |
| [NumberBox Card](https://github.com/junkfix/numberbox-card) | Numeric settings with − / + buttons |
| [hui-element](https://github.com/thomasloven/lovelace-hui-element) | Embedding cards in conditional rows and expandable sections |
| [Multiple Entity Row](https://github.com/benct/lovelace-multiple-entity-row) | Several values displayed on one row |
| [Template Entity Row](https://github.com/thomasloven/lovelace-template-entity-row) | Calculated information rows |
| [Scheduler Card](https://github.com/nielsfaber/scheduler-card) | Viewing and editing schedules |
| [ApexCharts Card](https://github.com/RomRider/apexcharts-card) | 24-hour and 6-hour diagnostic charts |
| [Mushroom](https://github.com/piitaya/lovelace-mushroom) | Presence cards and home-page summaries |
| [card-mod](https://github.com/thomasloven/lovelace-card-mod) | Styling, borders, spacing and alignment |

Also add the **community integrations** for the functions you use:

| Project | Purpose |
| --- | --- |
| [Scheduler Component](https://github.com/nielsfaber/scheduler-component) | Scheduling engine, separate from Scheduler Card |
| [Browser Mod](https://github.com/thomasloven/hass-browser_mod) | Pop-ups and `custom:popup-card`; no separate “Popup Card” extension |
| [My EcoWatt by RTE](https://github.com/kamaradclimber/rte-ecowatt) | Real EcoWatt signal and calendar; configure the RTE API credentials requested by the integration |

After installing them from Marketplace, configure these integrations in **Settings → Devices & services** according to their documentation. Browser Mod also requires reloading browser/app clients.

The following functions use **built-in HA integrations or features**, configured as needed: [Workday](https://www.home-assistant.io/integrations/workday/) for working days/public holidays, [Mobile App](https://www.home-assistant.io/integrations/mobile_app/) and [Companion](https://companion.home-assistant.io/docs/notifications/notifications-basic/) for notifications, [OpenWeatherMap](https://www.home-assistant.io/integrations/openweathermap/) and [Météo-France](https://www.home-assistant.io/integrations/meteo_france/) for weather sources. Template, Integral, Utility Meter and history are also built in. Tempo uses the supplied REST/template sensors; Linky information and other personal dashboard widgets need their own data sources.

Visual dependencies serve the dashboard; they are not required for TPI calculation alone. If a function or widget is removed, its dependency can also be removed after deleting all references to it. The supplied expandable sections do not require Bubble Card or fold-entity-row.

Installing a dashboard card does not create the sensors, helpers or automations it displays. Reload the browser after installing resources; also follow any integration restart instructions. If Lovelace resources are managed in YAML, add the resources indicated by Marketplace to that configuration.

Blueprints from this repository are imported separately: they are not Marketplace cards. SQLite Web and the experimental MELL-006 Zigbee-monitoring component are not required.

## Organisation and installation

The [blueprints](blueprint/) separate the TPI thermostat, weekday/weekend mode control, Boost, Tempo, Auto Absence and EcoWatt. The [config](config/) folder contains configuration exports; choose the export supplied with v1.50 rather than an older dated snapshot.

The setpoint chain is **Mode control → Tempo → EcoWatt → Auto Absence → final setpoint → TPI → heating command**, with the Boost and frost-protection/humidity exceptions described above.

Helpers remain organised by type (`input_boolean`, `input_number`, `input_select`, `input_datetime`, `input_text`, etc.). The `template`, `sensor`, `automation`, `script` and `utility_meter` folders hold calculations, actions and counters. Shared macros are in `custom_templates/`.

1. **Back up** the configuration and export the existing dashboard.
2. **Install dependencies** for the functions you retain, then configure integrations and devices.
3. **Merge configuration files**, adapting entity IDs for rooms, sensors, relays/thermostats, contacts, occupants and mobile notification services. Do not blindly replace `configuration.yaml` or personal automations.
4. **Respect existing includes**: lists (`template`, `sensor`, automations, notifications, etc.) use `!include_dir_merge_list`; dictionaries of helpers, scripts and meters use `!include_dir_merge_named`. YAML anchors remain local to their file. Do not leave an old `.yaml` copy in an included folder, as it would load duplicate definitions.
5. **Import blueprints** and connect their instances to each room. In HA, their files reside under `/config/blueprints/automation/`, even though the repository's source folder is named `blueprint/`. Copy `.jinja` macros to `/config/custom_templates/` and preserve the intended relationships between helpers.
6. **Check the configuration**, then reload the relevant domains or restart HA when the changes require it. Check created entities and logs before heating tests.
7. **Install the full dashboard**, keeping `decluttering_templates` at the root, alongside `views`. A reusable card reference alone is not sufficient without its templates. Also adapt view paths and Browser Mod pop-ups.
8. **Validate one room**, then extend to the others: Off mode, normal heating, Boost and its end, openings, frost protection/humidity, Tempo/EcoWatt, notifications and consumption estimates.

Common blocks, room registries and templates avoid large-scale duplication. To add a room, enter its entities in the relevant files and card variables while retaining useful exceptions: a sensor shared with another room, several heaters, a shared opening or RF equipment without state feedback.

In the Melleray example, 14 rooms have cards; 12 heating circuits are connected to the automations. **Boîtes and Couloir étage remain prepared for a later connection**. SdB Fond refers to the SdB heating circuit; it must not be counted as an additional radiator. These examples are not a room list to reproduce unchanged.

The [installation workbook](HA%20Chauffage%20Install.xlsx) and [illustrations](Images/) remain useful for understanding the original organisation. The workbook documents an earlier state and is not a comprehensive v1.50 guide. See the [changelog](CHANGELOG.md) for recent developments.

## Limitations and planned developments

- Consumption estimates do not replace an electricity meter; an X2D RF command state is not confirmation that the radiator received it.
- Relay command confirmation through state feedback, with alerts and support for devices without acknowledgement, remains to be developed.
- Humidity data freshness is checked within HA; the retained version does not add a direct Zigbee-monitoring component.
- Validation on one device and phone does not guarantee identical behaviour on all models and mobile versions.
- Planned work includes gradual preheating before returning from holidays, staggering heaters in the same room (`over_switch`), local load shedding based on household power and additional heating-anomaly monitoring.

## Original work and related project

This project builds on **Argonaute's “Home Assistant – Gestion de bout en bout du chauffage”**, presented on the [HACF forum](https://forum.hacf.fr/t/gestion-de-bout-en-bout-du-chauffage/4897).

Also worth exploring: **[Versatile Thermostat](https://www.versatile-thermostat.org/fr/)** by jmcollin78, for electric radiators, thermostatic radiator valves and air conditioning. It is a related project, not a dependency of this configuration.
