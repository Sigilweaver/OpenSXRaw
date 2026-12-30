# Known issues and gaps

What is wrong, missing or untested in OpenSXRaw now. Fixes are listed in the
[changelog](CHANGELOG.md).

These apply to opensxraw 0.5.0 and all earlier releases. Figures come from
checks run on the public validation corpus (see [CORPUS.md](CORPUS.md)).

- **m/z values are not reliable on any instrument family.** No part of the
  m/z axis has been validated against a physical reference. Do not use
  OpenSXRaw m/z values for identification, accurate-mass work, or
  m/z-based quantification.
- **TripleTOF and ZenoTOF m/z values are wrong.** The reader applies one
  linear `(slope, intercept)` calibration per file. In a sample of 48 TOF
  files, 33 contain negative m/z values (down to about -16) and 8
  proteomics runs never exceed m/z 700. In 6 files checked in detail,
  peaks do not line up with known peptide fragment ions, common background
  ions, or 1.003 Da isotope spacing; offsets scatter across +-2000 ppm
  with no cluster. This affects all 170 TripleTOF 5600/5600+/6600 and
  ZenoTOF 7600 `.wiff` files in the corpus. The shape of the error is not
  yet known, so any recalibration you apply must be checked against known
  ions in your own data.
- **QTRAP m/z values are raw detector bins, not m/z.** They are integers
  from 0 to about 179,000 and can repeat within a spectrum. This affects
  all 27 QTRAP 5500/6500+ files in the corpus.
- **MS level is wrong on TripleTOF and ZenoTOF.** Every scan is labelled
  MS2, including MS1 survey scans, so TOF MS2 spectra also have no
  precursor m/z and no link to a parent MS1 scan. Treat `ms_level` as
  unreliable on these files. QTRAP MS levels are correct.
- **MRM transitions are not reported.** QTRAP MRM spectra do not expose
  their Q1/Q3 transitions, and no SRM chromatograms are produced. Only a
  TIC chromatogram is available.
- **Scan mode is unknown on every spectrum.** No decoded stream says whether
  a scan is centroid or profile. The reader declares this once
  (`RunMetadata::unstated`), so mzML conversion succeeds by default. The
  mzML has no profile or centroid term on its spectra, each spectrum carries
  an `unknown_scan_mode` warning, and the run carries one
  `unstated_by_source` warning, so `WriteSummary::has_warnings` is true for
  every file. Centroiding with `Centroided` passes the spectra through
  unchanged for the same reason.
- **Collision energy and activation are not decoded.** `collision_energies`
  is empty and `activation` is `None` on every precursor (issue #23). Some
  methods store a collision energy per Experiment in the method tree, but no
  decoded stream links a scan to its Experiment (issue #7) and the file
  states no unit, so none is reported. No collision-energy unit check can
  fire because no energy is reported.
- **`.wiff2` is not supported.** The format is encrypted. The reader
  currently rejects these files with "Invalid CFB file (wrong magic
  number)" rather than a message naming `.wiff2`.
- **Multi-sample `.wiff` files** must be opened with `Reader::open_sample`
  (Python: `opensxraw.open_sample`); `Reader::open` returns an error.
- **Not reported or untested:** centroid/profile mode (`scan_mode` is
  always unknown); negative polarity (handled in code, but no negative-mode
  file is in the corpus).

What has been checked and holds: the `.wiff` container and `Idx` scan
index, retention times (no backwards steps or read failures in a 54-file,
1.16 million-spectrum sample), instrument model, polarity, acquisition
timestamp, and QTRAP MS levels. On QTRAP DDA files, MS2 precursor m/z is
the value the instrument recorded at acquisition (present on 3,084 of
3,087 sampled MS2 scans); it has not been cross-checked against MS1,
because QTRAP MS1 m/z is in raw bins.
