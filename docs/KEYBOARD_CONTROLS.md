# Keyboard Controls

The exact key handling and supported controls are defined in `scripts/bimanual_teleop_v8_2_input_fix.py`. Use the on-screen HUD and Script Editor console as the source of truth for the active mode and status.

## Control groups

- Left arm: W/S, A/D, Q/E for Cartesian translation; Z/X for wrist yaw; G for gripper.
- Right arm: I/K, J/L, U/O for Cartesian translation; N/M for wrist yaw; H for gripper.
- Global: Y starts the bimanual lift demo; SPACE toggles both grippers; B toggles synchronized mode; T switches control mode; R returns home; V prints FK; ESC enters safe hold; C resumes.
- Joint mode: left joints 1–7; right joints 8/9/0/U/I/O/P; `+` and `-` adjust the joint command.

## Input note

V8.2 latches key-down events and ignores repeated key-down/character events to prevent a held key from triggering repeated toggles. Release keys between discrete commands.
