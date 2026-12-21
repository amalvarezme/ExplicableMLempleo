# Toy dataset `fg-tpl-toy`

Seeded synthetic data for the proof of concept. Same parameters, same bytes.

| Parameter | Value |
|---|---|
| kind | classification |
| seed | 1701 |
| n_subjects | 28 |
| n_per_subject | 8 |
| channels | 1 |
| label_per | trial |

- File: `fg-tpl-toy.csv` (224 rows, 4 columns)
- sha256: `d667dc3c41cb4a339d6cf703f83af844915ab9eb7885ce79fd19f72c0ebf6b29`
- Labels: two balanced classes, alternating per subject.
- Features: Gaussian, class-dependent mean, plus a per-subject offset.

Regenerate: `python3 skills/datasets/scripts/datasets_cli.py synth --slug fg-tpl-toy --kind classification --seed 1701 --n-subjects 28 --n-per-subject 8 --channels 1 --label-per trial --force`
