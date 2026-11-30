# Drug permeation through POPC bilayer
This tutorial aims to study the permeation of a drug molecule (acetaminophen) through a POPC lipid bilayer using transition tempered metadynamics (TTMetaD) simulation through my learnings. The complete system (drug + POPC bilayer + water) are assembled using CHARMM-GUI. We have used CHARMM36m force field parameters to calculate the forces and hence study the time evolution of the system. The study consists of the following steps:

1. Assemble the system (drug + POPC bilayer + water) using CHARMM-GUI
2. Energy Minimization of the system using GROMACS
3. NVT and NPT equilibration of the system using GROMACS
4. Production run of the stable system using GROMACS
5. TTMetaD simulation using GROMACS + PLUMED
6. Analyzing the free energy surface and computing the free energy profile (FEP) for the drug permeation through the lipid bilayer using PLUMED and zero-temperature string method
   <p align="center">
   <img width="40%" alt="drug_popc" src="https://github.com/user-attachments/assets/8004b941-4826-44d1-a3ca-53bb776a3d4b" />
   </p>
The full documentation for the tutorial can be found [here]([url](https://chemrxiv.org/doi/full/10.26434/chemrxiv.15012958/v1)).

