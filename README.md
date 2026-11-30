# Math-paper

Research papers by Guehern Hwang (Department of Mathematics, Ajou University).

## Papers

| Paper | Status | PDF |
|---|---|---|
| An Exact Decomposition of the Divisor Summatory Function and Fixed-j Asymptotics | Finished | [PDF](papers/An_Exact_Decomposition_of_the_Divisor_Summatory_Function_and_Fixed-j_Asymptotics/An_Exact_Decomposition_of_the_Divisor_Summatory_Function_and_Fixed-j_Asymptotics.pdf) |

## Layout

```
papers/<Paper_Title>/
├── <Paper_Title>.pdf        # compiled PDF (copied here by latexmk)
└── paper/
    ├── main.tex
    ├── latexmkrc
    └── sections/            # section files and references.bib
templates/new-paper/         # skeleton for a new paper
```

## Starting a new paper

1. Copy the folder `templates/new-paper/` to `papers/<Paper_Title>/` (it contains `paper/`).
2. In `latexmkrc`, set `$pdf_name` to `<Paper_Title>`; in `main.tex`, set the title.
3. Build from `papers/<Paper_Title>/paper/` with `latexmk main.tex` (the copy step uses Windows `cmd`).
4. Add a row to the table above.
