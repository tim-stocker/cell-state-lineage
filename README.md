CellStateLineage

A package that places the cells in an scRNA-seq experiment on a pseudotime cell-state trajectory which describes the transition from the healthy state to some perturbed state.

Description:

Single-cell gene expression data is very noisy, especially for experiments involving perturbations. A possible explanation for this is out-of-sync cell states across the sample caused by uneven perturbation. The result is a group of cells which all have slightly different gene expression profiles representing different points along a cell-state trajectory that extends from healthy cells to fully perturbed cells. The purpose of this package is to align cells along this pseudotime axis, which may reduce noise in the sample by allowing the partitioning of cells into similar states/pseudotime zones. This package is primarily designed to analyze scRNA-seq data from viral and drug perturbations in cell culture experiments. 

