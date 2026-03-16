# Pugh Chart 

### Task 1 – Assign Weights to the Objectives
| Objectives | Weights |
|------------|---------|
| Time accuracy | 9 |
| Oscillation stability | 8 |
| Ease of construction | 7 |
| Cost | 6 |
| Standard components | 6 |

### Task 2 – Pugh Chart for Alternative Designs
| Design Objectives | Weights | Design 1 | Design 2 | Design 3 | Design 4 | Design 5 |
|------------------|---------|----------|----------|----------|----------|----------|
| Time accuracy | 9 | DATUM | + | - | ++ | + |
| Oscillation stability | 8 | DATUM | 0 | + | ++ | 0 |
| Ease of construction | 7 | DATUM | - | -- | -- | 0 |
| Cost | 6 | DATUM | 0 | - | -- | + |
| Standard components | 6 | DATUM | - | 0 | -- | 0 |
| **Score (+)** |  | 0 | +9 | +8 | +34 | +15 |
| **Score (-)** |  | 0 | -13 | -29 | -38 | 0 |
| **Total** |  | 0 | -4 | -21 | -4 | +15 |


# Justification for the scores given

### Task 3 – Justification for the Scores Given
| Design No. | Objective | Score Allocated | Justification for the Score |
|-------------|-----------|----------------|------------------------------|
| 1 | Time accuracy | 0 | This represents the standard project configuration using a simple pendulum and IR sensor for reference. |
| 1 | Oscillation stability | 0 | Stability is maintained using a basic pendulum mechanism similar to the reference configuration. |
| 1 | Ease of construction | 0 | The design uses basic components and simple assembly similar to the standard reference setup. |
| 1 | Cost | 0 | The cost remains the same as the reference configuration using standard electronic components. |
| 1 | Standard components | 0 | The system uses common components such as Arduino, IR sensor, and acrylic frame. |
| 2 | Time accuracy | + | The high-resolution Encoder Disc allows more precise angular feedback than a single-point IR sensor. |
| 2 | Oscillation stability | 0 | Stability remains similar to the datum since it still uses a battery-operated simple pendulum. |
| 2 | Ease of construction | - | Aligning a Direct Shaft Coupling with an encoder requires higher mechanical precision during assembly. |
| 2 | Cost | 0 | The ESP32 and encoder slightly increase cost but remain within a comparable range. |
| 2 | Standard components | - | ESP32 and encoders are common but slightly less standard than basic Arduino hobbyist kits. |
| 3 | Time accuracy | - | Mechanical timing is susceptible to friction and thermal expansion compared to microcontroller-based timing. |
| 3 | Oscillation stability | + | A compound pendulum in a heavy wooden frame provides better inertia and resistance to air disturbances. |
| 3 | Ease of construction | -- | Fabricating a mechanical winding system and gear train requires specialized tools and expertise. |
| 3 | Cost | - | Quality wood and mechanical hardware increase fabrication cost. |
| 3 | Standard components | 0 | Custom gears and wooden frames reduce standardization compared to electronic modules. |
| 4 | Time accuracy | ++ | The Raspberry Pi provides high processing speed and magnetic sensing reduces mechanical error. |
| 4 | Oscillation stability | ++ | Magnetic drive enables active feedback control to stabilize oscillations. |
| 4 | Ease of construction | -- | OS configuration and belt-drive mechanisms increase assembly complexity. |
| 4 | Cost | -- | This configuration significantly exceeds the project budget. |
| 4 | Standard components | -- | Raspberry Pi and belt drives are excessive for this scale of clock design. |
| 5 | Time accuracy | + | Hall Effect sensors provide cleaner digital signals than IR sensors affected by ambient light. |
| 5 | Oscillation stability | 0 | Magnetic triggering provides stable detection without affecting pendulum motion. |
| 5 | Ease of construction | 0 | Uses the same Arduino and acrylic frame as the datum configuration. |
| 5 | Cost | + | Hall sensors are inexpensive and comparable to IR sensors. |
| 5 | Standard components | 0 | Hall sensors and Arduino are widely used standard components in mechatronics projects. |







