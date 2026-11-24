# Portuguese Bend landslide: four radar geometries, two wavelengths, checked against GPS

> **Private research repository.** It contains unpublished PhysInSAR results. Do not make it public, or share the
> figures and numbers, until the co-authors have agreed.

The Portuguese Bend landslide complex in Rancho Palos Verdes, California, reactivated after the wet winters of
2022–2024 and is still moving: the city reported 1.21 inches a week at Portuguese Bend in May 2026, about 1.6 m a
year. It is a hard case for radar in four ways:

* **It moves fast.** NASA's OPERA Sentinel-1 product masks the slide from summer 2023 because it moved too fast for
  C-band.
* **Sharp edges, decorrelating scrub and moving houses** make per-interferogram unwrapping fail.
* **It moves south,** and polar-orbiting radars barely see north–south motion.
* **Independent truth exists:** the city surveys GPS points across the slide every month.

**The question.** Can four radar geometries (Sentinel-1 and NISAR, ascending and descending) and a physical
description of how a landslide moves recover the full 3-D motion, including north, and which route matches the GPS
best?

![Horizontal speed against GPS](figures/06_horizontal_speed_vs_gps.png)
*Horizontal speed from the PhysInSAR joint fit (left) and from SNAPHU 3-D with all four sensors (right), with the
city's GPS velocities as white arrows and InSAR as red arrows.*

## Key results

**GPS.** 76 points give a velocity for the study period; 24 move at 100 mm/yr or more, at up to 1.93 m/yr, towards
165° west of north (south-south-west).

**3-D velocity against GPS** at the 24 moving points (RMS difference, mm/yr):

| Method | East | North | Up | Direction error (median) | Speed / GPS |
|---|---|---|---|---|---|
| SNAPHU 3-D, all four sensors | 198 | 247 | 103 | **2.9°** | 0.90 |
| SNAPHU 3-D, NISAR only | **100** | 469 | 109 | | |
| pyunwrap (Sentinel-1) + SNAPHU (NISAR) | 186 | **201** | 111 | | |
| Hybrid (Sentinel-1) + SNAPHU (NISAR) | 184 | 211 | 110 | 3.2° | **0.96** |
| PhysInSAR joint | 209 | 607 | 132 | 4.9° | 0.53 |
| PhysInSAR joint, anchored to NISAR, strict prior | 143 | 487 | **93** | 5.2° | |
| PhysInSAR, NISAR only | | 1036 | | | 0.36 |
| PhysInSAR joint without the flow prior | | 1380 | | | |

**Reading it.**

* **The conventional route wins here.** SNAPHU on every interferogram, combined into 3-D, matches the GPS direction
  within 2.9° and 90 % of the speed. Using the pyunwrap hybrid for Sentinel-1 lowers the horizontal error further
  and brings the speed to 96 % of GPS.
* **PhysInSAR underestimates the slide** (53 % of the GPS speed) and its north error is the largest. The diagnostic
  fits (looser and no physics prior, longer runs, a larger velocity scale, anchoring to NISAR) narrow the gap but do
  not close it. The flow prior itself is not the cause: without it, north gets worse (1380 mm/yr).
* **C-band alone cannot measure this slide:** without NISAR the north error grows to more than 1.2 m/yr.
* **NISAR carries the measurement:** median coherence 0.62–0.63 against 0.17–0.22 for Sentinel-1, and a 12-day NISAR
  pair can measure up to 1.84 m/yr in the line of sight against 0.42 for Sentinel-1.
* **Learned unwrapping on Sentinel-1:** pyunwrap alone has 23–25 % closure errors, the hybrid 5–6 %, close to
  SNAPHU's 4–5 %.
* **Along-track offsets** in the GUNW products (80 m) showed no relation to the GPS, so the north component still
  needs NISAR's dedicated offset products (GOFF) or higher-resolution data. They are switched off in this run
  (`USE_ALONG_TRACK = False`, failed the sign check).

![InSAR against GPS in 3-D](figures/07_insar_vs_gps_3d.png)
*Horizontal speed, north and up velocity from InSAR against GPS at the moving points (1:1 dashed), per method.*

## What I learned

* **Synthetic success does not transfer by itself.** On a simulated 2 m/yr slide the physics prior helped; on the
  real one the conventional route matched GPS better, and only an independent measurement could show that.
* **The direction radar sees worst decides a south-moving landslide.** It needs its own measurement, such as offsets
  from long pairs or higher-resolution data, not more interferograms of the same kind.

## Data

| Sensor | Geometry | Period | Stack |
|---|---|---|---|
| Sentinel-1A, 1C, 1D (C-band, right-looking) | Ascending (CA) | 17 June – 10 November 2026 | 20 dates, 34 interferograms |
| Sentinel-1A, 1C, 1D | Descending (CD) | same | 16 dates, 26 interferograms |
| NISAR GUNW (L-band, left-looking), from ASF | Ascending, track 34, frame 19 (LA) | same | 10 dates, 17 pairs |
| NISAR GUNW | Descending, track 13, frame 71 (LD) | same | 11 dates, 19 pairs |
| City GPS survey workbook | 81 points, 20 surveys Sept 2007 – Nov 2026 | six surveys inside the period | 76 velocities, 24 moving |

