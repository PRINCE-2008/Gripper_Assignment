# Gripper_2Belts Solution Notes

## What I did
I completed the wiring and configuration of the pick-and-place model so that the simulation runs and performs the expected sequence:

1. Box moves on Belt In.
2. Gripper closes and grips the box.
3. Post and arm move the box to Belt Out.
4. Gripper opens and releases the box.
5. Box continues moving on Belt Out.

The final model file is:
- `Gripper_2Belts_solution.slx`

A simulation recording is included as:
- `screen_recording.mp4`

## How I figured out the missing connections
I used a structured comparison workflow:

1. Opened the top-level model and identified unconnected blocks and missing components.
2. Opened subsystem internals one by one (Gripper, Belt In, Belt Out, Commands, Box-related contact blocks).
3. Used Belt In as the reference template because it was already correctly connected.
4. Matched signal flow and frame-chain logic between Belt In and Belt Out.
5. Checked all physical frame chains from each mechanism back to World Frame.
6. Ran the model repeatedly after each major fix to isolate mistakes quickly.

## Key blocks I added at the top level
I added and configured the required missing blocks:

1. World Frame
- Purpose: Root inertial/ground reference for all multibody frame chains.

2. Transform Belt Out (Rigid Transform)
- Purpose: Places and orients the outgoing conveyor in the global scene.

3. Transform Belt In (Rigid Transform)
- Purpose: Places and orients the incoming conveyor in the global scene.

4. Goto block with tag `Out`
- Purpose: Routes the outgoing belt command signal without long wires.

5. Goto1 block with tag `In`
- Purpose: Routes the incoming belt command signal without long wires.

## What the important values represent
### 1) Transform Belt Out rotation
- Configured with 180 degrees about +Z.
- Meaning: The outgoing belt must face opposite to the incoming belt direction.
- Why this value: A half-turn around Z reverses belt travel orientation in the top view.

### 2) Transform Belt In rotation
- Configured with -90 degrees about +Z.
- Meaning: Aligns the incoming belt axis with the global coordinate layout used by the full assembly.
- Why this value: Quarter-turn clockwise about Z matches the intended entry direction.

### 3) Gain of -1 in Gripper
- Meaning: Finger B must move equal amount in opposite direction to Finger A.
- Why this value: Ensures symmetric open/close behavior around the centerline.

### 4) Belt speed chain (Gain + Integrator)
- Meaning: Converts command speed to roller angle over time.
- Why this value flow: Revolute joints need angular position/angle input evolution, so speed is integrated.

### 5) Contact force interface ports (PlaB and FacF)
- Meaning:
  - PlaB: Physical frame/location where contact acts.
  - FacF: Contact parameter input used by force model.
- Why important: Wrong port mapping causes no motion, unrealistic motion, or unstable contact.

## Validation process
I validated correctness in three ways:

1. Simulation behavior in Mechanics Explorer
- Confirmed full pick-and-place sequence runs continuously.

2. Plot script check
- Ran:
```matlab
run('Pick_And_Place/Examples/3D/Gripper_2Belts/Gripper_2Belts_plot1boxposition.m')
```
- Verified the box position profile shows move, grip/lift, transfer, and release phases.

3. Error symptom checks
- No persistent fatal wiring/frame errors.
- No exploding position due to wrong transform orientation.
- No flat-line position caused by broken belt-contact chain.

## Notes and assumptions
- I ran startup before simulation:
```matlab
run('Pick_And_Place/Scripts_Data/startup_Contact_Forces_Library.m')
```
- Image warnings from contact-force block icons are non-blocking and were ignored as instructed.

## Files in this submission folder
- `Gripper_2Belts_solution.slx`: Completed model.
- `screen_recording.mp4`: Simulation run recording.
- `README.md`: This explanation of approach and parameter meaning.
