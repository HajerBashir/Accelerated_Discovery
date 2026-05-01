# Accelerated_Discovery
small change changes the "Diffusion Signature."
Chemical Graph Diffusion & Structural Perturbation
This repository contains the core research code for my PhD project, focusing on human-guided graph diffusion for molecular analysis. It builds upon my MSc foundation by shifting from generic network analysis to a chemistry-aware framework.
Research Overview
The goal of this project is to quantify similarity and identify structural perturbations between molecules by simulating how information "diffuses" across a chemical graph.  

Key Evolution (MSc to PhD)
Unlike standard graph diffusion, this model incorporates specific chemical domain knowledge:  

Chemistry-Aware Representation: Instead of unlabeled nodes, we use RDKit to extract atomic numbers and aromaticity.  

Weighted Edges: Connections are weighted based on bond types (Single, Double, Aromatic).
Human Guidance ($W$): Introduced a Guidance Matrix that allows a researcher to steer the diffusion process toward specific chemical functional groups or "important" atoms.  🛠️ Technical StackLanguage: PythonChemistry Engine: RDKit  Tensor Math: PyTorch (for matrix diffusion and Laplacian calculations)  Environment: Jupyter Notebook / Anaconda
Human Guidance ($W$): Introduced a Guidance Matrix that allows a researcher to steer the diffusion process toward specific chemical functional groups or "important" atoms.  🛠️ Technical StackLanguage: PythonChemistry Engine: RDKit  Tensor Math: PyTorch (for matrix diffusion and Laplacian calculations)  Environment: Jupyter Notebook / Anaconda
