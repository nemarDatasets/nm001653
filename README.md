[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001653-blue)](https://doi.org/10.82901/nemar.nm001653)

Derivative epoched EEG from all 12 participants and four acquisition conditions in the dry-electrode c-VEP spelling study; 48 BrainVision recordings.

# A High-Speed Brain-Computer Interface (BCI) Using Dry EEG Electrodes

Source: A High-Speed Brain-Computer Interface (BCI) Using Dry EEG Electrodes
Pinned release: https://doi.org/10.6084/m9.figshare.4640686.v1
Author: Martin Spüler. License: CC-BY-4.0; see LICENSE.
Paper: https://doi.org/10.1371/journal.pone.0172400

Scope and signal representation
All 12 subject entries and all four blocks from data.mat were converted. No signal block was omitted. The source archive dry_cVEP_dataset.rar, MATLAB file data.mat, and readme.txt are omitted from this derivative. Each source subject cell defines one participant here. The source supplies already-epoched signals (630 samples per epoch) at the paper's acquisition rate of 600 Hz. They are stored sequentially within each block; gaps between epochs are unavailable and are not reconstructed. Each events.tsv row marks one 1.05-second epoch, preserving trial number, target class, and training flag. Total represented sample duration is 6.113625000 hours, excluding unrecorded inter-epoch gaps.

The paper reports acquisition notch filtering at 50 Hz and a 0.5–60 Hz bandpass, plus a 1–30 Hz FIR bandpass in its analysis. The deposit does not identify which analysis-filter stage its epoched arrays represent; no additional filtering, resampling or rereferencing was applied here. Source float64 samples are stored as float32. Physical amplitude units are not specified by the source README or array metadata; units are n/a, with numeric amplitudes preserved and no inferred volt conversion.

Labels
Task cvepspelling is the paper's code-modulated visual-evoked-potential spelling task. Source block order defines acquisition singleepoch (one epoch), twoepochs (two), threeepochs (three), dynamic (dynamic stopping). Source channel order is preserved: PO3, FZ, PO4, T7, C3, CZ, CPZ, T8, CP?, CPZ, CP4, POZ, O1, PZ, O2. The two source CPZ columns are named CPZ1 and CPZ2 in that order to distinguish them; CP? is retained verbatim. These labels differ from the electrode list in the paper and remain unresolved upstream. No anatomical coordinates or substituted electrode names are asserted. All 15 channels are EEG in both sidecars and channel tables.

Privacy and omissions
No source document, archive, MATLAB container, participant demographic values, voice audio, wall-clock timestamp, or subject crosswalk is included. Event codes are experimental labels, not identities.

Ethics
The study's paper states: The study was approved by the local ethics committee of the Medical Faculty at the University of Tübingen and written consent was obtained from all participants.
