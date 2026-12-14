# Lateral control with linear MPC

The vehicle starts 10 m from a straight reference line and travels at 20 m/s. The controller tracks heading and lateral position over a 20-step horizon, with a steering limit of ±30°.

## Reproduce the simulation

```sh
python -m pip install numpy==1.26.4 matplotlib==3.8.0
python mainfile.py
```

Use Python 3.11. [mainfile.py](mainfile.py) prints the metrics before opening the figures. For a noninteractive run set `MPLBACKEND=Agg`. [support_file.py](support_file.py) defines the reference path, vehicle and cost matrices.

## Default run

With trajectory 1 and the PID option off, the 10 s run produced 501 samples at 20 ms intervals. The full lateral RMSE was **3.043 m**, including the initial offset. Absolute error fell to **0.0060 m** at the last sample. The final value describes settling in this simulation. It cannot summarize the transient on its own.
