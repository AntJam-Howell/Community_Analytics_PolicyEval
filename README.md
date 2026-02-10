# PAF 516: Community Analytics & Policy Evaluation

Welcome to the PAF 516 lab repository. This repo contains all R lab tutorials, assignments, and data for the course.

---

## Getting Started

### 1. Install R and RStudio

If you haven't already, download and install:

- **R** (version 4.3+): [https://cran.r-project.org/](https://cran.r-project.org/)
- **RStudio Desktop** (free): [https://posit.co/download/rstudio-desktop/](https://posit.co/download/rstudio-desktop/)

### 2. Download or Clone This Repo

**Option A — Download the full repo (recommended for beginners):**

1. Click the green **Code** button at the top of this page
2. Select **Download ZIP**
3. Unzip the folder to a location on your computer (e.g., your Documents folder)

**Option B — Download a single module:**

Go to the [Releases](https://github.com/AntJam-Howell/Community_Analytics_PolicyEval/releases) page and download the ZIP for the module you need.

**Option C — Clone with Git (if you're comfortable with Git):**

```bash
git clone https://github.com/AntJam-Howell/Community_Analytics_PolicyEval.git
```

### 3. Open the R Project

1. Navigate to the downloaded/cloned folder
2. Double-click **`PAF516.Rproj`** — this will open the project in RStudio

### 4. Install All Required Packages

In the RStudio console, run:

```r
renv::restore()
```

This will automatically install every package needed for the course at the correct versions. This may take a few minutes the first time.

> **Note:** If prompted to install `renv` itself, type `y` and press Enter.

---

## Repo Structure

```
PAF516-Labs/
├── PAF516.Rproj              # Open this in RStudio
├── renv.lock                  # Package versions (do not edit)
├── data/
│   ├── module1/               # Data files for each module
│   ├── module2/
│   └── ...
├── Module_01/
│   ├── lab_instructions.Rmd   # Guided tutorial (work through this first)
│   └── lab_assignment.Rmd     # Assignment (submit this)
├── Module_02/
│   ├── lab_instructions.Rmd
│   └── lab_assignment.Rmd
└── ... (through Module_07)
```

---

## Working on a Lab

1. Open `PAF516.Rproj` in RStudio
2. Navigate to the module folder (e.g., `Module_02/`)
3. Open `lab_instructions.Rmd` — work through the tutorial step by step
4. Open `lab_assignment.Rmd` — complete the assignment and knit to HTML for submission

---

## Data Access

All datasets are saved in the `data/` folder so you can work offline. Some labs also include code to pull data directly from the Census API via `tidycensus`. If you have any trouble with the API, use the saved backup files (marked with a `_protected` suffix, e.g., `ACS_pov_protected.csv`).

---

## Troubleshooting

- **`renv::restore()` fails:** Make sure you opened the project via `PAF516.Rproj` (not just a single .Rmd file). Try `renv::restore(prompt = FALSE)` if prompted repeatedly.
- **Package won't load:** Run `renv::restore()` again — a package may not have installed fully.
- **Census API errors:** Use the `_protected` backup data files in the `data/` folder instead.
- **General questions:** Post on Yellowdig for help from classmates and the TA.
- **Specific questions:** Email the TA (cc the Instructor).

---

## Important

- Do **not** edit `renv.lock` or files in the `renv/` folder
- Do **not** rename or move files within the project — file paths are relative to the project root
- Always open the project via `PAF516.Rproj` to ensure paths and packages work correctly
