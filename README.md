# SolarWatch 0.1.2

Current space weather, alongside your SDR# receiver. SolarWatch uses a compact Studio-style panel with an expandable details window. The installed version, **0.1.2.0**, appears in both views.

## Install

1. Close SDR#.
2. Extract the install ZIP into your SDR# folder. Keep its `Plugins/SDRSharp.SolarWatch/` folder structure.
3. Start SDR# and open **Plugins → Utilities → SolarWatch**.

Keep one copy of `SDRSharp.SolarWatch.dll`, in its plugin folder. Remove older duplicate copies from the SDR# root or other plugin folders before restarting. No `Plugins.xml` entry is required.

Built for the .NET 10 SDR# v1922 plugin interface. The DLL is AnyCPU and has no bundled native dependencies. Native runtime verification and any compatibility limits are recorded in `VALIDATION.md`; an untested architecture or older beta is not implied to be verified.

## Compact panel and details

The power button enables or pauses background monitoring. **Refresh** checks immediately. **Details** opens a separate window; **Hide** or its close button hides that window while monitoring continues. SDR# controls where you dock or stack the compact panel.

Values are displayed directly on the tiles, without inset text boxes. Larger type adapts to the available width; readings remain selectable/copyable. Units stay to the right and observation times below.

Version 0.1.2 fixes clipped values at intermediate dock widths. It reserves unit space before fitting the number, uses the textbox's native width and text height, and refits immediately on layout changes—even while a value is selected for copying. Narrow tiles use compact UTC/date labels; hover for the full timestamp. A horizontal strip falls back to side layout below 420 pixels so the image cannot crowd out its values.

In **Display**, choose which readings appear on the compact panel and select Auto, Side panel or Horizontal strip. Auto adapts to the dock width. Available readings are:

- Estimated ongoing three-hour planetary **Kp**.
- Interplanetary magnetic field **Bz in GSM coordinates**, in nT.
- **Solar wind** speed, in km/s.
- **F10.7 solar flux**, in solar flux units (sfu).
- Estimated daily planetary **Ap**, including a provisional partial-day value when NOAA provides one.
- Daily **SWPC/SESC sunspot number**.
- Last reported **flare peak class**, with its peak observation time.

Hover a reading for its observation time, age and source notes. Daily figures identify the observation day rather than inventing an exact measurement time. OLD flags delayed observations; failed checks retain the last valid data. The Overview shows source-check results and a six-hour Bz history; gaps longer than five minutes are not connected.

The status strip uses NOAA's current **G** geomagnetic, **R** radio-blackout and **S** radiation-storm scales. Full details show all three. An X-class flare is a separate measurement. **Alerts & events** lists issued bulletins and forecasts separately; an old bulletin or future watch does not establish a current storm. Select a bulletin to read its full text.

## Solar images

Open the **Solar image** tab to see the current image, whether or not imagery is enabled on the docked panel. Its wavelength selector offers **94, 131, 171, 195, 284 or 304 Å**; **195 Å** is the default. The Display wavelength selector stays synchronized.

**Display → Show solar image on docked panel** controls only the compact/docked image. Leave it off if you want the metrics alone while retaining access to the full solar image. Image updates run while that tab is visible or the docked image is enabled; otherwise image polling pauses. Pausing global monitoring leaves a cached image available if one was received.

The timestamp is NOAA's actual capture interval, read from the timestamped image filename, rather than its download time. Current images require an internet connection.

## Refresh and saved preferences

Numeric data and bulletins are checked every **60 seconds**. Enabled SUVI manifests are checked on the same cycle; an unchanged image is reused. The larger Bz-history feed is checked every 15 minutes, with current Bz observations added between downloads. Refresh also requests that history immediately. Conditional requests reuse unchanged resources when NOAA supports them. No overlapping refresh cycles are launched.

The observation time remains primary: checking again does not make an unchanged measurement newer. The latest check is shown separately. Pausing monitoring leaves cached readings visible. Preferences and the details-window position are saved in SDR# settings on normal exit.

SolarWatch always shows **current global conditions**, including during IQ playback. It does not retrieve historical solar conditions for the date of a recording. It does not change tuning, receiver source, bandwidth or audio, and does not register signal-processing hooks.

## Data and privacy

Public HTTPS data and imagery come from [NOAA's Space Weather Prediction Center](https://www.spaceweather.gov/content/data-access). No account, application key or personal location is needed. Requests go to `services.swpc.noaa.gov` and include a SolarWatch version identifier. NOAA receives the normal network information associated with an HTTPS connection. No analytics or log uploads are included.

Data availability and publication intervals depend on NOAA. See [NOAA's scale definitions](https://www.spaceweather.gov/noaa-scales-explanation) and [SUVI product documentation](https://www.spaceweather.gov/products/goes-solar-ultraviolet-imager-suvi).

## Build from source

Use the Airspy VDK and .NET 10 SDK on Windows. Place this project next to the VDK `lib` directory, following the VDK's setup instructions to create its private `sdrsharp` runtime folder. Run `dotnet build SDRSharp.SolarWatch.csproj -c Release`. The unchanged VDK deployment target copies the plugin into that project's private runtime. SDR# and the VDK reference assemblies are not included in this package.
