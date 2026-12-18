[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001457-blue)](https://doi.org/10.82901/nemar.nm001457)

# fNIRS_openSource: breath-holding recordings from a do-it-yourself fNIRS headband

## What this dataset is

BIDS (raw) fNIRS dataset: fNIRS_openSource: breath-holding recordings from a do-it-yourself fNIRS headband. This deposit contains 1 participant(s); 2 SNIRF recording(s); task(s): breathhold. Source record: https://osf.io/ag46p/.
NEMAR BIDS-NIRS copy of a public data release (OSF project ag46p), converted to SNIRF. Please cite the original release and paper.

## Dataset type: raw

- Raw detector readings from an open-hardware fNIRS headband. The OSF project is the supplementary material of a hardware paper ("Source files for HardwareX submission of fNIRS_openSource manuscript"); only its two breath-holding data files are human recordings and only those are converted.
- This is a hardware demonstration, not a study cohort: two recordings.


## Licence and ethics status (2026-12-01)

- Licence: CC0-1.0, as stated on the upstream record 10.17605/osf.io/ag46p.
- Ethics approvals recorded in dataset_description.json: We have carried out our work in accordance with The Code of Ethics of the World Medical Association (Declaration of Helsinki) and Uniform Requirements for manuscripts submitted to Biomedical journals. This work was conducted under approval of IRB#192103 at Vanderbilt University. (Tsow et al. 2021, HardwareX, doi:10.1016/j.ohx.2021.e00204, 'Human and animal rights'; Europe PMC PMC8562714).


## At a glance

- 1 participant(s); 2 SNIRF recording(s); task(s): breathhold; device (sidecar): Bowden Biomedical Optics Laboratory BBOL Open-Source 1x4 fNIRS; sampling 9.70874 Hz (conversion is BIDS-converted; details in Conversion below).

## Contents of this copy

- 2 recordings of a breath-holding test (release files data/2_7_2021_breathHolding.csv and data/2_20_21_breathHolding.csv), about 9 minutes each at about 10 Hz.
- Both are filed under sub-01. The paper describes the test on "a healthy adult subject"; the release does not say whether the two files, recorded on different days, are from the same person.
- events.tsv marks the breath-hold periods from the Stimulus column of the source files.

## Channels, optodes and units

- One LED pair and four detectors, from the paper: "a single near-infrared LED pair (740 nm and 850 nm) and four silicon photodiode detectors placed collinearly at distances of 5 mm, 10 mm, 23 mm, and 28 mm".
- optodes.tsv gives these stated distances along one axis (source at 0; detectors at 5, 10, 23 and 28 mm). They are the paper's nominal source-detector distances, not measured scalp coordinates, and they are not stored in the data files.
- The source columns are named D<n>_Rn and D<n>_IRn; they are written here as 740 nm and 850 nm respectively (red and infrared). Units: the files state no unit; channels.tsv units are n/a (the dataUnit inside the SNIRF files reads "V", written by the converter).


## Citation and contact

Audrey Bowden, Harmony Bickerton, Anupam Kumar, Francis Tsow. "fNIRS_openSource: breath-holding recordings from a do-it-yourself fNIRS headband". https://osf.io/ag46p/. This deposit is a BIDS-converted BIDS conversion of that release.

## Source and licence

- Repository: OSF, https://osf.io/ag46p/ (doi:10.17605/OSF.IO/AG46P), contributors Audrey Bowden, Harmony Bickerton, Anupam Kumar, Francis Tsow
- Licence stated by the OSF project: CC0 1.0 Universal
- Associated paper: A low-cost, wearable, do-it-yourself functional near-infrared spectroscopy (DIY-fNIRS) headband. HardwareX (2021). doi:10.1016/j.ohx.2021.e00204

## Ethics

- "We have carried out our work in accordance with The Code of Ethics of the World Medical Association (Declaration of Helsinki) and Uniform Requirements for manuscripts submitted to Biomedical journals. This work was conducted under approval of IRB#192103 at Vanderbilt University." (paper, 'Human and animal rights')

## Conversion notes

- CSV columns were written to SNIRF as continuous-wave amplitude (dataType 1) without signal processing.
- Acquisition dates are not kept (SNIRF MeasurementDate is the placeholder 1900-01-01).
## SNIRF container notes
- Optode positions are stored as NaN in the SNIRF probe: the conversion kept only positions stored inside the original recording files, and these carried none (earlier versions of these files held zeros, which are not positions). Positions kept elsewhere in the original release (for example probe or layout files) may still be recovered.
- All 2 files open with `mne.io.read_raw_snirf` (MNE-Python 1.13.2) and pass the pysnirf2 validator; the data arrays are identical to the previous version.
