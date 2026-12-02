# Changelog

**English** | [Français](CHANGELOG-fr.md) · [Project overview](README.md)

## v1.50 — Heating, humidity, EcoWatt and reusable dashboard templates

State prepared for publication on **December 2, 2026**, on the `Week-Vs-WE` branch.

This release brings together the changes developed since the v1.30 baseline, from humidity control to reusable cards throughout the dashboard. It incorporates the final state of local deliveries through **MELL-020**; experiments superseded during development are not features to install.

**v1.50** is the overall GitHub release version. **MELL-xxx** identifiers track local deliveries, while individual blueprints retain their own versions. These are three separate numbering schemes.

### Humidity control in Frost Protection mode

- Added optional humidity control, enabled separately for each room, without changing the other heating modes.
- Replaced the fixed Frost Protection temperature with a minimum adjustable from **6 to 18 °C**, initially **8 °C**.
- Added a desired maximum relative humidity, initially **55%**, adjustable from **40 to 80%** in **5%** steps.
- Added a per-room setpoint ceiling, initially **18 °C**, adjustable from **8 to 20 °C**. An automation keeps the minimum and ceiling consistent while preserving the most recently changed setting.
- Calculates a holding temperature from the measured room temperature, relative humidity and humidity target. The request is rounded **up to the next tenth of a degree**, then bounded by the room settings.
- Normally applies the request every **30 minutes**, at **:00 and :30**. Mode, setting and validity changes are handled without waiting for the next regular interval.
- Validates values, units and age: **12 hours for temperature**, **24 hours for humidity**. Uses a conservative fallback when the humidity calculation is unusable; stops the TPI command if one of its thermal measurements or its setpoint is not numeric.
- Shared Jinja macro for calculation and validation; helpers and connections organized by room, with settings retained after restart.
- Connected all **12 equipped rooms**. Helpers and cards are prepared for Boîtes and Couloir étage, whose heating equipment still needs connecting.
- Preserved installation-specific sensor assignments, including Garçonnière using Atelier's sensors.

Freshness tracking uses `last_reported` from the existing Home Assistant entities, rather than only the last value-change timestamp. An unchanged value can be reported again; conversely, the timestamp exposed by HA does not by itself prove a recent radio reception. The **MELL-006** direct Zigbee reception experiment is **not part of this release**: no dedicated ZHA/Zigpy component or forced sensor wake-up is required.

Heating reduces **relative** humidity without removing water. The ceiling limits the requested setpoint; it does not guarantee that the desired humidity will be reached or that room temperature will never overshoot.

### Interaction with Tempo and EcoWatt

- Auto-Tempo now reduces the **temperature ceiling** used by humidity control in Frost Protection mode.
- EcoWatt then adjusts that ceiling, without subtracting twice from the calculated setpoint or lowering the ceiling below the Frost Protection minimum.
- The “Ne pas dépasser” label dynamically shows active reductions and their amounts, including simultaneous Tempo and EcoWatt reductions.
- Enable switches, signal changes and duration limits are reflected in calculations and diagnostics.

### EcoWatt RTE demand response

- Added a **separate EcoWatt blueprint**, with global and per-room enable switches.
- Uses the current signal from **MyEcoWatt by RTE**: Green, no signal, Orange or Red. Green is distinct from no signal.
- Per-room temperature reductions adjustable in **0.5 °C** steps: initially **−1 °C for Orange** and **−2 °C for Red**.
- Optional duration limit for each color: initially **1 hour for Orange** and **2 hours for Red**. Escalation from Orange to Red starts the Red duration.
- Stores deadlines: a return from Red to Orange preserves the existing Orange deadline; restarting, midnight or toggling the feature off/on does not reset durations.
- Calculates the setpoint after Tempo and then after EcoWatt; restores the applicable corrections when an episode or its allowed duration ends.
- Added a single test selector: Auto, manual Green, manual no signal, manual Orange or manual Red.
- Tests can include or exclude notifications. Real and forced signals use **the same notification path**; the actual RTE signal remains separately available.
- When forced notifications are excluded from a test, actual-signal notifications continue to be monitored. Real episodes and tests have separate stored state.
- Dashboard comparison of received and effective values. A restart returns the test mode to Auto and disables test notifications.

Manual forcing exercises the actual heating chain; it is not just a visual simulation.

### Boost and priorities

