# Biped Turning Gait — Controller & Visualization

A Python implementation of a six-servo bipedal robot gait controller with turning support, plus a companion visualization script for analyzing joint trajectories. Based on the trajectory planning method from:

> Tang, Zhou, Sun — *"Trajectory Planning for Smooth Transition of a Biped Robot"*, IEEE ICRA 2003

---

## File Overview

| File | Purpose |
|---|---|
| `ex9_BipedTuning.py` | Real-time gait controller — drives servos or simulates in terminal |
| `ex10PlotTuningCase.py` | Offline visualization — generates joint angle plots as PNG files |

---

## How It Works

### Straight Walking

Joint trajectories (hip, knee, ankle) are computed using cubic splines over a single gait cycle of duration `Tc`. The two legs are driven 180° out of phase — when one leg is in swing, the other is in stance. A short double-support phase `Td` at the end of each half-cycle ensures a smooth weight transfer.

### Turning

Turning is achieved by breaking left/right stride symmetry — the same principle a tank uses to steer on its tracks:

- The **inner leg** (on the turning side) takes a **shorter step** (reduced hip swing)
- The **outer leg** (opposite side) takes a **longer step** (increased hip swing)
- The stride length differential curves the robot's path

The theoretical turn radius is:

```
R = (W/2) * (S_outer + S_inner) / (S_outer - S_inner)
```

where `W` is hip width and `S` is stride amplitude.

A single `TURN` parameter in `[-1.0, 1.0]` controls steering:

| `TURN` | Behavior |
|---|---|
| `0.0` | Straight ahead |
| `+1.0` | Maximum right turn |
| `-1.0` | Maximum left turn |

---

## Installation

**Requirements:** Python 3.8+

```bash
pip install numpy scipy matplotlib
```

For real hardware, also install the Dynamixel SDK:

```bash
pip install dynamixel_sdk
```

If `dynamixel_sdk` is not installed, `ex9_BipedTuning.py` runs in **simulation mode** and prints joint angles to the terminal instead of driving servos. `ex10PlotTuningCase.py` never requires hardware.

---

## `ex9_BipedTuning.py` — Gait Controller

### Usage

```bash
python ex9_BipedTuning.py [straight | left | right | demo]
```

| Mode | Description |
|---|---|
| `straight` | Continuous forward walk |
| `right` | Continuous right turn (`TURN = +0.6`) |
| `left` | Continuous left turn (`TURN = -0.6`) |
| `demo` | Automated sequence: straight → right → straight → left → straight |

If no mode is specified, `straight` is used by default.

### Hardware Configuration

| Parameter | Value |
|---|---|
| Servos | Dynamixel AX-series (Protocol 1.0) |
| Port | `COM3` (configurable) |
| Baud rate | 1,000,000 |
| Control rate | 60 Hz |

**Servo IDs:**

| Side | Hip | Knee | Ankle |
|---|---|---|---|
| Right | 2 | 6 | 5 |
| Left | 4 | 9 | 3 |

Left-side servos are mechanically reversed; the controller automatically mirrors their angles.

### Demo Sequence

The `demo` mode runs 5 phases of `DEMO_CYCLES` gait cycles each (default: 6 cycles per phase):

```
Straight → Right Turn (0.6) → Straight → Left Turn (-0.6) → Straight
```

Each phase transition includes a 0.3 s pause, and the robot returns to the home (neutral) position at the end.

### Simulation Mode Output

```
[SIMULATION MODE] dynamixel_sdk not found — printing angles only.
[GAIT] STRAIGHT
[GAIT] R_swing=35.0°  L_swing=35.0°  n=54  Tc=0.9s
  t=0.0s | R hip=132.5° knee=150.0° ankle=150.0° | L hip=132.5°
  t=1.0s | R hip=167.4° knee=123.7° ankle=158.2° | L hip=132.5°
```

---

## `ex10PlotTuningCase.py` — Visualization

### Usage

```bash
python ex10PlotTuningCase.py
```

Saves PNG files to the working directory and opens all plots on screen.

### Output Files

| File | Description |
|---|---|
| `joints_straight.png` | Hip, knee, and ankle trajectories for both legs — straight walk |
| `joints_right_turn.png` | Hip, knee, and ankle trajectories for both legs — right turn |
| `joints_left_turn.png` | Hip, knee, and ankle trajectories for both legs — left turn |
| `hip_comparison_all_modes.png` | Right and left hip angles overlaid across all three modes |
| `two_cycle_straight.png` | Two full gait cycles of straight walking — all six joints |

### Plot Descriptions

**Per-mode joint plots** (`joints_<mode>.png`) show hip, knee, and ankle angle offsets from neutral for both legs side by side. Gray shaded regions mark the double-support phase. The figure title reports the swing amplitudes used for each leg.

**Hip comparison** (`hip_comparison_all_modes.png`) overlays all three modes on one chart to directly visualize the stride asymmetry that produces turning — in right-turn mode the right hip swings less and the left hip swings more, and vice versa for left turns.

**Two-cycle view** (`two_cycle_straight.png`) tiles two consecutive gait cycles for all six joints to verify smooth spline continuity at cycle boundaries.

> To suppress the interactive window (e.g. on a headless server), comment out `plt.show()` or add `matplotlib.use('Agg')` at the top of the script.

---

## Shared Gait Parameters

Both files use the same parameters. **If you change a value in one file, update it in the other.**

| Parameter | Default | Description |
|---|---|---|
| `CENTER` | `150.0°` | Servo neutral position |
| `HZ` | `60` | Control / sample rate |
| `Tc` | `0.9 s` | Full gait cycle duration |
| `Td` | `0.2 s` | Double-support phase duration |
| `Tm` | `0.38 s` | Time of peak swing height |
| `HIP_SWING` | `35.0°` | Baseline hip swing amplitude |
| `KNEE_LIFT` | `-40.0°` | Knee bend at peak swing |
| `ANKLE_LIFT` | `20.0°` | Ankle dorsiflexion at peak |
| `K1`, `K2` | `0.3` | Spline boundary curvature coefficients |

---

## Project Structure

```
ex9_BipedTuning.py        # Real-time gait controller
ex10PlotTuningCase.py     # Offline joint angle visualization
README.md
```

---

## Reference

> Z. Tang, C. Zhou, Z. Sun, *"Trajectory Planning for Smooth Transition of a Biped Robot"*, Proceedings of the 2003 IEEE International Conference on Robotics and Automation (ICRA), pp. 2455–2460.
