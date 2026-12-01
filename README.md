# A Metric of Software Complexity for C 


## 1. Quick start

1. Download this repository (Code → Download ZIP), extract it and install Python 3 if needed. Open a terminal in the extracted folder and run:

   ```sh
   python -m pip install pandas openpyxl
   ```

2. Put the C code you want to analyze in a folder named `input` inside the extracted folder. This can be a single `.c` file or an entire C project.

3. Open `Reporter.py` and replace the `ROOT` and `OUT` paths near the bottom of the file with:

   ```python
   ROOT = "input"
   OUT = "results/complexity.xlsx"
   ```

4. Save the file and run:

   ```sh
   python Reporter.py
   ```

Open `results/complexity.xlsx`. Each row contains the measurements for one function.

If your system uses `python3` instead of `python`, use that command in both steps above.






## 2. Advanced use

**Analysis options.** At the bottom of `Reporter.py`, the `build_report()` call accepts the following options:

| Option | Default | Purpose |
| --- | --- | --- |
| `max_mb` | `12` | Maximum source-file size in MB; use `0` for no limit. |
| `wrap_macros` | `None` | List of project-specific macros wrapping function definitions. |
| `stabilize` | `False` | Enable optional brace stabilization. |
| `header_cleanup` | `False` | Enable optional header cleanup. |
| `debug_chain` | `False` | Print the deepest detected guard chain. |

**Output.** `Essential` is linear essential complexity; `NestingScores` contains the raw reasoning-pocket depths. For each of the two models (Power, exponent 2.5; Exp, exponential), the report gives essential nesting, accidental nesting and whole complexity. Whole complexity is the sum of linear essential complexity and both nesting portions of the chosen model. The two models are alternatives, not additive. Executable LOC and modified McCabe are also reported.

**Use from Python.** To analyze a project without editing `Reporter.py`, run the following from a separate Python file in the repository folder:

```python
from Reporter import build_report, write_excel_report

results = build_report(root="input", max_mb=0,
                       wrap_macros=None, stabilize=False,
                       header_cleanup=False, debug_chain=False)
write_excel_report(results, "results/complexity.xlsx")
```

The returned pandas DataFrame can also be exported using `results.to_csv("results/complexity.csv", index=False)` after the Excel export.

**Limitations and reproducibility.** Keep all repository files and subdirectories intact. The tool uses heuristic C parsing; unusual macros and parse errors may affect coverage. Check warnings and file-size limits before using the results. For research, cite the accompanying paper and record the tool commit, source-code revision, Python and package versions, and analysis options.
