# Colorado Compute Campuses

**Build the next computers here, for every Coloradan.**

Open-source hardware, power, cooling, and financing blueprints for Colorado's three vision campus tiers on the **5-Rung Compute Ladder**.

```mermaid
flowchart LR
  S["Rung 3: Solar Campus\n(BTM PV + BESS + VNEM, 2027+)"] --> G["Rung 4: Geothermal Campus\n(Planetary 24/7 Baseload, 2029+)"]
  G --> F["Rung 5: Star Campus\n(Fusion Horizon, 2030s+)"]
  Q["Quantum Cluster\n(Beside Ladder: Invents Next Materials)"] -.-> S
  Q -.-> G
  Q -.-> F
```

## Five-Rung Compute Ladder

| Rung | Campus Tier | Powered By | Power / Water Gauge | Horizon | Blueprint |
|---|---|---|---|---|---|
| **1. Personal computer** | Local Desk | Wall socket | Takes a little / Neutral | Today | Open weights locally |
| **2. Data center** | Commercial Grid | Grid + Protect rules | Takes / Takes | Today | Zero potable water + new renewables |
| **3. Solar computer** | **Solar Compute Campus** | Sunlight + BESS + VNEM | Neutral / Neutral | **Vision (2027+)** | [`campuses/solar/blueprint.md`](campuses/solar/blueprint.md) · [`PUC 26AL-0137E / 26R-0295E Kit`](campuses/solar/puc_26AL_0137E_and_26R_0295E_comment_template.md) |
| **4. Planetary computer** | **Geothermal Compute Campus** | Geothermal earth heat | **Gives back / Gives back** | **Vision (2029+)** | [`campuses/geothermal/blueprint.md`](campuses/geothermal/blueprint.md) · [`GETCO Dec 31 Checklist`](campuses/geothermal/getco_2026_checklist.md) |
| **5. Star computer** | **Star Compute Campus** | Fusion | **Gives plenty / Gives plenty** | **Horizon (2030s+)** | [`campuses/star-fusion/blueprint.md`](campuses/star-fusion/blueprint.md) |

## Shared Standards & Visual Media

- **Capital Stack CSV:** [`campuses/solar/capital_stack.csv`](campuses/solar/capital_stack.csv) (`$38.25M` Low / `$56.0M` Base / `$93.0M` High, `$0` State general fund).
- **Telemetry Schema:** [`shared/public_telemetry_schema.json`](shared/public_telemetry_schema.json) (annual renewable match and zero-potable-water verification).
- **Visual & Game Manifest:** [`shared/visual_media_manifest.yaml`](shared/visual_media_manifest.yaml) (**Meshy** 3D models, **Fibo 2.0** images, **LTXV 2.5** flythroughs in State sister palette).

*Legal notice: Colorado Compute is the trade name of **Colorado AI Action**, a 501(c)(4) social welfare organization (IRS determination pending).*
