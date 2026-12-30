# Bimanual Franka Teleoperation

Bimanual Franka Panda teleoperation and manipulation simulation using NVIDIA Isaac Sim 5.1, Lula inverse/forward kinematics, synchronized dual-arm control, and a keyboard-driven interface.

## Project status

The current entry script is **V8.2** (`scripts/bimanual_teleop_v8_2_input_fix.py`). Earlier versions are retained under `archive/` as development snapshots.

**Validation note:** Python syntax compilation was checked for the included scripts. The scripts have not been fully runtime-validated in your Isaac Sim installation; verify them in Isaac Sim 5.1 before using physical hardware or relying on autonomous motion.

## Requirements

- NVIDIA Isaac Sim 5.1
- Isaac Sim Python environment with the required Isaac Core, Lula, and Omniverse modules enabled
- Two Franka Panda robot assets available to the stage

## Run

1. Open Isaac Sim 5.1.
2. Load a stage suitable for the two Franka Panda robots, or use the scene setup in the script.
3. Open **Window → Script Editor**.
4. Open `scripts/bimanual_teleop_v8_2_input_fix.py` and execute it.
5. Read the Script Editor console and on-screen HUD for initialization status and controls.

## Main features

- Bimanual Franka Panda control
- Lula IK/FK-based Cartesian control
- Joint-space control
- Synchronized dual-arm IK with atomic target commitment
- Direct finger-joint gripper control
- Keyboard edge-latching to prevent repeated toggle commands from OS key-repeat events
- Workspace bounds, safe hold, and a bimanual lift demonstration
- HUD status and control guidance

## Repository structure

```text
scripts/    Current V8.2 entry script
archive/    Historical V4 through V8.1 snapshots
docs/       Keyboard controls guide
```

## Development workflow

- `main` is the stable integration branch.
- `Samruddhi` is the development branch.
- Use descriptive commit messages and stage only intended files.
- Fetch and review remote changes before integrating. Do not force-push or rewrite shared history.

## Safety

This is simulation code. Start with low speeds, an empty workspace, and conservative motion limits. Confirm robot asset paths, joint names, end-effector frames, and workspace settings in your own stage. Do not connect the script to real hardware without a separate safety review and hardware-specific validation.
