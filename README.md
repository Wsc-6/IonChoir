# IonChoir

IonChoir predicts tandem mass spectra from molecular structures. It enumerates candidate fragment masses using chemical rules, selects peaks in the context of the candidate set, and estimates their relative intensities. The manuscript model, **0.5.0rc3**, supports protonated and deprotonated molecules at nominal laboratory levels 10, 20 and 40.

## Software

[Download IonChoir 0.5.0rc3](IonChoir_0.5.0rc3_software.zip). The archive includes the three frozen model checkpoints, SO-loss calibration, source, configuration, a desktop interface and a command-line interface. After extraction, run `python ionchoir_release.py verify` from the IonChoir directory to check the public files.

Exact prediction with the manuscript model requires its original inference reference library and structure-group index. Those two laboratory assets are separate from this download. The package README gives the runtime layout and prediction commands.

## External validation data

[Download the external validation data and antibiotic extractor](IonChoir_external_validation.zip).

- **Luxembourg surface water.** The package contains processed peak tables for all 49 positive-ion MS/MS queries from one unfortified sample and identifies the 23-query primary comparison. Each file can be imported into the desktop workbench. The index links each peak table to its original scan. The source is credited to Singh et al. and Emma Schymanski's MassIVE deposit. The peak files carry the deposited CC BY 4.0 license. [Study](https://doi.org/10.1021/acsenvironau.1c00008) · [Original mzML and data deposit](https://doi.org/10.25345/C5D81C) · [License](https://creativecommons.org/licenses/by/4.0/)
- **Antibiotic standards.** A record index and extractor reconstruct the 40 spectral-agreement standards, 41 coverage queries and 13 competitive queries from the authors' versioned MSP. Run `python extract_standards.py` in the antibiotics folder. The script checks the upstream file digest before extraction. [Huang et al.](https://doi.org/10.1021/acs.est.6c15357) · [Original spectral library, v1.0](https://github.com/littleyellow-ai/ABC-TPs-MS-MS/blob/ccb7b3af14c1ca77583e377d286fb047b69a86a7/Library-standard.msp)
