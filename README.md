# Active steering simulation

A Simulink model of active steering, which lets a car turn its wheels more or less than the driver asks. At low speed a motor adds to the steering, so parking takes less effort. At high speed it works against it, so the car stays stable.

## How it works

The driver and the motor both feed a planetary gear set, and its output is the final steering motion:

- The **driver** turns the sun gear.
- The **motor** turns the ring gear through a worm drive.
- The **planet carrier** gives the combined result.

Three motor settings are ready in the model:

| Motor value | Case |
| --- | --- |
| 750 | Supports the driver, more steering |
| 0 | Holds still, normal steering |
| -650 | Opposes the driver, less steering |

## Run it

Open `Active_Steering_Model.slx` in Simulink with Simscape Driveline, connect one of the three motor values, run it and open the scopes. `Active_Steering_Model_2019a.slx` is the same model saved for MATLAB R2019a.

University project for the Autotronics course at Ain Shams University, 2024.
