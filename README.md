# IonChoir

**[Download IonChoir-B 1.0.0](IonChoir-B-1.0.0.zip)** · [SHA-256](IonChoir-B-1.0.0.sha256)

IonChoir-B predicts an MS/MS spectrum offline from a neutral, connected molecular SMILES, ion mode ([M+H]+ or [M-H]-), and nominal collision-energy level (10, 20 or 40). It uses three frozen neural networks, structural features and 21 additional chemical descriptors. The training spectra are private. Every model resource required to predict a new structure comes with the download.

## Installation and prediction

Extract the ZIP. On Windows x64 with 64-bit Python 3.10 and Tcl/Tk, double-click **install_windows.cmd** once, then **launch_gui.cmd**. Installation downloads dependencies. Prediction runs offline on a CPU. In the desktop workbench select **English**, **Use example**, then **Predict spectrum**. Select a condition to inspect the spectrum and peak table. Exports support CSV, JSON, MSP and MGF.

In an activated Python 3.10 environment, run `python -m pip install .` in the extracted directory. The package README also describes how to choose a CPU wheel.

```shell
ionchoir-b predict "CC(=O)Oc1ccccc1C(=O)O" --id aspirin --adduct "[M+H]+" --ce 20 -o aspirin.msp
ionchoir-b batch examples/inputs.csv -o predictions.csv
```

The first command predicts 13 peaks. The included example MSP gives the expected masses and intensities. IonChoir-B accepts a single neutral molecule per SMILES. Salts, disconnected structures and net-charged inputs are unsupported. A valid request can produce an empty spectrum.

## Manuscript model and public offline model

**IonChoir-B 1.0.0** is configuration B in Supplementary Note 9 and Supplementary Fig. 12. It was trained on laboratory spectra with seven reference-derived features and their missingness indicators disabled. Its pre-SO core uses no internal reference asset at inference. The identity-weighted mean spectral cosine was 0.3911 for 300 501RT spectra (155 identities) and 0.3493 for 40 antibiotic standards (120 energy-specific requests).

**IonChoir 0.5.0rc3** is the full research model. It includes reference-derived features and conditional SO-loss calibration. [Frozen research checkpoints, normalization, SO coefficients and selected implementation definitions](IonChoir-0.5.0rc3-research.zip) are available for inspection. Inference with those weights depends on the internal laboratory reference library and structure-group map. Neither is distributed. The manuscript's results for the full model, including its retrieval results, apply to 0.5.0rc3. For the matched comparison with both feature groups enabled *before* SO calibration (configuration D), mean cosines were 0.4009 and 0.3644 on the respective panels above.

## External validation data

[Download the external validation data and antibiotic extractor](IonChoir_external_validation.zip).

- **Luxembourg surface water.** The package contains processed peak tables for all 49 positive-ion MS/MS queries from one unfortified sample and identifies the 23-query primary comparison. Each file can be imported into the desktop workbench. The index links each peak table to its original scan. The source is credited to Singh et al. and Emma Schymanski's MassIVE deposit. The peak files carry the deposited CC BY 4.0 license. [Study](https://doi.org/10.1021/acsenvironau.1c00008) · [Original mzML and data deposit](https://doi.org/10.25345/C5D81C) · [License](https://creativecommons.org/licenses/by/4.0/)
- **Antibiotic standards.** A record index and extractor reconstruct the 40 spectral-agreement standards, 41 coverage queries and 13 competitive queries from the authors' versioned MSP. Run `python extract_standards.py` in the antibiotics folder. The script checks the upstream file digest before extraction. [Huang et al.](https://doi.org/10.1021/acs.est.6c15357) · [Original spectral library, v1.0](https://github.com/littleyellow-ai/ABC-TPs-MS-MS/blob/ccb7b3af14c1ca77583e377d286fb047b69a86a7/Library-standard.msp)