- **Boost overrides Tempo, Auto Absence and EcoWatt reductions**, with applicable corrections resuming when Boost ends.
- Existing EcoWatt demand-response deadlines are not extended by a Boost.
- Fixed cases where enabling Boost did not actually switch the room to Manual mode and its Boost setpoint; corrected the Cuisine Boost connection.
- Strengthened the mobile “Stop” action and checks for actions belonging to an old Boost episode.
- Preserved existing protections, including heating suspension for open doors/windows: Boost priority applies to automatic reductions, not to these protections.

### Notifications and outdoor temperature sources

- Consolidated notification delivery for **Android and iOS/iPadOS**, with shared recipient handling, message identifiers, validity periods and clearing requests.
- Targets the phones **and tablets** assigned to the relevant people. The “Devices at home” filter follows the **person's presence**, without locating each device separately: when that person is home, all devices registered in their group are recipients.
- Reduced the effects of delayed or expired messages through current-state checks, rejection of stale actions, transport priorities and expirations, periodic cleanup and Android receipt handling where available.
- Outdoor temperature fallback chain: **OpenWeatherMap feels-like → Météo-France feels-like → local outdoor sensor → fixed fallback value**. The reference configuration uses **0 °C** as the fixed fallback.
- Reuses the shared notification mechanism for unavailable outdoor sources and their recovery.
- Corrected the template attribute format used for the recipient registry.

Actual delivery and removal depend on the Companion app, connectivity and mobile operating system. iOS does not provide the same non-dismissible notification behavior as Android; this release does not guarantee instant delivery or immediate removal.

### Tempo color notifications

- Validates the **date of the announced day**: after midnight, “Tomorrow” returns to Unknown when new information is unavailable. This avoids keeping the previous day's color until the next source refresh, a behavior previously observed until around **00:45**.
- Tempo checks every **30 minutes**.
- Non-persistent notification when tomorrow's color is announced, with stored deduplication state.
- Global switch plus independent per-person settings: enabled state, **All colors / White and Red / Red only**, and delivery to all their devices or only while that person is home.
- Migration of earlier preferences and a collapsible settings section, with a separate panel per person, equal-sized exclusive choices and settings hidden for disabled people.
- Settings heading and divider appear together according to the notification enable state.

### EcoWatt notifications

- Per-person settings: enable switch, independent permissions for Green, Orange and Red, and presence filtering.
- Notifications retained for the applicable episode, with clearing requested when it ends, is replaced, or is no longer allowed by the preferences.
- **“Clear notification”** action acknowledges the episode for the person, preventing it from returning at the next check.
- Identical title, content, actions and transport for a real signal and a forced signal with notifications enabled.

### Openings and heating suspension

- Added home-screen badges for openings left open while at least one associated room is in a heating mode other than Off.
- One badge and one alert per **physical contact**, even if it protects several rooms; the shared Atelier/Garçonnière door no longer produces duplicate alerts.
- Global opening tracking includes a counter in `sensor.chauffage_ouvertures`: the number of open contacts associated with active heating. The supplied dashboard shows the **three configured contact badges**, rather than a single badge containing this total; that combined presentation remains a possible extension.
- Theme-aware background with an orange outline, turning red after one minute; different shades and icons for doors and windows.
- Displays the room name, followed by “Door/Window - duration”. Duration refreshes every **10 seconds**, while visibility responds to state changes.
- Notification after at least one minute open and confirmation of suspension through the heating states monitored in HA; clearing requested when the opening closes or all associated heating is switched Off.
- Shared registry and per-room definitions to simplify adding contacts.

### Dashboard and heating cards

- Added Frost Protection and humidity controls to simple and advanced cards, with conditional settings and current humidity display.
- Violet/fuchsia setpoint indicators for humidity correction, brighter fuchsia when the ceiling limits the request, and a blue fallback indication according to calculation state. Current humidity colors match the home-screen table.
- Consistent alignment, borders and spacing; more compact setting panels, unclipped graphs and restored spacing between schedules.
- Clicking a radiator icon opens that room's card in a **Browser Mod popup**; navigation between Simple, Advanced and Prog, long-press links to full views, and previous/next room controls.
- Discreet radiator icon for rooms that are Off.
- **24-hour and 6-hour** diagnostic graphs now show the **final setpoint used by the heating control**, after applicable corrections, rather than only the base setpoint.
- Separate Tempo and EcoWatt panels in their shared drawer, consistent information rows and setpoints before/after each correction.
- EcoWatt takes visual priority over Tempo while EcoWatt correction is enabled; Tempo indicators return when EcoWatt is disabled globally or for the room. Tempo indicators also respect their enable switches.
- Home-screen EcoWatt block with the effective signal, muted orange/red backgrounds, current period and a collapsible upcoming-stress-periods section.
- Restored Auto Absence room list; principal occupant presence, dynamic icons and **four fixed columns** for detailed setpoints and states.
- Clearer Météo-France forecast title and preservation of the supplied dashboard's customizations.

