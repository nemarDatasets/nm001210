[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001210-blue)](https://doi.org/10.82901/nemar.nm001210)

# Towards a 384-channel magnetoencephalography system based on optically pumped magnetometers

## What this dataset is

BIDS (raw) MEG dataset: Towards a 384-channel magnetoencephalography system based on optically pumped magnetometers. This deposit contains 1 participant(s); 5 session label(s); 10 MEG recording(s); task(s): circles, dogday. Source record: https://zenodo.org/records/17807938.
﻿References
----------
Appelhoff, S., Sanderson, M., Brooks, T., Vliet, M., Quentin, R., Holdgraf, C., Chaumon, M., Mikulan, E., Tavabi, K., Höchenberger, R., Welke, D., Brunner, C., Rockhill, A., Larson, E., Gramfort, A. and Jas, M. (2019). MNE-BIDS: Organizing electrophysiological data into the BIDS format and facilitating their analysis. Journal of Open Source Software 4: (1896). https://doi.org/10.21105/joss.01896

Niso, G., Gorgolewski, K. J., Bock, E., Brooks, T. L., Flandin, G., Gramfort, A., Henson, R. N., Jas, M., Litvak, V., Moreau, J., Oostenveld, R., Schoffelen, J., Tadel, F., Wexler, J., Baillet, S. (2018). MEG-BIDS, the brain imaging data structure extended to magnetoencephalography. Scientific Data, 5, 180110. https://doi.org/10.1038/sdata.2018.110



## Files left out

8 auxiliary FIF file(s) of the upstream deposit that are not BIDS recordings (for example event or transform files with names ending in -eve.fif) are not part of this release.

## Citation and contact

Schofield, Holly. "Towards a 384-channel magnetoencephalography system based on optically pumped magnetometers". https://zenodo.org/records/17807938. This deposit is a BIDS conversion of that release (10 OPM-MEG FIF recordings across 5 sessions for 1 participant; headers verified anonymized via MNE-Python `read_raw_fif(..., preload=False)`).

## Conversion

Packaged as BIDS MEG (`DatasetType`: `raw`) with BIDS sidecars; recordings are stored in raw FIFF (`.fif`) format with all header identifiers verified anonymized. Sidecar sampling frequency: 375.0 Hz.

## Licence and ethics status (2026-12-06)

- Licence recorded for this deposit: CC-BY-4.0 (matching the open licence stated by the source record).
- Ethics approvals recorded in dataset_description.json: The participant provided written informed consent prior to taking part, and all experiments were approved by the University of Nottingham School of Medicine and Health Sciences Research Ethics Committee. (europepmc:PMC12723407 (doi:10.1162/imag.a.1042)).

## At a glance

- 1 participant(s); 5 session(s); 10 MEG recording(s); task(s): circles, dogday; device (sidecar): Elekta; sampling 375.0 Hz (raw OPM-MEG `.fif` recordings, headers verified anonymized; TRIG channel units normalized to n/a in channels.tsv).
