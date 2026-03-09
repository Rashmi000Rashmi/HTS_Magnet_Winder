# HTS Magnet Winder — Dual-Axis Synchronized Winding Controller

## Overview

A **dual-axis synchronized winding system** built on Beckhoff TwinCAT 3, designed for precision HTS (High Temperature Superconductor) tape winding. The system uses **Electronic Gearing** via the NC-Kernel to maintain a constant 4.0mm tape pitch, which is critical for superconducting magnet performance.

The controller implements a **deterministic state machine** that handles fully autonomous layer-by-layer winding with smooth reversals at configurable boundaries — eliminating the need for manual operator intervention during the winding process.

---

## Architecture

### Hardware Layer
| Component | Description |
|-----------|-------------|
| **Spool Axis** | Master axis — rotates the winding mandrel at configurable velocity |
| **Guide Axis** | Slave axis — traverses the HTS tape across the winding width |
| **EtherCAT** | Real-time fieldbus communication between PLC and servo drives |

### Control Architecture

```
┌──────────────────────────────────────────────────────┐
│                   HMI VISUALIZATION                  │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌────────┐ │
│  │  Spool   │ │  Guide   │ │ System   │ │ Layer  │ │
│  │ Velocity │ │ Position │ │  Log     │ │ Count  │ │
│  └──────────┘ └──────────┘ └──────────┘ └────────┘ │
└───────────────────────┬──────────────────────────────┘
                        │
┌───────────────────────▼──────────────────────────────┐
│                 STATE MACHINE (PLC)                   │
│                                                      │
│  ┌─────┐   ┌─────┐   ┌──────┐   ┌──────┐   ┌─────┐│
│  │IDLE │──▶│READY│──▶│ GEAR │──▶│ WIND │──▶│REVRS││
│  │  0  │   │  5  │   │  10  │   │  20  │   │ 25  ││
│  └─────┘   └─────┘   └──┬───┘   └──────┘   └──┬──┘│
│                          │◀─────────────────────┘   │
│                                                      │
│  ┌───────┐                                          │
│  │ ESTOP │  (State 100 — Emergency Stop)            │
│  └───────┘                                          │
└───────────────────────┬──────────────────────────────┘
                        │
┌───────────────────────▼──────────────────────────────┐
│              NC-KERNEL (Motion Control)              │
│                                                      │
│   MC_Power ──▶ MC_MoveVelocity ──▶ MC_GearIn        │
│   MC_Halt  ──▶ MC_GearOut      ──▶ MC_SetPosition   │
└──────────────────────────────────────────────────────┘
```

---

## Key Features

### 1. Electronic Gearing (Constant Pitch)
The guide axis is electronically geared to the spool axis via `MC_GearIn` with a configurable ratio (`fPreparedPitch / 360`). This maintains a **constant 4.0mm pitch** regardless of spool velocity variations — critical for HTS tape integrity.

### 2. Autonomous Reversal
When the guide axis reaches the winding limit (default: 50mm), the system **automatically**:
1. Halts the spool (guide stops via coupling)
2. Disengages the gear coupling (`MC_GearOut`)
3. Flips the gear ratio sign (+4.0 → -4.05)
4. Re-engages the gear with reversed direction
5. Resumes winding — no operator input required

### 3. Layer Boundary Compensation
Each reversal applies a **0.05mm offset** (`fLayerOffset`) to the pitch ratio, preventing tape edge stacking defects that can degrade magnet performance.

### 4. Safety Interlocks
- **Safe Pause** — Smooth deceleration stop via `MC_Stop` (jerk-limited)
- **Emergency Stop** — Immediate halt on both axes
- **Fault Reset** — Clears axis errors and resets state machine
- **Session Reset** — Zeros all coordinates for a fresh winding session

### 5. HMI Dashboard
Real-time visualization displaying:
- Spool velocity gauge & guide position gauge
- Sequential process state indicator
- System health bar with heartbeat
- EtherCAT status indicator
- Winding setpoint controls (speed, pitch, limit)
- Layer completion counter

---

## State Machine

| State | Name | Description |
|-------|------|-------------|
| **0** | IDLE | System ready, waiting for Drive Enable |
| **5** | READINESS | Verifies EtherCAT communication before motion |
| **10** | GEAR LOCK | Engages electronic gearing between spool and guide |
| **20** | WINDING | Active winding — monitors position limits for reversal |
| **25** | REVERSAL | Autonomous direction change — flips gear ratio and re-engages |
| **100** | E-STOP | Emergency halt on all axes — requires manual reset |

---

## Configuration Parameters

| Parameter | Default | Description |
|-----------|---------|-------------|
| `fPreparedSpeed` | 100.0 mm/s | Spool rotational velocity |
| `fPreparedPitch` | 4.0 mm | HTS tape winding pitch |
| `fPreparedLimit` | 50.0 mm | Guide traversal limit (winding width) |
| `fLayerOffset` | 0.05 mm | Edge stacking compensation per layer |

---

## PLCopen Function Blocks Used

| Function Block | Purpose |
|----------------|---------|
| `MC_Power` | Enable/disable servo drives |
| `MC_Reset` | Clear axis errors |
| `MC_MoveVelocity` | Continuous spool rotation |
| `MC_GearIn` | Electronic gearing (master-slave coupling) |
| `MC_GearOut` | Clean gear disengagement for reversal |
| `MC_Halt` | Controlled deceleration stop |
| `MC_Stop` | Jerk-limited safe pause |
| `MC_SetPosition` | Coordinate reset for new sessions |

---

## Setup & Running

### Prerequisites
- TwinCAT 3.1 (Build 4024 or later)
- Tc2_MC2 library (included with TwinCAT)
- Two configured NC axes (Spool_Axis, Guide_Axis) with EtherCAT servo drives

### Steps
1. Open the `.tnzip` archive in TwinCAT
2. Map `Spool_Axis_Ref` and `Guide_Axis_Ref` to your physical NC axes
3. Configure axis scaling and limits in the NC configuration
4. Activate the configuration and switch to Run mode
5. On the HMI:
   - Press **Drive Enable** to start the system
   - Watch the autonomous winding cycle in real-time
   - Use **Safe Pause** to temporarily stop
   - Press **Reset Session** when complete

---

## Project Structure

```
HTS_Magnet_Winder/
├── Winder_Control/           # TwinCAT PLC project
│   ├── POUs/
│   │   └── MAIN.TcPOU        # Main program (state machine + motion control)
│   ├── VISUs/
│   │   └── Visualization.TcVIS  # HMI dashboard
│   └── References/
│       └── Tc2_MC2            # Motion control library
└── README.md
```
