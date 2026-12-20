# Fast Probabilistic Seismic Hazard Analysis through Adaptive Importance Sampling

## Overview

This repository provides a Python implementation of adaptive importance sampling (AIS) for probabilistic seismic hazard analysis (PSHA).

The framework improves the computational efficiency of seismic hazard estimation, particularly for ground-motion intensities with low exceedance probabilities. It also enables approximate seismic hazard disaggregation through optimized importance sampling distributions.

## Publication

Houng, S. E., & Ceferino, L. (2025).
Fast Probabilistic Seismic Hazard Analysis Through Adaptive Importance Sampling.
*Bulletin of the Seismological Society of America*, 115(2), 646–663.

**DOI:** https://doi.org/10.1785/0120240153

## Code and Data

The Python implementation is available directly in this repository.

- `ais_psha/`: Python implementation of the AIS-PSHA framework.
- `Test_PEER1_11.py`: Example application for Test 1.11, Site 1, of the PEER PSHA verification benchmarks.
- `setup.py`: Python package configuration.

**Original repository:** [sehoung/ais_psha](https://github.com/sehoung/ais_psha)

The benchmark problems are documented in:

Hale, C., Abrahamson, N., & Bozorgnia, Y. (2018).
*Probabilistic Seismic Hazard Analysis Code Verification*.
PEER Report 2018-03, Pacific Earthquake Engineering Research Center, University of California, Berkeley.

https://doi.org/10.55461/KJZH2652

## Funding and Acknowledgments

This research was supported by:

- Tandon School of Engineering, New York University.
- Department of Civil and Environmental Engineering, University of California, Berkeley.

The authors also acknowledge Ziqi Wang (UC Berkeley) for his insights on the mathematical derivations presented in the study.

## License and Intellectual Property

The source code is publicly available under the University of California software license included in this repository, which permits use, modification, and redistribution for educational, research, and nonprofit purposes, subject to its terms.

A patent application related to the methodology was disclosed in the original publication. However, the application was subsequently not pursued further and did not result in a granted patent.

The authors encourage the research community to use, evaluate, and build upon the methodology.

See the [LICENSE](LICENSE) file for the applicable software licensing terms.

## Maintenance Status

This repository contains research software associated with the 2025 publication. It is hosted by the Disaster Risk Analysis Lab to facilitate research dissemination, reproducibility, and further development.

## Citation

If you use this code or methodology in your research, please cite:

Houng, S. E., & Ceferino, L. (2025).
Fast Probabilistic Seismic Hazard Analysis Through Adaptive Importance Sampling.
*Bulletin of the Seismological Society of America*, 115(2), 646–663.
https://doi.org/10.1785/0120240153

## Research Group

[Disaster Risk Analysis Lab](https://github.com/DisasterRiskAnalysisLab-UCBerkeley)  
Department of Civil and Environmental Engineering  
University of California, Berkeley
