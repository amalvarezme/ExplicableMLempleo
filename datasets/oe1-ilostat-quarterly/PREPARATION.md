# Official preparation of `oe1-ilostat-quarterly` (version 1)

The single preparation the proof of concept and the full experiments both read.
Change it here, never in an experiment's own code.

## Source

- File: `.papersmith/cache/oe1-r05/ilostat/panel.csv`
- sha256: `2068f33fb771239df052eda6776a2013aa29a6095ce3b965713bde74c74f5f50`
- Rows: 2712; groups (country): 28

## Steps

1. Read `.papersmith/cache/oe1-r05/ilostat/panel.csv`; check its sha256 against the value above and refuse on mismatch.
2. Assign every `country` to one of 28 folds by stratified group k-fold on `group` (seed 1701); no subject appears in two folds.
3. A row's fold is its group's fold, read from `splits.json` (`assignment`).

## Parameters

| Parameter | Value |
|---|---|
| label | `group` |
| group | `country` |
| folds | 28 |
| seed | 1701 |

## Folds

| Fold | Rows | Groups | Classes |
|---|---|---|---|
| 0 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 1 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 2 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 3 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 4 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 5 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 6 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 7 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 8 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 9 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 10 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 11 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 12 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 13 | 107 | 1 | {"Balkans": 0, "Europe": 107, "Other Latin America": 0, "Pacific Alliance": 0} |
| 14 | 106 | 1 | {"Balkans": 0, "Europe": 0, "Other Latin America": 106, "Pacific Alliance": 0} |
| 15 | 106 | 1 | {"Balkans": 0, "Europe": 0, "Other Latin America": 0, "Pacific Alliance": 106} |
| 16 | 103 | 1 | {"Balkans": 0, "Europe": 103, "Other Latin America": 0, "Pacific Alliance": 0} |
| 17 | 102 | 1 | {"Balkans": 0, "Europe": 0, "Other Latin America": 0, "Pacific Alliance": 102} |
| 18 | 98 | 1 | {"Balkans": 0, "Europe": 0, "Other Latin America": 0, "Pacific Alliance": 98} |
| 19 | 94 | 1 | {"Balkans": 0, "Europe": 94, "Other Latin America": 0, "Pacific Alliance": 0} |
| 20 | 91 | 1 | {"Balkans": 91, "Europe": 0, "Other Latin America": 0, "Pacific Alliance": 0} |
| 21 | 88 | 1 | {"Balkans": 0, "Europe": 88, "Other Latin America": 0, "Pacific Alliance": 0} |
| 22 | 82 | 1 | {"Balkans": 0, "Europe": 82, "Other Latin America": 0, "Pacific Alliance": 0} |
| 23 | 77 | 1 | {"Balkans": 0, "Europe": 77, "Other Latin America": 0, "Pacific Alliance": 0} |
| 24 | 76 | 1 | {"Balkans": 0, "Europe": 0, "Other Latin America": 76, "Pacific Alliance": 0} |
| 25 | 66 | 1 | {"Balkans": 0, "Europe": 0, "Other Latin America": 0, "Pacific Alliance": 66} |
| 26 | 64 | 1 | {"Balkans": 64, "Europe": 0, "Other Latin America": 0, "Pacific Alliance": 0} |
| 27 | 61 | 1 | {"Balkans": 61, "Europe": 0, "Other Latin America": 0, "Pacific Alliance": 0} |
