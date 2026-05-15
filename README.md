# Plasma Control Co-Pilot

Open-source Python module for real-time plasma stability control in fusion devices.

**Core capabilities:**
- Adaptive divertor heat-flux optimization using resonant magnetic perturbations (RMP) and liquid-metal divertor modeling
- Real-time neoclassical tearing mode (NTM) island suppression via model-predictive control and ECCD/RMP actuators
- <5 ms latency on standard edge hardware (Jetson, FPGA, or EPICS-integrated systems)
- Easy integration with PlasmaPy, TORAX, EFIT, and standard magnetic/ECE diagnostics

**Goal:** Help experimental teams achieve more stable, longer-duration high-beta shots and accelerate progress toward commercial fusion power.

### Quick Start
```bash
pip install -r requirements.txt
python examples/diii_d_demo.py
