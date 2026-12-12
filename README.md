# Ligand parameterisation with ACPYPE

**Generate a GROMACS-ready topology (`.itp`) for a small-molecule ligand from a MOL2 file, using GAFF2 atom types and AM1-BCC charges.**

Protein force fields such as AMBER and CHARMM do not cover arbitrary
small molecules, so a ligand needs its own parameters before it can go into an MD
simulation. This repository is a short, working example of that step:
[ACPYPE](https://github.com/alanwilter/acpype) wraps AmberTools' `antechamber`
to assign **GAFF2** types and **AM1-BCC** charges, then writes the result in
GROMACS format.

The example ligand, `MU3116_keep1` (55 atoms, 58 bonds, neutral), comes from the
LRRK2 WD40 analog series — see
[LRRK2_WD40_Analog_Scoring](https://github.com/nancyihechu/LRRK2_WD40_Analog_Scoring).

## Contents

```
ACPYPE-4-WD40.ipynb   the workflow, with each flag explained
input/ligA.mol2       the example ligand
output/ligA.itp       the topology it produces (ACPYPE 2023.10.27), committed
                      so you can inspect the result without running anything
```

## Requirements

- Python 3
- [ACPYPE](https://github.com/alanwilter/acpype)
- AmberTools — supplies `antechamber`, which does the actual charge fitting
- RDKit — used for an input sanity check
- GROMACS — only for using the topology downstream, not for making it

```bash
conda install -c conda-forge rdkit ambertools acpype
```

`antechamber` must be on your `PATH`; `conda activate` handles that. Check with
`which antechamber` before running the notebook.

## Quickstart

```bash
git clone https://github.com/nancyihechu/ligand-parametrization-acpype.git
cd ligand-parametrization-acpype
jupyter lab ACPYPE-4-WD40.ipynb     # run the cells in order
```

Or go straight to the one command that matters:

```bash
acpype -i input/ligA.mol2 -b ligA -c bcc -a gaff2 -o gmx -w
```

| flag | meaning |
|---|---|
| `-i` | input structure (MOL2) |
| `-b` | basename for the output files |
| `-c bcc` | derive **AM1-BCC** charges with `antechamber` |
| `-a gaff2` | assign **GAFF2** atom types |
| `-o gmx` | write GROMACS-format output |
| `-w` | work in a fresh directory, overwriting any previous run |

Add `-n <charge>` for a charged ligand. The notebook reads the net formal charge
with RDKit and passes it automatically.

## Output

ACPYPE writes a `ligA.acpype/` directory; the notebook keeps the one file a
GROMACS run needs and deletes the rest.

| File | What it is |
|---|---|
| `ligA_GMX.itp` | **the topology** — atom types, charges, bonds, angles, dihedrals. Kept as `output/ligA.itp`. |
| `ligA_GMX.gro` | ACPYPE's coordinates. Keep this only if you want them instead of your own docked pose. |
| `ligA_AC.prmtop`, `ligA_AC.inpcrd` | the Amber-format equivalents |

### Using it in a GROMACS system

Include the topology **after** the force field and **before** the solvent, then
list the ligand under `[ molecules ]`:

```
#include "amber99sb-ildn.ff/forcefield.itp"
#include "ligA.itp"
#include "amber99sb-ildn.ff/tip3p.itp"

[ molecules ]
Protein   1
ligA      1
SOL       8420
```

GAFF2 belongs to the Amber family, so pair it with an Amber protein force field.
Combining it with CHARMM or OPLS would be inconsistent.

## Notes

- **The MOL2 file carries a `USER_CHARGES` block, but `-c bcc` recomputes the
  charges.** That is deliberate: GAFF2 was parameterised against AM1-BCC, so
  carrying over arbitrary user charges makes the topology internally
  inconsistent. Use `-c user` if you specifically need to keep them.
- Charge fitting is the slow step — expect a minute or two for a ligand this
  size, and considerably longer for anything much larger.
- `MolFromMol2File(..., sanitize=False)` is used on purpose. Sanitisation
  rejects unusual valences that are common in docked poses, and only the
  composition is needed here, not a cleaned molecule.

## Licence

The code and notebook in this repository are released under the
[MIT licence](LICENSE).

The tools it calls are **separately licensed and are not distributed here**:

| Tool | Licence |
|---|---|
| ACPYPE | GPL-3.0 |
| AmberTools / `antechamber` | its own terms — see the AmberTools licence |
| RDKit | BSD-3-Clause |
| GROMACS | LGPL-2.1 |

Install them from conda-forge as shown above rather than copying them into a
project. An earlier version of this repository included a copy of `acpype.py`;
it has been removed, because redistributing GPL-3.0 code inside an
otherwise-MIT repository without its licence text is not something a reader can
rely on.

## Citation

If this workflow is useful, please cite the tools it depends on:

- **ACPYPE** — Sousa da Silva & Vranken, *BMC Research Notes* **5**, 367 (2012)
- **GAFF2 / antechamber** — Wang et al., *J Comput Chem* **25**, 1157–1174 (2004)
- **AM1-BCC charges** — Jakalian et al., *J Comput Chem* **23**, 1623–1641 (2002)
- **RDKit** — [rdkit.org](https://www.rdkit.org)
- **GROMACS** — Abraham et al., *SoftwareX* **1–2**, 19–25 (2015)
