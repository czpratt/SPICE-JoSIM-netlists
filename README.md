# SPICE-JoSIM-netlists

SPICE netlists used for the manuscript in preparation: 
**C. Z. Pratt**, K. J. Ray and J. P. Crutchfield. Comparing Langevin and SPICE Simulations of Dynamical Landscape Computing with Superconducting Circuits

For our work, we used JoSIM version 2.6.10: https://joeydelp.github.io/JoSIM/

### Netlists

`r2023.cir`: The superconducting quantum-interference device (SQUID) based on: Ray, Kyle J., and James P. Crutchfield. "Gigahertz sub-Landauer momentum computing." Physical Review Applied 19.1 (2023): 014049.

`t2018.cir`: The adiabatic quantum-flux parametron (AQFP) directly from: Takeuchi, Naoki, and Nobuyuki Yoshikawa. "Minimum energy dissipation required for a logically irreversible operation." Physical Review E 97.1 (2018): 012124.

### Manuscript-in-preparation abstract

To help address our exponentially growing information processing needs, the dynamical landscape computing paradigm offers a promising platform for investigating the fundamental physics of computing and the thermodynamic performance of logic gate designs. Here, computations are performed by controlling the distinguishable minima of a potential energy landscape that is coupled to the thermal environment. The minima serve as the system’s mesoscopic memory states, while information is represented by microstate distributions in the landscape. Dynamically manipulating the memory states then corresponds to information processing. Given a candidate substrate that generates a suitably controllable landscape, it is unclear how thermodynamically optimized parameter choices translate to electrical engineering simulations under realistic operating conditions. A common substrate that is effectively modeled with Langevin dynamics and Simulation Program with Integrated Circuit Emphasis (SPICE) simulators is the superconducting quantum interference device (SQUID). Constructed from Josephson junctions, SQUIDs can operate at GHz frequencies at the $k_BT$ thermal energy scale. To bridge the gap between physics and engineering, we assess whether stochastic thermodynamic predictions agree with Josephson SIMulator (JoSIM), a superconducting SPICE simulator, for two 1-bit computations: an information erasure that takes place in metastable equilibrium, and a logically reversible momentum-based NOT gate that occurs far from equilibrium. For each protocol, we find agreement in the work cost associated with performing the computation, and its corresponding dynamics. Establishing this connection provides opportunities to build energy-efficient superconducting computers that perform thermodynamically optimal computations.
