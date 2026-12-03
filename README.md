# LabMSMS 0.5.0rc3

LabMSMS predicts high-resolution tandem mass spectra from molecular structures.
The predictor supports protonated and deprotonated ions at nominal laboratory
collision-energy levels 10, 20 and 40. It supplies a command-line interface and
a desktop interface.

## Download and contents

[`LabMSMS_0.5.0rc3_software.zip`](LabMSMS_0.5.0rc3_software.zip) contains browsable Python source after extraction,
an environment specification, example molecular inputs, the three frozen
model checkpoints, normalization statistics, the model lock and SO-loss
calibration parameters. `PUBLIC_SHA256.json` inside the archive records the
checksums for the included files.

The frozen 0.5.0rc3 pipeline also requires two files retained by the laboratory:
its measured-spectrum inference reference library (`reference_library.json`)
and the associated structure-group index (`training_groups.json`). The public
archive is therefore suitable for software inspection and is not a standalone
package for running the exact predictor. The distribution contains no measured
spectrum records, raw acquisition files, or paper analysis archives.

## Running with the complete laboratory assets

If you already have both original files, extract the archive and place them in
`runs/labmsms_chemical_candidate_20261114` within the extracted `LabMSMS_source` directory. Then run:

```sh
conda env create -f environment.yml
conda activate labmsms
python labmsms_release.py verify
python labmsms_release.py predict "CC(=O)Oc1ccccc1C(=O)O" --adduct "[M-H]-" --ce 20 -o aspirin.msp
python labmsms_release.py gui
```

The original runtime manifest records the digests of all required assets.
The verification command requires the two laboratory files in addition to the
files distributed here. The predictor returns version 0.5.0rc3, which wraps
the frozen 0.5.0rc2 core with conditional SO-loss calibration.

No reuse licence has been assigned to the LabMSMS software. Dependency licences
remain those of their respective projects.
