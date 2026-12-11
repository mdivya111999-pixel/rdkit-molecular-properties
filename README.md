# rdkit-molecular-properties
from rdkit import Chem
from rdkit.Chem import Draw
from rdkit.Chem import rdMolDescriptors
aspirine = Chem.MolFromSmiles("CC(=O)OC1=CC=CC=C1C(=O)O")
caffeine = Chem.MolFromSmiles("CN1C=NC2=C1C(=O)N(C(=O)N2C)C")
print ("Aspirin Formula: ", rdMolDescriptors.CalcMolFormula(aspirin))
print ("Caffeine Formula: ", rdMolDescriptors.CalcMolFormula(caffeine))
