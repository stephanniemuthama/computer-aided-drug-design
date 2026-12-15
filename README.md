# computer-aided-drug-design
from FASTA file to molecular docking
Step 1: protein identification, download, and preparation.
I identified my protein of interest, Plasmepsin II from Plasmodium falciparum, a key malaria drug target. It helps the parasite break down hemoglobin, so blocking it is a promising antimalarial strategy.
Download the protein in PDB format from the Protein Data Bank. Consider selecting a halo protein, checking whether a ligand is bound, and accounting for mutations, engineering, and tags.
Protein preparation involves removing non-specific residues such as water and bound ligands, then adding charges. I used UCSF Chimera to do this, then saved the protein as ILFcleaned. In PyMOL, load the raw and cleaned proteins to note their differences.

Step 2: identification of binding site
The binding site is used during docking. I used the DogSiteScorer website to identify it. I loaded the 1LF3 FASTA file into DogSiteScorer and ran the binding site prediction. The first pocket is the preferred one because of its drugability score and size. I downloaded the results. I used PyMOL to identify the residues in the predicted active site.

Step 3: ligand preparation
I downloaded the SDF file and copied the SMILES of luteolin, quercetin, and apigenin from PubChem. The SDF files show the 3D structures in PyMOL.
PubChem IDs: luteolin- 5280445, Quercetin- 5280343, and Apigenin- 5280443.
I saved the SMILES in a text file and uploaded it to SWISSADME for drug-likeness screening. All compounds passed this screening.

Step 4: molecular docking
I used PyRx in this step. I loaded the cleaned 1LF3 protein and the compounds' SDF files into PyRx. I selected the residues in the active site and used them to define the docking grid box.
The next step was energy minimization of the ligands using the Vina wizard. Then I ran docking using AutoDock Vina. This produced a table with the docking scores, which showed Luteolin and Quercetin as the better ligands.
I exported the docking poses for the ligand-protein complexes in pdqt format. I used them to generate 3D interaction images in Biovia Discovery Studio (DS). In DS, I created 2D ligand interaction diagrams showing the bonds between each ligand and the protein.
