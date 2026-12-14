# Touchscreen GUI ("Understand-Before-It-Acts")

Launch the GUI (`ros2 run ut_automata gui`) on the car's touchscreen display to monitor system status and visualize commanded velocity and curvature inputs.

## The "Understand-Before-It-Acts" Protocol

Crucially, the on-car GUI displays live system health tiles and the exact `velocity` (`m/s`) and `curvature` (`1/m`) commands being sent to `/ackermann_curvature_drive` **even while autonomous motors are disengaged (`R1` released)**. Before holding `R1` to drive any classical or learned policy:

1. Verify every required subsystem tile on the GUI is **green**.
2. Predict aloud what your controller *should* command in the current physical pose (e.g., *"Turning left should command positive curvature"*).
3. Inspect the GUI's live commanded velocity/curvature vector while holding the car stationary (`R1` released). Only hold `R1` once the commanded actions match your prediction.

## Start the GUI and Launch the Teleoperation tmux Configuration

<iframe width="560" height="315" src="https://www.youtube.com/embed/D0qN_9ZtApI?si=TC3LUzv_NGAJhANL" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Stop the currently running tmux configuration session if it's running:

<iframe width="560" height="315" src="https://www.youtube.com/embed/G4tO0hgtId0?si=-pPXfdUdfujHen20" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

## Safe Shutdown of the Car

The car should always be powered down safely using the GUI to avoid data corruption.

First press the red power button on the touchscreen GUI. Select "yes" to confirm shutdown. Once the screen powers off, flip the main power switch on the car to the "off" position. The car is now safe to leave unattended.

<iframe width="560" height="315" src="https://www.youtube.com/embed/pLYVHZlN2k0?si=eu9gdP9aXuxaqnHQ" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>