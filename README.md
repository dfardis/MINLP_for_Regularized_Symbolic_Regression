# MINLP for regularized symbolic regression

Supplementary material of the paper:

> D. M. Fardis, R. Tumbalam Gooty, N. V. Sahinidis, A. Garciadiego, S. Lee. *Advances in MINLP for symbolic
> regression: Improved formulations and regularization.*

Please cite this paper if you use the data or results of this repository.

## Model and implementation

The MINLP model for symbolic regression and its implementation in Python are available at
<https://github.com/IDAES/idaes-pySTAR>. If you use the implementation, please cite the paper above.

## Contents

- `data/`: the training and test datasets of the Feynman laws and of the leaching case study.
- `results/`: the results of all symbolic regression runs of the paper, one file per run, together with tables of all
  runs and summaries.
- `figures/`: the figures of the paper and additional figures.

## License

BSD 3-Clause License (`LICENSE`), except the files `info.txt`, `trndata.txt` and `tstdata.txt` in `data/feynman`,
which are copied from the repository of Kim et al. (2023), <https://github.com/INFORMSJoC/2022.0050>, and are
distributed under its license (`data/feynman/LICENSE_Kim_et_al`).
