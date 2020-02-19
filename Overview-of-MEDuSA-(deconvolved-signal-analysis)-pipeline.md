Our preprint, Dombrovski, Luna, & Hallquist (https://www.biorxiv.org/content/10.1101/2020.01.02.893255v1) contains a novel analytic approach in which we use deconvolved activity from hippocampal voxels to examine temporal dynamics during the decision and feedback phases of the clock task. This page provides a brief overview of the scripts involved in generating the data for these analyses.

## Overview of MEDuSA procedure

Specifically, the data presented in Figures 3 and 4 of the preprint above were generated using the approach below. We have termed this analysis MEDuSA: Multilevel Event-related Deconvolved Signal Analysis. As the name suggests, the approach builds on the following procedures:

1. Generate masks of voxels within a structure of interest.
2. Run the [Bush & Cisler 2013](https://www.ncbi.nlm.nih.gov/pubmed/23602664) deconvolution algorithm on the preprocessed fMRI data for each run. Save the voxelwise deconvolved time series into a structured CSV file containing deconvolved time series for all voxels, runs, and subjects.
3. Use the timing of the experimental events to examine activity surrounding events of interest. For example, for the onset of the decision phase, identify a time window that encompasses the decision phase for each trial. Extract event-locked deconvolved activity for each trial.
4. Linearly interpolate event-locked BOLD activity within the window onto a consistent time grid so that all subjects have the same grid for formal analysis. Here, we interpolated onto a 1s grid based on fMRI data that were acquired with a 1s TR (i.e., interpolation without any temporal resampling).
5. For any deconvolved activity that extends into the occurrence of another experimental event, censor the estimates (i.e., replace them with missing values). This prevents the possibility that estimated activity for event X is due to the occurrence of the subsequent event Y.
6. Divide the deconvolved data into a set of topographically organized bins for simplifying the analysis. The bin names are stored as a column in the output.
7) For each topographical bin and time point, conduct a multilevel analysis of deconvolved neural activity in which trial and subject are treated as random (trial nested within subject).
8) Correct for multiple models (bins x time points) using the Benjamini-Yekutieli false discovery rate correction on the p-values from each multilevel analysis. This FDR correction allows for arbitrary dependency in the tests, which is important given that time points and topographical bins are likely to be correlated.

## Scripts implementing MEDuSA

1. The masks for the Harvard-Oxford and CoBrALab atlases of the hippocampus are warped into the MNI 2009c template space and resampled to 2.3mm isotropic.
    - fmri/hippo_voxelwise/create_hippo_masks_cobra.bash
    - fmri/hippo_voxelwise/transform_masks.bash

2. The hippocampal masks are mapped onto the long axis gradient by finding the most antero-inferior and postero-superior voxels within the mask. These are used as end points and a slope is computed that connects these points. To map the long axis onto a 0--1 normalized space (0 = most postero-superior, 1 = most antero-inferior), compute the percentile rank of each voxel along the line connecting the long axis. Write new NIfTI files for the long axis containing floating-point values representing position along the long axis.
  - fmri/hippo_voxelwise/get_hippo_voxels.R

3. 