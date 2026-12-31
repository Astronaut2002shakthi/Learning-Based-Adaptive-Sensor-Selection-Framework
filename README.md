# Adaptive Sensor Selection Framework for Air Pollution Monitoring

![Python 3.9](https://img.shields.io/badge/python-3.9-blue)
[![Paper: IEEE ICC 2023](https://img.shields.io/badge/paper-IEEE%20ICC%202023-00629B)](https://doi.org/10.1109/ICC45041.2023.10279138)

Learning-based sensor selection for energy-efficient, multi-parameter IoT nodes. Only a subset of sensors is activated in each measurement cycle, and Gaussian Process Regression (GPR) predicts the readings of the rest.

Developed during the IAS–INSA–NASI Summer Research Fellowship Programme 2022 under the guidance of Prof. Swades De, IIT Delhi.

## Contents

- [Highlights](#highlights)
- [How it works](#how-it-works)
- [Hardware and data](#hardware-and-data)
- [Getting started](#getting-started)
- [Related publications](#related-publications)
- [Citation](#citation)
- [Author and acknowledgements](#author-and-acknowledgements)
- [License](#license)

## Highlights

| Metric | Result |
|---|---|
| Mean Relative Error (MRE) | < 1% |
| Energy savings | Up to 54% |
| GPR confidence interval | 95% |

## How it works

Battery-powered sensor nodes have tight energy budgets, yet many environmental parameters are strongly correlated. The framework uses this redundancy. Sensor selection is modeled as a Multi-Armed Bandit (MAB) problem and solved with a Discounted Upper Confidence Bound (UCB) algorithm, which balances cross-correlation against sensing energy.

```mermaid
flowchart LR
    A[Collect multi-parameter data] --> B[Train GPR models]
    B --> C[Compute cross-correlation and energy cost]
    C --> D[Select sensors with Discounted UCB]
    D --> E[Adapt measurement cycle]
    E --> F[Sense with active sensors only]
    F --> G[Predict inactive sensor readings]
    G --> C
```

| Component | Role |
|---|---|
| Sensor hub | Multi-parameter node with 7 sensors monitoring 9 parameters |
| Active sensors | Selected in each measurement cycle |
| Sleep sensors | Readings predicted by trained GPR models |
| Edge node | Performs learning, prediction and feedback control |

Key techniques: GPR with composite kernels, Discounted UCB, cross-correlation and temporal correlation, and Nyquist-based adaptive sampling.

## Hardware and data

The Air Pollution Monitoring Device (APMD) was deployed at IIT Delhi.

| Sensor | Parameters |
|---|---|
| DHT11 | Temperature, humidity |
| MQ-137 | NH₃ |
| Alphasense AFE-A4 | NO₂, O₃, CO, SO₂ |
| Alphasense OPC-N3 | PM₂.₅, PM₁₀ |

- **Training set size:** 1500–1600 samples gave the best results.
- **Correlation threshold:** 0.5 maximized reward and energy savings.

## Getting started

### Prerequisites

- Python 3.9
- Anaconda (recommended)

### Installation

From the root of the cloned repository:

```bash
conda create -n apmd python=3.9
conda activate apmd
pip install -r requirements.txt
```

## Related publications

This work builds on the sensor selection framework in [1]. The extended study [2], which I co-authored, adds temporal correlation and energy-harvesting awareness.

1. S. Ghosh, S. De, S. Chatterjee, and M. Portmann, "Learning-based adaptive sensor selection framework for multi-sensing WSN," *IEEE Sensors Journal*, vol. 21, no. 12, pp. 13551–13563, 2021, doi: [10.1109/JSEN.2021.3069264](https://doi.org/10.1109/JSEN.2021.3069264).
2. S. Ghosh, P. Das, S. Murugesh, S. De, S. Chatterjee, and M. Portmann, "Energy aware smart sensing and implementation in green air pollution monitoring system," in *Proc. IEEE Int. Conf. Commun. (ICC)*, Rome, Italy, 2023, pp. 2153–2158, doi: [10.1109/ICC45041.2023.10279138](https://doi.org/10.1109/ICC45041.2023.10279138).

> **Note:** The figures in [Highlights](#highlights) and [Hardware and data](#hardware-and-data) describe this project. The ICC 2023 paper uses a different setup (8 parameters, without NH₃, and a correlation threshold of 0.7) and reports 68% energy savings over the method in [1].

## Citation

If you use this repository in your research, please cite:

```bibtex
@inproceedings{ghosh2023energyaware,
  author    = {Ghosh, Sushmita and Das, Payali and Murugesh, Shakthipriya and
               De, Swades and Chatterjee, Shouri and Portmann, Marius},
  title     = {Energy Aware Smart Sensing and Implementation in Green Air
               Pollution Monitoring System},
  booktitle = {ICC 2023 - IEEE International Conference on Communications},
  address   = {Rome, Italy},
  year      = {2023},
  pages     = {2153--2158},
  doi       = {10.1109/ICC45041.2023.10279138}
}
```

If you build on the underlying sensor selection framework, please cite [1] as well.

## Author and acknowledgements

**Shakthi Priya M** (published as Shakthipriya Murugesh)<br>
Summer Research Fellow (IAS–INSA–NASI), Electrical Engineering

I thank Prof. Swades De, IIT Delhi, for his guidance, and the IAS–INSA–NASI fellowship programme for its support.

## License

This project is intended for academic and research use only.
