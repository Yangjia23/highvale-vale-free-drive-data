# Highvale (Vale Free Drive) — 24-Car Physics, 11 Raven Valley Coordinates & WebGL 2 Dataset

An open, MIT-licensed JSON reference dataset for **HIGHVALE v1.1** (also widely played as **[Vale Free Drive](https://highvalegame.com/vale-free-drive)**), the Three.js and WebGL 2 open-world 3D browser driving sandbox created by **Morax Hub**.

> Want to test the builds live in your browser instead of parsing JSON? Launch the full 24-car open world at **[Highvale Game](https://highvalegame.com/)**, switch between the **[69 MB Lite vs. 180 MB Full Vale Free Drive stage](https://highvalegame.com/vale-free-drive)**, compare vehicle tiers on the **[Highvale Fastest Cars & 350 km/h Top Speed Benchmarks](https://highvalegame.com/fastest-cars)**, or run GPU diagnostics with the **[WebGL 2 Black Screen & FPS Fix Guide](https://highvalegame.com/webgl-fix)**.

---

## 1. Dual-Build WebGL 2 Architecture: 69 MB Lite vs. 180 MB Full (`data/weather-webgl-profiles.json`)

Shipping a multi-hundred-megabyte Three.js open world directly in mobile and desktop browsers requires balancing asset fidelity against cold-download patience and GPU memory ceilings:

| Runtime Build | Asset Payload | Vehicles | Map Scope | Shader Compile | Target Hardware & Network |
| :--- | :---: | :---: | :--- | :---: | :--- |
| **Full v1.1 (`full_180mb`)** | **~180 MB** | **24 cars** (all with `Shift` nitro) | Full **Raven Valley** (11 fast-travel depots + 9×9 city grid) | 5–15 s | Desktop browsers, 6 GB+ RAM mobile on Wi-Fi |
| **Lite Demo (`lite_69mb`)** | **~69 MB** | **3 cars** | Compact damp forest valley | 3–8 s | 4 GB RAM Android/iOS, Chromebooks, 4G mobile data |

### Memory-Safe WebGL 2 Context Swap Pattern

When switching between a 180 MB and a 69 MB WebGL 2 bundle inside an embedded stage, assigning a new cross-origin URL directly can briefly overlap two live WebGL contexts and evict the tab on 4 GB mobile devices. Tearing down through `about:blank` first releases GPU textures cleanly:

```js
/**
 * Swap between 180MB Full and 69MB Lite WebGL 2 builds without stacking GPU contexts.
 * @param {HTMLIFrameElement} stageIframe
 * @param {"full" | "lite"} targetMode
 */
export function swapWebGLBuild(stageIframe, targetMode) {
  const nextUrl =
    targetMode === "lite"
      ? stageIframe.dataset.liteSrc
      : stageIframe.dataset.fullSrc;

  if (!nextUrl) return;
  stageIframe.src = "about:blank";
  setTimeout(() => {
    stageIframe.src = nextUrl;
    stageIframe.focus();
  }, 60);
}
```

---

## 2. All 11 Raven Valley Fast-Travel Coordinates (`data/locations.json`)

Verified from `src/atlas.js` (`1:1` meter scale, north-up `-Z` axis). Press `M` in-game to fast-travel or `Z` to project the on-road GPS line. Interactive SVG schematic available on the **[Raven Valley 11-Depot Coordinate Map](https://highvalegame.com/map)**.

| # | Depot Name | Region Tag | `z` Coordinate (m) | Recommended Testing Discipline |
| :---: | :--- | :--- | :---: | :--- |
| `01` | **Summit Lodge** | Start Depot | `+1100.0` | Default Porsche 911 Turbo S (`#08`) spawn; `F` board + `E` ignition |
| `02` | **Amber Canyon** | South Valley | `+905.0` | Sweeping downhill S-curves & trail-braking transitions |
| `03` | **Lookout Bend** | Drift Spot | `+719.0` | Elevated canyon hairpin; #1 spot for *After rain* `Space` drifts |
| `04` | **Sable Crossing** | Mid Valley | `+369.0` | River-bridge junction linking southern canyon to central highway |
| `05` | **North Parkway** | Top Speed | `+35.0` | Widest straightaway for ~350 km/h `Shift` nitro runs & Rocket Launches |
| `06` | **Union Station** | City Gateway | `-366.0` | Southern boulevard entering high-density AI traffic |
| `07` | **Highvale City** | 9×9 Downtown | `-786.0` | 9×9 avenue grid; step out (`F`) and hail any AI car (`G`) |
| `08` | **North Quarter** | North City | `-973.6` | Tight 90-degree northern blocks; ideal in *Blue hour* lighting |
| `09` | **Kestrel Pass & Tunnel** | Signature Pass | `+964.0` | Eastern alpine climb & rock-cut Kestrel Tunnel (*Golden hour*) |
| `10` | **Raven Lake** | West Lake | `+329.0` | Western shoreline loop with real-time WebGL 2 water reflections |
| `11` | **Glacier Road** | NW Mountain | `-863.0` | High-elevation northwestern alpine pass |

---

## 3. 24-Vehicle Roster & Performance Benchmarks (`data/cars.json`)

Every vehicle in `v1.1` is unlocked on launch and supports blue-flame `Shift` nitro plus **70%–84% Rocket Launch control** from a standstill (with Automatic `D` gearbox active). Full visual cards are listed in the **[24-Car 3D Vehicle Gallery](https://highvalegame.com/highvale-car-game)** and ranked in **[Fastest Cars in Highvale v1.1](https://highvalegame.com/fastest-cars)**.

| Slot | Vehicle | Category | Primary Engineering / Driving Benchmark |
| :---: | :--- | :--- | :--- |
| `#12` | **BMW M3 GTR** | BMW & Porsche | **#1 Top-Speed Leader** (~350 km/h with sustained `Shift` nitro on North Parkway) |
| `#05` | **Lamborghini Centenario** | Supercars | **#1 Off-the-Line Launch** (0–200 km/h + 70–84% Rocket Start) |
| `#15` | **Lamborghini Veneno** | Supercars | High-downforce aero hypercar (~344 km/h tested, Glacier Road) |
| `#24` | **Tachyon** | Supercars | Experimental top-end nitro prototype (~346 km/h tested) |
| `#10` | **Ferrari LaFerrari** | Supercars | Hybrid V12 canyon sweeper (~342 km/h tested) |
| `#06` | **Aventador SVJ Katana** | Supercars | Rapid mid-gear nitro pickup & high-speed corner grip |
| `#08` | **Porsche 911 Turbo S** | BMW & Porsche | Balanced default starter parked outside Summit Lodge (`z = 1100`) |
| `#07` | **BMW M8 Competition** | BMW & Porsche | Planted widebody grand tourer (companion to *Meridian Drive*) |
| `#11` | **Toyota Supra** | JDM & Drift | Top JDM drift coupe for wet *After rain* Lookout Bend hairpins |
| `#13` | **Nissan Skyline R34** | JDM & Drift | High-grip wet-asphalt JDM street legend |
| `#01` | **Toyota Altezza** | JDM & Drift | Predictable rear-drive touge drift sedan |
| `#20` | **Ford Mustang GT-R** | Muscle & Track | Torque-heavy V8 muscle drifter |
| `#14`, `#21`–`#23` | **Mazda Furai, McLaren, Velora, Raijin** | Supercars | Lightweight rotary, mid-engine & custom aero hypercars |
| `#02`–`#04`, `#09`, `#16`–`#19` | **MPV, SUV, Delivery Truck, Escalade, Zhiguli I–IV** | Classics & Utility | Open-world traffic & classic fleet (all `Shift` nitro capable) |

---

## 4. Quick CLI Queries (`jq`)

```bash
# List north-to-south depot order by z-coordinate (North = -Z, South = +Z)
jq -r '.depots | sort_by(.zMeters)[] | "\(.zMeters)m\t[\(.depotNumber)] \(.name) (\(.regionTag))"' data/locations.json

# Filter top-speed benchmarked cars (>= 335 km/h)
jq -r '.vehicles[] | select(.testedTopSpeedKmh != null and .testedTopSpeedKmh >= 335) | "\(.testedTopSpeedKmh) km/h\t#\(.id) \(.name)"' data/cars.json | sort -rn

# Inspect low-GPU-load weather presets for integrated laptops & mobile
jq -r '.weatherPresets[] | select(.gpuReflectionLoad == "low" or .gpuReflectionLoad == "medium") | "\(.name)\tgrip=\(.surfaceFrictionMultiplier)\tgpu=\(.gpuReflectionLoad)"' data/weather-webgl-profiles.json
```

---

## 5. Related Documentation

- Official Playable Portal: https://highvalegame.com/
- Dual-Mode Lite (69 MB) & Full (180 MB) Browser Build: [Vale Free Drive](https://highvalegame.com/vale-free-drive)
- Ignition (`E`), Manual/Auto Gearbox (`G`/`V`) & Touch Bindings: [Highvale Controls Reference](https://highvalegame.com/controls)
- Hardware Acceleration & `PREPARING SHADERS` Triage: [WebGL 2 & FPS Fix Guide](https://highvalegame.com/webgl-fix)

## License

JSON datasets, coordinate tables, and helper snippets in this repository are released under the [MIT License](LICENSE). Original *HIGHVALE* / *Vale Free Drive* 3D WebGL 2 game created by Morax Hub.
