# Quebrachitol-Derived SGLT2 Inhibitor Library

A virtual library of **746 quebrachitol-derived analogues** designed and prioritised as candidate
inhibitors of the human sodium–glucose co-transporter 2 (SGLT2), together with the docking
workflow and manuscript materials behind it.

Quebrachitol (2-*O*-methyl-L-*chiro*-inositol) is a naturally occurring cyclitol. Because its
polyhydroxylated ring mimics the sugar recognised by SGLT2, it is used here as the glycoside-like
anchor of a fragment-growing campaign, in the spirit of the C-aryl glucoside drugs
(dapagliflozin, empagliflozin, canagliflozin).

> **Status:** research code and data accompanying a manuscript in preparation. Not validated
> experimentally. Nothing here is a therapeutic recommendation.

---

## Contents

| Path | Description |
| --- | --- |
| `quebrachitol_sglt2_library.sdf` | The full library: 746 molecules, 2D coordinates, with design and property fields |
| *(add remaining files here)* | |

## The library

`quebrachitol_sglt2_library.sdf` is a V2000 SD file. Molecules are numbered
`QB_SGLT2_0001` … `QB_SGLT2_0746`, all SMILES are unique, and every entry carries the
following data fields:

| Field | Meaning |
| --- | --- |
| `SMILES` | Isomeric SMILES of the analogue |
| `Rank` | Position in the prioritised list (1 = highest priority) |
| `NP_smiles`, `NP_variant` | The quebrachitol core used, and how it was derivatised |
| `Design_mode` | Which enumeration route produced the molecule |
| `Scaffold`, `Frag1`, `Frag2` | Central scaffold and appended fragments |
| `Linker1`, `Linker2` | Chemistry joining core, scaffold and fragments |
| `C_bond` | Whether the core–aryl connection is a C-glycosidic-type bond |
| `MW`, `LogP`, `TPSA`, `HBD`, `HBA` | Calculated physicochemical descriptors |
| `QED` | Quantitative estimate of drug-likeness |
| `SA` | Synthetic accessibility score (1 = easy, 10 = hard) |
| `PAINS` | Pan-assay interference substructure flag |

### How the library was built

Four enumeration routes were combined:

| `Design_mode` | Construction | Count |
| --- | --- | --- |
| `B:QB+Frag1+Frag2(chained)` | Core plus two chained fragments | 475 |
| `A:QB+Frag1` | Core plus a single fragment | 136 |
| `D:QB+Scaffold+Frag(chained)` | Core plus scaffold plus a fragment | 129 |
| `C:QB+Scaffold` | Core plus scaffold only | 6 |

Five core variants were used: the native cyclitol (`QB_native`, 381 molecules), a dimethyl ether
(`QB_2Me`, 251), a fluorinated dimethyl ether (`QB_F_2Me`, 64), and di- and tri-acetates
(`QB_2Ac`, 49; `QB_3Ac`, 1). 29 distinct aryl and heteroaryl fragments — indole, pyrrole,
benzothiophene, naphthol and others — were attached through six linker chemistries: methylene,
ethylene, propylene, carbamate, amide and ester. 663 of the 746 analogues (89%) carry a
C-glycosidic-type linkage, the motif responsible for the metabolic stability of the marketed
gliflozins.

### Property profile

Computed over all 746 entries:

| Descriptor | Min | Median | Max |
| --- | --- | --- | --- |
| MW (Da) | 350.4 | 460.5 | 545.0 |
| cLogP | −1.84 | 1.46 | 4.54 |
| TPSA (Å²) | 90.2 | 121.5 | 139.9 |
| HBD | 3 | 4 | 5 |
| HBA | 6 | 8 | 10 |
| QED | 0.20 | 0.42 | 0.73 |
| SA score | 4.8 | 5.6 | 6.0 |

The whole library sits inside Lipinski space and no member triggers a PAINS alert. TPSA is
high throughout, which is expected for a polyol series and consistent with the marketed
gliflozins. Synthetic accessibility is moderate: these are multi-step targets, not
one-pot chemistry.

## Reproducing the work

```bash
# inspect the library with RDKit
python -c "
from rdkit import Chem
supp = Chem.SDMolSupplier('quebrachitol_sglt2_library.sdf')
mols = [m for m in supp if m is not None]
print(len(mols), 'molecules')
print(mols[0].GetPropsAsDict())
"
```

*(Add the generation and docking scripts, the receptor structure and the run parameters here —
protein source and PDB ID, binding-site definition, box or grid, search exhaustiveness,
software and version, and how `Rank` was assigned.)*

## Citation

*(Add the manuscript reference once available.)*

## Licence

*(Choose one — e.g. MIT for the code, CC BY 4.0 for the data.)*
