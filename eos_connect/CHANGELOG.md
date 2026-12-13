## **Version 0.3.44** published on 2026-12-13

### Contributors

Special thanks to the contributors who made this release possible:
- **@TheNavy** for named load profiles and the Victron BatteryLife control-loop fix
- **@fstumpf** for the aligned optimization run boundary fix and the input-readiness report
- **@paulelsner** for counting managed loads in the PV>Load override
- **@Awienert** for the Victron reviews

See the complete release merge in [PR #436](https://github.com/ohAnd/EOS_connect/pull/436).

### NEW FEATURES & IMPROVEMENTS

- **Discharge the battery into the grid** - A new override mode asks the inverter to
  discharge at the planned power, so the battery can feed the grid — for direct marketing
  or with a dynamic feed-in tariff (thanks to @stefan-juergens for the request).
  Supported out of the box: Fronius (minimum-discharge rule), Victron (negative AC
  setpoint) and Home Assistant entities via a `discharge_to_grid` sequence; other
  inverters allow normal discharge. Control it with the new switches
  `eos.battery_discharge_to_grid` (default OFF) and `eos.battery_charge_from_grid`.
  Manual overrides are now validated properly. Fixes
  [#249](https://github.com/ohAnd/EOS_connect/issues/249), see
  [PR #422](https://github.com/ohAnd/EOS_connect/pull/422).
  - ACTION REQUIRED (behaviour change): with the built-in optimizer or an external EVopt
    server, battery feed-in was previously always allowed in the plan; it now follows
    `eos.battery_discharge_to_grid`, which is off by default. If you plan with a dynamic
    feed-in tariff, switch it on
  - With the Akkudoktor EOS server, the direct-marketing flag is now set on every run
    from this switch, so a value set in EOSdash is overwritten

- **Time-variable grid fees (Section 14a EnWG, Module 3)** - Enable
  `price.grid_fee_schedule_enabled`, then set the fees in ct
  (`price.grid_fee_standard_ct`, `price.grid_fee_high_ct`, `price.grid_fee_low_ct`), the
  VAT percentage and the four quarterly windows; the high or low fee replaces the
  standard fee per slot, on any price source. Changes apply without a restart. A
  malformed window is refused with the problem described in words. Fixes
  [#51](https://github.com/ohAnd/EOS_connect/issues/51), see
  [PR #423](https://github.com/ohAnd/EOS_connect/pull/423).

- **Named load profiles for extra household demand** - Tell the optimizer about a busier
  day: up to 8 named profiles ("Home office", "Guests evening" and "Visitors all day" are
  preconfigured), each twelve 2-hour blocks with extra average power of up to 10,000 W.
  Edited in the dashboard's Load Profile overlay, switched on in the Current Controls
  menu, a Home Assistant select or over MQTT — for 1 to 7 days; an activation survives a
  restart and lapses on its own once the day is over. Thanks to @TheNavy - see
  [PR #425](https://github.com/ohAnd/EOS_connect/pull/425).

- **EXPERIMENTAL: Victron: avoid discharge via ESS minimum SoC** - The previous hold
  method wrote a 0 W setpoint, which stops the MultiPlus inverting — DC-coupled PV could
  then only charge the battery, never feed the house. Set
  `inverter.victron_avoid_discharge_method` to `min_soc` to use it (default
  `external_control` keeps today's behaviour; restart required; Victron only). If you
  enable it, monitor how holds behave on your GX while a battery is charging from PV.
  Fixes [#344](https://github.com/ohAnd/EOS_connect/issues/344), see
  [PR #378](https://github.com/ohAnd/EOS_connect/pull/378).

### FIXES & RELIABILITY

- **First optimization after a start no longer runs on empty data** - The first run could
  start before the PV forecast or prices had arrived and was rejected or planned a day
  without sun. Runs now wait for the input data, show the wait in the web UI, and retry
  every 15 seconds. A failed run no longer reaches the inverter; battery-only setups plan
  with zero PV instead of failing. Fixes
  [#412](https://github.com/ohAnd/EOS_connect/issues/412), see
  [PR #421](https://github.com/ohAnd/EOS_connect/pull/421).

- **Aligned optimization run finishes before the slot boundary** - The quarter-aligned
  run could finish late, so the previous plan applied again and the inverter was written
  twice on every boundary. Runs now finish 20 seconds early. Fixes
  [#411](https://github.com/ohAnd/EOS_connect/issues/411) - thanks @fstumpf, see
  [PR #426](https://github.com/ohAnd/EOS_connect/pull/426).

- **PV>Load override counts managed loads** - The dynamic PV override compared PV against
  the household base load only, ignoring demand already scheduled for managed loads.
  Thanks to @paulelsner - see [PR #424](https://github.com/ohAnd/EOS_connect/pull/424).

- **Victron: a failed BatteryLife restore no longer stops battery control** - The control
  loop — the only thread that commands the inverter — ended for good when a BatteryLife
  state could not be restored, while the optimizer kept planning grid charges that
  nothing applied. The loop now survives any error and keeps running; a lasting error is
  logged once with a reminder every ten minutes. BatteryLife state 0 counts as disabled.
  Thanks to @TheNavy - see [PR #428](https://github.com/ohAnd/EOS_connect/pull/428).

- **Optimization and data loops survive errors; EOS 0.4 plans work again** - EOS 0.4
  answers a valid plan with an empty start solution, which EOS Connect read as a crash —
  nothing was planned until a restart (reported by @seltersonal). The loops now survive
  any error, like the control loop already does. Fixes
  [#429](https://github.com/ohAnd/EOS_connect/issues/429) and
  [#430](https://github.com/ohAnd/EOS_connect/issues/430).

- **PV forecast via EVCC stays compatible with the next EVCC release** - An upcoming EVCC
  version reorganises how the solar forecast is published. Both the current and the new
  layout are now read, whichever EVCC version answers. See
  [PR #433](https://github.com/ohAnd/EOS_connect/pull/433).

- **Battery overview no longer stays empty after a wrong sensor direction** - The
  direction of the battery and grid sensors was determined once and then kept; a first
  look at too little history (for example right after a Home Assistant restart) could
  read a one-way battery sensor with the wrong sign, leaving the battery overview empty
  until a restart. The direction is now re-checked on every analysis. See
  [PR #434](https://github.com/ohAnd/EOS_connect/pull/434).

- **Alerts overlay stays usable on a phone** - A long unbroken word in an alert message
  (a sensor name, a URL) pushed the overlay's columns past the edge of a phone screen.
  Messages are now broken cleanly, and the alert tags no longer show as [Unknown]. See
  [PR #435](https://github.com/ohAnd/EOS_connect/pull/435).

## **Version 0.3.43** published on 2026-12-03

### Contributors

Special thanks to the contributors who made this release possible:
- **@rndfm** for Strømligning grid forecasting, resolution handling, and feed-in prices
- **@emmertsimon** for stronger PV outage fallback behavior
- **@paulelsner** for reliable supplementary data source URL defaults
- **@fstumpf** for code reviews and improvements

See the complete release merge in [PR #420](https://github.com/ohAnd/EOS_connect/pull/420).

### NEW FEATURES & IMPROVEMENTS

- **Strømligning feed-in prices and clearer forecast data**
  Select `price.feed_in_source: stromligning`; optionally set `price.feed_in_token` for
  a production agreement (`supplierId/productId`). Published quarter-hour prices and the
  hourly forecast are placed in the correct slots. Forecast hours are marked correctly in
  the chart, and a warning appears if feed-in and grid prices use different currencies.
  See [PR #391](https://github.com/ohAnd/EOS_connect/pull/391) and
  [PR #392](https://github.com/ohAnd/EOS_connect/pull/392).

- **More energy data in MQTT** - Stored battery price and PV share are published; enable
  `mqtt.publish_forecast_series` (default: OFF) to publish the complete optimization plan
  as retained time series for Home Assistant charts and external automation. Fixes
  [#106](https://github.com/ohAnd/EOS_connect/issues/106) and
  [#246](https://github.com/ohAnd/EOS_connect/issues/246).

- **Helios Forecast works without a template sensor** - Use the entity directly and turn PV
  auto-scaling off because Helios already learns the forecast. Fixes
  [#377](https://github.com/ohAnd/EOS_connect/issues/377).

- **Flexible web views** - Switch chart and schedule between 15-minute and 1-hour views;
  each view remembers its own selection. The dashboard now fits the screen more reliably
  on phones, and restart or other short confirmations use a centered dialog or mobile
  bottom sheet.

### FIXES & RELIABILITY

- **PV forecasts survive provider outages** and autoscaling retains complete days; each
  installation keeps its own last valid curve instead of multiplying cached values.
  Failed forecasts are carried forward safely, and PV autoscaling ignores implausible
  outage data. See [PR #397](https://github.com/ohAnd/EOS_connect/pull/397).

- **PV surplus charging is no longer blocked unnecessarily** - PV charge control now blocks
  charging only where the plan exports to the grid, allowing surplus PV to charge the
  battery where intended. Fixes [#236](https://github.com/ohAnd/EOS_connect/issues/236).

- **Planning stays aligned at slot and day boundaries** - Optimization requests and results
  use one consistent time grid, including runs ending on a full hour. Managed-load plans,
  cached forecasts, charts, schedules, and MQTT series now remain on the correct day and
  slot. Fixes [#413](https://github.com/ohAnd/EOS_connect/issues/413) and
  [#417](https://github.com/ohAnd/EOS_connect/issues/417).

- **Grid charging limits are applied correctly** - Planned battery charging respects the
  inverter's maximum grid charge rate, while an unset house import limit no longer caps
  the whole household at that inverter value. Fixes
  [#390](https://github.com/ohAnd/EOS_connect/issues/390).

- **EVCC battery hold control supports EVCC 0.320+** - EOS Connect selects the compatible
  `hold` or `holddischarge` mode for avoid-discharge operation and retries with the other
  name when needed. Fixes [#405](https://github.com/ohAnd/EOS_connect/issues/405).

- **Supplementary data sources use their shown defaults** - Home Assistant, OpenHAB, and
  EVCC supplementary connections continue to work when the displayed default URL has not
  been explicitly saved. See [PR #394](https://github.com/ohAnd/EOS_connect/pull/394).

- **Live configuration changes stay consistent** - Switching grid price sources updates
  the dashboard currency immediately, and inverter messages now follow the global log
  level for clearer troubleshooting. See
  [#398](https://github.com/ohAnd/EOS_connect/issues/398).

- **Startup and shutdown are safer** - A script-mode import that could prevent the
  container from starting is fixed, and database storage is now closed under the same
  lock used by active configuration requests. See [PR #418](https://github.com/ohAnd/EOS_connect/pull/418)
  and [PR #419](https://github.com/ohAnd/EOS_connect/pull/419).

---

## **Version 0.3.42** published on 2026-11-22

### Contributors

Special thanks to all contributors for this release:
- **@emmertsimon** for space heating managed loads, the Open-Meteo PV forecast and MQTT fixes (PRs #367, #368, #369, #370)
- **@Zedas030** for the EVCC price forecast fix (PR #387)

### NEW FEATURES & IMPROVEMENTS

- **Space heating and smarter heat-pump planning for managed loads**
  A new `space_heating` preset plans a house heated by a heat pump, with starting values
  from what you know about the house. With the built-in optimizer (`local_evopt`), heated
  stores can be planned by temperature, so pre-heating on cheap power or PV surplus comes
  out of the optimization. Loads can prefer the warmer, more efficient hours, and heating
  and hot water from one heat pump can share an `exclusive_group`. See [PR #368](https://github.com/ohAnd/EOS_connect/pull/368)
  - New, on by default: plan stability stops managed loads flipping between near-equal plans
    every cycle. `eos.local_evopt_plan_stability_weight: 0` switches it off
- **Akkudoktor EOS server: support for recent EOS builds** - EOS builds from 2026-11-11
  on describe batteries by profile and silently dropped capacity and power limits. They
  now arrive, and settings made in EOSdash are no longer reset on every start. The
  efficiencies then come from the battery profile. Fixes [#385](https://github.com/ohAnd/EOS_connect/issues/385)

### FIXES

- **Open-Meteo PV forecast** keeps its quarter-hour shape and timing; ramps were smoothed and each hour about 1.7 % low. [PR #367](https://github.com/ohAnd/EOS_connect/pull/367)
- **MQTT no longer stops after a start** with managed loads configured. [PR #369](https://github.com/ohAnd/EOS_connect/pull/369)
- **Charging curve no longer limits discharging**, so a nearly full battery covers load peaks again. Fixes [#355](https://github.com/ohAnd/EOS_connect/issues/355)
- **EOS server, 15-minute slots:** planned grid charging was shown four times too large and partial charges ran at full power. Fixes [#371](https://github.com/ohAnd/EOS_connect/issues/371)
- **History reads with a data source URL ending in "/"** work again. Fixes [#340](https://github.com/ohAnd/EOS_connect/issues/340)
- **Built-in optimizer stays within the optimization interval** on slow hardware. `eos.local_evopt_time_limit: 0` now means 80 % of `eos.timeout` instead of no limit. Fixes [#366](https://github.com/ohAnd/EOS_connect/issues/366)
- **Schedule table** lines up with the chart again. Fixes [#374](https://github.com/ohAnd/EOS_connect/issues/374)
- **EVCC prices:** tomorrow is now predicted instead of copied from today. Fixes [#376](https://github.com/ohAnd/EOS_connect/issues/376)
- **Managed loads** no longer show false fallback warnings when idle. [PR #370](https://github.com/ohAnd/EOS_connect/pull/370)

---

## **Version 0.3.41.1** published on 2026-11-08

Maintenance release. No changes to EOS Connect itself -- the add-on version is
unchanged at 0.3.41, only the way its container image is built has moved on.

- **Rebuilt on Home Assistant's current build toolchain**
  The build moved off the retired Home Assistant builder, which upstream has announced
  will be removed. Had we waited, add-on builds would have stopped working without
  notice. The image is otherwise identical: same base, same packages, same version of
  EOS Connect.

- **FIX: Builds no longer fail when GitHub's download servers hiccup**
  One download during the amd64 build had no retry, so a transient server error was
  enough to abandon a release halfway, leaving one architecture updated and the other
  stuck on the previous version. It now retries.

---

## **Version 0.3.41** published on 2026-11-08

### Contributors

Special thanks to all contributors for this release:
- **@nanoBit93** for managed loads fixes and improvements (PRs #365, #372)
- **@fstumpf** for EOS genetic algorithm horizon configuration (PR #359)
- **@emmertsimon** for scheduler gap-fill fix (PR #352)

### MAJOR FEATURES

- **EVCC as Central Data Source**: EVCC is now a full data source with its own configuration section, offering native EVCC integration for wallbox and battery management. All EVCC sensors (charging, battery, PV, home, grid) are now available as unified data sources alongside non-EVCC sensors. See [PR #341](https://github.com/ohAnd/EOS_connect/pull/341) by @ohAnd

- **Web UI Available Immediately on Startup**: Access settings and configuration even while interfaces are initializing. If a required interface fails, the system stays up in rescue mode so you can fix the configuration without container restart. See [Issue #349](https://github.com/ohAnd/EOS_connect/issues/349)

- **Restart Button in Web UI**: Restart EOS Connect directly from the web interface without logging into the host. Essential when you change settings that require a restart. See [Issue #336](https://github.com/ohAnd/EOS_connect/issues/336) - Thanks to @ohAnd for [PR #364](https://github.com/ohAnd/EOS_connect/pull/364)

- **Security Improvements**: Sensitive data (Home Assistant tokens, Forecast.Solar API keys) are now masked in logs and error messages. Path injection vulnerabilities in asset handler and test-json route have been fixed.

### NEW FEATURES & IMPROVEMENTS

- **15-Minute Slot Planning on EOS Server**: EOS Connect can now use 15-minute optimization slots with a modern EOS server, providing finer-grained control. The system automatically uses the genetic algorithm for 15-minute forecasting. See [PR #360](https://github.com/ohAnd/EOS_connect/pull/360) by @ohAnd addressing [Issue #353](https://github.com/ohAnd/EOS_connect/issues/353)
- **Standby Threshold for Managed Loads**: Each managed load can configure a standby power threshold. Power at or below this threshold is treated as the appliance's permanent draw and stays out of calibration and planning. See [PR #372](https://github.com/ohAnd/EOS_connect/pull/372) by @nanoBit93
- **EVCC Battery SoC Limits**: Battery state-of-charge limits are now read directly from EVCC when available, ensuring consistent behavior between EVCC and EOS Connect.
- **EVCC History as Data Source**: EVCC history data can now be used as a data source, enabling you to leverage historical charging and energy data for analysis.
- **Improved Load Sensor Support**: Non-EVCC load sensors can now be read through the second data source connection, expanding compatibility.
- **Managed Loads Display in Charts**: Forecast-only managed loads now appear in the chart and are correctly labeled, instead of being hidden. See [Issue #362](https://github.com/ohAnd/EOS_connect/issues/362)

### STABILITY & RELIABILITY FIXES

- **Fronius GEN24 Login Improvements**: Fixed login issues with firmware 1.41.11 and stale session tokens. The inverter now retries with fresh tokens and reduces unnecessary login warnings.
- **Forecast API Reliability**: Slow PV forecast providers (Forecast.Solar, Open-Meteo) are retried with growing timeouts. Invalid API keys are no longer retried. See [PR #361](https://github.com/ohAnd/EOS_connect/pull/361) by @ohAnd addressing [Issue #358](https://github.com/ohAnd/EOS_connect/issues/358)
- **EVCC Loadpoint Handling**: EVCC groups loadpoints differently than household meters — the base load calculation now handles EVCC loadpoint series correctly, preventing incorrect subtraction and false warnings. See [PR #365](https://github.com/ohAnd/EOS_connect/pull/365) by @nanoBit93
- **Managed Load Planning Improvements**: Contingent managed loads now use a single planner to prevent stale data issues. Loads taken over by fallback can be handed back to the solver.
- **Discharge Block Fix**: While the dynamic PV>Load override is active, the inverter no longer switches to avoid discharge at the start of a new slot until the next optimization run. See [PR #351](https://github.com/ohAnd/EOS_connect/pull/351) by @ohAnd addressing [Issue #347](https://github.com/ohAnd/EOS_connect/issues/347)
- **Optimization Pause Fix**: In quarter-hourly mode, runs finishing just before a quarter boundary no longer leave a whole slot without optimization. See [PR #352](https://github.com/ohAnd/EOS_connect/pull/352) by @emmertsimon addressing [Issue #348](https://github.com/ohAnd/EOS_connect/issues/348)
- **Battery Charge Distribution**: Unplaced PV energy is no longer charged to batteries by default, preventing inefficient energy distribution. See [PR #345](https://github.com/ohAnd/EOS_connect/pull/345) by @ohAnd
- **EOS Genetic Algorithm Horizon**: The EOS optimization algorithm now reads its planning horizon from the correct configuration key. See [PR #359](https://github.com/ohAnd/EOS_connect/pull/359) by @fstumpf addressing [Issue #357](https://github.com/ohAnd/EOS_connect/issues/357)

---

## **Version 0.3.40** published on 2026-10-17

### MAJOR IMPROVEMENTS

- **Unified Timestamped Forecast Grid**: All forecasts now share a single timestamped grid, ensuring perfect alignment between PV production, price data, and load schedules. This eliminates timing mismatches and provides a consistent view across all optimization calculations.

### NEW FEATURES & IMPROVEMENTS

- **Timeseries Feed-In Price Source**: You can now use Home Assistant timeseries sensors as feed-in price sources, with full adjustment options (adder, multiplier, negative price switch) for maximum flexibility. See [PR #333](https://github.com/ohAnd/EOS_connect/pull/333)

### STABILITY & RELIABILITY FIXES

- **Elpris API Day-Two Prices Now Correct**: The Elpris API parser now correctly fetches day-two prices instead of silently repeating day one. See [PR #335](https://github.com/ohAnd/EOS_connect/pull/335)
- **EVCC Price Sources Align by Time**: Grid and feed-in prices from EVCC now map to time slots instead of array positions, preventing dropped data and misaligned timelines. See [PR #334](https://github.com/ohAnd/EOS_connect/pull/334)
- **Price Adders/Multipliers Limited to Exchange Sources**: Adjustments now only apply to raw exchange sources (default/akkudoktor, smartenergy_at, timeseries). Tibber, stromligning, EVCC and fixed_24h that already include grid fees are no longer double-counted. See [PR #332](https://github.com/ohAnd/EOS_connect/pull/332)
- **DST Transition Days Work Correctly**: Forecasts, managed-load windows, washing schedules and PV autoscaler now anchor to true local midnight, fixing one-hour misalignments on DST days. See [PR #329](https://github.com/ohAnd/EOS_connect/pull/329), [PR #328](https://github.com/ohAnd/EOS_connect/pull/328), [PR #330](https://github.com/ohAnd/EOS_connect/pull/330)
- **Managed-Load Windows Open and Close on Time**: Slot-to-hour conversion uses the proper anchor, so windows open and close at the correct time, especially on 25-hour DST days. See [PR #327](https://github.com/ohAnd/EOS_connect/pull/327), [PR #326](https://github.com/ohAnd/EOS_connect/pull/326)
- **Managed-Loads Card No Longer Shows Sporadic 500 Errors**: A race condition caused the managed-loads card to fail intermittently. The card now displays reliably without internal errors. See [PR #316](https://github.com/ohAnd/EOS_connect/pull/316)
- **Migration Auth Fix**: When migrating from config.yaml to SQLite, old per-section data source overrides could block the new global data source, causing authentication failures. The migration now automatically clears stale overrides when a proper global data source is configured. See [Issue #320](https://github.com/ohAnd/EOS_connect/issues/320)
- **Feed-In Price Settings Survive Corrupted Configuration**: A corrupted feed-in price configuration no longer crashes the application. The system now handles the error gracefully and continues operating. See [Issue #321](https://github.com/ohAnd/EOS_connect/pull/321), [PR #324](https://github.com/ohAnd/EOS_connect/pull/324)
- **Managed Loads Season Validation**: Season configuration is now only available for pool heat pump loads. Managed loads of other types (sauna, hot water tank, buffer tank, external profiles) no longer accept season settings, and any existing invalid configurations are cleaned up automatically. See [Issue #322](https://github.com/ohAnd/EOS_connect/issues/322), [PR #325](https://github.com/ohAnd/EOS_connect/pull/325)

---

## **Version 0.3.39** published on 2026-09-29

### MAJOR FEATURES

- **Managed Loads for Shiftable Appliances**: Schedule high-power appliances (heat pumps, sauna, hot water tanks, buffer tanks) to run in the cheapest slots. Two types: Contingent loads declare energy needs and time windows for automatic placement; Profile loads use fixed schedules. Presets cover common appliances with thermal models that learn loss coefficients and COP. Shared power budget prevents multiple loads from stacking. New dashboard tile shows state, remaining demand, next run time, and planned slots for each load.

### STABILITY & RELIABILITY FIXES

- **Battery State Survives Unavailable Sensor Readings**: When a battery sensor entity reports an empty or unknown state, EOS Connect now handles it gracefully instead of crashing the battery update thread, preventing SOC, temperature, and price data from freezing.
- **Full Support for EVCC 0.316+ Charging Modes**: New EVCC instances use "smart" and "alwaysCharge" modes, now translated to legacy "pv" and "minpv" modes for backward compatibility.
- **Home Assistant Load Profile History Now Reliable**: Load consumption data is cached efficiently and reused, preventing history understatement when managed loads are disabled. Thanks to the contribution @nexulm
- **Prevent Startup Hang on Unreachable Fronius Inverter**: Inverter initialization runs in a background thread after web server starts, with reduced retries for fail-fast behavior. Falls back to NullInverter and shows error in startup panel.

### OPTIMIZER IMPROVEMENTS

- **EVopt Battery Pricing Fix**: Leftover battery charge at the end of the horizon is now priced at its buy-back value (feed-in tariff) rather than historical cost, preventing the model from exporting solar surplus instead of keeping it.

---

## **Version 0.3.38-fix1** published on 2026-09-26

- **FIX: EOS_Connect not starting after re-install**
  enhance web server port description and clean up configuration options
  [#310](https://github.com/ohAnd/EOS_connect/issues/310)

## **Version 0.3.38** published on 2026-09-05

### MAJOR FEATURES

- **PV Forecast Auto-Scaling**: Automatically corrects PV forecasts with learned scale factors to account for panel soiling, shading, or model drift. Per-timeframe factors now align with solar production hours (00-08, 08-12, 12-16, 16-24) for better accuracy across morning ramp, midday peak, and evening ramp.
- **Whole-Install Backup and Restore**: Complete system state backup with browser-based interface. Restore previews all changes before committing, with time-shift support for historical data and scale factor preservation.

### NEW FEATURES & IMPROVEMENTS

- **forecast.solar Personal/Professional Support**: Use your forecast.solar API key for higher rate limits and more accurate predictions with 30-minute resolution. Correctly handles yield calculation and timing (previously one hour late and missing half the yield).
- **Docker Standalone Mode**: Settings database now persists across container restarts when mounted at `/app/data`.
- **Improved Error Handling**: akkudoktor weather errors are now visible with proper logging; rate-limited requests (429) handled correctly.
- **Configuration Reliability**: Fresh installs can now complete setup end-to-end; evcc and Solcast PV sources work without requiring a PV installation entry.

### STABILITY & RELIABILITY FIXES

- **Temperature Forecast Hardening**: More reliable and accurate outside temperature forecasts for PV prediction refinement.
- **Feed-In Price Unit Conversion**: Fixed 100x inflation bug in battery price calculations when feed-in pricing enabled.
- **Timeseries Unit Alignment**: Custom timeseries sources now correctly read EUR/kWh and W (previously expected internal units).

### UI/UX IMPROVEMENTS

- **PV Autoscaler Mobile Optimization**: Overlay panels now fit phone screens with responsive CSS classes, eliminating overflow and nested scroll issues.
- **Enhanced Documentation**: Comprehensive user guide updates covering new features and configuration options.

---

## **Version 0.3.37** published on 2026-08-22

### NEW FEATURES & IMPROVEMENTS

- **Compact EVCC Forecasts API Integration**: Added support for EVCC's newer compact forecast format, which publishes PV forecast data as arrays with Unix timestamps. Improves compatibility with modern EVCC versions using this format.

### STABILITY & RELIABILITY FIXES

- **Local EVopt Solver Reliability on x86_64 (Home Assistant OS)**: Fixed `local_evopt` failing with a misleading `FileNotFoundError` on x86_64 add-on installs. The bundled CBC solver binary is glibc-linked and can't run on this add-on's Alpine/musl base.
  - The add-on solver detection now prefers a working system `cbc` binary, and probes it by actually running it (not just checking that the file exists) before trusting it — a broken system `cbc` correctly falls back to the bundled binary instead of failing at solve time.
  - This add-on's image now also ships a statically linked CBC solver (COIN-OR 2.10.13) on x86_64, so a working solver is available out of the box.
  - aarch64 installs are unaffected — the bundled arm64 CBC binary was already statically linked.
  - Fixes [#260](https://github.com/ohAnd/EOS_connect/issues/260), [#264](https://github.com/ohAnd/EOS_connect/issues/264), [#265](https://github.com/ohAnd/EOS_connect/issues/265), [#273](https://github.com/ohAnd/EOS_connect/issues/273)
- **PV Setup Wizard**: Fixed location-based PV installation entries being lost when saving configuration; installation and dependent settings are now correctly preserved across merged-config rebuilds.
- **Improved Version Comparison Handling**: Internal version comparison logic hardened, with clearer test coverage.
- **Dependency Hardening**: Pinned `pulp` to `<4` in the add-on image. PuLP 4.0 drops the bundled CBC solver binary this add-on's `local_evopt` backend relies on; the pin prevents that from silently breaking the aarch64 build on a future image rebuild.

## **Version 0.3.36** published on 2026-07-16

### NEW FEATURES & IMPROVEMENTS

- **Robust PV Timeseries Source**: Complete timeseries PV forecast source dispatch with arbitrary start time support for maximum flexibility
- **Enhanced EVCC Integration**: 
  - Timestamp-aware resolution conversion for feed-in data fixes [#267](https://github.com/ohAnd/EOS_connect/issues/267)
  - Cyclic padding for complete calendar days handling
- **Smart EVopt Grid Defaults**: Implement intelligent defaults for grid import/export limits to prevent spurious Infeasible errors [#268](https://github.com/ohAnd/EOS_connect/issues/268)
- **PV Forecast Data Source**: Timeseries PV forecast source dispatch dispatch missing implementation
- **Price Validation**: Added strict validation requiring exactly 24 values for fixed_24h_array price source
- **Home Assistant Addon Optimization**: Update config creation logic to exclude HA addon mode from legacy flows

### STABILITY & RELIABILITY FIXES

- **Optimizer Accuracy**: Fixed grid flow energy calculation in tight_M sizing that caused spurious Infeasible errors (regression from #268) [#269](https://github.com/ohAnd/EOS_connect/issues/269)
- **Home Assistant Sensor Recovery**: Recover gracefully from incomplete HA sensor data with forward-fill fallback strategy
- **Improved Logging**:
  - Reduced log noise: LoadInterface filled value logging reduced from warning to debug level
- **EVCC Resolution Handling**: Proper timestamp-aware handling of feed-in resolution conversions

### DOCUMENTATION

- Enhanced Proxmox VM troubleshooting section for CPU configuration issues
- Clarified mandatory git workflow rules and user approval processes

### EXPERIMENTAL FEATURES (Inherited from v0.3.35, Opt-in)

- **local_evopt Backend**: Built-in MILP optimizer—configure `eos.source: local_evopt` to use (default remains `eos_server` for backward compatibility)
- **Dynamic Feed-In Pricing**: Factor your feed-in tariff as opportunity cost in battery pricing (battery.battery_price_include_feedin)
- **PV Battery Charge Control**: Route PV output directly to battery via optimizer signal (pv_battery_charge_control_enabled)

### RELEASE INFO

For complete details and PR references, see: https://github.com/ohAnd/EOS_connect/releases/tag/v0.3.36

---

## **Version 0.3.35** published on 2026-06-23

### MAJOR FEATURES

- **Built-in MILP Optimizer (local_evopt)**: Full linear programming optimizer integrated as default backend—no external EOS server required for advanced energy optimization
- **EVCC Price & Feed-In Integration**: Dynamically fetch electricity prices and feed-in tariffs directly from EVCC (eliminates manual price configuration)
- **Multi-Source Price System**: Unified timeseries data source architecture supporting multiple price/forecast sources with fallback strategies
- **Day/Night Cycle Awareness**: Optimizer now understands day/night cycles for smarter battery charging and PV utilization decisions

### IMPROVEMENTS & FIXES

- **Enhanced Logging & Diagnostics**:
  - Better Home Assistant connection error logging
  - Improved PV interface initialization with clearer taint chain breaking
  - Startup error helper with scoped alerts and actionable config links
  
- **Security & Stability**:
  - SSL ignore option for self-signed certificates across all Home Assistant interfaces
  - Better PV forecast fallback caching on API failures
  - Crash prevention on incomplete config—web UI remains accessible for repairs
  - Hot-reload feed-in price changes take effect immediately on next optimizer run
  
- **Configuration & UX**:
  - Fully configurable Home Assistant inverter service calls (issue #253)
  - Negative price switch support for fixed_24h price source
  - Grid Price Forecast now marked as **STABLE** (previously experimental)
  - Improved Price section UI clarity with reorganized display groups

- **Code Quality**:
  - Reduced config.py to bootstrap-only, moved full config to web schema
  - Legacy config code cleanup and refactoring
  - Pylint/mypy compliance improvements across codebase

### EXPERIMENTAL FEATURES (Opt-in)

- **local_evopt Backend**: New built-in MILP optimizer—configure `eos.source: local_evopt` to use (default remains `eos_server` for backward compatibility)
- **Dynamic Feed-In Pricing**: Factor your feed-in tariff as opportunity cost in battery pricing (battery.battery_price_include_feedin)
- **PV Battery Charge Control**: Route PV output directly to battery via optimizer signal (pv_battery_charge_control_enabled)

### CHANGELOG

For complete details and PR references, see: https://github.com/ohAnd/EOS_connect/releases/tag/v0.3.35

---

## **Version 0.2.34** (2026-04-21)

### Key New Features & Improvements

- **Web-Based Configuration UI:** Manage all settings in a modern, user-friendly web interface.
- **Setup Wizard:** New installations are guided through initial setup—no YAML or manual editing required.
- **Automatic Migration:** Existing settings are seamlessly imported; no data loss or manual steps.
- **Live Hot-Reload:** Change many settings (like price sources, battery thresholds) without restarting the addon.
- **PV & Battery Enhancements:** Improved PV forecast handling, battery pricing, and new options for advanced users.
- **Inverter Support:** Expanded support for Home Assistant and Victron inverters, with easier integration.
- **Experimental Features:** Try feed-in price optimization and granular PV-to-battery charge control (opt-in, see web UI).
- **Improved Logging & Diagnostics:** Better error handling, logging, and troubleshooting tools.
- **Security & Stability:** Passwords are masked, migration is atomic, and the system recovers gracefully from errors.

### Upgrade Notes

- All new features are fully backward compatible.
- Existing configurations continue to work without changes.
- Optional new parameters default to previous behavior.
- No mandatory configuration changes required.
- Recommended: Explore the new web UI and try out advanced features like feed-in price optimization or PV charge control if they fit your setup.

For full details, see: https://github.com/ohAnd/EOS_connect/releases/tag/v0.3.34

## **Version 0.2.33** (2026-04-01)

### HEADLINE IMPROVEMENTS
- **Better Economic Battery Charging** - Optional new experimental feed-in aware battery pricing mode for smarter energy storage decisions
- **Major Inverter Expansion** - New Home Assistant (thanks to @chriszero) and Victron (thanks to @Awienert) inverter support with cleaner architecture
- **Improved Reliability** - Better ARM64 Docker stability, robust time-series handling during DST transitions, and configuration robustness
- **Cleaner Operations** - Reduced log noise, better configuration defaults, and fewer edge-case failures

### NEW FEATURES

- **Experimental Feed-in Price in Battery Optimization** - Factor your feed-in tariff as an "opportunity cost" when the optimizer decides to charge or sell PV power
  - New Option: `battery.battery_price_include_feedin` (default: **OFF**, opt-in)
  - Lets optimization consider potential feed-in revenue when making storage decisions
  - Can improve economic decisions when deciding between storing PV energy and exporting it
  - **Status: EXPERIMENTAL** — recommended for testing before permanent enablement
  - How to enable: Set `battery.battery_price_include_feedin: true` in addon config (only if you have a favorable feed-in rate)
  - Fixes [PR #234](https://github.com/ohAnd/EOS_connect/pull/234)

- **PV Battery Charge Control via Optimizer** - Per-slot optimizer control for PV-to-battery charging decisions
  - New Option: `eos.pv_battery_charge_control_enabled` (default: **OFF**, opt-in)
  - Enables granular optimizer control of PV energy routing (to battery vs. grid) on a per-slot basis
  - Currently supported for Fronius inverters
  - **Status: EXPERIMENTAL** — behavior depends on your specific system, load patterns, and PV forecast accuracy
  - **Important Note:** Optimizer decisions may lead to increased feed-in instead of battery charging if real-time conditions differ from forecast data (e.g., actual PV generation exceeds forecast or load is lower than expected)
  - **Recommendation:** Enable only if you understand the tradeoffs and can monitor results. Verify over multiple cycles that it improves your overall economic benefit before permanent enablement
  - How to enable: Set `eos.pv_battery_charge_control_enabled: true` in addon config if you want to experiment with optimizer-driven PV routing
  - Fixes [PR #227](https://github.com/ohAnd/EOS_connect/pull/227)

- **Home Assistant Inverter Support** - Direct inverter control via Home Assistant entities
  - New inverter type: Home Assistant integration for seamless HA-centric setups
  - Query inverter data directly from HA sensors and entities
  - Reduces configuration complexity (no separate inverter endpoint credentials needed)
  - Thanks to @chriszero for contribution

- **Victron Inverter Support** - Complete ESS (Energy Storage System) control with intelligent state restore
  - Supports key ESS control states: avoid_discharge, force_charge, normal discharge
  - Automatic recovery of ESS mode when EOS Connect restarts
  - Successfully tested on real three-phase Victron systems
  - Thanks to @Awienert for Victron ESS interface implementation and testing

- **Inverter Platform Architecture Refactor** - Cleaner base/factory architecture for better maintainability and extensibility
  - Easier extension for future inverter types
  - Full backward compatibility preserved

### IMPROVEMENTS

- **Battery Pricing & Economic Decisions:**
  - Feed-in price integration improved with better defaults and opt-in behavior
  - Stored energy price display corrected to ct/kWh
  - More accurate battery price calculation for smarter economic charging

- **Time-Series Reliability (DST & Slot Consistency):**
  - Robust spring-forward and fall-back scenario management in PV and EVOpt interfaces
  - Array normalization ensures consistent output lengths (e.g., 48 hourly slots)
  - Comprehensive unit tests for DST edge cases
  - Fixes [Issue #231](https://github.com/ohAnd/EOS_connect/issues/231)

- **PV API Integration Hardening:**
  - Better parameter validation and handling in PV interface
  - Fixed URL parameter construction to prevent HTTP 400 errors
  - Improved horizon and resource_id parameter handling
  - Sensible configuration defaults (azimuth=0.1, tilt=30°, power=1kW, efficiency=0.95)
  - Supports flexible parameter types (e.g., integer resource_id values)
  - Fixes [Issue #188](https://github.com/ohAnd/EOS_connect/issues/188)

- **Operations & CI/CD:**
  - GitHub Actions dependencies modernized (checkout and setup-python to v6)
  - Docker workflow cleanup with better SHA manifest handling
  - Improved build reliability and reproducibility

- **Documentation & User Guidance:**
  - Expanded EVCC integration documentation with detailed monitoring scenarios
  - Updated inverter configuration guides for new HA and Victron support
  - Enhanced optimization parameter documentation
  - Improved setup and troubleshooting guides

### BUG FIXES

- **Stability & Runtime (Critical):**
  - **ARM64 container crash fix:** Replaced gevent with waitress as WSGI server
    - Eliminates container crashes on ARM64 architecture
    - Better compatibility with Home Assistant container environments
    - Fixes [Issue #141](https://github.com/ohAnd/EOS_connect/issues/141)
  - Docker wrapper follow-up fix for psutil build tools

- **Configuration Robustness:**
  - Added sensible default EOS timeout when not explicitly configured
  - Automatic whitespace trimming of access tokens and YAML folded values to prevent configuration failures
  - Better type handling and parsing to reduce edge-case breakage

- **Logging Quality:**
  - Suppressed noisy internal waitress task-queue logging for clearer troubleshooting
  - Adjusted logging levels for better operational visibility
  - Reduced log noise while preserving important debug information

- **Data Handling & Compatibility:**
  - Fixed PvInterface crash on integer resource_id values
  - Improved MQTT retained message handling to avoid stale control effects
  - Better azimuth parameter handling for Akkudoktor API

- **Inverter Behavior & Control:**
  - Restored Fronius grid charging functionality
  - Fixed dynamic discharge override with correct UI duration handling up to 24h
  - Improved battery and load interface whitespace handling
  - Better type hints and validation in inverter base classes

### UPGRADE NOTES

- All new features are fully backward compatible
- Existing configurations continue to work without changes
- Optional new parameters default to previous behavior
- No mandatory configuration changes required
- Recommended: Review new PV battery charge control and feed-in price features if applicable to your setup

## **Version 0.2.32** (2026-03-12)

### NEW FEATURES

- **Dynamic PV>Load Discharge Override** - Allow battery discharge when solar PV forecast exceeds household load, preventing unwanted grid input during cloud shadows
  - New config option: `eos.dyn_override_discharge_allowed_pv_greater_load` (default: false)
  - Fixes [#157](https://github.com/ohAnd/EOS_connect/issues/157)
- **Victron VRM API Integration** - Direct Victron VRM API solar forecast integration with 15-minute aligned forecasts
  - Reuse existing `api_key` and `resource_id` parameters
  - Support for EVopt optimization
  - Fixes [#188](https://github.com/ohAnd/EOS_connect/issues/188)
- **EVCC Mode Handling** - Updating EVCC mode handling with control display priority (manual > evcc > dyn override)
- **Energy Commitment Strategy** - Implement energy commitment strategy for stable power delivery
  - Addresses discrepancy between requested energy (0.6 kWh) and actual AC Charge Demand
  - Refs [#200](https://github.com/ohAnd/EOS_connect/issues/200)
- **AC Charging Precedence** - Implement AC charging precedence in dynamic discharge override logic

### IMPROVEMENTS

- **Battery Max Charge Power** - Update battery max charge power calculation for accurate demand capping
- **Default Azimuth** - Update default azimuth value to 0° (South) for PV configuration
  - Refs [#94](https://github.com/ohAnd/EOS_connect/issues/94)
- **Household Energy Logging** - Enhance logging for household energy calculations and save original sensor value
  - Fixes [#221](https://github.com/ohAnd/EOS_connect/issues/221)
- **AC Charge Display** - Update AC charge display to show power in kW and include energy in kWh
- **AC Charge Logging** - Enhance AC charge power logging to reduce noise with threshold-based change detection
- **DC Charge Logging** - Enhance DC charge demand logging to avoid duplicates with heartbeat tracking
- **Temperature Derating** - Implement generic temperature derating curve for battery charging based on BYD HVM specifications
- **Charge Demand Logging** - Enhance charge demand logging across modules
- **Controls Display** - Update controls display with improved UI feedback

### BUG FIXES

- **High-Frequency State Updates** - Fix [BUG] High-frequency state updates for eos_ac_charge_demand
  - Fixes [#217](https://github.com/ohAnd/EOS_connect/issues/217)
- **Data Error Handling** - Fix [LOAD-IF] DATA ERROR load smaller than car load with improved logging

## **Version 0.2.31** (2026-02-22)

### NEW FEATURES

- **Price Forecast Visualization** - Add price forecast visualization with metadata API
- **Smart Price Prediction** - Implement smart caching and throttling for energyforecast.de API calls to optimize usage and stay within rate limits
- **Smart Price Prediction with energyforecast.de integration** - Add Smart Price Prediction with energyforecast.de integration
- **Update Checker** - Implement Update Checker and Update Banner for EOS Connect
- **Toast Notifications** - Add toast notification styles for mobile and clean up grid power section rendering
- **Unrestricted Mode Overrides** - Unrestricted mode overrides with enhanced UI feedback
- **Forecast Display Adjustments** - Adjust forecast start index calculations for price and schedule displays based on current time frame

### BUG FIXES

- **Price & Update Endpoints Caching** - Fix cache issue preventing price and update endpoints via HA addon ingress
- **Fetch URL Paths** - Fix remove leading slash from fetch URLs in data and update banner managers
- **UI/UX Improvements** - Fix Correct version number in version.py and update z-index in UI styles; add responsive version comparison layout
- **Logging Messages** - Improve logging messages in PriceInterface for clarity and UI compatibility - touches [#192](https://github.com/ohAnd/EOS_connect/discussions/192)
- **Chart Styling** - Update chart segment styling logic to use current slot offset for price forecast data

### IMPROVEMENTS

- **Python 3.13 Upgrade** - Upgraded to Python 3.13 and NumPy 2.0+ for improved performance
- **Docker Base Image Update** - Updated to Python 3.13 Alpine 3.22 base images
- **Dependency Alignment** - Aligned NumPy requirements across Dockerfile and requirements.txt (>=2.0.0)
- **Import Correction** - Correct import statement for PortInterface in update_checker.py
- **Responsive UI** - Responsive version comparison layout with improved z-index handling

### NOTES

- Proxmox users should set VM CPU type to 'host' for optimal compatibility
- See [Override sollte unabhängig vom aktuellen Modus möglich sein](https://github.com/ohAnd/EOS_connect/discussions/206) for unrestricted mode overrides details
- Check [ENERGYFORECAST_TESTING.md](https://github.com/ohAnd/EOS_connect/blob/develop/ENERGYFORECAST_TESTING.md) for Smart Price Prediction testing

## **Version 0.2.30** (2026-02-07)

### IMPROVEMENTS

- **Python 3.13 Upgrade** - Upgraded to Python 3.13 and NumPy 2.0+ for improved performance
- **Docker Base Image Update** - Updated to Python 3.13 Alpine 3.22 base images
- **Dependency Alignment** - Aligned NumPy requirements across Dockerfile and requirements.txt (>=2.0.0)

### NOTES

- Proxmox users should set VM CPU type to 'host' for optimal compatibility with Python 3.13

---

## **Version 0.2.29** (2026-02-01)

### NEW FEATURES

- **Dynamic Battery Price Calculation** - System now calculates stored energy pricing using inventory valuation method for smarter optimization
- **Battery Dashboard Sections** - New Battery Overview & Battery Pricing displays showing real-time status, pricing modes, and energy attribution
- **Temperature-Aware Charging Curve** - Charging adapts to battery temperature to prevent thermal stress
- **Enhanced Dashboard** - Improved responsiveness across desktop and mobile devices
- **New full documentation** - reduced the detailing in readme and moved details to the new full doc at https://ohand.github.io/EOS_connect/

---

### OTHER IMPROVEMENTS

- **Chart Responsiveness Fix** - Enhanced dashboard layout for desktop/various screen sizes (#203)
- **AC Charge Demand Logging** - Now displays in Wh instead of kWh for clarity (#200)
- **Temperature Forecast for EOS** - Backend-specific handling with improved documentation (#199)
- **Battery Capacity Handling** - Fixed EVopt charging to respect max SOC limits (#194, #174)
- **Battery Sensor Auto-Detection** - Improved grid polarity attribution (#195)
- **Battery Overview & Pricing Sections** - Mobile-responsive status and pricing information
- **Request Timeout Config** - Configurable Home Assistant/OpenHAB API timeout (#193)
- **Documentation Enhancements** - Version badges, mobile nav, back-to-top button
- **SOC Auto-Detection** - Fixed decimal format handling (0.0-1.0 vs 0-100%) (#187)
- **Temperature Protection in Charging Curve** - Enhanced dynamic max charge power
- **MQTT Integration Clarity** - Improved documentation for MQTT control handling
- **Improved Documentation** - README and user guide clarity updates

### BUGFIXES

- Fixed EVopt charging too slowly - Charge rate limiting for AC/DC (#167, #171)
- Fixed battery 100% charging despite max SOC limit (#194, #174)
- Fixed battery overview incorrectly attributing grid to PV (#195)
- Fixed AC override charge not working (#173)
- Fixed double inverter control triggers - State change event handling
- Fixed AC charge power during override calculation (#173)
- Fixed dynamic charge power not transferred to controls
- Fixed copy-to-clipboard on iOS compatibility (#180)
- Fixed load profile sanity checks for implausible values
- Fixed EVCC error handling with safe defaults
- Fixed temperature forecast retrieval with better defaults
- Improved error handling in optimization scheduler and PV interface
- Fixed discharge state handling with effective discharge logic (#175)
- Enhanced SOC failure handling and recovery
- Ruamel.yaml version pinning for Docker build compatibility

### TECHNICAL

- Enhanced logging memory capacity for EOS/EVopt backends
- Improved datetime patching for accurate AC demand testing
- Better error handling across all interfaces

## **Version 0.2.28** (2025-11-22)

Highlights
- Added support for 15-minute optimization intervals (`time_frame: 900`) with EVopt backend only.
- Fixed Solcast integration issues: corrected yield forecasts and API rate limits.
- Improved EVCC temperature forecasts and EOS API compatibility.
- Enhanced reliability with better PV forecast retries and error handling.
- Updated web interface with backend indicators and granularity display.
- Added unit tests for Fronius inverter and EOS backend.

### Features
- Optimization & scheduling
  - Support for 15-minute time frames in addition to hourly intervals.
  - Automatic data transformation between 15-min and hourly modes.
  - Web UI shows active backend and time granularity.

**Configuration:**
```yaml
optimization:
  backend: evopt
  time_frame: 900  # 15 minutes (or 3600 for hourly)
```

### Bug Fixes
- **Solcast**: Corrected kW to Wh conversion for yield forecasts; added automatic rate limit adjustment.
- **EVCC**: Fixed temperature forecast errors; added fallback to default values.
- **EOS**: Resolved "422 Unprocessable Entity" errors; support for EOS version 0.2.0+dev.
- **Load Profile**: Fixed stuck profiles at 50% with missing data; better handling of incomplete data.
- **Data Accuracy**: Fixed AC charge calculations for 15-minute slots; improved discharge control and battery price calculations.

### Improvements
- Reliability: Enhanced PV forecast request retries, EVopt response processing, and server timestamp consistency.
- Configuration: Port defaults to 8081 in Home Assistant mode; better validation and error messages.
- Web Interface: Backend indicator (EOS/EVopt) in menu; granularity display (hourly/15min); improved monitoring.
- Testing: Added unit tests for Fronius inverter monitoring and EOS backend; enhanced test coverage.

## Migration Notes
- For 15-minute optimization: Switch to EVopt backend and set `time_frame: 900`.
- Solcast users: Forecasts now accurate automatically; rate limiting handled.
- EVCC users: PV forecast integration more reliable; temperature errors resolved.

## Known Limitations
- 15-minute intervals require EVopt backend (EOS support coming soon).
- Solcast free tier: 10 API calls/day (auto-managed).
- Dynamic max charge power via EVCC external battery control not yet supported.

---
---

## **Version 0.2.27** (2025-11-01)

Highlights
- Added new optimization backend `evopt` for flexible control and broader optimization tasks.
- Strømligning.dk price provider added for Denmark, including support for supplier/product/customer group tokens. ( thanks to @LordMike )
- UI now displays correct currency symbols for all price providers (Tibber, SmartEnergy AT, Strømligning.dk, etc.). ( thanks to @LordMike )
- Refactored interfaces for battery, load, price, PV, and optimization to improve modularity and future integration.
- Updated Web UI for better usability, clearer system status, and improved statistics visualization.
- Enhanced support for multiple EVCCs, including override handling for reliable operation in multi-controller setups.
- Expanded and refined test coverage for interfaces and optimization logic to increase reliability.
- Improved robustness in reading and processing configuration and test data to reduce errors and edge-case failures.

### Features
- Optimization & backend selection
  - New standalone optimizer `evopt` available; select between EOS optimizer and `evopt` in your config for more flexibility.
  - Easily switch optimization engines by changing the `source` value in the `eos` section of `config.yaml`.
- Price handling
  - Added Strømligning.dk price provider for Denmark, supporting supplier/product/customer group tokens.
  - UI now shows correct currency symbol for selected price provider.
- Interfaces
  - Refactored battery, load, price, PV, and optimization interfaces for easier integration and future-proofing.
- Web UI
  - HTML, CSS, and JS updates for more intuitive controls and better visualization.
- Multi-EVCC support
  - Improved logic for handling multiple EV charge controllers and user overrides.
- Testing
  - Expanded tests for interfaces and optimization logic.

### Configuration Updates
- Backend selection
  - In the `eos` section of `config.yaml`, set `source` to either `eos_server` (original optimizer) or `evopt` (standalone optimizer).
  - Example:
    ```yaml
    eos:
      source: evopt  # EOS server source - eos_server, evopt - default: eos_server
      server: <your_ip>
      port: 7050
      timeout: 30
    ```
  - For `evopt`, default port is `7050`. For `eos_server`, default port is `8503`.
- Price provider
  - In the `price` section, you can now set `source: stromligning` and provide the required token:
    ```yaml
    price:
      source: stromligning
      token: "<supplier_id>:<product_id>:<customer_group_id>"
    ```
  - UI will show the correct currency symbol for Tibber, SmartEnergy AT, Strømligning.dk, etc.
- New JSON formats
  - Optimization request and response formats have changed for `evopt`. See `src/json/optimize_request_evopt.json` and `src/json/optimize_response_evopt.json` for examples.
- Documentation
  - Comments in `config.yaml` updated to guide you through available options and usage.

### Notes
- Set the optimizer backend in the `eos` section (`source: evopt` or `source: eos_server`).
- Update the `server` and `port` fields as needed for your optimizer.
- Review and update integrations to use the new JSON formats if you switch to `evopt`.
- For price provider, select the appropriate source and provide tokens as needed; UI will display the correct currency.
- Check documentation and comments in `config.yaml` for details on new features and setup steps.

---
---

## **Version 0.2.24** (2025-10-18)

Highlights
- Improved scheduling and optimization with 15‑minute interval support and better quarter-hour alignment.
- Solcast integration for higher-precision solar forecasts and improved PV/temperature forecast handling.
- UI: full-screen override menu, improved override controls, and a searchable web log viewer.
- Reliability: fixes for battery SOC handling, EVCC scaling, price/forecast retries, and logging.

### Features
- Optimization & scheduling
  - Better scheduler/state management with 15‑minute interval support and timed executions.
  - Aggregation of 15‑min PV forecasts to hourly Wh for improved accuracy.

- PV & forecasts
  - Solcast integration and improved timezone-aware PV/temperature forecast handling.
  - Replaced pvlib with in-repo solar calculations.

- Price handling
  - Background price update service.
  - Configurable fixed price adder and relative price multiplier.

- Controls & UI
  - Full-screen override controls, improved override UI, and a web system log view with filters and clickable links.
  - In-memory logging API for retrieving/managing logs.

### Bug fixes
- Battery & SOC
  - Fixed SOC source selection and capacity calculation; added SOC failure/reset handling.

- Forecasts & price
  - Fixed PV/forecast timezone and retrieval issues; added retry logic for price retrieval.
  - Increased precision for hourly price calculations to avoid rounding issues.

- UI & logging
  - Fixed schedule display, mobile font/overlay issues, and web logger API paths (Home Assistant addon compatibility).
  - Improved logging messages and timestamp handling.

### Notes
- If you use external price adjustments, review new price adder/multiplier settings.
- Solcast requires a Solcast API key to enable that provider.
- pvlib was removed; typical user configs should continue to work, but custom setups depending on pvlib internals may need review.

---
---

## **Version 0.1.23** (2025-09-22)
- **Features:**
  - Add new Fronius GEN24 V2 interface with enhanced authentication support for improved inverter compatibility - [#86](https://github.com/ohAnd/EOS_connect/issues/86)
  - Implement timezone handling for schedule display and update time labels to reflect server time for better user experience
  - Add PortInterface for managing port availability and conflicts in EOS Connect web server - [#83](https://github.com/ohAnd/EOS_connect/issues/83)
  - Add EVCC support for PV forecasts and improve configuration documentation - [#89](https://github.com/ohAnd/EOS_connect/issues/89)
  - Add safety check to prevent AC charging when battery SoC exceeds maximum limit (EOS bug workaround)
  - Add test endpoints for optimization request and response JSON files for debugging
  - Update chart and battery data handling to use server timestamp for accurate hour labels
  - **Web Interface Enhancements:**
    - Implement timezone handling strategy: server time for data processing, local time for user display
    - Add timezone indicator to schedule header showing "Local Time" for better user orientation
    - Improve chart time labels to display hours in user's local timezone with consistent :00 format
    - Enhanced grid/AC charge data validation with intelligent redistribution logic for invalid EOS values
    - Add visual test mode indicator (green background) for debugging purposes
    - Improved error handling and logging for negative grid calculations with fallback to actual consumption data
- **Fixes:**
  - Enhance SOC value handling in BatteryInterface for improved format detection - [#87](https://github.com/ohAnd/EOS_connect/issues/87)
  - Enhance MQTT connection handling with failure tracking and improved logging - [#91](https://github.com/ohAnd/EOS_connect/issues/91)
  - Disable test mode by setting TEST_MODE to false for production use
  - Correct comment for battery price unit in configuration for clarity
  - Adapt displaying of grid/AC charge data for wrong given EOS values
  - Enforce Python version requirement to 3.11 or higher for compatibility
  - Refactor timezone handling in load_interface for improved accuracy
- **Configuration Updates:**
  - Add EOS configuration requirements section with prediction settings and troubleshooting guidance - [#93](https://github.com/ohAnd/EOS_connect/issues/93)
  - Enhance PV forecast documentation with azimuth conventions and examples - [#94](https://github.com/ohAnd/EOS_connect/issues/94)
  - Update Fronius GEN24 interfaces for enhanced authentication and backward compatibility
- **Documentation:**
  - Enhanced firmware detection and authentication handling documentation for Fronius GEN24 V2 interface
  - Updated README and CONFIG_README to reflect new inverter type support
  - Improved configuration documentation for EVCC PV forecasts

## **Version 0.1.22** (2025-08-03)
- **Features:**
  - Add new `charging_curve_enabled` configuration option to dynamically adjust battery charging power based on the state of charge (SOC), optimizing battery health and efficiency
  - Update EVCC interface to handle both old and new API versions with automatic version detection and logging [evcc-io/evcc#22299](evcc-io/evcc#22299)
  - Add default detail data for EVCC when server is unreachable, providing fallback values for continued operation
- **Fixes:**
  - Enhance error handling in EVCC update loop to ensure system continues using last known values when EVCC server is unreachable
  - Refactor BatteryInterface initialization to use single configuration object instead of multiple parameters, reducing code redundancy
- **Configuration Updates:**
  - Clarify configuration options for load sensors, electricity prices, and battery settings
  - Ensure consistent tax/fee bases for price values and improve descriptions for better user understanding
  - Update default configuration generation to reflect new `charging_curve_enabled` option and improve formatting
- **Documentation:**
  - Update README to better explain the dynamic charging curve and load sensor requirements
  - Align documentation with new features and configurations for improved clarity

## **Version 0.1.21-fix1** 2025-07-04
- fix:
    - change max configurable value in HA addon for inverter max_grid_charge_rate and max_pv_charge_rate - [#74](https://github.com/ohAnd/EOS_connect/issues/74)
- org:
    - add building of armhf/ armv7 / i386 - until finally deprecated - https://www.home-assistant.io/blog/2025/06/11/release-20256/#deprecating-installation-methods-and-32-bit-architectures

## **Version 0.1.21** published on 2025-06-28
- Features
    - enhance error logging for OPTIMIZE requests by including payload and response details
    - add the payload too to the error, so a user could replay the request
    - add the text content of a failed response to the output
- Fixes
    - refactor: - adjust initialization wait time for interfaces based on pv_forecast entries - fix: shift in akkudoktor forecast by 1 hour over the day - fix: extend data for openmeteo lib for the whole current day - fix: extend error recognition for openmeteo lib integration fix #68 OpenMeteo forecast failing with many forecast entries
- Other Changes
    - fixes screenshot filename for readme
    - Update README.md with enhanced features and quick start guide; add flow diagram and updated screenshot

## **Version 0.1.20-fix1** published on 2025-06-26
- Fixes
    - fix: wrong naming of image for release version

## **Version 0.1.20** published on 2025-06-25
- Features
    - feat: update Python version in Pylint workflow to 3.11
    - feat: add open-meteo-solar-forecast dependency to requirements
    - feat: enhance PV forecast options and configuration, adding Open-Meteo sources and timezone support - fix #63 Akkudoktor forecast Server not available, got error 422
    - feat: add OpenMeteo Lib forecast integration and refactor forecast retrieval logic for second openmeteo option 'openmeteo'=lib and 'openmeteo_local' with local model calculation
    - feat: enhance PV interface to support multiple forecast sources and improve error handling - step 1 for 'Akkudoktor forecast Server not available, got error 422' #63
    - feat: add default PV and temperature forecast to use at request errors and improve error handling in price interface - small workaorund for akkudoktor api outage
    - feat: enhance EVCC interface and web display for multiple vehicle support - fix  #57 second load point from evcc
- Fixes
    - fix: correct 'horizont' to 'horizon' in configuration and update related logging
    - fix: correct 'horizont' to 'horizon' in configuration (breakabale change!) and updated config description for new solar forecast sources
    - fix: remove unnecessary punctuation in CONFIG_README for clarity - fix #60 CONFIG_README.md: Note and/or corrections
- Other Changes
    - docs: update configuration hints for load parameters to clarify optional settings - fix  #60 CONFIG_README.md: Note and/or corrections
    - docs: add hints for access token usage in load and battery configurations - closes #61 - Request failed while fetching battery SOC: 403 Client Error: Forbidden for url: and others
    - org: refactoring of pv interface - prep for additional sources of solar forecast

**Version 0.1.19** published on 2025-06-09
- Features
    - no specific
- Fixes
    - fix: update CONFIG_README with enhanced configuration sections and clearer usage hints
    - fix: enhance EVCC configuration handling with improved URL validation and logging
    - fix: update CONFIG_README with hint on configuration errors and comment out debug logs in PriceInterface - fix Allow in the parsing of the yaml that optional properties can left empty or not mentioned #52
    - fix: enhance MQTT connection handling with error logging and status updates - reference Allow in the parsing of the yaml that optional properties can left empty or not mentioned #52
    - fix: add configuration validation in EvccInterface class to ensure valid URL and server reachability
    - fix: improve code readability and add configuration validation in PriceInterface class - references Allow in the parsing of the yaml that optional properties can left empty or not mentioned #52
    - fix: enhance configuration validation in LoadInterface class - reference Allow in the parsing of the yaml that optional properties can left empty or not mentioned #52
- Other Changes

**Version 0.1.18-fix1** published on 2025-06-07
- Fixes: workwround for HA addon config bug for optional parameters - default is now set to "" (empty string) to avoid to fill up with 'null'

**Version 0.1.18** published on 2025-06-06
- Features
    - feat: enhance PriceInterface to support string input for fixed 24-hour price array and extend default prices to 48 hours - needed for HA addon config
    - feat: add fixed 24-hour price configuration and update price interface handling - step 1 of #51 Modul 3 Prices - TOU - static/ dynamic prices - grid fees
    - feat: enhance load management with additional load configurations and UI updates - touches #34 (Add other Loads (Heat pumps, Dishwasher, Washing machine)) - and also small points approaching #52 (regarding Allow in the parsing of the yaml that optional properties can left empty or not mentioned)
- Fixes
    - fix: use get method for additional load configuration to provide default values - part of #52
    - fix: update configuration key for feed-in tariff price to improve clarity - fix #53
    - fix: update fixed_24h_array format in configuration to remove brackets and improve clarity
    - fix: round temperature values in inverter data
- Other Changes
    - docs: update README to enhance clarity and detail on EOS Connect features and functionality

**Version 0.1.17** published on 2025-05-22
- Features
    - feature: add support for smartenergy.at as a price source and implement price retrieval logic - closes [#47](https://github.com/ohAnd/EOS_connect/issues/47)
    - feature: implements the evcc external battery control to integrate the control of all evcc known inverter/ battery systems ([Support newly developed evcc battery API #12](https://github.com/ohAnd/EOS_connect/issues/12))
- Fixes
    - no specific
- Other Changes
    - refactor: update callback assignments for interfaces to improve clarity and avoid concurrent calls at startup
    - doc cleanup to close #12 Support newly developed evcc battery API

**Version 0.1.16** published on 2025-05-17
- Features
    - feature: - closes [#38 openHAB: Extension of the load data range to a configurable value between 2 days and 2 weeks](https://github.com/ohAnd/EOS_connect/issues/38) - refactoring of load interface to have same result for openhab and homeassistant source
    - feat: add price configuration for battery in €/Wh and update related logic
    - Enhance Fronius Inverter Interface and MQTT Integration
      - new method to retrieve real-time inverter data, including various temperature readings and fan control percentages.
      - Updated the MQTT interface to include new sensors for inverter temperature, AC module temperature, DC module temperature, battery module temperature, and fan control metrics.
- Fixes
    - fix: adjust energy comparison logic to allow equal values for car and load energy - fixes [#39 Error Load smaller then car load, if both values are 0.0 Wh](https://github.com/ohAnd/EOS_connect/issues/39)
- Other Changes
    - Refactor change_control_state function and remove commented-out code in EosInterface
    - Enhance logging for zero energy readings in LoadInterface
    - Remove commented-out logic for skipping zero energy readings in LoadInterface - homeassistant
    - Improved logging messages for better debugging and tracking of inverter operations

**Version 0.1.14** published on 2025-05-09
- Features
  - feat: update max charge power handling to event based by soc changes
  - feat: implement MQTT control command handling and update base control modes
  - feat: refine C-rate calculation for dynamic maximum charge power with improved thresholds and rounding
  - feat: add dynamic maximum charge power to MQTT integration and reduce dyn max charge to 10 watts steps
  - feat: enhance dynamic charge power calculation with minimum threshold and decay function incl. c-rate
  - feat: dyn max charge popwer also for DC; enhance BaseControl for DC charge demand tracking; modify UI label for charge power
- Fixes
  - fix: removed max car load detection - car load has to be in watts
  - fix: update fetch URL for mode override control to use relative path - fixes HA ingress integration
  - fix: update dynamic maximum charge power display to show two decimal places
- Other Changes
  - docs: Update README and CONFIG_README for clarity and feature enhancements

**Version 0.1.12** published on 2025-04-27
- Features
    - feature: Enhance EVCC charging mode handling and update UI for smart cost scenarios
- Fixes
    - fix: Update version prefix in docker_develop.yml to include minor version
    - fix: Update max charge power display from watts to kilowatts in index.html
    - fix: Correct calculation of remaining charging duration in index.html
- Other Changes
  - no specific

**Version 0.1.11-fix6** published on 2025-04-25
- adding builds for armhf / armv7 - after verifiying run for aarch64

**Version 0.1.11-fix5** published on 2025-04-25
- fixing image build - submodule fetching

**Version 0.1.11-fix4** published on 2025-04-25
- Other Changes
    -  HA addon: pre build images - fixing copy path/ submodule

**Version 0.1.11-fix2** published on 2025-04-25
- Other Changes
    -  HA addon: pre build images - fixing executable path
  
**Version 0.1.11-fix1** published on 2025-04-25
- Other Changes
    -  HA addon: switching to pre build images

**Version 0.1.11** published on 2025-04-25
- Features
    - no specific
- Fixes
    - fix: Add paho-mqtt dependency to requirements
- Other Changes
    - no specific

**Version 0.1.10** published on 2025-04-25
- Features
    - feature: Add MQTT configuration support and interface for Home Assistant integration - close #11 Extract Current Controls values to Homeassistant entities
    - feat: (inverter) refactor version handling and add Docker workflow for image build and push
    - feature: Enhance EVCC interface and UI: - Added detailed vehicle data fetching to the EVCC interface. - Updated HTML to display vehicle charging details and status. - Improved CSS for smoother transitions on value changes.
- Fixes
    - fix: (inverter) update API path handling in login and logout methods
    - fix: (inverter) add version handling for Fronius GEN24 API endpoints
- Other Changes
    - nothing ;-)

**Version 0.1.9** published on 2025-04-22
- Features
    - feature: add several detail data for direct visibility + update layout and font sizes for better readability in dashbaord
- Fixes
    - feature: refactor battery interface initialization and add calculating of remaining usable energy
- Other Changes
  - org: update versioning scheme in workflows and version.py for consistency


**Version 0.1.8** published on 2025-04-21
 - Features
     - feat: Update chart data to include income fixes #15 Showing revenue on generated website  and change label for expenses
 - Fixes
     - fix: refine overlay menu styles + incl. links to repo, changelog, issues and improve mobile responsiveness
     - fix: update terminology and color coding for charge modes in index.html
     - fix: enhance error handling in EOS Connect interface - fixes startup behavior with default config
 - Other Changes
     - docs: Update README and CONFIG_README for clarity and configuration details - fix #20

**Version 0.1.6** published on 2025-04-20
- Features
  - Add new mode for discharge allowed during e-car charging in min+pv mode and enhance battery charging data display
- Fixes
  - initialization / startup phase to avoid inverter changes at restart
  - Comment out inverter_mode_num assignment for testing purposes
  - state messages in log and clearer error messages
- Other Changes
  - refactor: Simplify overall state checks and enhance EVCC state handling if charging in PV mode

**Version 0.1.4** published on 2025-04-18
- Features
  - Add versioning to Docker workflows and implement cleanup for old develop versions
  - Add step to pull latest changes before setting version string in Docker workflow
  - Update cleanup process for old Docker images using GitHub CLI
  - Enhance Docker workflows and add version display in web interface
- Fixes
  - Update commit message format for version file changes in Docker workflow
  - Force push changes to version file during Docker image build
  - Enhance cleanup process for old Docker versions by adding VERSION_PREFIX environment variable
  - Update upload artifact action to v4 and rename artifact for clarity

- Other Changes
  - Consolidate Docker workflows by removing nightly and snapshot workflows, and enhancing the main workflow for versioning and cleanup

**Version 0.0.26** published on 17.04.2025
- Fixes:
    - [Resolved inconsistencies between request and response states on the dashboard.](https://github.com/ohAnd/EOS_connect/issues/14)
- Features:
    - improving dashbaord especially for mobile view and usual screen sizes
    - Enhance EVCC integration by adding charging mode handling and updating UI to reflect current charging state and mode
- Documentation:
    - ...

**Version 0.0.24** published on 15.04.2025
- Fixes:
    - Resolved inconsistencies between request and response states on the dashboard.
    - Fixed a bug where the EVCC state change did not revert to the former EOS target state correctly.
- Features:
    - Improved the response messages for the optimization scheduler and added timing details for the current and next run.
    - Enhanced the optimization scheduler's state management for better functionality.
- Documentation:
    - Updated the README to include additional details about configuring the feed-in price.

**Version 0.0.22-fix1** published on 13.04.2025
- fixing ha addon config for new entries
  
**Version 0.0.22** published on 13.04.2025
- feat: Add support for Tibber price integration
- fix: Resolve issue with incorrect PV forecast data parsing
- feat: Add health check endpoint for monitoring
- refactor: Simplify configuration schema validation logic
- fix: Address issue with EVCC integration causing unnecessary API calls
- chore: Update dependencies to latest versions
- feat: Enhance web interface with additional diagnostic information
- fix: Correct handling of time zones in load interface
- refactor: Optimize logging for better debugging and performance
- feat: Add support for multiple PV forecast sources in configuration

**Version 0.0.19** published on 11.04.2025
- fixes retrieving historical data if day not fully provided in data

**Version 0.0.18** published on 10.04.2025
- new EOS version released - adapting EOS connect to run with both
- see https://github.com/ohAnd/EOS_connect?tab=readme-ov-file#current-status

**Version 0.0.15** published on 07.04.2025
- feat: Enhance README with detailed functionality and usage instructions
- requesting with last startup_solution
- update logging messages in LoadInterface for clarity

**Version 0.0.14** published on 07.04.2025
- changing versioning of HA addon accprding to snapshot release
- feat: changing HA load interface to use data according to the current workday instead of last 2 days - closes [#4 Unterscheidung Arbeits- / Wochentage beim Erstellen des Lastprofils](https://github.com/ohAnd/EOS_connect/issues/4)
- adapting error feedback on webpage
- enhancing readme regarding historic data

**Version 0.0.7** published on 07.04.2025
- feat: Update control state logging and enhance data structure for current demands + extend webview

**Version 0.0.6** published on 07.04.2025
- fixing wrongly shifted load request and refactoring

**Version 0.0.5** published on 06.04.2025
- extend with EVCC connection to avoid discharge when car is charging

**Version 0.0.4-fix5** published on 06.04.2025
- change icon

**Version 0.0.4-fix4** published on 06.04.2025
- minor change regarding HA addon config

**Version 0.0.4-fix2** published on 06.04.2025
- fixes unnecessary logins and writing of battery settings to fronius inverter

**Version 0.0.4** published on 06.04.2025
- extend config and feature to control fronius inverter

**Version 0.0.3** published on 05.04.2025
- cleanup config and translations

**Version 0.0.2-fix2** published on 05.04.2025
- fixes default config

**Version 0.0.2** published on 04.04.2025
- bump to latest eos_connect
- breakable change in config - see pv_forecast

**Version 0.0.1-fix1** published on 04.04.2025
- adapt config.yaml for unneeded entry

**Version 0.0.1** published on 30.03.2025
- inital start
