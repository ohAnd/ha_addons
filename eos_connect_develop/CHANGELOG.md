**Version 0.3.44.444** published on 2026-12-13

- **FIX: Battery overview no longer stays empty after a wrong sensor direction**
  The direction of the battery and grid sensors (what counts as charging) was
  determined once from the available history and then kept. If that first look
  covered too little time — for example right after a Home Assistant restart — a
  one-way battery sensor could be read with the wrong sign, and the battery
  overview stayed empty until EOS Connect was restarted. The direction is now
  re-checked on every analysis and only from periods all sensors cover, so it
  corrects itself without a restart.
  - See [PR #434](https://github.com/ohAnd/EOS_connect/pull/434)

- **FIX: Alerts overlay stays usable on a phone**
  A long unbroken word in an alert message (a sensor name, a URL) pushed the
  overlay's columns past the edge of a phone screen. Messages are now broken
  cleanly, and the alert tags no longer show as [Unknown].
  - See [PR #435](https://github.com/ohAnd/EOS_connect/pull/435)

**Version 0.3.44.442** published on 2026-12-13

- **FIX: PV forecast via EVCC stays compatible with the next EVCC release**
  An upcoming EVCC version reorganises how the solar forecast is published — the
  series moves to a new place and the scale factor along with it. EOS Connect read
  only the current layout, so after such an EVCC update the forecast would have
  failed silently and been quietly replaced by cached data and finally the default
  PV curve. Both layouts are now read, whichever EVCC version answers.
  - See [PR #433](https://github.com/ohAnd/EOS_connect/pull/433)

**Version 0.3.44.441** published on 2026-12-12

- **FIX: Victron: a failed BatteryLife restore no longer stops battery control**
  The GX device's BatteryLife state can move within its group on its own, so a state
  saved before a force charge could read back as a different one afterwards. The
  verified restore then raised an unexpected error and the control loop — the only
  thread that commands the inverter — ended for good, while the optimizer kept
  planning grid charges that nothing applied. The restore now accepts any state of
  the group, and the control loop survives any error and keeps running.
  - A lasting error (for example the GX being offline) is logged once with a reminder
    every ten minutes, instead of a full traceback every second
  - BatteryLife state 0 is now treated as disabled, as the register defines it
  - Thanks for the contribution to @TheNavy - see
    [PR #428](https://github.com/ohAnd/EOS_connect/pull/428)

- **FIX: Optimization and data loops survive errors; EOS 0.4 plans work again**
  EOS 0.4 answers a valid plan with an empty start solution, which EOS Connect read as
  a crash — the optimization thread ended for good and nothing was planned until a
  restart. The optimization and data loops now survive any error, like the control
  loop already does, and a run counts as a plan when its control arrays are present.
  - Fixes [#430](https://github.com/ohAnd/EOS_connect/issues/430)

**Version 0.3.44.439** published on 2026-12-12

- **NEW FEATURE: Named load profiles for extra household demand**
  Until now there was no way to tell the optimizer about a busier day — the load
  forecast was the flat measured history, so extra demand from a home-office day or
  guests went unplanned. Load profiles now carry that extra demand in two-hour blocks,
  so the optimizer includes it and plans charging around exactly those hours.
  - Up to 8 named profiles, each twelve 2-hour blocks with an extra average power of up
    to 10,000 W per block; "Home office", "Guests evening" and "Visitors all day" are
    preconfigured, and profiles are edited in the dashboard's Load Profile overlay
  - Switch a profile on in the Current Controls menu, a Home Assistant select or over
    MQTT — starting today or tomorrow, for 1 to 7 days; one profile per day, an
    activation survives a restart and lapses on its own once the day is over
  - The extra load is added to the household forecast only: managed loads are never
    raised, and the chart shows the added energy in its own band
  - Thanks for the contribution to @TheNavy - see
    [PR #425](https://github.com/ohAnd/EOS_connect/pull/425)

- **FIX: Aligned optimization run finishes before the slot boundary**
  The quarter-aligned run was timed to finish exactly on the boundary, but varying
  runtimes made it finish late — the previous plan's entry then applied and the
  inverter was written twice on every boundary. Runs now finish 20 seconds early, so
  the new plan is ready on the boundary.
  - Fixes [#411](https://github.com/ohAnd/EOS_connect/issues/411) - thanks
    @fstumpf, see [PR #426](https://github.com/ohAnd/EOS_connect/pull/426)

- **FIX: PV>Load override counts managed loads**
  The dynamic PV override compared PV against the household base load only, ignoring
  the demand already scheduled for managed loads. The comparison now includes them,
  and the log line shows the managed share.
  - Thanks for the contribution to @paulelsner - see
    [PR #424](https://github.com/ohAnd/EOS_connect/pull/424)

**Version 0.3.44.436** published on 2026-12-06

- **NEW FEATURE: Discharge the battery into the grid**
  Until now the battery could only be charged from the grid or discharge to cover the
  house. A new override mode asks the inverter to discharge at the planned power, so the
  battery can feed the grid — for direct marketing or with a dynamic feed-in tariff.
  - Supported out of the box: Fronius (minimum-discharge rule), Victron (negative AC
    setpoint) and Home Assistant entities via a `discharge_to_grid` sequence; other
    inverters simply allow normal discharge instead of a forced one
  - Feed-in is only planned where the inverter can actually force it. Control it with
    the new switches `eos.battery_discharge_to_grid` (default OFF) and
    `eos.battery_charge_from_grid` (grid charging can be turned off, e.g. for the EEG
    option); with the Akkudoktor EOS server the direct-marketing flag follows this
    switch, so the EOS plan and the inverter agree
  - Manual overrides are now validated properly — invalid modes were previously
    accepted and applied
  - Fixes [#249](https://github.com/ohAnd/EOS_connect/issues/249), see
    [PR #422](https://github.com/ohAnd/EOS_connect/pull/422)

- **NEW FEATURE: Time-variable grid fees (Section 14a EnWG, Module 3)**
  Final-tariff price sources already contain the standard grid fee. Module 3 now swaps
  that fee for a high- or low-tariff fee depending on the time window, applied per slot
  on any price source.
  - Enable `price.grid_fee_schedule_enabled`, then set the fees in ct
    (`price.grid_fee_standard_ct`, `price.grid_fee_high_ct`, `price.grid_fee_low_ct`),
    the VAT percentage and the four quarterly windows — changes apply without a restart
  - A malformed window is refused with the problem described in words, not a regex
  - Fixes [#51](https://github.com/ohAnd/EOS_connect/issues/51), see
    [PR #423](https://github.com/ohAnd/EOS_connect/pull/423)

**Version 0.3.44.434** published on 2026-12-01

- **FIX: First optimization after a start no longer runs on empty data**
  The first run could start before the PV forecast or prices had arrived and was sent with
  empty series — the optimizer rejected the run or planned a day without sun. Runs now wait
  for the input data and retry every 15 seconds.
  - The waiting is shown in the web UI like the startup panel: which inputs have arrived,
    a countdown to the next check, then the first plan being calculated
  - A failed optimization run no longer reaches the inverter; it keeps its previous mode
  - Battery-only setups without a PV installation now plan with zero PV instead of failing
  - The startup overlay shows the real version from the start
  - Fixes [#412](https://github.com/ohAnd/EOS_connect/issues/412), see
    [PR #421](https://github.com/ohAnd/EOS_connect/pull/421)

- **NEW FEATURE: Victron: avoid discharge via ESS minimum SoC (EXPERIMENTAL)**
  The previous hold method wrote a 0 W setpoint, which stops the MultiPlus inverting —
  DC-coupled PV could then only charge the battery, never feed the house. A new opt-in
  method keeps ESS running and holds the battery by raising its minimum SoC instead.
  - Set `inverter.victron_avoid_discharge_method` to `min_soc` to use it (default
    `external_control` keeps today's behaviour; restart required; Victron only)
  - While a hold is active, the minimum SoC now follows a battery that is charging from
    PV, so the hold no longer ends on its own
  - Fixes [#344](https://github.com/ohAnd/EOS_connect/issues/344), see
    [PR #378](https://github.com/ohAnd/EOS_connect/pull/378)

**Version 0.3.43.430** published on 2026-12-01

- **FIX: Add-on no longer crashes on startup**
  A recent change broke the container startup with an import error. The add-on now starts
  reliably again.

**Version 0.3.43.429** published on 2026-12-01

- **FIX: Configuration store closed safely under its lock**
  The web server handles requests on separate threads and does not wait for running
  requests when stopping. The config store close() now takes the lock that queries hold,
  preventing segmentation faults when SQLite reads data while the store is being closed.
  - Fixes [#418](https://github.com/ohAnd/EOS_connect/issues/418)

- **FIX: One consistent time grid per optimization run**
  Request and answer for an optimization run now share the same time grid. Previously,
  when a run finished on a slot boundary, the request and answer could fall in different
  slots (even different days), causing arrays to shift one slot late and using yesterday's
  data for today's planning.
  - Fixes [#417](https://github.com/ohAnd/EOS_connect/issues/417)

- **FIX: Run ending on full hour planned from that hour**
  A quarter-aligned run ending on a full hour was previously requested with the hour
  it started in, causing EOS to book remaining charge into the ending hour and plan
  nothing for the new one. Grid charging would stop on the boundary until the next run.
  - Fixes [#413](https://github.com/ohAnd/EOS_connect/issues/413)

- **FIX: PV autoscaler keeps whole days in history**
  PV autoscaler history now preserves complete days, preventing data loss at day
  boundaries.
  - Fixes [#415](https://github.com/ohAnd/EOS_connect/issues/415)

- **NEW FEATURE: Dialog layer for short questions in web UI**
  Restart confirmation and other short questions now appear as centered dialog cards
  (bottom sheets on mobile) instead of full-screen overlays or native browser dialogs.
  - Fixes [#416](https://github.com/ohAnd/EOS_connect/issues/416)

**Version 0.3.43.424** published on 2026-11-29

- **NEW FEATURE: MQTT publishes the optimization plan as time series**
  The optimization plan is now published via MQTT as sensors with the whole series as an
  attribute, enabling you to create charts in Home Assistant. Each series goes out as one
  retained message in EVCC's MQTT forecast shape, only when a new plan arrives, and only
  with the new opt-in flag enabled. - Fixes [#106](https://github.com/ohAnd/EOS_connect/issues/106)

**Version 0.3.43.423** published on 2026-11-29

- **NEW FEATURE: Helios Forecast can be read without a template**
  Helios publishes its curve as datetime/watts, so you no longer need to rename fields
  in a template sensor first. The timeseries source can read the entity directly.
  - Note: turn PV auto-scaling off since Helios learns too
  - Fixes [#377](https://github.com/ohAnd/EOS_connect/issues/377)

- **FIX: PV charging only blocked where PV exports**
  With PV charge control enabled, the system now only blocks PV charging where the plan
  would export PV to the grid. Previously, it blocked charging wherever the plan did not
  charge, which could send surplus PV to the grid instead of the battery.
  - Fixes [#236](https://github.com/ohAnd/EOS_connect/issues/236)

**Version 0.3.43.421** published on 2026-11-29

- **NEW FEATURE: MQTT publishes stored energy price and PV share**
  The battery overview shows both values, and they are now also published via MQTT so you can
  use them in template sensors to calculate battery savings. - Fixes [#246](https://github.com/ohAnd/EOS_connect/issues/246)

- **FIX: EVCC battery hold mode works with EVCC 0.320+**
  EVCC 0.320.0 renamed the battery mode "hold" to "holddischarge" without backward
  compatibility. EOS Connect now picks the correct name based on the EVCC version.
  - Fixes [#405](https://github.com/ohAnd/EOS_connect/issues/405)

- **NEW FEATURE: 15-minute and 1-hour view for chart and schedule**
  At 15-minute slots the chart shows kWh per quarter-hour. You can now toggle between
  15-minute and 1-hour views for both chart and schedule, with the preference remembered
  in your browser. - Fixes [#374](https://github.com/ohAnd/EOS_connect/issues/374)

- **FIX: Dashboard layout fits and lines up correctly**
  The chart box now properly respects the window height, and the bottom row aligns with
  the tile row columns. On mobile, the chart has its own height setting.

- **FIX: Schedule now treats local_evopt like evopt**
  Both EVopt solvers start their horizon at the time of the run. The schedule now labels
  the first slot consistently for both local and remote EVopt.

- **FIX: Strømligning forecast hours marked in grid prices**
  Grid price data from Strømligning now correctly identifies forecast hours, so the chart
  can display them with the appropriate hatching. Previously, forecast hours were treated
  as real prices.

**Version 0.3.43.416** published on 2026-11-29

- **NEW FEATURE: Strømligning as feed-in price source**
  You can now use Strømligning as a feed-in price source. It reads per-slot sale prices from
  Strømligning's API, with full support for production agreements. - See [PR #391](https://github.com/ohAnd/EOS_connect/pull/391)

- **FIX: PV forecasts stay realistic during provider outages**
  When a PV forecast provider failed, each installation fell back to a shared cache, causing
  the forecast to multiply uncontrollably. Now each installation keeps its own last good
  curve, so forecasts remain accurate even when providers are unreachable. - See [PR #397](https://github.com/ohAnd/EOS_connect/pull/397)

- **FIX: Grid currency updates when you switch price sources**
  Previously, the grid currency was only set at startup. Now it updates immediately when you
  switch price sources in the configuration, so the dashboard symbol and currency checks
  always match your active source.

**Version 0.3.43.415** published on 2026-11-22

- **FIX: Currency mismatch warning for feed-in and grid prices**
  You now get a clear warning when your feed-in and grid prices use different currencies
  (for example DKK feed-in vs EUR grid), preventing optimization errors from currency
  conversion issues. Sources with user-set units are not affected.

**Version 0.3.43.414** published on 2026-11-22

- **FIX: Inverter log verbosity now follows the global log level**
  Inverter logs were previously pinned to INFO level. You can now control their verbosity
  through the global log level setting, making it easier to diagnose inverter communication
  issues. - See [Issue #398](https://github.com/ohAnd/EOS_connect/issues/398)

**Version 0.3.43.413** published on 2026-11-22

- **FIX: Supplementary power sources now use default URLs correctly**
  When a supplementary power source URL is left at its default value, it is now properly
  stored and used by all readers (inverter injection, HA entities, API checks). This
  includes the EVCC supplementary source. - See [PR #394](https://github.com/ohAnd/EOS_connect/pull/394)

- **FIX: local_evopt no longer limits whole-house power to inverter rate by default**
  An unset import limit previously fell back to the inverter's grid charge rate (e.g., 5 kW),
  capping the entire house including load peaks and managed loads. The import limit is now
  separate from the inverter's grid charge constraint. - See [Issue #390](https://github.com/ohAnd/EOS_connect/issues/390)

- **FIX: Grid charge planning now respects inverter rate limits**
  The optimizer now caps planned grid charging at the inverter's maximum AC charge rate,
  matching what the control loop enforces. This fixes DC-coupled systems where charge windows
  were planned too short. - See [Issue #390](https://github.com/ohAnd/EOS_connect/issues/390)

- **FIX: Strømligning hourly forecast entries now parsed correctly**
  Strømligning's forecast API provides hourly entries marked as "1h" resolution. These are
  now read correctly instead of being treated as 15-minute entries, preventing incomplete
  coverage warnings. - See [PR #392](https://github.com/ohAnd/EOS_connect/pull/392)

**Version 0.3.43.410** published on 2026-11-22

- **No functional changes**
  This build opens the 0.3.43 development line after the 0.3.42 release. Everything in it
  was already part of 0.3.42.408 and is now released as 0.3.42 on the stable add-on.

**Version 0.3.42.408** published on 2026-11-22

- **No functional changes**
  Documentation update only: the managed loads guide now covers the space heating profile
  introduced in 0.3.42.407.

**Version 0.3.42.407** published on 2026-11-22

- **NEW FEATURE: Space heating and smarter heat-pump planning for managed loads**
  A new `space_heating` preset plans a house heated by a heat pump. Its starting values
  come from what you know about the house (living area, construction, insulation, emitter)
  and are refined by calibration. With the built-in optimizer (`local_evopt`), heated stores
  can be planned by temperature within a comfort band, so pre-heating on cheap power or PV
  surplus comes out of the optimization. Loads can prefer the warmer, more efficient hours
  (`efficiency_source`), and heating and hot water from one heat pump can share an
  `exclusive_group` so they are never planned into the same slot.
  See [PR #368](https://github.com/ohAnd/EOS_connect/pull/368)
  - New: plan stability. Managed loads no longer flip between near-equal plans from one
    cycle to the next. On by default (`eos.local_evopt_plan_stability_weight` = `0.25`,
    `0` switches it off); `eos.local_evopt_plan_stability_scope` can include the battery
  - Adding a managed load or changing its type now fills in that type's default values

- **FIX: EVCC prices: tomorrow is predicted instead of copied from today**
  With EVCC as the price source, the uncovered part of the horizon was an exact copy of
  today, even with the smart price forecast enabled. It is now predicted from the
  day-ahead market, as it already was for other price sources.
  Fixes [#376](https://github.com/ohAnd/EOS_connect/issues/376) - See
  [PR #387](https://github.com/ohAnd/EOS_connect/pull/387) and [PR #388](https://github.com/ohAnd/EOS_connect/pull/388)

**Version 0.3.42.404** published on 2026-11-16

- **FIX: Akkudoktor EOS server: battery settings reach recent EOS builds again**
  EOS builds from 2026-11-11 on describe batteries and inverters by profile and silently
  dropped the capacity and power limits EOS Connect sent, leaving the battery without a
  capacity. They now arrive. Settings made in EOSdash, such as the chosen battery profile,
  are no longer reset on every start. Fixes [#385](https://github.com/ohAnd/EOS_connect/issues/385)
  - On such a server the charge and discharge efficiencies come from the battery profile,
    not from `battery.charge_efficiency` / `battery.discharge_efficiency`. If they do not
    fit your battery, choose or create a matching profile in EOSdash
  - Grid charging no longer overshoots when an optimization starts in the middle of a slot
  - See [PR #386](https://github.com/ohAnd/EOS_connect/pull/386)

**Version 0.3.42.403** published on 2026-11-15

- **FIX: Built-in optimizer no longer overruns the optimization interval**
  On slow hardware such as a Raspberry Pi, one optimization with the built-in optimizer
  (`local_evopt`) could take longer than the interval itself, and managed loads then showed
  as unscheduled. The solver now finishes within the interval and keeps the best plan it
  found. Fixes [#366](https://github.com/ohAnd/EOS_connect/issues/366)
  - `eos.local_evopt_time_limit` now covers the whole optimization, and `0` no longer means
    "no limit" but 80 % of `eos.timeout`; it never exceeds a quarter of `refresh_time`

- **FIX: Schedule table lined up with the chart again**
  The hourly schedule beside the chart was shifted by the quarter-hours already past in the
  current hour, so a row could show the wrong half hour. Each row now covers exactly its
  clock hour. Fixes [#374](https://github.com/ohAnd/EOS_connect/issues/374)

**Version 0.3.42.401** published on 2026-11-15

- **FIX: Partial grid charges with the EOS server on 15-minute slots**
  With the Akkudoktor EOS server and quarter-hourly planning, planned grid charging was
  shown at four times its size and partial charges ran at full power. Planned and actual
  charging now match. Fixes [#371](https://github.com/ohAnd/EOS_connect/issues/371)

- **FIX: History reads work again with a data source URL ending in "/"**
  A trailing slash in the data source URL made every history read fail, while
  the Test button in the configuration still reported the sensor as working. The log was
  also flooded with repeated "failed after 5 attempts" messages. Both are fixed.
  - Battery price calculation: the load sensor must be the whole household (wallbox and
    managed loads included), and the price sensor the current grid import price
  - Fixes [#340](https://github.com/ohAnd/EOS_connect/issues/340)

**Version 0.3.42.399** published on 2026-11-15

- **FIX: Charging curve no longer holds back the battery at load peaks**
  With `battery.charging_curve_enabled` on, the reduced charge power near full was also
  applied to discharging, so a nearly full battery could not cover a load peak. Discharging
  is now never limited by the curve. With the built-in optimizer (`local_evopt`), the plan
  now follows the curve slot by slot; EOS and EVopt plan with `battery.max_charge_power_w`.
  Fixes [#355](https://github.com/ohAnd/EOS_connect/issues/355)

**Version 0.3.42.396** published on 2026-11-14

- **FIX: Open-Meteo PV forecast keeps its quarter-hour shape**
  With the `openmeteo` PV source, sunrise and sunset ramps and passing clouds were smoothed
  out and the curve ran a quarter of an hour early; each hour also came out about 1.7 % low.
  The forecast now follows Open-Meteo's own 15-minute energy values, in quarter-hourly and
  hourly planning alike. - See [PR #367](https://github.com/ohAnd/EOS_connect/pull/367)

- **FIX: MQTT no longer stops right after a start**
  With managed loads configured, some starts left MQTT dead: entities in Home Assistant
  stopped updating and MQTT commands were ignored until the next restart. This no longer
  happens, and entities no longer keep showing an older value after two quick updates.
  - See [PR #369](https://github.com/ohAnd/EOS_connect/pull/369)

**Version 0.3.42.394** published on 2026-11-08

- **FIX: Managed loads no longer show false fallback warnings**
  Idle loads with nothing to place no longer report a fallback to the base load, fixing
  misleading UI messages. Contingent loads with no demand no longer wait for optimizer
  schedules or log false staleness warnings after 600 seconds. - See [PR #370](https://github.com/ohAnd/EOS_connect/pull/370)

**Version 0.3.42.393** published on 2026-11-08

- **No functional changes**
  This build only realigns the develop version line after the 0.3.41 release was merged
  back from the main branch. Everything in it was already part of 0.3.41.391.

**Version 0.3.41.391** published on 2026-11-02

- **NEW FEATURE: Standby threshold for managed loads**
  Each managed load can now configure a standby power threshold. Power at or below this
  threshold is treated as the appliance's permanent draw (e.g., circulation pumps) and stays
  out of calibration and planning, while anything above is counted as the appliance running.
  This prevents idling heat pumps from appearing permanently active. - See [PR #372](https://github.com/ohAnd/EOS_connect/pull/372)

- **FIX: Managed loads now display correctly in charts**
  Forecast-only managed loads (pushed or pulled profiles) now appear in the chart and are
  correctly labeled, instead of being hidden inside the total load with no visibility.
  Fixes [#362](https://github.com/ohAnd/EOS_connect/issues/362)

- **FIX: Managed load planning and fallback improvements**
  Contingent managed loads now use a single planner to prevent stale data issues. Loads
  taken over by fallback can now be handed back to the solver. Standby terms no longer
  outlive their thresholds. The fallback age is now correctly held against quarter-aligned
  waits. - See [PR #365](https://github.com/ohAnd/EOS_connect/pull/365)

- **FIX: EVCC loadpoint series no longer subtracted from base load**
  EVCC groups loadpoints differently than household meters, causing incorrect subtraction
  and false warnings. The base load calculation now handles EVCC loadpoint series correctly.

**Version 0.3.41.388** published on 2026-11-02

- **NEW FEATURE: Web UI now available immediately on startup**
  You can access the settings and configuration even while interfaces are initializing.
  If a required interface fails, the system stays up in rescue mode so you can fix the
  configuration without container restart. - See [Issue #349](https://github.com/ohAnd/EOS_connect/issues/349)

- **NEW FEATURE: Restart button in web UI**
  Restart EOS Connect directly from the web interface without logging into the host.
  Essential when you change settings that require a restart. - See [Issue #336](https://github.com/ohAnd/EOS_connect/issues/336)

- **FIX: Security — Sensitive data no longer exposed in logs**
  Home Assistant tokens and Forecast.Solar API keys are now masked in logs and error
  messages. Path injection vulnerabilities in asset handler and test-json route have
  been fixed.

**Version 0.3.41.386** published on 2026-10-31

- **NEW FEATURE: 15-minute slot planning on current EOS server**
  EOS Connect can now use 15-minute optimization slots with a modern EOS server, providing finer-grained
  control over energy management. The system automatically uses the genetic algorithm for 15-minute forecasting.
  Fixes [#353](https://github.com/ohAnd/EOS_connect/issues/353) - see [PR #360](https://github.com/ohAnd/EOS_connect/pull/360)

- **FIX: Forecast API reliability with timeouts and rejection**
  Slow PV forecast providers (Forecast.Solar, Open-Meteo) are now retried with growing timeouts instead of
  failing immediately. Invalid API keys are no longer retried, reducing unnecessary attempts.
  Fixes [#358](https://github.com/ohAnd/EOS_connect/issues/358) - see [PR #361](https://github.com/ohAnd/EOS_connect/pull/361)

---

**Version 0.3.41.383** published on 2026-10-31

- **FIX: Genetic algorithm horizon configuration**
  The EOS optimization algorithm now reads its planning horizon from the correct configuration key,
  ensuring the optimizer uses the intended time window for calculations.
  Fixes [#357](https://github.com/ohAnd/EOS_connect/issues/357) - see [PR #359](https://github.com/ohAnd/EOS_connect/pull/359)

- **FIX: 15-minute slot optimization clarity**
  When EOS plans only 24 hours ahead (e.g., with certain price feeds), using 15-minute slots requires the
  genetic algorithm. The log now clearly explains this constraint.

- **FIX: Charge-rate write logging**
  Charge-rate commands are now logged only when successfully written to the inverter, reducing log noise
  from duplicate attempts.

---

**Version 0.3.41.381** published on 2026-10-29

- **FIX: Fronius GEN24 login with a stale session token**
  When the inverter rejected a request because its session token had expired, EOS Connect could keep
  failing until a full re-login. It now retries with the fresh token straight away, and the log shows
  fewer expected login warnings.

---

**Version 0.3.41.380** published on 2026-10-28

- **FIX: Fronius GEN24 login on firmware 1.41.11**
  Inverter login failed on firmware 1.41.11 because each request opened a new connection. Login now works
  and the inverter stays reachable.
  Fixes [#356](https://github.com/ohAnd/EOS_connect/issues/356)

- **FIX: PV forecast keeps running during OpenMeteo errors**
  When OpenMeteo was unreachable or timed out, the PV forecast could stop updating. The last cached forecast
  is now used instead and updates resume automatically.
  Fixes [#354](https://github.com/ohAnd/EOS_connect/issues/354)

---

**Version 0.3.41.378** published on 2026-10-27

- **FIX: Discharge block at slot change with dynamic PV>Load override**
  While the dynamic PV>Load override was active, the inverter could switch to avoid discharge at the start
  of a new slot until the next optimization run. The override now applies from the first second of the slot.
  Fixes [#347](https://github.com/ohAnd/EOS_connect/issues/347) - see [PR #351](https://github.com/ohAnd/EOS_connect/pull/351)

- **FIX: Optimization pause of a full quarter hour**
  In quarter-hourly mode, a run finishing a few seconds before a quarter boundary could leave a whole slot
  without any optimization run. Runs now continue at the usual interval.
  Fixes [#348](https://github.com/ohAnd/EOS_connect/issues/348) - see [PR #352](https://github.com/ohAnd/EOS_connect/pull/352)

---

**Version 0.3.41.376** published on 2026-10-26

- **FIX: EOS device configuration shape compatibility** — EOS devices configuration can now be read in both old and new shapes,
  ensuring compatibility with different configuration structures. - See [PR #350](https://github.com/ohAnd/EOS_connect/pull/350)

- **NEW FEATURE: Resolve configuration status** — The system now provides feedback on whether a configuration has been
  successfully saved or is still pending, improving visibility during setup. - See [PR #346](https://github.com/ohAnd/EOS_connect/pull/346)

- **FIX: Battery charge distribution accuracy** — Unplaced PV energy is no longer charged to batteries by default,
  preventing inefficient energy distribution in mixed systems. - See [PR #345](https://github.com/ohAnd/EOS_connect/pull/345)

---

**Version 0.3.41.372** published on 2026-10-25

- **NEW FEATURE: EVCC as Central Data Source**
  EVCC is now a full data source with its own configuration section, offering native EVCC integration
  for wallbox and battery management. All EVCC sensors (charging, battery, PV, home, grid) are now
  available as unified data sources alongside non-EVCC sensors.
  - See [PR #341](https://github.com/ohAnd/EOS_connect/pull/341)

- **EVCC Battery SoC Limits**: Battery state-of-charge limits are now read directly from EVCC when available,
  ensuring consistent behavior between EVCC and EOS Connect. - See [PR #341](https://github.com/ohAnd/EOS_connect/pull/341)

- **EVCC History as Data Source**: EVCC history data can now be used as a data source, enabling you to leverage
  historical charging and energy data for analysis and optimization.

- **Improved Load Sensor Support**: Non-EVCC load sensors can now be read through the second data source connection,
  expanding compatibility and flexibility for mixed system configurations.

- **Configuration UX Improvements**: 
  - EVCC-native configuration interface with better field organization
  - Notices now depend on multiple settings for more context-aware guidance
  - Clearer error messages and connection status indicators

---

**Version 0.3.40.367** published on 2026-10-12

- **NEW FEATURE: Timeseries feed-in price source**
  You can now use Home Assistant timeseries sensors as feed-in price sources, with full
  adjustment options (adder, multiplier, negative price switch). - See [PR #333](https://github.com/ohAnd/EOS_connect/pull/333)

- **FIX: Elpris API now fetches day-two prices correctly**
  The parser expected a wrapper the API never provided, causing it to silently repeat day one.
  Day two prices are now fetched correctly. - See [PR #335](https://github.com/ohAnd/EOS_connect/pull/335)

- **FIX: EVCC price sources align correctly by time**
  Grid and feed-in prices from EVCC now map to time slots instead of array positions,
  preventing dropped data and misaligned timelines. - See [PR #334](https://github.com/ohAnd/EOS_connect/pull/334)

- **FIX: Price adders/multipliers limited to exchange sources**
  Adjustments now only apply to raw exchange sources (default/akkudoktor, smartenergy_at,
  timeseries). Tibber, stromligning, EVCC and fixed_24h that already include grid fees
  are no longer double-counted. - See [PR #332](https://github.com/ohAnd/EOS_connect/pull/332)

- **FIX: DST transition days work correctly**
  Forecasts, managed-load windows, washing schedules and PV autoscaler now anchor to
  true local midnight, fixing one-hour misalignments on DST days. - See [PR #329](https://github.com/ohAnd/EOS_connect/pull/329), [PR #328](https://github.com/ohAnd/EOS_connect/pull/328), [PR #330](https://github.com/ohAnd/EOS_connect/pull/330)

- **FIX: Managed-load run windows open and close on time**
  Slot-to-hour conversion uses the proper anchor, so windows open and close at the
  correct time, especially on 25-hour DST days. - See [PR #327](https://github.com/ohAnd/EOS_connect/pull/327), [PR #326](https://github.com/ohAnd/EOS_connect/pull/326)

**Version 0.3.40.357** published on 2026-10-10

- **FIX: Season configuration is now only available for pool heat pump loads**
  Managed loads of other types (sauna, hot water tank, buffer tank, external profiles)
  no longer accept season settings, and any existing invalid configurations are
  cleaned up automatically. The UI prevents this by clearing season fields when you
  switch types. - See [Issue #322](https://github.com/ohAnd/EOS_connect/issues/322), [PR #325](https://github.com/ohAnd/EOS_connect/pull/325)

**Version 0.3.40.355** published on 2026-10-10

- **FIX: Managed-loads card no longer shows sporadic 500 errors**
  A race condition caused the managed-loads card to fail intermittently. The card now
  displays reliably without internal errors. - See [PR #316](https://github.com/ohAnd/EOS_connect/pull/316)

- **FIX: Migration from old config no longer causes 401 authentication errors**
  When migrating from config.yaml to SQLite, old per-section data source overrides
  could block the new global data source, causing authentication failures. The migration
  now automatically clears stale overrides when a proper global data source is configured. - See [Issue #320](https://github.com/ohAnd/EOS_connect/issues/320)

- **FIX: Feed-in price settings survive corrupted configuration**
  A corrupted feed-in price configuration no longer crashes the application. The system
  now handles the error gracefully and continues operating. - See [Issue #321](https://github.com/ohAnd/EOS_connect/pull/321), [PR #324](https://github.com/ohAnd/EOS_connect/pull/324)

**Version 0.3.39.351** published on 2026-09-28

- **NEW FEATURE: Documentation restructured into topic-based guides**
  The user guide and configuration reference are now split into focused pages (Install,
  First Run, Daily Use, Troubleshooting, Configuration topics) with their own
  navigation, so you can jump directly to what you need instead of scrolling through
  one long page. Managed loads now have a dedicated guide with presets and parameters
  in one place. Help links in the web UI now land on the correct section. - See [PR #314](https://github.com/ohAnd/EOS_connect/pull/314)

**Version 0.3.39.350** published on 2026-09-28

- **NEW FEATURE: Develop documentation now publicly available**
  Documentation for develop branch features is now published under /develop/ on the
  GitHub Pages site, so you can read docs for upcoming features without waiting for
  release. In-app links automatically point to the matching docs for your version. - See [PR #313](https://github.com/ohAnd/EOS_connect/pull/313)

**Version 0.3.39.349** published on 2026-09-26

- **FIX: Prevent startup hang on unreachable Fronius inverter**
  Inverter initialization now runs in a background thread after the web server starts,
  with reduced retries and sleep times for fail-fast behavior. If initialization fails,
  the system falls back to a NullInverter and shows the error in the startup panel, so you
  can fix the configuration without restarting the container. - See [Issue #309](https://github.com/ohAnd/EOS_connect/issues/309)

**Version 0.3.39.348-fix1** published on 2026-09-26

- **FIX: EOS_Connect not starting after re-install**
  enhance web server port description and clean up configuration options
  [#310](https://github.com/ohAnd/EOS_connect/issues/310)

**Version 0.3.39.348** published on 2026-09-26

- **FIX: Battery state survives unavailable sensor readings**
  When a battery sensor entity reports an empty/unknown state, EOS Connect now handles
  it gracefully instead of crashing the battery update thread. This prevents SOC,
  temperature and price data from freezing until a restart. - See [PR #308](https://github.com/ohAnd/EOS_connect/pull/308)

- **FIX: Full support for EVCC 0.316+ charging modes**
  New EVCC instances (v0.316+) use "smart" and "alwaysCharge" modes. These are now
  translated to the legacy "pv" and "minpv" modes so your existing battery-priority
  logic works unchanged. Unknown mode values fall back to "off" instead of crashing. - See [Issue #307](https://github.com/ohAnd/EOS_connect/issues/307)

**Version 0.3.39.346** published on 2026-09-26

- **FIX: Home Assistant load profile history now reliable**
  Load consumption data from Home Assistant was not cached efficiently, causing profiles
  to be rebuilt on every optimizer run and history to be understated when managed loads
  were disabled. The profile is now built once per day and reused, timezone handling is
  corrected, and disabling a managed load no longer removes its history from the total.

  Thanks for the contribution to  @nexulm - see [PR #306](https://github.com/ohAnd/EOS_connect/pull/306)
  

**Version 0.3.39.345** published on 2026-09-22

- **NEW FEATURE: Managed Loads for shiftable appliances**
  Schedule high-power appliances (heat pumps, sauna, hot water tanks) to run in the
  cheapest slots. Two kinds: *Contingent* loads declare how much energy they need and
  when they can run — EOS Connect places them in the cheapest allowed slots; *Profile*
  loads inject a fixed schedule for appliances whose timing is outside your control.
  Presets cover pool heat pumps, sauna, hot water and buffer tanks over a thermal model
  that learns loss coefficients and COP from real operation. Shared power budget
  prevents multiple loads from stacking. New dashboard tile shows state, remaining
  demand, next run time and planned slots for each load. - See [PR #304](https://github.com/ohAnd/EOS_connect/pull/304)

**Version 0.3.39.344** published on 2026-09-19

- **FIX: EVopt now prices leftover battery charge at its buy-back value, not what was paid**
  The built-in optimizer was valuing charge left at the end of the horizon at its
  historical cost, which for PV-charged batteries often sat below the feed-in tariff.
  This caused the model to export solar surplus rather than keep it. Now uses the
  cheapest price ahead (the window always ends at midnight, so that is also what the
  charge could be rebought for just after). Applies to both built-in local_evopt and
  external EVopt server. - See [PR #301](https://github.com/ohAnd/EOS_connect/pull/301)

- **DOCS: User guide rebuilt with app theme and disclosure levels**
  The six documentation pages have been re-authored against current code, with a new
  style that matches the app design tokens and three disclosure levels
  (getting_started/standard/expert). Also corrects documentation clarifications:
  load uses consumption history, temperature is EOS-only, and EOS Connect never
  commands a wallbox. - See [PR #299](https://github.com/ohAnd/EOS_connect/pull/299)

**Version 0.3.38.340** published on 2026-09-05

- **FIX: PV autoscaler overlay now usable on mobile devices**
  The overlay panel was built with hard-coded inline styles that no media query could
  override. On phones, the Forecast Comparison card overflowed, four timeframe cells
  wrapped every reading across multiple lines, and nested scrollers made the UI
  difficult to use. Layout now uses CSS classes that collapse under 768px, the
  WHOLE DAY scaling percentage has its own line, and overlay dimensions adapt
  correctly when the device orientation changes. - See [PR #297](https://github.com/ohAnd/EOS_connect/pull/297)

**Version 0.3.38.339** published on 2026-09-03

- **FIX: forecast.solar yields now accurate and properly timed**
  forecast.solar timestamps each value with the end of the period it covers, but
  EOS_connect was reading it as the start — making the whole curve one hour late.
  Additionally, API keys give 30-minute resolution, but only the full-hour values were
  being read, losing roughly half the yield. Both are now fixed: values are summed
  over the hour they were actually produced in, at whatever resolution your
  account provides. - See [PR #296](https://github.com/ohAnd/EOS_connect/pull/296)

**Version 0.3.38.338** published on 2026-09-02

- **IMPROVEMENT: PV autoscaler now aligns with solar production hours**
  The PV auto-scaling factors are now grouped into timeframes that match actual
  sunlight patterns: 00-08, 08-12, 12-16, 16-24. Previously, four 6-hour blocks
  wasted half the feature by grouping night hours with productive ones. The new
  boundaries give morning ramp, midday peak, and evening ramp their own factors,
  while night hours (which add zero to both sides of the ratio) no longer dilute
  the scaling. - See [PR #294](https://github.com/ohAnd/EOS_connect/pull/294)

**Version 0.3.38.337** published on 2026-09-02

- **NEW FEATURE: forecast.solar Personal and Professional accounts**
  You can now use your forecast.solar API key to access Personal or Professional
  tier forecasts, which offer higher rate limits and more accurate predictions.
  - Enter your API key in the PV source configuration
  - Rate limiting is now handled gracefully: retries respect the server's
    retry-after header and polling scales with the number of PV installations
  - See [PR #293](https://github.com/ohAnd/EOS_connect/pull/293)

- **FIX: akkudoktor weather errors are now visible**
  The akkudoktor service proxies upstream weather faults as generic 500 errors,
  hiding the real cause. Error bodies are now logged so you can see what went wrong,
  and rate-limited requests (429) are handled correctly instead of retrying
  endlessly.
  - See [Issue #289](https://github.com/ohAnd/EOS_connect/issues/289)

**Version 0.3.38.335** published on 2026-09-01

- **FIX: Outside temperature forecast is now reliable and accurate**
  Temperature data is used to refine PV predictions. Previous versions could lose
  forecast data on request failure, insert a 0-degree slot, or degrade unnecessarily
  when location coordinates were missing — causing poor PV estimates.
  - You can now disable external temperature calls entirely via
    `eos.temperature_forecast_enabled` (default: ON) and use a static 15 °C curve
  - See [PR #292](https://github.com/ohAnd/EOS_connect/pull/292)

**Version 0.3.38.334** published on 2026-09-01

- **FIX: Docker standalone mode now retains your settings across container restarts**
  In a standalone Docker setup (without Home Assistant), all configuration and
  historical data was lost whenever the container was recreated. The settings
  database is now persisted to a volume, so your setup survives updates and restarts.
  - ACTION REQUIRED: ensure you mount a volume at `/app/data` — see the updated
    Docker documentation
  - See [PR #287](https://github.com/ohAnd/EOS_connect/pull/287)

**Version 0.3.38.333** published on 2026-08-30

- **FIX: A fresh install can now be set up**
  The setup wizard could not be completed on a first boot — the final save was always
  rejected and nothing was ever stored. Setup now works end to end.
  - The wizard asks for the data source before the inverter, and steps that used to
    render empty now show their fields
  - It starts on the built-in PV forecast, so a first run finishes without entering
    coordinates. That forecast is demo data sized to a 4 kW home — replace it with
    your own PV source
  - The review step names what a choice still leaves outstanding
  - See [PR #290](https://github.com/ohAnd/EOS_connect/pull/290)

- **FIX: evcc and Solcast PV sources were refused without an installation**
  These sources bring their own configuration and need no PV installation, but the
  check demanded one anyway — leaving the forecast at zero and refusing the switch
  from the web UI.

- **FIX: New installs warned about features that were switched off**
  A first boot raised a PV auto-scaling alert for a feature that was not enabled, and
  polled Home Assistant entities nobody had chosen. Sensor fields now start empty and
  appear once a data source is saved.

- **FIX: Sensor "Test" button**
  It now sits in its own row on every sensor field instead of wrapping underneath the
  input, and its error messages no longer show internal connection details.

**Version 0.3.38.332** published on 2026-08-25

- **BREAKING: Custom timeseries sources now read EUR/kWh and W**
  The unified timeseries source was documented as accepting EVCC's
  `{start, end, value}` payload, but expected the units EOS_connect uses internally —
  EUR/Wh for prices and Wh-per-slot for PV. No real source publishes either, so
  pointing it at EVCC's own `/api/tariff/grid` rendered 34660 ct/kWh, and Home
  Assistant sensors were rejected over a mandatory `end` field that is never read.
  Prices are now read as EUR/kWh and PV as W, matching what EVCC and the common Home
  Assistant integrations actually deliver.
  - ACTION REQUIRED: if you already use a timeseries source, it inherits the new
    default unit and changes meaning. Set `value_unit` to `EUR/Wh` (price) resp. `Wh`
    (PV) to restore the previous behaviour
  - `value_unit` is available as an escape hatch for other units — prices accept
    `EUR/kWh`, `ct/kWh`, `EUR/Wh`; PV accepts `W`, `kW`, `Wh`, `kWh`
  - `end` is now derived from the following entry instead of being required
  - A new "Test" button next to the timeseries URL shows the first slots converted
    into the unit the schedule displays, so a wrong unit is visible before saving
    rather than hours later (backed by the documented but previously missing
    `POST /api/config/test-timeseries` endpoint)
  - Foreign attribute names remain unsupported by design — use a Home Assistant
    template sensor; the user guide now carries ready-made snippets for the reported
    sources. Parsing stays strict otherwise: one malformed entry rejects the whole
    payload rather than silently shifting every later hourly price a slot early
  - Fixes [#214](https://github.com/ohAnd/EOS_connect/issues/214), see
    [PR #284](https://github.com/ohAnd/EOS_connect/pull/284)

- **FIX: Feed-in price inflated the battery price by 100x**
  With `battery.battery_price_include_feedin` enabled, the configured feed-in price
  (ct/kWh) was passed to the battery cost calculation unconverted, where EUR/kWh was
  expected — inflating the PV opportunity cost, and therefore the computed battery
  price, by a factor of 100. Both the startup path and the hot-reload path were
  affected. The conversion now happens at the same boundary as every other price.
  - Also removed the fixed-price unit auto-detection in the feed-in interface, which
    guessed EUR vs. ct from a magnitude threshold and missed exactly this class of
    mistake for realistic ct/kWh values
  - Documentation corrected: `feed_in_price` is a `price.*` key in ct/kWh, and
    `battery_price_include_feedin` must be enabled for it to take effect
  - Fixes [#283](https://github.com/ohAnd/EOS_connect/issues/283), see
    [PR #286](https://github.com/ohAnd/EOS_connect/pull/286)

- **CHANGE: Battery wear price is now entered in ct/kWh**
  `battery.price_euro_per_wh_accu` was the only price typed directly into the
  configuration that used EUR/Wh instead of ct/kWh, unlike every other price field.
  It is now `battery.price_ct_kwh_accu` and takes ct/kWh.
  - A one-time migration moves and rescales the stored value of existing
    installations, so an already-configured price survives the change unchanged in
    meaning — no action needed
  - The internal engine and the payload sent to the EOS optimizer are untouched

- **FIX: Temperature forecast could return PV power values**
  Temperature and PV power forecasts shared one Akkudoktor client method, error
  handler, cache, and failure counter. A failed temperature request could hand back
  cached PV watts mislabeled as degrees Celsius, and the shared failure counter reset
  on every successful power fetch before it could reach the threshold that falls back
  to the 15 C default.
  - Temperature now has its own cache and failure counter, the fetch target is
    threaded through the error handler so it picks the matching one, fallback data no
    longer re-enters raw-JSON processing, and a range check was added as a fail-safe
  - Fixes [#276](https://github.com/ohAnd/EOS_connect/issues/276), see
    [PR #285](https://github.com/ohAnd/EOS_connect/pull/285)

**Version 0.3.38.329** published on 2026-08-23

- **FIX: PV Auto-Scaling now applies the correction it reports**
  The PV Auto-Scaling panel could show a scale correction while every timeframe
  factor still read 1.000x, and the solar forecast handed to the optimizer lost more
  of the current hour on every run — so the running hour was optimized against a
  forecast decaying towards zero. Most visible on a fresh install at the day
  rollover. Panel and forecast now agree, and the forecast keeps its real values.
  - A newly computed scale factor now takes effect immediately instead of waiting for
    the next forecast provider fetch — up to 15 minutes, or 2.5 hours on Solcast — so
    the panel and the optimizer no longer disagree after the factors update
  - Both issues date from the PV Auto-Scaling feature in 0.3.38.327; no add-on
    options changed and no action is needed

- **FIX: Error messages no longer expose internal details**
  Failure messages shown in the web UI and returned by the API included the raw
  exception text, which could name resolved hostnames, ports, any proxy in the chain,
  and absolute file paths inside the container. They now state what failed and where
  to look, with the full technical detail kept in the log for bug reports.
  - Affects the optimizer status and PV Auto-Scaling status responses; the solver
    message keeps its actionable advice

**Version 0.3.38.328** published on 2026-08-23

- **NEW: Whole-Install Backup and Restore**
  Complete backup/restore with measured PV history, configuration, and system state.
  New menu entry makes backup/restore discoverable and unified, with browser-based
  interface. Restore previews all changes (settings to be removed, replaced values,
  time-shifted history) before committing to the database.
  - Configuration import/export now validates and applies changes through hot-reload,
    with restart-required tracking and per-field error reporting
  - Measured PV history export includes timestamp and forecast; import marks restored
    rows with an origin stamp so the UI can distinguish measured vs. seeded data
  - History time-shift seeding preserves measured/forecast ratios while shifting old
    data to recent timeframes so the auto-scaler still reads it; prevents loss of
    scale factors after hardware moves or reinstalls
  - PV Auto-Scaling panel marks restored days with a badge showing restored-hour count
  - Documentation covers the file format, what replace-mode removes, time-shift
    semantics, and the API endpoints
  - See [PR #282](https://github.com/ohAnd/EOS_connect/pull/282)

**Version 0.3.38.327** published on 2026-08-22

- **NEW: PV Forecast Auto-Scaling**
  Learns from historical measured solar yield and automatically corrects PV forecasts
  with per-timeframe scale factors before optimization, so persistent forecast bias
  (panel soiling, shading, model drift) self-corrects over time instead of requiring
  manual tuning.
  - New `PvAutoscaler` collects hourly real yield vs. live EOS forecast and computes
    kWh-based scale factors; `PvYieldStore` persists the history with automatic
    Wh→kWh migration
  - PV interface also gained a startup readiness guard to prevent incomplete forecast
    writes, and now accepts EVCC's compact `[unix_ts, value]` forecast format
    ([evcc-io/evcc#32391](https://github.com/evcc-io/evcc/pull/32391)) alongside the
    legacy `{ts, val}` format
  - Configured entirely through the web UI; no add-on options changed
  - [Learn more →](https://ohAnd.github.io/EOS_connect/user-guide/configuration.html#pv-autoscaling)
  - See [PR #281](https://github.com/ohAnd/EOS_connect/pull/281)

**Version 0.3.37.324** published on 2026-08-22

- **FIX: Upstream CBC solver detection now probes before use**
  `PULP_CBC_CMD.available()` only stat'd the binary, so the glibc-linked x86_64 CBC
  bundled with `pulp` passed the check on Alpine/musl and only then failed at solve
  time. The solver candidate is now executed, not just stat'd, and a broken system
  `cbc` on PATH falls back to the bundled binary. Also fixes the solver logger
  (previously wrote to a handler-less logger, hiding the solver choice from bug
  reports) and corrects README/docs: the failure was never an AVX issue, and the
  Alpine `coin-or-cbc` package it told users to install does not exist.
  - Addresses the same root cause as the wrapper's `0.3.37.323-fix1` static-CBC
    Dockerfile workaround; the two fixes are complementary for now.
  - Fixes [#260](https://github.com/ohAnd/EOS_connect/issues/260), [#264](https://github.com/ohAnd/EOS_connect/issues/264), [#265](https://github.com/ohAnd/EOS_connect/issues/265), [#273](https://github.com/ohAnd/EOS_connect/issues/273)

**Version 0.3.37.323-fix1** published on 2026-08-21

- **FIX: local_evopt now works on x86_64 Home Assistant OS**
  The add-on image now ships a statically linked CBC solver (COIN-OR 2.10.13) on x86_64.
  The binary bundled with `pulp` is glibc-linked and cannot be executed on the Alpine/musl
  add-on base, which surfaced as `FileNotFoundError` on a file that plainly exists.
  - aarch64 is unchanged — PuLP's bundled arm64 CBC is already statically linked
  - Removed `gcompat`: it cannot provide glibc's internal `__fpu_control` and never helped
  - Fixes [#260](https://github.com/ohAnd/EOS_connect/issues/260), [#264](https://github.com/ohAnd/EOS_connect/issues/264), [#265](https://github.com/ohAnd/EOS_connect/issues/265), [#273](https://github.com/ohAnd/EOS_connect/issues/273)

**Version 0.3.37.323** published on 2026-08-16

- **NEW: Compact EVCC Forecasts API Integration**
  - Enhanced PV forecast handling to support compact format from EVCC [#32391](https://github.com/evcc-io/evcc/pull/32391)
  - Forecast data now published as arrays with Unix timestamps (before commit BC)
  - Improves compatibility with modern EVCC versions that use the compact timestamp format

**Version 0.3.37.322** published on 2026-08-09

- **FIX: Prefer system CBC solver for local_evopt on musl/Alpine**
  Detect a system-installed `cbc` binary and use it before falling back to the PuLP bundled binary. Resolves CBC launch failures on Home Assistant OS x86_64 add-ons where the bundled binary is glibc-linked. Fixes [#273](https://github.com/ohAnd/EOS_connect/issues/273), [#260](https://github.com/ohAnd/EOS_connect/issues/260), [#264](https://github.com/ohAnd/EOS_connect/issues/264), [#265](https://github.com/ohAnd/EOS_connect/issues/265)

**Version 0.3.37.321** published on 2026-08-08

- **FIX: Location-based PV forecast handling (PR #277)**
  Prevent issues when a location-based PV source is selected but no PV installations are configured; preserve merged configuration and installation entries. See [PR #277](https://github.com/ohAnd/EOS_connect/pull/277)
- **FIX: Improve version comparison & tests**
  Enhanced version comparison handling and updated test assertions for clarity.
- **FIX: Preserve PV installation saves**
  Ensure location-based PV installation saves are preserved when merging configuration.
- **DOCS/CHORE: Update documentation/workflow version references**
  Updated references to v0.3.37 in documentation and workflow files.
- **Merge:** Merge branch 'main' into develop

**Version 0.3.36.318** published on 2026-07-13

- **BUG FIX: Robust PV timeseries source**
  Added support for a flexible `timeseries` PV forecast source that handles arbitrary start times and provides improved resilience. [#270](https://github.com/ohAnd/EOS_connect/issues/270)
- **Improved Source Dispatch**: Added missing PV forecast source dispatch for `timeseries` and `external`.

**Version 0.3.36.317** published on 2026-07-12

- **BUG FIX: EVCC Feed-in Price Resolution**
  Fixed issue where EVCC feed-in price data could be misaligned due to incorrect resolution conversion. Now uses timestamp-aware processing. Fixes [#267](https://github.com/ohAnd/EOS_connect/issues/267)

**Version 0.3.36.316** published on 2026-07-12

- **BUG FIX: Improved EVCC price padding**
  EVCC price source now uses cyclic padding for complete calendar days, ensuring smoother operation when data is sparse. Fixes [#267](https://github.com/ohAnd/EOS_connect/issues/267)
- **STRICTER CONFIG VALIDATION**
  The `price.fixed_24h_array` setting now strictly requires exactly 24 values to prevent configuration errors.

**Version 0.3.36.315** published on 2026-07-05

- **BUG FIX: Prevent spurious Infeasible errors in EVopt**
  Fixed regression where tight_M sizing ignored grid limits, leading to solver failures. Fixes [#269](https://github.com/ohAnd/EOS_connect/issues/269)
- Reduced log noise by changing missing value fill messages to debug level in LoadInterface

**Version 0.3.36.314** published on 2026-07-05

- Improved data reliability: automatically recover from incomplete Home Assistant sensor data using forward-fill techniques

**Version 0.3.36.313** published on 2026-06-29

- Implement smart defaults for EVopt grid limits [#268](https://github.com/ohAnd/EOS_connect/issues/268)
- Enhance Proxmox VM troubleshooting documentation for CPU configuration issues
- Update config creation logic to exclude HA addon mode

**Version 0.3.35.312** published on 2026-06-23

- Improved error logging for Home Assistant connection failures
- Enhanced PvInterface logging by breaking taint chains in initialization and configuration

**Version 0.3.35.309** published on 2026-06-23

- **BUG FIX: Display Correct Backend Label for Local EVOPT**
  - Fixed incorrect backend label display in info menu for local_evopt interface
  - Dashboard Info menu now correctly shows: "Local EVOpt (built-in)" when local_evopt is active
  - Improves clarity when viewing system information

**Version 0.3.35.308** published on 2026-06-21

- **REFACTOR: Bootstrap Configuration Cleanup**
  - Removed legacy config.py, now only used for bootstrap
  - Streamlined configuration initialization for improved startup performance
  - Cleaner separation between bootstrap and web-based configuration management

**Version 0.3.35.307** published on 2026-06-16

- **MAJOR FEATURE: EVCC as Price Source**
  - Added EVCC as a new price source with intelligent 3-tier fallback strategy
  - Fallback sequence: energyforecast.de smart prediction → yesterday prices → today repetition
  - Enables price optimization when EVCC instance provides tariff data
  - Fixed hot-reload: price_interface.src now properly updates on configuration changes
  - Added cross-field validation: EVCC price source requires EVCC URL to be configured
  - Comprehensive test suite: 11 new EVCC price tests + 8 hot-reload tests (all passing)
  - Updated GitHub Pages with EVCC configuration guide
  - Fixes [#176](https://github.com/ohAnd/EOS_connect/issues/176)

- **MAJOR FEATURE: EVCC as Feed-In Source**
  - Added EVCC as a new feed-in price source with hot-reload support
  - Enables battery discharge optimization based on EVCC feed-in tariffs
  - Added comprehensive test suite (402 tests for feed-in validation)
  - Automatically validates configuration and provides user guidance
  - Works seamlessly with hot-reload configuration changes

- **ENHANCEMENT: Grid Price Forecast Feature Marked Stable**
  - Removed experimental label from Grid Price Forecast feature
  - Feature is now fully supported and production-ready
  - All edge cases handled and tested

- **ENHANCEMENT: Price Section UI Clarity Improvements**
  - Reorganized display groups in Price configuration section for better clarity
  - Improved user experience when selecting price sources
  - Better visual grouping of related price configuration options

**Version 0.3.35.306** published on 2026-06-15

- **ENHANCEMENT: Refactor PV Source Configuration with Code Quality Improvements**
  - Move `resource_id` from PV forecast array entries to `pv_forecast_source` section
  - Reclassify sources as location-based vs non-location-based for better organization
  - Architecture: Added `LOCATION_BASED_PV_SOURCES` constant for code reuse
  - Location-based sources (4): akkudoktor, openmeteo, forecast_solar, openmeteo_local — require PV Installations array
  - Non-location-based sources (5): default (built-in), solcast (resource ID), victron (resource ID), evcc (from EVCC instance), timeseries (HTTP/HA)
  - Improved UX: Added source-specific messages in config panel explaining data configuration requirements
  - Updated documentation with comprehensive requirements matrix

**Version 0.3.35.305** published on 2026-06-15

- **MAJOR FEATURE: Unified Timeseries Data Source for Prices and PV Forecasts**
  - Add "timeseries" as price source with HTTP endpoint support
  - Add "timeseries" as PV forecast source with HTTP endpoint support
  - Enable Home Assistant sensor integration for both prices and PV forecasts
  - Support custom HTTP APIs with JSON timeseries format: [{start, end, value}, ...]
  - Implement central Home Assistant data source reuse (avoid credential duplication)
  - Add pre-flight validation for Home Assistant sensor existence
  - All timeseries fields support hot-reload without restart
  - Automatic resolution detection (900s vs 3600s) with conversion
  - Value range validation and clamping (-0.5 to 1.0 EUR/Wh)
  - Smart hot-reload behavior: immediate for timeseries/summarized, debounced for per-installation sources
  - Comprehensive test suite: 42 timeseries parsing tests + 8 hot-reload tests + 3 merger tests
  - Updated GitHub Pages with timeseries configuration guide and JSON path reference
  - Fixes [#214](https://github.com/ohAnd/EOS_connect/discussions/214)

**Version 0.3.35.304** published on 2026-06-12

- **NEW FEATURE: SSL Certificate Verification Control for Self-Signed Certificates**
  - Add `data_source.ssl_ignore` config option (expert level) to disable SSL verification
  - Enables connection to Home Assistant and OpenHAB instances with self-signed or private CA certificates
  - Applied to LoadInterface with security warnings logged
  - Extended SSL ignore support to all Home Assistant interfaces (battery, inverter, etc.)
  - All HTTP requests respect the ssl_ignore setting
  - Comprehensive test coverage: new tests for SSL verify behavior
  - Fixes [#254](https://github.com/ohAnd/EOS_connect/pull/254)

**Version 0.3.35.303** published on 2026-06-11

- **MAJOR ENHANCEMENT: Fully Configurable Home Assistant Inverter Service Calls**
  - Remove deprecated inverter.url/token fields from schema
  - Consolidate HA credentials at data_source level via merger injection
  - Add three JSON-type fields for custom mode-sequence service call definitions
  - Enable users to configure exact HA service calls for different battery modes (charge, discharge, auto, etc.)
  - Implement cross-field dependencies (inverter configuration depends on selected data_source)
  - Add JSON textarea field type to web UI with on-blur validation and dark-theme styling
  - Update InverterHA to parse and execute JSON-defined service call sequences
  - Fix address logging bug: override schema default with actual HA URL
  - Comprehensive test suite: 14 new tests (289 total passing)
  - User-facing configuration guide added to documentation
  - Fixes [#253](https://github.com/ohAnd/EOS_connect/issues/253)

**Version 0.3.35.302** published on 2026-06-11

- **ENHANCEMENT: Refactor negative_price_switch to FeedInPriceInterface**
  - Move negative price detection logic from PriceInterface to FeedInPriceInterface
  - Support all feed-in price sources: Fixed prices, Elpris DK, EPEX Spot via Akkudoktor
  - Add `price.feed_in_negative_price_switch` configuration field with dynamic descriptions
  - Implement hot-reload support for live configuration changes without restart
  - Add cross-field dependency validation (e.g., inverter.type="evcc" requires evcc.url)
  - Enhance /api/config/schema endpoint with resolved descriptions and dependency mapping
  - Cleaner separation of concerns: FeedInPriceInterface now owns all negative-price logic
  - Fixes [#255](https://github.com/ohAnd/EOS_connect/issues/255)

- **DOCS: Add Troubleshooting Notes for local_evopt on Proxmox**
  - New troubleshooting section for users running EOS Connect on Proxmox
  - Guidance for optimizing CBC solver behavior in containerized environments

**Version 0.3.35.300** published on 2026-06-06

- **FIX: Implement PV Forecast Fallback Caching on API Failures**
  - Add cache mechanism similar to PriceInterface for fault tolerance
  - Track consecutive API failures (max 24) before falling back to defaults
  - When any PV forecast API fails, reuse last successful forecast
  - Applies to all PV sources: Akkudoktor, Solcast, Victron, OpenMeteo
  - Cache resets automatically when PV configuration changes (source switch, etc.)
  - Improves system reliability during external API outages
  - Fixes [#256](https://github.com/ohAnd/EOS_connect/issues/256)

- **FIX: Prevent Startup Crash on Incomplete Configuration**
  - Enable web UI access even when configuration is incomplete or invalid
  - Prevents startup crashes during initial setup or configuration errors
  - Users can now fix issues directly through the web UI without manual config edits

**Version 0.3.35.299-fix3** published on 2026-06-06

- **FIX: rollback CBC Solver System Package for local_evopt**
  
**Version 0.3.35.299-fix2** published on 2026-06-06

- **FIX: Add CBC Solver System Package for local_evopt**
  - Added missing `coinor-cbc` system package to Dockerfile
  - Ensures CBC solver binary is available for local_evopt MILP optimizer on all architectures
  - Fixes fresh installs on ARM64 (Raspberry Pi) where CBC binary was not included
  - Previous fix (v0.3.35.299-fix1) only added Python PuLP package without the actual solver binary
  - Fixes [#260](https://github.com/ohAnd/EOS_connect/issues/260)

**Version 0.3.35.299-fix1** published on 2026-06-04

- **FIX: Dockerfile PuLP Dependency for local_evopt**
  - Added missing `pulp>=2.7.0` dependency to wrapper Dockerfile
  - Ensures local_evopt MILP optimizer has required solver library
  - Required for full functionality of the new local_evopt optimizer introduced in v0.3.35.299
  
**Version 0.3.35.299** published on 2026-06-04

- **MAJOR FEATURE: Built-in Local MILP Optimizer (local_evopt)**
  - EOS Connect now includes a fully self-contained MILP optimizer—no external server required for most home setups
  - Solves 2-day energy dispatch problem in-process using PuLP/CBC (MIT licence)
  - Supports charging strategies: charge_before_export, maximize_self_consumption, attenuate_grid_peaks, discharge_before_import
  - Supports discharging strategies: discharge_before_import, emergency reserve with configurable SOC floor
  - Set as new default optimizer source (configurable via web UI)
  - Hot-reload support for strategy/parameter changes—immediate re-run triggers automatically
  - Closes [#258](https://github.com/ohAnd/EOS_connect/pull/258)

- **NEW FEATURE: Day/Night Cycle Awareness in Optimizer**
  - Optimizer now includes smart PV forecast extension teaching day/night cycles
  - Improves forecast accuracy outside standard daylight hours
  - Better planning for early morning/evening discharge and charging

- **BUG FIXES & IMPROVEMENTS**
  - Fix chart grid display for local_evopt backend
  - Restore penalty_base floor matching upstream behavior
  - Improve hot-reload feed-in price changes to take effect on next run
  - Display-only inverter mode warning fixed
  - Prevent stale past-data corruption in MILP horizon truncation
  - Startup PV forecast race condition: poll up to 30s for forecast population
  - Improve `maximize_self_consumption` strategy: lower charging break-even from 9.8 ct/kWh to 7.6 ct/kWh

**Version 0.3.35.298** published on 2026-05-22

- **NEW FEATURE: Dynamic Feed-In Pricing with Multi-Source Support**
  - Support for multiple feed-in pricing sources: Fixed prices, Elpris DK spot prices, EPEX-Spot prices via Akkudoktor API
  - All prices standardized to ct/kWh for consistency across the UI
  - FeedInPriceInterface handles multi-source management with background price updates
  - Backward compatible: Existing fixed prices automatically migrated (config key renamed)
  - New web UI configuration section with hot-reload support
  - Comprehensive test suite (26 tests) covering all sources
  - Fixes [#219](https://github.com/ohAnd/EOS_connect/issues/219)

- **FIX: MQTT state labels for EVCC discharge modes**
  - Corrected incorrect state display: States 4 & 5 now show "Discharge Allowed EVCC" instead of "Avoid Discharge"
  - Users can now manually select discharge-allowed modes in Home Assistant
  - MQTT command mapping fixed to enable proper mode selection
  - Documentation updated to reflect correct behavior
  - Fixes [#252](https://github.com/ohAnd/EOS_connect/issues/252)

**Version 0.3.35.297** published on 2026-05-20

- **FIX: Add metadata markers to runtime data fetch errors**
  - Price interface now marks Tibber fetch errors with config links for easier troubleshooting
  - Battery interface marks state update errors with actionable metadata
  - Properly handles NoneType errors in Tibber price responses
  - Enables visibility of data fetch failures in startup panel instead of just HA logs
  - Continues improvement of [#251](https://github.com/ohAnd/EOS_connect/issues/251)

**Version 0.3.35.296** published on 2026-05-10

- **NEW FEATURE: Startup Error Helper with Scoped Alerts**
  - EOS Connect now shows only startup-relevant errors in the web UI startup panel
  - Errors include direct links to configuration sections where fixes are needed ("ACTION REQUIRED" markers)
  - Reduces confusion from pre-existing errors and focuses on what matters for startup
  - Improves troubleshooting experience for users experiencing configuration issues
  - Fixes [#251](https://github.com/ohAnd/EOS_connect/issues/251)

**Version 0.3.35.295** published on 2026-05-01

- **NEW FEATURE: negative_price_switch support for fixed_24h prices**
  - When using fixed 24-hour electricity rates, you can now enable `negative_price_switch` to automatically set feed-in compensation to 0 during negative wholesale price periods
  - Your fixed_24h prices remain active for grid cost calculations
  - This allows cost-optimal battery discharge timing while avoiding penalties during negative price events
  - Fixes [#228](https://github.com/ohAnd/EOS_connect/issues/228)

- **FIX: Removed redundant debug logging for disabled MQTT configuration**
  - Cleans up logs when MQTT is not configured

---
**Version 0.3.34.xxx**
## !! IMPORTANT: Web-Based Configuration — Action Required for All Users !!

**This update changes how EOS Connect stores its configuration.**

### What changed
All settings (load, battery, EOS server, price, inverter, MQTT, etc.) are now managed through the **built-in EOS Connect web UI** and stored in a local database. The HA addon config panel will only retain 3 fields in a future release: Web Port, Time Zone, Log Level.

### For existing users (including auto-update users)
**Your settings are safe.** On first start after this update, EOS Connect automatically reads your current `options.json` and migrates all your settings into the new storage. No manual action needed — your system will continue running with your existing configuration.

### For new installs
After installation, open the EOS Connect web UI. A Setup Wizard will guide you through the initial configuration.

### What you will notice
- The EOS Connect web UI now has a **Configuration** section where all configuration is managed
- The HA addon config panel still shows all fields for now — they will be removed in a later release once migration is confirmed working for all users
- Any changes made via the HA addon config panel after this update **will be ignored** — use the web UI instead
----
**Version 0.3.34.293** published on 2026-04-20
- feat: Add “use real data correction” option for EVCC PV forecast
    - Adds a config option to enable/disable real data correction (scaling) for EVCC PV forecasts
    - When enabled (default), EOS Connect multiplies EVCC forecast values by the scale - factor from the EVCC API for improved accuracy using real measured data
    - When disabled, the scale factor is ignored and raw forecast values are used (no correction)
    - Option is only visible when EVCC is selected as PV forecast source
  
**Version 0.3.34.292** published on 2026-04-12
- fix(chart): improve household load calculation and optimizer load handling in chart updates for EOS (akkudoktor) responses - touches [#204](https://github.com/ohAnd/EOS_connect/issues/204)

**Version 0.3.34.291** published on 2026-04-11
- feat(config-web): hot-reload battery price feed-in settings in runtime handler

**Version 0.3.34.290** published on 2026-04-10
- fix(control): always cap DC PV charge by battery max
- fix(battery): trigger max-charge change callbacks when charging curve is disabled

**Version 0.3.34.289** published on 2026-04-09
- fix: preserve PV installations in the config UI after migration (#243)

**Version 0.3.34.288** published on 2026-04-08
- fix: frontend asset cache busting for config UI updates (#242)
- cleanup: remove deprecated legacy dashboard route and legacy assets

**Version 0.3.34.287** published on 2026-04-07
- feat: make optimizer settings hot-reloadable (timeout and control flags)
- test: enhance dummy backend integration with additional configuration options

**Version 0.3.34.285** published on 2026-04-06
- feat: section reordering and cross-field dependency system in the web configuration UI

**Version 0.3.34.284** published on 2026-04-05
- add PV hot-reload support and update hot-reload guidance
- fix PV forecast configuration handling and add template-based installation creation

**Version 0.3.34.283** published on 2026-04-04
- refactor: move time frame base validation after DB merge for accurate configuration

**Version 0.3.34.281-fix1** published on 2026-04-04
- fix: update fetch URLs to remove leading slashes for consistency
- refactor: format JSON responses for improved readability

**Version 0.3.34.281** published on 2026-04-04

**MAJOR RELEASE — Version prefix bumped to 0.3.34**

- **NEW: Web-Based Configuration UI** — All EOS Connect settings are now managed through the built-in web interface and stored in a local SQLite database. The HA addon config panel is no longer the place to configure the system.
  Introduced via [PR #241](https://github.com/ohAnd/EOS_connect/pull/241)

- **NEW: Setup Wizard** — New installs show a guided Setup Wizard on first start to walk through initial configuration without touching any YAML files.

- **NEW: Hot-Reload for Live Config Changes** — Selected settings (price sources, battery SOC thresholds) apply immediately without restarting the addon.

- **NEW: HA Addon Bootstrap & Legacy Migration** — Running as HA addon is detected automatically. Bootstrap values (port, timezone, log level) are read from `options.json`. A legacy `options.json` with full config is automatically imported into SQLite on first run — no data loss during upgrade.

- **NEW: Environment Variable Bootstrap** — `EOS_WEB_PORT`, `EOS_TIMEZONE`, `EOS_LOG_LEVEL` can override bootstrap values (useful for Docker/non-HA installs).

- **fix: Atomic migration and DB corruption recovery** — Migration writes atomically; corrupted DB is auto-recovered with a clean state and graceful startup fallback.

- **fix: Wizard UX improvements** — Wizard no longer shows on real existing configs; fixed crash on fresh install with invalid `eos.source` default; replaced auto-close with persistent restart screen and action buttons.

- **fix: Password masking in config API** — Passwords are now correctly masked in all API responses including nested keys.

- **fix: Hot-reload wiring** — Hot-reload adapter correctly connected to running interfaces (was missed in Phase 4).

- **fix: Validation hardening** — Invalid field values fall back to schema defaults rather than crashing.

**Version 0.2.33.278** published on 2026-03-31
- **NEW EXPERIMENTAL FEATURE: Feed-in Price in Battery Optimization**
  
  Added `battery.battery_price_include_feedin` (default: OFF) to factor your feed-in tariff as an "opportunity cost" when the optimizer decides to charge or sell PV power.
  
  **Advantages:** Smarter economic decisions that consider what you'd earn by selling PV power instead of storing it.
  
  **Note (EXPERIMENTAL):** Monitor results to verify it improves your savings. Change charging patterns significantly. Requires accurate `price.feed_in_price` configuration.
  
  **Enable it:** Set `battery.battery_price_include_feedin: true` in addon config (only if you have a favorable feed-in rate and want to experiment).
  
Fixes [#234](https://github.com/ohAnd/EOS_connect/pull/234)

**Version 0.2.33.277** published on 2026-03-30
- chore: update version to v0.2.33 across documentation and add optimization configuration section - see [discussion #216](https://github.com/ohAnd/EOS_connect/discussions/216)
- docs: enhance EVCC integration section with detailed monitoring and control scenarios
- fix: handle retained MQTT messages and adjust azimuth parameter for Akkudoktor API
- chore: update actions/checkout and actions/setup-python to v6 in workflow files

**Version 0.2.33.276** published on 2026-03-29
- Add DST handling tests and normalize time-series arrays in EVOpt and PV interfaces
  - Enhance the `normalize` function in `EVOptBackend` to ensure time-series arrays are consistently padded or truncated to the expected length
  - Implement DST handling in the `PvInterface` to normalize PV forecasts to exactly 48 hourly slots, accommodating spring-forward and fall-back scenarios
  - Introduce comprehensive unit tests for DST handling in both `EVOptBackend` and `PvInterface`, covering various edge cases and ensuring consistent output lengths
  - Validate that all time-series arrays produced by the transformation functions maintain the same length, regardless of input variations due to DST changes
Fixes [#231](https://github.com/ohAnd/EOS_connect/issues/231)

**Version 0.2.33.274** published on 2026-03-29
- feat: PV battery charge control via optimizer dc_charge signal - Introduce eos.pv_battery_charge_control_enabled to let the optimizer control PV-to-battery charging on a per-slot basis
Fixes [#227](https://github.com/ohAnd/EOS_connect/pull/227)
- fix: improve serve_forever documentation and adjust waitress logging level to ERROR

**Version 0.2.33.273-fix1** published on 2026-03-29
- fix: update wrapper Dockerfile to replace gevent with waitress and add build tools for psutil compilation

**Version 0.2.33.273** published on 2026-03-29
- fix: add default timeout value for eos configuration if not specified
- fix: suppress waitress internal task-queue logging noise in PortInterface
- fix: strip whitespace from access_token in BatteryInterface and LoadInterface to prevent configuration errors

**Version 0.2.33.272** published on 2026-03-29
- fix: enhance Docker workflows to clean up orphaned SHA manifests and improve tagging consistency

**Version 0.2.33.271** published on 2026-03-29
- fix: replace gevent with waitress to fix ARM64 container crash
Fixes [#141](https://github.com/ohAnd/EOS_connect/issues/141)

**Version 0.2.33.270** published on 2026-03-28
- fix: handle resource_id as integer in PvInterface to prevent crashes - fixes PV Prognose über EVCC template victron funktioniert nicht
Touches [#188](https://github.com/ohAnd/EOS_connect/issues/188)

**Version 0.2.33.269** published on 2026-03-28
- Merge pull request #229 from Chesstimation/develop
- Corrected display of Stored Energy Price to correctly display ct/kWh

**Version 0.2.33.268** published on 2026-03-28
- fix: update price prediction logic to use slots instead of hours - fixing DST issues with 15min slots and evopt
Fixes [#231](https://github.com/ohAnd/EOS_connect/issues/231)

**Version 0.2.33.267** published on 2026-03-21
- Fix and improve dynamic discharge override functionality - thanks to @Chesstimation
  - Corrected override duration to allow up to 24h as selectable in the UI
  - Merged feature branch with UI improvements

**Version 0.2.33.266** published on 2026-03-21
- Fix: Restore Fronius grid charging functionality
  - Remove zero-initialization that was overwriting config values
  - Add proper type hints to BaseInverter
  - Suppress pylint warnings for intentional API attribute updates

**Version 0.2.33.265** published on 2026-03-16
- **New: Home Assistant inverter support** - Control your inverter directly from Home Assistant - thanks for contribution to @chriszero
  - Implement InverterHA class for seamless Home Assistant integration
  - Query inverter data directly from HA entities and sensors
  - Eliminates need for separate inverter IP/credentials when using Home Assistant as intermediary
  - Full BaseInverter compliance (avoided repeat code via tests/BaseInverterTestSuite)
- Add config parameters: `inverter.token` and `inverter.url` for Home Assistant inverter type
- Document Home Assistant inverter setup and configuration in guide

**Version 0.2.33.263** published on 2026-03-15
- Cleanup regarding pylint for new inverter abstraction and belonging tests

**Version 0.2.33.262** published on 2026-03-15
- **New: Victron inverter support** - Full ESS control with state restore (automatic recovery when EOS Connect closes)
  - Support for Fronius (Legacy/V2), Victron, EVCC, and display-only modes
  - Victron ESS modes: avoid_discharge (neutral to grid), force_charge (import from grid), normal discharge
  - Successfully tested on real three-phase Victron systems
  - Special thanks to @Awienert for Victron inverter interface implementation and testing
- Improved inverter architecture for better maintainability and extensibility (backend refactoring)
- Full backward compatibility - all existing configurations continue to work unchanged

**Version 0.2.33.261** published on 2026-03-14
- Refactor PV interface validation and fix API integration issues
  - Split validation into 3 independent paths: source-specific, common, temperature
  - Fix Akkudoktor API 400 errors: change from URL string concat to requests.get(params=dict)
  - Fix horizon parameter encoding: convert list to comma-separated string
  - Decouple temperature forecasting from PV source requirements
  - Add config format validation with user-friendly error messages
  - Set sensible defaults (azimuth=0.1, tilt=30°, power=1kW, eff=0.95)
Fixes [#188](https://github.com/ohAnd/EOS_connect/issues/188)

**Version 0.2.32.259** published on 2026-03-12
- Implement EVCC mode handling and update controls display priority with precedence order: manual > evcc > dyn override
- Enhance logging for household energy calculations and save original sensor value
Fixes [#221](https://github.com/ohAnd/EOS_connect/issues/221)

**Version 0.2.32.258** published on 2026-03-08
- Add direct Victron VRM API solar forecast integration with 15-minute aligned forecasts for EVopt optimization
Fixes [#188](https://github.com/ohAnd/EOS_connect/issues/188)
- Update default azimuth value to 0° (South) for PV configuration
Refs [#94](https://github.com/ohAnd/EOS_connect/issues/94)

**Version 0.2.32.257** published on 2026-03-07
- Implement energy commitment strategy for stable power delivery - addresses Discrepancy between requested energy (0.6 kWh) and actual AC Charge Demand
Refs [#200](https://github.com/ohAnd/EOS_connect/issues/200)

**Version 0.2.32.256** published on 2026-03-06
- Update battery max charge power calculation for accurate demand capping

**Version 0.2.32.255** published on 2026-03-05
- Implement AC charging precedence in dynamic discharge override logic

**Version 0.2.32.254** published on 2026-03-05
- Implement dynamic PV>Load discharge override - allow battery discharge when PV forecast exceeds household load, preventing unwanted grid input during cloud shadows
Fixes [#157](https://github.com/ohAnd/EOS_connect/issues/157)

**Version 0.2.32.253** published on 2026-03-04
- feat: update AC charge display to show power in kW and include energy in kWh
- feat: enhance AC charge power logging to reduce noise and implement threshold-based change detection

**Version 0.2.32.252** published on 2026-03-02
- feat: enhance DC charge demand logging to avoid duplicates and implement heartbeat tracking
- feat: implement generic temperature derating curve for battery charging based on BYD HVM specifications

**Version 0.2.32.251** published on 2026-02-28
- feat: improve logging for AC charge power to reduce duplicates and add heartbeat tracking - fixes [BUG] High-frequency state updates for eos_ac_charge_demand
Fixes [#217](https://github.com/ohAnd/EOS_connect/issues/217)

**Version 0.2.32.250** published on 2026-02-28
- feat: enhance charge demand logging across modules - touches Discrepancy between requested energy (0.6 kWh) and actual AC Charge Demand
Fixes [#200](https://github.com/ohAnd/EOS_connect/issues/200)

**Version 0.2.31.248** published on 2026-02-22
- fix: Update chart segment styling logic to use current slot offset for price forecast data

**Version 0.2.31.247** published on 2026-02-21
- feat: Add toast notification styles for mobile and clean up grid power section rendering

**Version 0.2.31.246** published on 2026-02-21
- feat: Unrestricted mode overrides with enhanced UI feedback - see [Override sollte unabhängig vom aktuellen Modus möglich sein](https://github.com/ohAnd/EOS_connect/discussions/206)

**Version 0.2.31.245** published on 2026-02-17
- fix: remove leading slash from fetch URLs in data and update banner managers

**Version 0.2.31.244** published on 2026-02-17
- fix: cache issue preventing price and update endpoints via HA addon ingress

**Version 0.2.31.243** published on 2026-02-16
- fix: update z-index in UI styles; add responsive version comparison layout

**Version 0.2.31.242** published on 2026-02-16
- feat: Adjust forecast start index calculations for price and schedule displays based on current time frame

**Version 0.2.31.241** published on 2026-02-15
- feat: Add price forecast visualization with metadata API
- feat: Implement smart caching and throttling for energyforecast.de API calls to optimize usage and stay within rate limits

**Version 0.2.31.240** published on 2026-02-15
- fix: Improve logging messages in PriceInterface for clarity and UI compatibility - touches [#192](https://github.com/ohAnd/EOS_connect/discussions/192)

**Version 0.2.31.239** published on 2026-02-14
- feat: Add Smart Price Prediction with energyforecast.de integration - check [ENERGYFORECAST_TESTING.md](https://github.com/ohAnd/EOS_connect/blob/develop/ENERGYFORECAST_TESTING.md)
- fix: Correct import statement for PortInterface in update_checker.py
- feat: Implement Update Checker and Update Banner for EOS Connect

**Version 0.2.31.236** published on 2026-02-07
- feat: enhance documentation for load configuration to support Home Assistant energy entities
- fix: feature branch Docker workflow - add conditional GHCR push
- feat: merge PR [#179](https://github.com/ohAnd/EOS_connect/pull/179) - Home Assistant energy entities support thanks to https://github.com/forouher
- chore: update version to 0.2.31 across documentation and configuration files

**Version 0.2.30.232** published on 2026-02-06
- feat: upgrade to Python 3.13 and NumPy 2.0+ for improved performance
- fix: align Dockerfile NumPy requirement with requirements.txt (>=2.0.0)
- note: Proxmox users should set VM CPU type to 'host' for optimal compatibility

**Version 0.2.29.231** published on 2026-02-03
- fix: pin Python 3.11 across Docker and CI for NumPy/Pandas compatibility - https://github.com/ohAnd/EOS_connect/issues/209

**Version 0.2.29.229** published on 2026-02-01
- feat: enhance documentation clarity and improve MQTT integration details
- feat: update README and user guide for improved clarity and installation instructions

**Version 0.2.29.227** published on 2026-01-25
- feat: enhance chart responsiveness and layout for better display on various screen sizes ([#203](https://github.com/ohAnd/EOS_connect/issues/203))
- feat: update AC charge demand logging to reflect values in Wh and improve clarity ([#200](https://github.com/ohAnd/EOS_connect/issues/200))

**Version 0.2.29.226** published on 2026-01-23
- feat: patch datetime to return a real object for accurate AC charge demand testing
- feat: add sanity check for implausible energy values in load profile
- feat: increase log memory capacity and enhance logging messages for EOS and EVopt backends

**Version 0.2.29.224** published on 2026-01-18
- feat: add temperature forecast handling for EOS backend only and update documentation - fix Temperature forecast for EOS Fixes #199
Fixes [#199](https://github.com/ohAnd/EOS_connect/issues/199)
- feat: update configuration documentation for inverter and EVCC settings
- feat: improve EVCC error handling and ensure safe defaults for loadpoints

**Version 0.2.29.223** published on 2026-01-13
- feat: enhance battery capacity handling in EVOptBackend and update API version
Fixes [#194](https://github.com/ohAnd/EOS_connect/issues/194) and [#174](https://github.com/ohAnd/EOS_connect/issues/174)

**Version 0.2.29.222** published on 2026-01-11
- feat: enhance sensor auto-detection documentation and implementation for battery and grid polarity - fixes [#195](https://github.com/ohAnd/EOS_connect/issues/195)
- feat: update documentation for energy source attribution and cost assignment in battery configuration
- feat: update configuration documentation for time_frame settings and backend capabilities

**Version 0.2.29.221** published on 2026-01-10
- feat: add diagnostics and logging for missing sensor data in BatteryPriceHandler - Battery Overview incorrectly attributes Grid charging to PV touches [#195](https://github.com/ohAnd/EOS_connect/issues/195)
- feat: add scroll-margin-top to body for improved navigation experience
- feat: add Battery Pricing section with dynamic pricing modes and configuration details
- feat: enhance Battery Overview section with real-time status and mobile-responsive display

**Version 0.2.29.220** published on 2026-01-07
- feat: add request_timeout configuration for Home Assistant and OpenHAB API calls - fixes [#193](https://github.com/ohAnd/EOS_connect/issues/193)
- feat: add version badge to navigation across documentation and enforce documentation updates for code changes
- Enhance documentation and styling for EOS Connect
- feat: add mobile menu toggle and back-to-top button functionality across documentation and fix mobile view

**Version 0.2.29.218** published on 2026-01-06
- feat: enhance dynamic charging curve with temperature protection and update configuration options
- docs: add comprehensive user guide and "What is EOS Connect?" documentation
- docs: create new GitHub Pages documentation with detailed configuration reference -> https://ohand.github.io/EOS_connect/
- docs: introduce new configuration reference document (CONFIG_README_NEW.md)

**Version 0.2.29.217** published on 2026-01-02
- fix: pin ruamel.yaml version to 0.18.17 for compatibility - and avoid building ruamel.yaml.clibz during image build
- fix: change log level from warning to info for no energy charged event in BatteryPriceHandler - touches calculating price for stored energy in battery and using dynamically for optimization [#185](https://github.com/ohAnd/EOS_connect/issues/185)
- feat: improve battery price calculation startup hang and race conditions [#185](https://github.com/ohAnd/EOS_connect/issues/185)
- fix: update was_overall_state_changed_recently method to support consuming state change events - prevent double triggers for inverter control
- fix: integrate BaseControl with BatteryInterface for dynamic charge power updates - prevent dyn charge limit not taken over to control
- feat: enhance SOC auto-detection logic and add comprehensive unit tests - fixes Detected decimal format (0.0-1.0): 1.0 -> 100.0% Fixes [#187](https://github.com/ohAnd/EOS_connect/issues/187)

**Version 0.2.29.215** published on 2025-12-23
- feat: remove experimental banner for optimization source 'evopt' in controls manager
- feat: adjust canvas size and stroke color for charging data patterns in battery chart
- feat: implement auto-detection of battery power convention and enhance historical data fetching - touches calculating price for stored energy in battery and using dynamically for optimization touches [#185](https://github.com/ohAnd/EOS_connect/issues/185)

**Version 0.2.29.214** published on 2025-12-22
- Feature: implement dynamic battery price calculation and update configuration settings - adds comprehensive battery price analysis and overview features
- Feature: enhance battery overview UI for better mobile responsiveness and readability
- Feature: enhance battery price calculation by adjusting gap tolerances and improving event handling
- Feature: implement inventory valuation for dynamic battery price calculation and enhance UI for better clarity
- Fix: correct import statement for BatteryPriceHandler in battery_interface.py
- Feat: add sanitization step for Docker tag reference name in workflow
- Feat: enhance battery overview to reflect dynamic price calculation status and improve UI responsiveness
Closes [#186](https://github.com/ohAnd/EOS_connect/pull/186)

**Version 0.2.29.213** published on 2025-12-20
- Feature: add dynamic battery energy price from Home-Assistant/OpenHAB - adds support for price_euro_per_wh_sensor to dynamically fetch battery price
Closes [#172](https://github.com/ohAnd/EOS_connect/pull/172)
- Refactor: update battery price configuration and unify data fetching methods
- Add defensive handling for price of stored energy in EVOptBackend

**Version 0.2.29.209** published on 2025-12-20
- Refactor charge demand calculations in BaseControl to use optimization_max_charge_power_w for consistent value conversion - fixes evopt lädt zu wenig/langsam
Fixes [#167](https://github.com/ohAnd/EOS_connect/issues/167)
- Enhance clipboard functionality in BugReportManager for improved iOS compatibility and user experience - fixes Copy to clipboard funktioniert nicht
Fixes [#180](https://github.com/ohAnd/EOS_connect/issues/180)
- Enhance error handling in EVOptBackend for response validation and initial SOC clamping
- Improve error handling in OptimizationScheduler and PvInterface for robustness against None values and API errors - closes [#178](https://github.com/ohAnd/EOS_connect/issues/178) [FIX] catch more exceptions in main loop

**Version 0.2.29.208** published on 2025-12-15
- Enhance discharge state handling by introducing effective discharge logic and updating related MQTT topics to reflect final states after overrides - fixes Missing State in HA for Allow Discharge EVCC
Fixes [#175](https://github.com/ohAnd/EOS_connect/issues/175)
- Implement dynamic max charge power based on charging curve configuration in get_pv_akku_data function - fixes part 2 of evopt lädt zu wenig/langsam
Fixes [#167](https://github.com/ohAnd/EOS_connect/issues/167)

**Version 0.2.29.207** published on 2025-12-14
- Fix AC charge power calculation during override in get_current_ac_charge_demand method - fixes Override Charge funktioniert nicht mehr unter EOS Connect develop
Fixes [#173](https://github.com/ohAnd/EOS_connect/issues/173)

**Version 0.2.29.202** published on 2025-12-07
- Add charge rate limiting for AC and DC in change_control_state function - fixes Max grid charge rate wrong calculation
Fixes [#171](https://github.com/ohAnd/EOS_connect/issues/171)

**Version 0.2.29.198** published on 2025-12-02
- Limit AC charge power to the maximum battery charge capacity in get_current_ac_charge_demand()
- Add battery charge max settings to AC charge demand tests for accurate power simulation - touches [#167](https://github.com/ohAnd/EOS_connect/issues/167)

**Version 0.2.29.196** published on 2025-11-30
- Refactor AC charge demand handling to use get_needed_ac_charge_power() for MQTT updates and add comprehensive tests for AC charge demand conversion - fixes evopt lädt zu wenig/langsam
Fixes [#167](https://github.com/ohAnd/EOS_connect/issues/167)

**Version 0.2.28.194** published on 2025-11-22
- Refactor FroniusWRV2 inverter data fetching to improve error handling and add unit tests for monitoring functionality

**Version 0.2.28.193** published on 2025-11-16
- Refactor EOS version handling and add unit tests for EOSBackend class - fixes 422 Client Error: Unprocessable Entity for url: http://eos:8503/optimize?start_hour=9 Fixes [#158](https://github.com/ohAnd/EOS_connect/issues/158)
- Refactor temperature forecast handling in PvInterface to use default values and clean up commented code - fixes [#154](https://github.com/ohAnd/EOS_connect/issues/154) - PV Forecats from evcc but I get [PV-IF] Akkudoktor API error for temperature: HTTPSConnectionPool

**Version 0.2.28.192** published on 2025-11-16
- Update port configuration logic to default to 8081 in HA addon mode
- Fix: Enable Docker port mapping by removing host_network mode
  - Removes host_network: true to allow port mapping configuration
  - Removes eos_connect_web_port from addon UI options (use ports: section instead)
  - Retains schema for backward compatibility with local installations
  - Fixes issue [#144](https://github.com/ohAnd/EOS_connect/issues/144): 404 in home assistant UI

**Version 0.2.28.191** published on 2025-11-15
- Add fallback for avg_runtime and error handling in calculate_next_run_time method
- Update discharge_allowed mapping to convert values to binary representation
- HA addon specific - fixed external port config for addon - fixes https://github.com/ohAnd/EOS_connect/issues/144

**Version 0.2.28.190** published on 2025-11-12
- Refactor chart data processing to ensure consistent use of server timestamp for current slot calculations
- Adjust update interval logic for Solcast based on configuration length - fixes Solcast, rate limit exceeded Fixes [#151](https://github.com/ohAnd/EOS_connect/issues/151)
- Enhance load profile calculation to handle cases with zero values, ensuring accurate averaging and data integrity - fix load profile at 50% if two weeks before have no historical data Fixes [#156](https://github.com/ohAnd/EOS_connect/issues/156)

**Version 0.2.28.189** published on 2025-11-12
- Refactor battery price calculation to remove unnecessary division and update schedule manager to use hourly sums for AC charge transformation

**Version 0.2.28.188** published on 2025-11-11
- HA addon specific - added port config for addon - fixes https://github.com/ohAnd/EOS_connect/issues/144
- Enhance EVOpt response handling with detailed array length specifications and improved processing logic for control and result arrays. Update methods to ensure correct sizing and padding based on time frame, and extract battery parameters more robustly.
- Fix AC charge value calculation for quarterly slots in ChartManager to ensure correct power distribution.
- Update PV Forecast Configuration section in CONFIG_README.md to clarify sources and parameters
- Increase retry parameters in PV forecast request to enhance error handling and data retrieval reliability.
- Fix lambda function in test_api_error_triggers_fallback to correctly handle additional arguments in retry request

**Version 0.2.28.186** published on 2025-11-09
- Update EOS version checks to include 0.2.0+dev for configuration handling
- Refactor control data handling in optimize method to use current step index instead of hour, improving accuracy for AC and DC charge demands and discharge allowance logging.

**Version 0.2.28.185** published on 2025-11-09
- Enhance time frame configuration with validation and fallback. Add type checking for time_frame and improve logging for invalid configurations.

**Version 0.2.28.184** published on 2025-11-09
- Refactor EVOptBackend to correct variable names for request and response handling, ensuring consistency in transformation methods and improving debug file outputs.
- Enhance ScheduleManager to transform ac_charge and discharge_allowed to hourly values, improving data accuracy for schedule display.
- Refactor ChartManager to improve label time calculation for hourly intervals and enhance discharge data handling based on time frame settings.
- Enhance showMainMenu and showInfoMenu to include backend and granularity parameters, improving information display for users.
- Enhance battery and schedule managers to support conversion of 15-min interval data to hourly averages, improving data accuracy and UI updates. Update setBatteryChargingData to accept data_controls for better handling of charging data.

**Version 0.2.28.183** published on 2025-11-08
- Enhance LoadInterface to extend energy calculation for incomplete intervals and update related tests for accurate load profile generation
- Enhance EVOptBackend to support dynamic time frame base for load and price series calculations, accommodating both hourly and 15-minute intervals.
- Enhance chart and statistics management to support dynamic time frame base for data processing, including 15-minute and hourly intervals, and update related calculations and display logic.
- Enhance configuration and documentation to support new time frame settings for optimization cycles, allowing 15-minute and hourly intervals. Update related logic in the ConfigManager and EOS connection handling. (currently only with EVopt as backend)

**Version 0.2.28.182** published on 2025-11-07
- Fix energy conversion calculation in PvInterface to correctly convert kW to Wh for 30-minute periods - fix Solcast forecast for yield way too high Fixes [#149](https://github.com/ohAnd/EOS_connect/issues/149)
- Enhance PvInterface to support dynamic time frame base for PV forecasts and adjust related tests
- Enhance PriceInterface to support dynamic time frame base for price retrieval and update related tests for hourly and 15-minute aggregations
- Enhance LoadInterface to support dynamic time frame base for load profile calculations and update related tests

**Version 0.2.28.181** published on 2025-11-02
- Refactor PvInterface configuration validation and enhance Solcast data handling in tests
- Update CONFIG_README and pv_interface.py for clarity on configuration parameters and source requirements - fix Solcast forecast for yield way too high Fixes [#149](https://github.com/ohAnd/EOS_connect/issues/149)

**Version 0.2.25.174** published on 2025-11-01
- bugreport - fix: show current version - refactor: clean up whitespace and improve readability in BugReportManager methods
- refactor: rename EVCCOptBackend to EVOptBackend and update related transformation methods
- refactor: adjust forecast calculations for EVopt source based on current time
- refactor: adjust background opacity of experimental banner in index.html

**Version 0.2.25.173** published on 2025-11-01
- fix: comment out debug logging for needed AC charge power calculation
- refactor: enhance MQTT control command handling and add SOC limit management incl. via MQTT
- refactor: update configuration for EOS and EVopt sources, including time frame base adjustments - breaking change in config evcc_opt -> evopt

**Version 0.2.25.172** published on 2025-10-31
- fix: enhance Docker workflows to support multi-platform builds and QEMU setup
- fix: update BaseControl to include time frame base and calculate needed AC charge power

**Version 0.2.25.171** published on 2025-10-30
- fix: update default azimuth, tilt, power, and inverter settings in PvInterface configuration for solcast, evcc
- fix: enhance EOS version handling and configuration validation for version 0.1.0+dev - incl. automatic config update if needed

**Version 0.2.25.170** published on 2025-10-30
- feat: enhance PV configuration handling with default values for azimuth and tilt, and improve horizon parameter checks - fix PV: All options seem to be required, despite not using akkudoktor Fixes [#135](https://github.com/ohAnd/EOS_connect/issues/135)
- fix: update references from EVCC Opt to EVopt across documentation and codebase
- Renaming EVCCOptBackend to EVOptBackend + fix grid charge calculation for fulfilling EOS api and get right target value

**Version 0.2.25.166** published on 2025-10-29
- EXPERIMENTAL: Evcc opt wrapper ([#138](https://github.com/ohAnd/EOS_connect/issues/138))
  - first working draft of second source for optimization - evcc opt
  - feat: update README and configuration for EOS server source and port settings - fixes eos intrerface tests
  - feat: update README and UI to support evcc optimization backend and display experimental mode banner
  - refactor: remove hardcoded base URL for EVCC optimization request
  - feat: Add OptimizationInterface for backend optimization management
    - Introduced OptimizationInterface class to serve as an abstraction layer for interacting with EOS and EVCC Opt optimization backends.
    - Implemented methods for optimization, control data examination, and scheduling management.
    - Added functionality to calculate the next optimal run time and retrieve EOS version from the backend.
    - Created unit tests for OptimizationInterface, covering backend selection, response handling, and error management.
    - Included a dummy backend for testing integration without actual backend dependencies.
    - refactor: remove obsolete test module for EosInterface scheduling algorithm

**Version 0.2.25.164** published on 2025-10-27
- feat: enhance historical data processing to include attributes and unit conversion for HA source - found by @WolfImBusch

**Version 0.2.25.163** published on 2025-10-27
- Add Strømligning.dk price provider ([#126](https://github.com/ohAnd/EOS_connect/issues/126)) - implements [#123](https://github.com/ohAnd/EOS_connect/issues/123) - thanks to @LordMike
  - feat: add Stromligning price provider
  - feat: extend stromligning price window by using their forecast API
  - Update price interface for stromligning as per discussion
  - Tweak the docs
  - Handle some pylint issues
- fix: [#122](https://github.com/ohAnd/EOS_connect/issues/122) set all evcc states to avoid discharge ([#134](https://github.com/ohAnd/EOS_connect/issues/134)) - fixes [#122](https://github.com/ohAnd/EOS_connect/issues/122)
  - fix: [#66](https://github.com/ohAnd/EOS_connect/issues/66) set all evcc states to avoid discharge
  - fix: enhance MQTT value and command templates for better state handling

**Version 0.2.25.158** published on 2025-10-27
- fix: remove currency symbol from in/out text display in schedule
- update EVCC charging modes in connection with EOS demands
- Introduced a new color constant for "Charge From Grid During E-Car Fast Charge" in `constants.js`.
- Updated the schedule display logic in `schedule.js` to include the new charging mode.
- Improved logging format in `pv_interface.py` for better readability.
- feat: add 'Charge from Grid EVCC FAST' option to MQTT command templates - touches Haus-Batterie wird nicht gesperrt, sofern evcc mode = "PV" und Ladeplan aktiv touches [#66](https://github.com/ohAnd/EOS_connect/issues/66)


**Version 0.2.25.153** published on 2025-10-25
- Implement currency symbols from price provider ([#129](https://github.com/ohAnd/EOS_connect/issues/129)) thanks to @LordMike
  - * feat: expose currency for chosen price provider such that ui sees it
  - * bugfix: currency ui symbol
  - * refactor localization for a centrilzed structure

**Version 0.2.25.151** published on 2025-10-25
- fix: enhance data validation by checking for 'unknown' state in energy data
- fix: add DST change detection and adjust EMS data retrieval accordingly - preperation for full EOS DST change capability - fixes Null values lead to crash Fixes [#130](https://github.com/ohAnd/EOS_connect/issues/130)
- fix: implement last control data tracking for optimized charging decisions - fixes Log file flooded with 'WARNING [Main] EOS requested AC charging (0.75) but battery SoC (100.0%) at/above maximum (100%) - overriding to 0' Fixes [#131](https://github.com/ohAnd/EOS_connect/issues/131)

**Version 0.2.25.145** published on 2025-10-20
- fix: update API version to 0.0.2 and enhance logging for EVCC charging state transitions
- fix: improve grid charge power handling and logging in ControlsManager - fix 0.2.24: After setting override, I cannot disable override or change it, from the UI Fixes [#119](https://github.com/ohAnd/EOS_connect/issues/119)
- fix: update expense and income color representation to use 'lightgray' for better visibility
- fix: update expense and income color representation to improve visibility thresholds
- chore: update version prefix in workflow and version file to 0.2.25 - adjust SOC color representation in schedule manager

**Version 0.2.25.144-fix1** published on 2025-10-19
- fix HAaddon - src missing
- feat: implement retry logic for HTTP requests in LoadInterface and add unit tests
- style: improve CSS formatting and enhance font size scaling for better responsiveness
- feat: update schedule display to include SOC and improve expense/income representation
- fix: improve logging for charge power limitation in FroniusWRV2 class
- feat: add planActive state and update charging mode logic in EVCC interface - fix Haus-Batterie wird nicht gesperrt, sofern evcc mode = "PV" und Ladeplan aktiv Fixes [#66](https://github.com/ohAnd/EOS_connect/issues/66)
- chore: update version prefix in workflow and version file to 0.2.25 - adjust SOC color representation in schedule manager
- fix: update API version to 0.0.2 and enhance logging for EVCC charging state transitions

**Version 0.2.01.138** published on 2025-10-14
- feat: refactor API request handling in PvInterface for improved error management and retry logic
- feat: add testing workflows for Docker builds and implement unit tests for PvInterface error handling and retry logic
- feat: improve scheduling algorithm in EosInterface and add comprehensive unit tests
- fix: correct conditional checks for SOC data source selection and ensure proper capacity calculation - fix ERROR [BATTERY-IF] source currently not supported. Using default start SOC = 5%. Fixes [#111](https://github.com/ohAnd/EOS_connect/issues/111)

**Version 0.2.01.136** published on 2025-10-11
- feat: enhance error logging in LoadInterface and improve SOC error handling in BatteryInterface
- feat: aggregate 15-min intervals to hourly Wh in __get_pv_forecast_evcc_api for improved accuracy - closes [#108](https://github.com/ohAnd/EOS_connect/issues/108) - thanks to @forouher

**Version 0.2.01.135** published on 2025-10-10
- feat: update logging.js for improved functionality and performance
- feat: add SOC failure handling and reset logic in BatteryInterface for improved reliability

**Version 0.2.01.134** published on 2025-10-09
- feat: enhance optimization scheduling logic to support first run alignment and improve quarter-hour synchronization
- feat: implement background price update service in PriceInterface for improved data retrieval - touches [#45](https://github.com/ohAnd/EOS_connect/issues/45)

**Version 0.2.01.133** published on 2025-10-08
- feat: add override modes to test scenarios and update HTML for selection
- feat: enhance override menu with better order for duration selection and grid charge power controls - touches [#105](https://github.com/ohAnd/EOS_connect/issues/105)
- feat: add fixed price adder and relative price multiplier to price calculations for akkudoktor/ default price source - fix Excluded taxes and grid fees lead to wrong optimization - Fixes [#88](https://github.com/ohAnd/EOS_connect/issues/88) and Modul 3 Prices - TOU - static/ dynamic prices - grid fees
touches [#51](https://github.com/ohAnd/EOS_connect/issues/51)
- feat: add fixed price adder and relative price multiplier to configuration readme for default price source
- feat: update bug report manager to use EOS_connect repository for bug reports
- feat: refactor optimization scheduler and control logic for improved state management and runtime calculations -  Real-Time Price Response with EOS Connect: Supporting 15-Minute Intervals (and timed executions) touches [#104](https://github.com/ohAnd/EOS_connect/issues/104)

**Version 0.2.01.132** published on 2025-10-05
- refactor: update test mode handling and improve variable naming in data fetching methods
- fix: correct max charge power retrieval in schedule manager
- style: comment out console logs in menu notifications

**Version 0.2.01.131** published on 2025-10-05
- refactor: improve code formatting and enhance timestamp handling in MemoryLogHandler
- feat: clickable links and log [Main] with color in web logger
- feat: web logger adding search filter
- feat: create generated bug report for github issue
- fix: correct condition for determining current mode at hour in showSchedule

**Version 0.2.01.130** published on 2025-10-05
- fix: web api pathes for logger to align also with HA addon

**Version 0.2.01.129** published on 2025-10-04
- fix: improve error messages and refactor variable names for clarity in PvInterface
- fix: rename timezone parameter to tz_name for consistency and clarity
- feat: implement in-memory logging handler with API endpoints for log retrieval and management
- full refactoring of UI backend + integration of ui log viewer
- fix: update logging prefixes for consistency and clarity across API and control modules
- feat: introduce web ui system log view with several filters and alert dashboard incl. notification via menu and menu entries
- fix: update showSchedule function to include data_controls parameter for enhanced schedule management
- fix: conditions in evcc state overrides
- fix: adjust font sizes for mobile responsiveness in main and full-screen overlays
- feat: implement full-screen override controls menu and enhance UI interactions + new info popup
- feat: add EOS Connect icons for control modes and update ControlsManager and ScheduleManager to utilize them
- fix: update logging.js for improved functionality and compatibility

**Version 0.1.24.124** published on 2025-10-03
- refactor: remove pvlib dependency and implement custom solar position and angle of incidence calculations
- fix: enhance temperature forecast retrieval with error handling and default fallback
- feat: add Solcast integration for high-precision solar forecasting and update configuration documentation - fix feature request: solcast data from home assistant Fixes [#100](https://github.com/ohAnd/EOS_connect/issues/100)
- fix: increase precision of hourly price calculations to 9 decimal places - fix smartenergy_at prices deviate Fixes [#98](https://github.com/ohAnd/EOS_connect/issues/98)

**Version 0.1.24.123** published on 2025-09-28
- fix: implement retry mechanism for price retrieval failures
- fix: enhance PV forecast retrieval with timezone-aware processing and error handling - fixing evcc change at 0.208.1 - touches [#89](https://github.com/ohAnd/EOS_connect/issues/89)
- fix: update datetime handling for historical energy data to use timezone-aware processing due to deprecated functions
- refactor: remove unused load profile creation methods and improve fallback logic for historical data - fix In EOS connect Grafik wird Load nicht angezeigt.
Fixes [#97](https://github.com/ohAnd/EOS_connect/issues/97)

**Version 0.1.24.122** published on 2025-09-27
- fix: improve error handling for missing solar forecast data in EVCC API
- fix: enhance logging for invalid sensor data processing in LoadInterface
- fix: improve error handling and logging for EVCC API forecast retrieval
- fix: enhance error handling and logging in PV forecast_solar retrieval
- fix: enhance error handling and logging for PV forecast akkudoktor and openmeteo lib retrieval
- fix: improve error handling and logging for EOS version retrieval and connection issues - close Connection problem Fixes [#72](https://github.com/ohAnd/EOS_connect/issues/72)
- docs: update installation instructions for EOS Connect and Home Assistant add-ons - touches [#72](https://github.com/ohAnd/EOS_connect/issues/72) Connection problem
- fix: disable debug logging for loadpoints and EVCC state fetching

**Version 0.1.23.120** published on 2025-09-21
- feat: update chart and battery data handling to use server timestamp for accurate hour labels
- feat: add safety check to prevent AC charging when battery SoC exceeds maximum limit (EOS bug workaround)
- feat: adapt displaying of grid/ ac charge data for wrong given eos values and add test endpoints for optimization request and response JSON files
- fix: correct comment for battery price unit in configuration
- fix: disable test mode by setting TEST_MODE to false
- feat: implement timezone handling for schedule display and update time labels to reflect server time

**Version 0.1.23.117** published on 2025-09-13
- feat: enhance MQTT connection handling with failure tracking and improved logging - touches [#91](https://github.com/ohAnd/EOS_connect/issues/91)

**Version 0.1.23.116** published on 2025-09-11
- feat: add EVCC support for PV forecasts and improve configuration documentation - fix [#89](https://github.com/ohAnd/EOS_connect/issues/89)

**Version 0.1.23.115** published on 2025-09-10
- feat: enhance SOC value handling in BatteryInterface for improved format detection - fix [#87](https://github.com/ohAnd/EOS_connect/issues/87) openHAB items with UoM throw an error

**Version 0.1.0.114** published on 2025-09-07
- feat: update Fronius GEN24 interfaces for enhanced authentication and backward compatibility - touches [#86](https://github.com/ohAnd/EOS_connect/issues/86)
- feat: enhance firmware detection and authentication handling in Fronius GEN24 V2 interface

**Version 0.1.0.113-fix1** published on 2025-09-06
- fix: update inverter type options to include fronius_gen24_v2 in config.yaml

**Version 0.1.0.113** published on 2025-09-06
- feat: add Fronius GEN24 V2 interface with enhanced authentication support
  - Implemented FroniusWRV2 class for improved authentication handling
  - Updated README and CONFIG_README to reflect new inverter type
  - Modified eos_connect.py to support both fronius_gen24 and fronius_gen24_v2
  - Enhanced error handling and logging for authentication issues
  - fixes [#86](https://github.com/ohAnd/EOS_connect/issues/86)

**Version 0.1.0.111** published on 2025-08-20
- fix:
    - feat: add PortInterface for managing port availability and conflicts in EOS Connect web server - fixes [#83](https://github.com/ohAnd/EOS_connect/issues/83) EOS Connect starting and immediatly shuts down again in Home Assistant
    - fix: enforce Python version requirement to 3.11 or higher

**Version 0.1.0.109** published on 2025-08-03
- doc:
    - docs: enhance load sensor requirements and configuration details for improved clarity - touches [#78](https://github.com/ohAnd/EOS_connect/issues/78) Load Sensor Fehlende Daten

**Version 0.1.0.108** published on 2025-07-30
- feat:
    - add EVCC version handling and improve API response parsing - in advance to https://github.com/evcc-io/evcc/pull/22299
- doc:
    - update electricity price configuration with important notes on tax/fee basis - fix [#76](https://github.com/ohAnd/EOS_connect/issues/76)

**Version 0.1.0.106** published on 2025-07-22
- feat:
    - enhance EvccInterface with default state handling and improved error resilience

**Version 0.1.0.105** published on 2025-07-18
- fix:
    - fix: correct key for ambient temperature in inverter data retrieval
- doc:
    - enhance dynamic charging curve functionality for battery management

**Version 0.1.0.103** published on 2025-07-06
- feature:
    - [feat] enable/disable charging curve - based on discussion with @WolfImBusch

**Version 0.1.0.102-fix2** published on 2025-07-04
- fix:
    - change max configurable value in HA addon for inverter max_grid_charge_rate and max_pv_charge_rate - [#74](https://github.com/ohAnd/EOS_connect/issues/74)
- org:
    - add building of armhf/ armv7 / i386 - until finally deprecated - https://www.home-assistant.io/blog/2025/06/11/release-20256/#deprecating-installation-methods-and-32-bit-architectures


**Version 0.1.0.102** published on 2025-06-28
- orj:
    - Update README.md with enhanced features and quick start guide; add flow diagram and updated screenshot
**Version 0.1.0.99** published on 2025-06-26
- feat: 
    - Merge pull request [#62](https://github.com/ohAnd/EOS_connect/issues/62) from paule96/make_errors_with_more_conent. Make errors with more content and make it possible in debug mode to replay request.

**Version 0.1.0.97** published on 2025-06-26
- org:
    - adjust initialization wait time for interfaces based on pv_forecast entries
- fix:
    - fix: shift in akkudoktor forecast by 1 hour over the day
    - fix: extend data for openmeteo lib for the whole current day
    - fix: extend error recognition for openmeteo lib integration fix [#68](https://github.com/ohAnd/EOS_connect/issues/68) OpenMeteo forecast failing with many forecast entries

**Version 0.1.0.94** published on 2025-06-25
- org:
    - docs: update configuration hints for load parameters to clarify optional settings - fix  [#60](https://github.com/ohAnd/EOS_connect/issues/60) CONFIG_README.md: Note and/or corrections
    - docs: add hints for access token usage in load and battery configurations - closes [#61](https://github.com/ohAnd/EOS_connect/issues/61) - Request failed while fetching battery SOC: 403 Client Error: Forbidden for url: and others
    - removed building of armhf/ armv7 / i386 - deprecated - https://www.home-assistant.io/blog/2025/06/11/release-20256/#deprecating-installation-methods-and-32-bit-architectures

**Version 0.1.0.92** published on 2025-06-23
- Features:
    - feat: enhance PV forecast options and configuration, adding Open-Meteo sources and timezone support - fix [#63](https://github.com/ohAnd/EOS_connect/issues/63) Akkudoktor forecast Server not available, got error 422
    - feat: add OpenMeteo Lib forecast integration and refactor forecast retrieval logic for second openmeteo option 'openmeteo'=lib and 'openmeteo_local' with local model calculation
- Fixes: 
    - fix: correct 'horizont' to 'horizon' in configuration and update related logging
    - fix: correct 'horizont' to 'horizon' in configuration (breakabale change!) and updated config description for new solar forecast sources

**Version 0.1.0.87-fix2** published on 2025-06-22
- Fixes:
    - HA addon: missing dependency for pvlib building for image generation

**Version 0.1.0.87-fix1** published on 2025-06-22
- Fixes:
    - HA addon: missing dependency for pvlib for image generation

**Version 0.1.0.87** published on 2025-06-22
- Features:
    - feat: enhance PV interface to support multiple forecast sources and improve error handling - step 1 for 'Akkudoktor forecast Server not available, got error 422' #63
- Fixes:
    - fix: correct 'horizont' to 'horizon' in configuration (breakabale change!) and updated config description for new solar forecast sources

**Version 0.1.0.85** published on 2025-06-18
- org:
    - refactoring of pv interface - prep for additional sources of solar forecast

**Version 0.1.0.84** published on 2025-06-17
  - Features:
    - feat: add default PV and temperature forecast to use at request errors and improve error handling in price interface - small workaorund for akkudoktor api outage

**Version 0.1.0.83** published on 2025-06-10
- Features:
    - feat: enhance EVCC interface and web display for multiple vehicle support - fix  [#57](https://github.com/ohAnd/EOS_connect/issues/57) second load point from evcc
- Fixes:
    - fix: remove unnecessary punctuation in CONFIG_README for clarity - fix [#60](https://github.com/ohAnd/EOS_connect/issues/60) CONFIG_README.md: Note and/or corrections

**Version 0.1.0.81** published on 2025-06-09
- Fixes:
    - fix: update CONFIG_README with enhanced configuration sections and clearer usage hints
    - fix: enhance EVCC configuration handling with improved URL validation and logging

**Version 0.1.0.80** published on 2025-06-08
- Fixes: 
    - fix: update CONFIG_README with hint on configuration errors and comment out debug logs in PriceInterface - fix Allow in the parsing of the yaml that optional properties can left empty or not mentioned [#52](https://github.com/ohAnd/EOS_connect/issues/52)
    - fix: enhance MQTT connection handling with error logging and status updates - reference Allow in the parsing of the yaml that optional properties can left empty or not mentioned [#52](https://github.com/ohAnd/EOS_connect/issues/52)
    - fix: add configuration validation in EvccInterface class to ensure valid URL and server reachability
    - fix: improve code readability and add configuration validation in PriceInterface class - references Allow in the parsing of the yaml that optional properties can left empty or not mentioned [#52](https://github.com/ohAnd/EOS_connect/issues/52)
    - fix: enhance configuration validation in LoadInterface class - reference Allow in the parsing of the yaml that optional properties can left empty or not mentioned [#52](https://github.com/ohAnd/EOS_connect/issues/52)

**Version 0.1.0.78-fix1** published on 2025-06-07
- Fixes: workaround for HA addon config bug for optional parameters - default is now set to "" (empty string) to avoid to fill up with 'null'

**Version 0.1.0.78** published on 2025-06-01
- fix: use get method for additional load configuration to provide default values - part of [#52](https://github.com/ohAnd/EOS_connect/issues/52)
- fix: update configuration key for feed-in tariff price to improve clarity - fix [#53](https://github.com/ohAnd/EOS_connect/issues/53)
- fix: update fixed_24h_array format in configuration to remove brackets and improve clarity

**Version 0.1.0.76** published on 2025-05-26
- Fix: HA addon config for fixed_24h_array - input as string (fixed_24h_array: 10.25, 15.2, ... without brackets) - direct array not supported

**Version 0.1.0.75** published on 2025-05-25
- Features:
  - feat: add fixed 24-hour price configuration and update price interface handling - step 1 of [#51 Modul 3 Prices - TOU - static/ dynamic prices - grid fees](https://github.com/ohAnd/EOS_connect/issues/51)
  
**Version 0.1.0.74** published on 2025-05-25
- Features:
  - feat: enhance load management with additional load configurations and UI updates - touches #34 (Add other Loads (Heat pumps, Dishwasher, Washing machine))
  - feat: small points approaching #52 (regarding Allow in the parsing of the yaml that optional properties can left empty or not mentioned)

**Version 0.1.0.72** published on 2025-05-21
- Features:
  - feat: add support for smartenergy.at as a price source and implement price retrieval logic - closes #47
- Other Changes
  - refactor: update callback assignments for interfaces to improve clarity and avoid concurrent calls at startup

**Version 0.1.0.71** published on 2025-05-19
- Fix: refactor: update callback assignments for interfaces to improve clarity and avoid concurrent calls at startup

**Version 0.1.0.70** published on 2025-05-18
- Features:
  - implements the evcc external battery control to integrate the control of all evcc known inverter/ battery systems

**Version 0.1.0.67** published on 2025-05-16
- Fixes
  - Refactor change_control_state function and remove commented-out code in EosInterface

**Version 0.1.0.66** published on 2025-05-14
- Features:
  - feature: - closes #38 openHAB: Extension of the load data range to a configurable value between 2 days and 2 weeks - refactoring of load interface to have same result for openhab and homeassistant source
  - Enhance logging for zero energy readings in LoadInterface

- Fixes
  - Remove commented-out logic for skipping zero energy readings in LoadInterface - homeassistant
  - Remove commented-out logic for skipping zero energy readings in LoadInterface - openhab

**Version 0.1.0.60-fix1** published on 2025-05-13
- Fixes
  - fix: config schema for price_euro_per_wh_accu

**Version 0.1.0.60** published on 2025-05-13
- Features
  - Enhance Fronius Inverter Interface and MQTT Integration new method fetch_inverter_data to retrieve real-time inverter data, including various temperature readings and fan control percentages.
  - Updated the MQTT interface to include new sensors for inverter temperature, AC module temperature, DC module temperature, battery module temperature, and fan control metrics.
  - Improved logging messages for better debugging and tracking of inverter operations.
- Fixes
  - fix: config schema for price_euro_per_wh_accu

**Version 0.1.0.59** published on 2025-05-13
- Fixes
  - fix: adjust energy comparison logic to allow equal values for car and load energy - fixes #39 Error Load smaller then car load, if both values are 0.0 Wh

**Version 0.1.0.58-fix1** published on 2025-05-13
- Fixes
  - fix: config also for HA addon

**Version 0.1.0.58** published on 2025-05-13
- Features
  - feat: add price configuration for battery in €/Wh and update related logic

**Version 0.1.0.56** published on 2025-05-06
- Features
  - feat: update max charge power handling to event based by soc changes

**Version 0.1.0.55** published on 2025-05-04
- Features
  - no specific
- Fixes
  - fix: removed max car load detection - car load has to be in watts
- Other Changes
  - no specific

**Version 0.1.0.54** published on 2025-05-04
- Features
  - feat: implement MQTT control command handling and update base control modes
- Fixes
  - no specific
- Other Changes
  - no specific

**Version 0.1.0.53** published on 2025-05-04
- Features
  - no specific
- Fixes
  - fix: update fetch URL for mode override control to use relative path - fixes HA ingress integration
- Other Changes
  - no specific

**Version 0.1.0.52** published on 2025-05-03
- Features
  - feat: refine C-rate calculation for dynamic maximum charge power with improved thresholds and rounding
  - feat: add dynamic maximum charge power to MQTT integration and reduce dyn max charge to 10 watts steps
- Fixes
  - fix: update dynamic maximum charge power display to show two decimal places
- Other Changes
  - no specific
  
**Version 0.1.0.51** published on 2025-05-02
- Features
  - feat: dyn max charge power also for DC; enhance BaseControl for DC charge demand tracking; modify UI label for charge power
  - feat: enhance dynamic charge power calculation with minimum threshold and decay function incl. c-rate
- Fixes
  - no specific
- Other Changes
  - docs: Update README and CONFIG_README for clarity and feature enhancements

**Version 0.1.13** published on 2025-04-30
- Features
  - feat: Implement mode override functionality and enhance UI for control management (-> current controls - click icon on the right)
- Fixes
  - fix: correction of unplausible car load vs. main load
- Other Changes
  - no specific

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
    - feature: add several detail data for direct visibility + update layout and font sizes for better readability in dashboard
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
    - improving dashboard especially for mobile view and usual screen sizes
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