All four sensors share one 60 m grid over land. Fit box `(-118.405, 33.715, -118.315, 33.785)`; reference: the
stable ridge north of the complex (−118.372, 33.772, radius 600 m).

## What the notebook does

1. **Data access with pygeofetch:** NISAR GUNW for both passes from ASF; Sentinel-1 scenes from the drive and the
   Copernicus archive, interferograms formed without filtering, with streaming clean-up.
2. **All four sensors on one grid**, each sensor's sign checked, and the LOS rate each one sees read without unwrapping.
3. **Landslide physics:** no motion normal to the ground, and horizontal motion along the fall line of the smoothed
   DEM. The same equations go to the conventional route, so the comparison is about unwrapping and fitting.
4. **PhysInSAR** joint fit of all four sensors, plus ablations (NISAR only, Sentinel-1 only, no flow prior) and
   diagnostic fits.
5. **Conventional route:** SNAPHU on every interferogram of every sensor (NISAR's ionosphere removed first), a rate
   and DEM-error fit per cell, and the four LOS rates combined into 3-D. pyunwrap and its hybrid on Sentinel-1.
6. **GPS comparison:** the city's workbook (California State Plane, US survey feet) converted to velocities for the
   study period and compared at the 24 moving points; hold-out on NISAR; export.

## More figures

| | |
|---|---|
| ![First look](figures/01_first_look_four_sensors.png) | ![LOS rate without unwrapping](figures/02_los_rate_without_unwrapping.png) |
| One interferogram and mean coherence per sensor | LOS rate from the shortest pairs, per sensor, without unwrapping |
| ![DEM and downslope](figures/03_dem_and_downslope_direction.png) | ![Profile](figures/05_profile_portuguese_bend.png) |
| DEM, slope and the downslope direction used by the flow prior | North and up velocity along a south–north profile through Portuguese Bend |
| ![All methods](figures/04_velocity_all_methods.png) | ![LOS at GPS](figures/08_los_at_gps_points.png) |
| East, north, up and horizontal speed for every method | Each sensor's LOS rate against GPS projected into its line of sight |
| ![Along-track offsets](figures/09_along_track_offsets.png) | |
| NISAR along-track offsets with the GPS points | |

## Run it

**Requirements.** Python 3.12 or newer, [pygeofetch](https://github.com/EOCoreINT/pygeofetch) ≥ 2.7.2 (NISAR search
at ASF is built in), PhysInSAR with `physinsar.core.kinematics` (private; install from your clone), SNAPHU on the
PATH, and optionally pyunwrap for section 10. Accounts: Copernicus Data Space (Sentinel-1) and NASA Earthdata (NISAR).

```bash
conda env create -f environment.yml          # edit the PhysInSAR path in it first
conda activate palos-verdes-landslide
cp config.example.yaml config.yaml           # your drive, work folder and switches
jupyter lab palos_verdes.ipynb
```

* **config.yaml** overrides the settings marked `cfg(...)` in section 0: data folders, downloads, streaming clean-up,
  GPS file, along-track offsets and the optional steps. Derived folders follow `EXTERNAL_DIRS` and `WORK_DIR`. It is
  in `.gitignore`.
* **Credentials** are stored once per machine by pygeofetch and never written into the notebook.
* **Without data:** `python -m physinsar.synthetic.stacks.landslide /tmp/pv_test` writes a synthetic stack in the
  real formats (both Sentinel-1 passes, NISAR GUNW for both passes with along-track offsets, GOFF long-pair offsets,
  DEM, monthly GPS surveys and the truth). Run without the cells tagged `acquisition` and set `EXTERNAL_DIRS`,
  `WORK_DIR`, `DEM_PATH`, `GPS_PATH` and `TRUTH_NPZ` in config.yaml.

**Checks to make on real data:** the along-track offset sign (section 9b: the slope of observed on predicted offsets
should be near +1; flip `ALONG_TRACK_SIGN` if it is near −1) and NISAR looks (section 6: `source_looks` about 6–9
per GUNW pixel).

## Repository layout

```
palos_verdes.ipynb      the notebook, with the outputs of the last full run
config.example.yaml     local settings to copy to config.yaml
environment.yml         conda environment
requirements.txt        pip requirements
figures/                figures from the notebook, used in this README
```

## Next steps

* Find why PhysInSAR underestimates the slide although NISAR stays coherent.
* NISAR's dedicated offset products (GOFF) or long-pair offsets for the north component.
* More GPS surveys as they are published, and the next NISAR months.

## Related

* [pygeofetch](https://github.com/EOCoreINT/pygeofetch): data access and the Sentinel-1 InSAR chain.
* [pyunwrap](https://github.com/EOCoreINT/pyunwrap): the learned unwrapper (research preview).
* City of Rancho Palos Verdes, landslide GPS surveys: [rpvca.gov](https://www.rpvca.gov).

## Licence

No licence yet: all rights reserved until the repository is made public.

Samuel Appiah Kubi · Copernicus Master in Digital Earth, Paris Lodron University Salzburg
