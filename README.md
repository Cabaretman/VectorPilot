# VectorPilot

A copy of Bilal Himite's [trafficSimulator](https://github.com/BilHim/trafficSimulator), a microscopic traffic simulator in Python. Vehicles follow the Intelligent Driver Model ([Treiber, Hennecke & Helbing, 2000](https://arxiv.org/abs/cond-mat/0002177)). The visualizer uses Dear PyGui.

## Run

Python 3.7+.

```sh
pip install -e .
python examples/test1.py
```

The code is in `src/trafficSimulator/`: `core/` has the simulation, vehicles and road geometry, and `visualizer/` has the window.

MIT licensed. See `LICENSE`. The original author wrote [an article](https://towardsdatascience.com/simulating-traffic-flow-in-python-ee1eab4dd20f) on how it works.
