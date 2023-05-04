# Neutron-Data

[![License: Apache 2.0](https://img.shields.io/badge/License-cc-Attribution4.svg)](https://git.rwth-aachen.de/surrogat-models/neutron-data/-/blob/main/LICENSE)
<!-- [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.6383868.svg)](https://doi.org/10.5281/zenodo.6383868) -->



## Table of contents
1. [Introduction](#introduction)
2. [Strucuture of Raw Data Files](#rawstructure)
3. [Strucuture of Folder Tree](#folderstructure)
4. [Known Problems](#bugs)
5. [Publications & Links](#publications)
6. [Contributers](#contributors)
7. [Funding](#funding)

## 1. Introduction <a name="introduction"></a>

This repository contains data for double differential neutron yield simulations.
It consists of the simulations scripts, the individual raw data, the postprocessing script and the joined data files.
More details are given in the structure chapter.

The data was calculated using the PHITS Monte Carlo code [1] on a 130 node Windows cluster at TEMF, TU Darmstadt. 
<!-- This data is the basis for the liquid jet modeling paper [3].-->
This dataset was created as part of the LOEWE NP research cluster at TU Darmstadt [2] and the work was done at the Fachgebiet Beschleunigerphysik at TU Darmstadt [3].


## 2. Structure of raw data files <a name="rawstructure"></a>

The individual simulations are saved in tally output files (.out). 
They are labeled by the detector position according to their position in the simulation.
Its output format is fully described in the PHITS manual [1] and implicitely given in the postprocessing scripts.
Each set of detectors is also accompanied by a `batch.out` which lists some basic numerical quantities of each simulation run.

The raw data files list the minimum and maximum bin energy, the count rate of neutrons for the energy and its correpsonding statistical uncertainty.

## 3. Structure of Folder Tree <a name="folderstructure"></a>

The data is ordered in different folders, which all belond to the simulations ecosystem. 
* `./PHITS-Data/X/Y/ZZZ.ZMeV/l.ll/*.out`: The PHITS-Data tree is separated into:
    * X: Element of the converter.
    * Y: Element of the projectile.
    * Z: Energy of the projectile in ZZZ.Z MeV
    * l: Converter length in ll.l mm.
* `./PHITS-Input/OS/`: Contains the full simulation script adjusted for two different operating systems. Due to the structure of the cluster used, some hacks to ease parallelization of all simulations had to be made. The Windows subdirectory is therefore the better maintained part. Due to the internal structure of PHITS and its subsequent parallelization, several subfolders have to be created and used. 
    * `energy/`: The kinetic energy of the projectile.
    * `particle/`: The type of the projectile. 
    * `geometry/`: The element of the geometry.
    * `converter/`: The length of a cylindrical neutron converter.
* `./Prepare PHITS Calc/`: Contains a python script to calculate all needed auxiliary files, mirroring the structure from above.
* `./bootstrap/`: Contains fully resampled spectra with a variation of the data following the statistical uncertainty of the data. These are needed to evaluate the resulting uncertainties on the calculated models.
* `./`: In the root directory the resulting data files, combining all datasets and scripts for the evaluation of the data are included.
    * `ImportPHITS.py`:
    * `h`: 

## 4. Known Problems <a name="bugs"></a>
The PHITS code does run into infinity loops for several parameter combinations. The exact reason is not known. 

The simulation data assumes cylindrical converter targets, which have a constant radius of 2.5 cm. It can therefore not reconstruct the variation in the spectrum due to radius variation. 
Major problems might arise through the nuclear cross section database used (FENDL), since all data bases have some inherent bias. 
As soon as this database is not valid, then the use case should be recalculated and merged with the current data set.

## 5. Publications & Links <a name="publications"></a>

[1] [PHITS Code](https://phits.jaea.go.jp/)

<!-- [3] [Modeling of a Liquid Leaf Target TNSA Experiment Using Particle-In-Cell Simulations and Deep Learning](https://doi.org/10.1155/2023/2868112)-->

[2] [LOEWE center for Nuclear Photonics](https://www.ikp.tu-darmstadt.de/nuclearphotonics/nuclear_photonics/index.en.jsp) 

[3] [Accelerator Pyhsics at TEMF, TU Darmstadt](https://www.bp.tu-darmstadt.de/fachgebiet_beschleunigerphysik/index.en.jsp)

## 6. Contributors <a name="contributors"></a>
Contributors include (alphabetically): 
*   B. Schmitz

## 7. Funding <a name="funding"></a>
* This work was funded by HMWK through the LOEWE center “Nuclear Photonics”.
