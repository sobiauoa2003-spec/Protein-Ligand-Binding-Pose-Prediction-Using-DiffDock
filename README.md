 Drug–Target Interaction Prediction (DiffDock)

Predict how small-molecule ligands bind to a protein target. Give the tool a protein structure (PDB) and one or more ligands (SMILES), and it returns ranked docking poses with confidence scores, using [DiffDock](https://github.com/gcorso/DiffDock), a diffusion-based molecular docking model.

 Features

- Blind docking: no binding pocket needs to be specified
- Multiple ligands per run, one SMILES per line
- Several poses per ligand, ranked by confidence
- Adjustable sampling: number of samples, inference steps and batch size

 Inputs

| Parameter | Required | Description |
|---|---|---|
| `protein_pdb_file` | Yes | Protein structure in PDB format |
| `ligand_description` | Yes | Ligand(s) as SMILES strings, one per line |
| `samples_per_complex` | No | Number of poses to generate per ligand |
| `inference_steps` | No | Number of diffusion (denoising) steps |
| `batch_size` | No | Number of samples processed in parallel |

 Outputs

| Output | Description |
|---|---|
| `predictions` | Ranked poses and confidence scores for each ligand |
| `protein_pdb_string` | The protein structure returned as a PDB string, for visualisation alongside the poses |

 Example

Input

Protein: [`protein.pdb`](protein.pdb) (17,661 atoms, chains A and B)

Ligands:

CC(=O)Nc1ccc(O)cc1
Cn1cnc2c1c(=O)n(C)c(=O)n2C


 SMILES | Compound |
|---|---|---|
| 1 | `CC(=O)Nc1ccc(O)cc1` | Paracetamol (acetaminophen) |
| 2 | `Cn1cnc2c1c(=O)n(C)c(=O)n2C` | Caffeine |

 Output

Five poses were generated for each ligand. Scores are in [`diffdock_ranking.csv`](diffdock_ranking.csv):

| Ligand | Rank | Confidence score |
|---|---|---|
| 1 | 1 | 0.2553 |
| 1 | 2 | 0.0761 |
| 1 | 3 | 0.0383 |
| 1 | 4 | 0.0046 |
| 1 | 5 | -0.0135 |
| 2 | 1 | -0.2575 |
| 2 | 2 | -0.5273 |
| 2 | 3 | -0.6277 |
| 2 | 4 | -1.1216 |
| 2 | 5 | -1.8508 |

The top-ranked pose for ligand 1 is saved as a protein–ligand complex in [`complex_Lig_1_Pose_1.pdb`](complex_Lig_1_Pose_1.pdb). The protein is written as `ATOM` records and the ligand as `HETATM` records (residue `LIG`, chain `L`). Open it in PyMOL, ChimeraX or Mol* to inspect the binding pose.

 Reading the confidence score

- The score is a relative measure of how confident the model is in a pose. It is **not** a binding affinity.
- Higher is better. Scores above 0 indicate higher confidence, and scores below -1.5 indicate low confidence.
- Compare poses of the **same** ligand with each other. Scores across different ligands depend on ligand size and type, so do not read them as relative binding strength.
- In this example, paracetamol has a positive top score (0.2553), while caffeine's best pose is negative (-0.2575), so its predicted poses are less reliable.

Repository structure

```
.
├── README.md
├── protein.pdb                  # Input protein structure
├── complex_Lig_1_Pose_1.pdb     # Top-ranked pose for ligand 1 (protein + ligand)
└── diffdock_ranking.csv         # Confidence scores for all poses
```

 Output file formats

diffdock_ranking.csv`

| Column | Description |
|---|---|
| `ligand` | Index of the ligand in the input list (1-based) |
| `rank` | Pose rank for that ligand (1 = most confident) |
| `confidence_score` | DiffDock confidence score |
 Limitations

- Predictions are computational and need experimental validation.
- Confidence scores are not binding affinities. Use a scoring or free-energy method for affinity estimates.
- Blind docking over a large protein (this example has two chains) can return poses at multiple sites.



