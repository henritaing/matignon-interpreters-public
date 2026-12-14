# Matignon Interpreters

Interpreter labels for Matignon-LSF, the largest corpus of interpreted French Sign Language (LSF).

Each of the 242 segments of the 67 videos has an interpreter ID, and the 175 transitions between interpreters are marked.

- **Dataset:** https://doi.org/10.5281/zenodo.25165783 (Zenodo, version 1.0.0)
- **Paper:** *Interpreter Annotations for Matignon-LSF* (preprint coming soon)

This repository holds the code and the analysis results. The dataset itself lives on Zenodo.

## Why this project exists

Side project to contribute to research on LSF.

Signer-independent evaluation needs to know who signs where. Matignon-LSF reports 15 interpreters, but not which one appears in each segment. This project adds that layer.

## What's in it

- `results/cooccurrence.csv`: 15×15 matrix of shared-video counts per interpreter pair.
- `results/coocc_src.csv`: interpreter-video mapping (`Video_ID`, `Interpreter_A`) used to build `cooccurrence.csv`.
- `scripts/`, in pipeline order:
  1. `download_videos.py`: downloads the videos from YouTube with yt-dlp into `data/videos/`.
  2. `crop.py`: crops each video to the 494×494 interpreter area (coordinates from the Matignon-LSF toolkit) into `data/cropped_videos/`.
  3. `blank.py`, `check_all_blanks.py`: blank-frame detector used to check that no transition was missed. Not evaluated, not used to produce the labels.
  4. `randomsample.py`: draws the 20% random agreement sample (seed 42) and the 10 distractor segments for the minority check (seed 3). The 16 target segments are all segments of the 6 interpreters missing from the first sample, so they are not sampled.
  5. `cohen.py`: inter-annotator agreement (work in progress).
  6. `co_occurrence.py`: builds `cooccurrence.csv` from `coocc_src.csv`.

## Getting the data

The annotations are not stored here. Download them from Zenodo (https://doi.org/10.5281/zenodo.25165783) and place them as follows before running the scripts:

- `annotation_results.csv` → `results/annotation_results.csv`
- `Matignon-LSF_video_list.csv` → `annotations/Matignon-LSF_video_list.csv`

The annotation protocol and the full column description are also on Zenodo (`annotation_protocol.md`, `README.md`).

## What's not in it

- **The videos.** They are not redistributed here. You can download them from YouTube by video ID, or rebuild the corpus with the Matignon-LSF toolkit: https://github.com/JulieLascar/Matignon-LSF. They are also gathered in this playlist for convenience: https://www.youtube.com/playlist?list=PLgtU_g_Bn-2Y1tvjm97zGzEZDhnpiM6Au
- **The interpreter gallery.** It stays private to protect the interpreters' privacy. Only arbitrary IDs are released.

## Known issues

The crop coordinates are fixed. For 7 videos, the crop is slightly off the interpreter: 1AjRdJ5d_Ww, 1MHphyCtLLE, aTtX70EXGVo, CDsP8gaVGbg, CxgdUjywiDE, dGxmroECIlU, Vyl8jrHGA6k. The labels are not affected, but check these videos if you use the cropped frames.

## Main findings

- 15 interpreters, but the corpus behaves like 5 of equal size.
- Every video has at least two interpreters, so a strict interpreter- and video-disjoint split discards 23–34% of the remaining data.
- The only splits that discard nothing are 3 small groups of 1–2 videos, each under 45 min.

## Setup

```
uv sync
```

Then activate the environment:

- Windows: `.venv\Scripts\activate`
- macOS / Linux: `source .venv/bin/activate`

## License

- Annotations (on Zenodo): CC BY 4.0.
- Code: MIT (see `LICENSE`).

## Use and contact

The labels are meant for designing evaluations, not for assessing or comparing interpreters.

Questions, or an interpreter who wants their labels removed or merged: henri.taing.pro@gmail.com

## Citation

If you use the annotations, please cite:

Taing, H. (2026). *Interpreter Annotations for Matignon-LSF* (Version 1.0.0) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.25165783

Please also cite the source corpus:

Halbout, J., Fabre, D., Ouakrim, Y., Lascar, J., Braffort, A., Gouiffès, M., and Beautemps, D. (2024). Matignon-LSF: a Large Corpus of Interpreted French Sign Language. In *Proceedings of the LREC-COLING 2024 11th Workshop on the Representation and Processing of Sign Languages: Evaluation of Sign Language Resources*, pages 95–101, Torino, Italy. ELRA and ICCL.
