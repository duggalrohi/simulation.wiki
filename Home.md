## Introduction
This section will describe the steps involved in setting up and running a simulation in Waiwera.

## Description: Trials
**1. Problem 1**

Assume a 5 km by 5 km field having a 1 km deep reservoir initially at 150 deg C and 50 bar. The distance between production and injection well is 3 km. Both are located in the middle of the reservoir and 1 km away from the reservoir boundaries. The rock properties of the reservoir are as follows: porosity = 20 %, permeability = 1.2 mD, rock density = 2600 kg/m3, specific heat of the rock = 1000 J/kgK. The fluid is produced at 100 kg/s and reinjected back into the reservoir.

![problem1](https://github.com/duggalrohi/simulation/blob/904c66447e213b97330fbd0e36fe119633bc3eb2/images_conceptual_models/problem1.png)

For the detailed procedure to solve this problem, please see [Problem1](https://github.com/duggalrohi/simulation/wiki/Problem1)

**2. Lumped parameter model**

Assume a reservoir of volume 1 m3 initially at 10 bar pressure produced at a constant rate 0.0041667 kg/s. Take properties of water at ambient temperature. The rock density is 2650 kg/m3.

![one_cell_theo_book](https://github.com/duggalrohi/simulation/blob/2e5c3c1f46ac6d7b0a6b5d685d979af7fdae5a6f/images_conceptual_models/one_cell_lump_theo_book.png)

For the detailed procedure to solve this problem, please see [Lumped parameter model theory book](https://github.com/duggalrohi/simulation/wiki/Lumped-parameter-model-theory-book)

**3. one_cell_1e7_vol model**

Assume a reservoir of volume 1e7 m3 initially at 50 bar pressure and 140 deg C temperature produced at a constant rate 5 kg/s. 

![one_cell_1e7_vol](https://github.com/duggalrohi/simulation/blob/d95140faf64f3d7ebd114d4b0de5eab16304d8cd/images_conceptual_models/one_cell_1e7_vol.png)

For the detailed procedure to solve this problem, please see [one_cell_1e7_vol](https://github.com/duggalrohi/simulation/wiki/one_cell_1e7_vol)

**4. 0.1_co2_2500_cells_25e9_vol model**

A reservoir at 100 bar and 300 deg C has a production and injection well. The fluid flows and injected back at the same rate of 100 kg/s with 10% by weight CO2 in it. The reservoir geometry is similar to [Problem1](https://github.com/duggalrohi/simulation/wiki/Problem1)