### Heating consumption and cost

- Added estimated daily radiator totals split into **off-peak, peak and total**, with a corresponding cost for each row.
- Integrates cost using the Tempo tariff applicable over time; the day's total is not retrospectively repriced using only the current tariff.
- Added “Chauffage puissance instantanée”, calculated as the sum of **nominal heater powers × TPI demands / 100**, with no contribution from a room that is Off.
- Clicking the watt value opens its native HA history.
- Keeps the distinction between mean power requested by TPI and estimated kWh/cost based on ON/OFF commands.
- Indicates a partial estimate when the available data does not cover the whole period.

These are heating estimates, not individual electrical measurements from Linky. RF heaters without feedback remain estimated from the known commands.

### Reusable templates and maintainability

- Extended **Decluttering Card** beyond the Voitures pilot: simple cards, advanced cards, diagnostic components and Prog popups now share templates.
- Preserved entities, shared sensors, RF-specific behavior, Scheduler filters, batteries, actions and room-specific styles.
- Reference dashboard: **17 templates**, **157 external calls**, covering **14 rooms**, including the two rooms prepared for later equipment installation.
- Reduced the dashboard from **86,207 to 28,821 lines**, and from **4,021,387 to 1,136,395 bytes**, approximately **72% smaller YAML**.
- Automatically compared the configuration expanded by Decluttering with the source configuration, preserving entities, actions, text, styles and expressions.
- Updated bilingual documentation and prerequisites using Home Assistant 2026.11 **Marketplace** terminology.

Templates simplify maintenance and reduce the stored file. They do not represent a measured rendering speedup: the browser still has to expand and display the cards.

### Local delivery milestones

These identifiers trace the development of v1.50. They are not twenty additional GitHub releases to install in sequence when starting from a complete, current configuration.

| Milestone | Main change |
|---|---|
| Before MELL-001 | Humidity control, helpers, TPI validation, conditional cards, room popups, opening alerts and initial notification fixes. |
| MELL-001 | Boost 1.18, Météo-France feels-like fallback and notification registry fix. |
| MELL-002 | Auto-Tempo-aware humidity ceiling and dynamic label. |
| MELL-003 | Humidity connections for the other eleven equipped rooms, in addition to Voitures. |
| MELL-004 | Date validation for Tempo “Tomorrow” after midnight. |
| MELL-005 | Tempo notifications and shared transport. |
| MELL-006 | Direct Zigbee reception experiment, **not retained**. |
| MELL-007 | Retained solution: temperature 12 hours / humidity 24 hours, without an extra Zigbee component. |
| MELL-008 | Half-hourly Tempo checks and per-person notification preferences. |
| MELL-009 | Personal panels and equal-sized choices. |
| MELL-010 | Consistent visibility of the settings divider and heading. |
| MELL-011 | EcoWatt reductions, durations, notifications and dashboard. |
| MELL-012 | Boost priority and resumption of corrections. |
| MELL-013 | Manual EcoWatt tests and received/effective comparison. |
| MELL-014 | EcoWatt humidity ceiling and persistent notifications shared by real/forced signals. |
| MELL-015 | Collapsible calendar and corrected EcoWatt display. |
| MELL-016 | Auto Absence list, fixed columns and EcoWatt subtitles. |
| MELL-017 | Voitures template pilot, enable-aware indicators and off-peak/peak/cost counters. |
| MELL-018 | Power proportional to TPI demand and access to its history. |
| MELL-019 | Radiator block alignment and weather title. |
| MELL-020 | Reusable templates throughout the heating cards. |

### Scope and remaining work

- Relay command acknowledgement monitoring was considered but is **not added** in this release. Delta Dore X2D RF commands without feedback do not gain physical confirmation.
- Local load shedding based on a Linky power threshold and distributing commands among multiple heaters remain separate from national EcoWatt demand response and are not added here.
- Home-specific variants and settings still need adapting for another installation. Automated checks do not replace verification of actual equipment and notifications on the devices in use.

See the [English README](README.md) for prerequisites and setup.
