[![DOI](https://img.shields.io/badge/DOI-10.82901%2Fnemar.nm001333-blue)](https://doi.org/10.82901/nemar.nm001333)

# Manual Material Handling Dataset for Biomechanical and Ergonomics Analysis.

This raw surface EMG subset contains 676 distinct continuous BDF recordings from all 14 participants. The eight EMG channels cover the upper limb during load handling, isokinetic movements and calibration. The BDF records span 47,623 seconds (13.23 hours), including end padding marked BAD_ACQ_SKIP. Exclude those intervals from analysis.

## Source

Giulia Bassani, Alessandro Filippeschi and Carlo Alberto Avizzano released the data under CC BY 4.0 (see LICENSE). This conversion uses the first Zenodo release, https://zenodo.org/records/4633087 (DOI 10.5281/zenodo.4633087). Please cite the dataset and the [companion paper](https://doi.org/10.1109/JSEN.2021.3113123).

The paper’s abstract describes the wider motion and EMG experiment with 16 EMG channels and 18.6 hours of recordings. The files here follow the eight raw voltage columns used by the authors’ Process.m script. The deposited duration is measured from these BDF headers.

## Scope and conversion

Of 679 converted EMG files from EMG_Data.7z, three calibration files repeated another recording and event window for the same participant. Only one copy of each is included. EMG_Labels.7z supplies the event intervals and Subjs_info.7z supplies participant characteristics. The normalized and RMS columns, motion recordings and motion labels, original archives and MATLAB programs are omitted.

The converter exported Raw_V_1 through Raw_V_8 as 24-bit BDF in microvolts. It estimated each file’s sampling frequency from the number of sample intervals divided by elapsed time in the millisecond Time column, rounded to whole hertz (367–1006 Hz). This represents each trial on a uniform time axis.

The authors’ MATLAB guide estimates frequency as N / T, where N is the sample count and T is the elapsed time in seconds between the first and last timestamps. The BDF conversion uses (N − 1) / T before rounding. For event timing in these files, use the SamplingFrequency in each EMG sidecar. The original millisecond timestamps are available in the source CSV files.

The converter did not apply the filtering, rectification or normalization in the source analysis script. Its amplitude conversion used a magnitude threshold to infer scale and allowed channel mean subtraction for large offsets. Check the original CSVs before absolute amplitude analysis.

The [authors’ MATLAB guide](https://github.com/GiuliaBassani/Manual-Material-Handling-Dataset-for-Biomechanical-and-Ergonomics-Analysis.) assigns channels 1–2 to extensor digitorum, 3–4 to brachioradialis, 5–6 to triceps brachii and 7–8 to biceps brachii. The acquisition system was developed in the laboratory. The reference location is unverified.

## Tasks and events

The Zenodo protocol describes 37 trials per participant. Of these, 21 involved lifting, lowering or carrying loads with one or both hands, and 16 involved one-handed isokinetic lifts. The table counts BDF files, including separate side recordings and MVC calibrations.

| Task | Recordings | Activity |
| --- | ---: | --- |
| mmhbimanual | 252 | Two-handed material handling |
| mmhonehand | 168 | One-handed material handling |
| isokinetic | 223 | Isokinetic protocol including static trials |
| mvc | 33 | Maximum voluntary contraction calibration |

The source EMG label archive contains 252 bimanual, 168 one-handed and 223 isokinetic label files (111 left and 112 right for the isokinetic set). It also contains 36 MVC range files, of which 33 correspond to the retained calibration recordings.

The acquisition label preserves the source condition in lowercase without separators. The prefixes mmhbim, mmhone, isokin and mvc identify the four activities. The l and r codes retain the source side, kg gives load, trial gives repetition, bpm gives pacing and st denotes a static trial. MVC labels retain the source grouping (all or the corresponding activity).

The event tables contain 10,643 intervals. Start_Frame was converted from one-based indexing to a zero-based sample index. End_Frame was treated as inclusive. Two source rows with the end before the start were omitted. Some source intervals overlap. Use trial_type for the source action codes and MVC_window for calibration ranges. In the 223 isokinetic *_events.tsv files (167 updated to remove per-recording numbering differences), numeric value codes are harmonized to a single consistent mapping: K=1, LT=2, N=3, PT=4. Numeric value codes for other tasks remain local to each task/recording.

## Ethics

The [companion paper](https://doi.org/10.1109/JSEN.2021.3113123) (Bassani, Filippeschi and Avizzano, IEEE Sensors Journal 21(21), 2021) states:

> Approval of all ethical and experimental procedures and protocols was granted by the Joint Ethics Committee of Scuola Superiore Sant'Anna and Scuola Normale Superiore under Application No. 10/2019.

Its Experimental Protocol section states that, before the experiment, participants received an information sheet about the protocol and goals "and they signed an informed consent form."

## File Layout

```text
dataset_description.json
participants.tsv
participants.json
README.md
CHANGES
LICENSE
sub-<label>/
  emg/
    sub-<label>_task-*_emg.*
    sub-<label>_task-*_channels.tsv
    sub-<label>_task-*_events.tsv
derivatives/
  neuralreport/
    report.html
```

## Signal Scale and Duplicate Check

- **`sub-07` scale correction:** `mmhbimr08kgtrial3`, `mmhbimr12kgtrial1`, `mmhbimr12kgtrial2`, `isokinr02kg40bpm` and `isokinr02kgst` (all right arm) had been converted 1000 times too small. Their BDF calibration now matches the source CSV `Raw_V_*` columns read as volts, as in the other recordings of this participant; digital samples are unchanged. In the source CSVs themselves, the three two-handed files are still much larger than most `sub-07` files (largest absolute values 1.6-2.0 V, against 0.15 V or less), while the two isokinetic files are in the usual range. The deposit does not explain the three large recordings, so inspect them before amplitude analysis.
- **`sub-11` repeated MVC signal:** `mvcisokinl` and `mvcmmhbiml` hold the same signal because the two source files in Zenodo `EMG_Data.7z` (`Subj_11_MVC_Isokin_L_EMG_data.csv` and `Subj_11_MVC_MMH_Bim_L_EMG_data.csv`) are identical (same size, CRC 99A600C5). The authors' label files give them different windows (frames 5000-7000 for isokinetic, 4600-6600 for two-handed handling), and each `events.tsv` follows its own label file. The deposit does not say in which of the two acquisitions the signal was recorded, so treat these as one recording with two analysis windows, not as independent calibrations. The right-arm pair is also identical, with the same window (frames 2000-4000), and only one copy is included.
