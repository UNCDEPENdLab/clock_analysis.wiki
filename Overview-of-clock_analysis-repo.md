## Overview

This repository contains analyses of behavior, fMRI, and MEG data for the emotional clock paradigm. The paradigm and normative computational modeling findings are described in Hallquist & Dombrovski (2019): https://www.sciencedirect.com/science/article/pii/S0010027718302907.

## Required software

- R 3.6 or later
- R packages: tidyverse, lme4, afex, coxme
- MATLAB 2015b or later
- VBA-toolbox: https://github.com/MBB-team/VBA-toolbox
- FSL 6.0.1 or later
- AFNI version 19.0.26 or later 

Installing the software dependencies on a standard desktop computer would take a typical user approximately 3 hours to download and setup.

## Required resources

The fsl_pipeline subfolder contains scripts for voxelwise general linear modeling using FSL 6.0.1 or later. The scripts therein assume that the analysis pipeline is running on a TORQUE-based high-performance computing cluster. These could be adapted for execution on a desktop, but the core analyses would take many weeks to run.

## Subfolder structure

- [behavioral_pilot/](https://github.com/PennStateDEPENdLab/clock_analysis/tree/master/behavioral_pilot)
   * contains pilot data and analyses using the Frank TC model for n = 36 subjects.
- [coxme/](https://github.com/PennStateDEPENdLab/clock_analysis/tree/master/coxme)
   * contains multilevel Cox proportional hazard models for modeling within-trial dynamics such as effect of value or uncertainty on probability of responding at that moment.
- [fmri/](https://github.com/PennStateDEPENdLab/clock_analysis/tree/master/fmri)
   * contains all scripts for model-based fMRI processing and analysis of clock task data, as well as brain-to-behavior analyses of GLM clusters and hippocampal voxelwise time series

- [fmri/keuka_brain_behavior_analyses](https://github.com/PennStateDEPENdLab/clock_analysis/tree/master/fmri/keuka_brain_behavior_analyses): contains core analysis and plotting scripts for [hippocampal preprint](https://www.biorxiv.org/content/10.1101/2020.01.02.893255v1).
   * beta_cluster_import_pca_clean.R: conducts factor analyses on whole-brain fMRI activation betas for entropy and prediction. Used to examine separability of hippocampal activation relative to other regions and to compute factor scores for individual differences hippocampal prediction error sensitivity.
   * beta_cluster_behavior_analyses_clean.R: contains multilevel analyses relating response times and 'swings' (trial-wise changes in response times) to individual differences in hippocampal sensitivity to reward prediction errors and entropy, extracted from voxelwise GLM analyses. Used for analyses related to Figure 2e-h).
   * beta_double_dissociation.R: analyzes and plots the activation betas along the hippocampal long axis for reward prediction errors and entropy of the value distribution (Figure 2b, d).
   * load_medusa_data.R: loads event-locked deconvolved time series along the hippocampal long axis. Prepares these data for analysis.
   * medusa_event_locked_lmer_clean.R: conducts multilevel analyses of hippocampal activity as a function of antero-posterior location and time within trial. Used to for analyses and plots related to Figures 3 and 4 (ramping to value max and post-feedback activity, respectively).

- [fmri/hippo_voxelwise](https://github.com/PennStateDEPENdLab/clock_analysis/tree/master/fmri/hippo_voxelwise): contains scripts for generating hippocampal masks, long axis position, and alignment of deconvolved time series to events in the experiment.

- [meg/](https://github.com/PennStateDEPENdLab/clock_analysis/tree/master/meg)
   * contains data from the MEG session and analysis scripts

- [td_model/](https://github.com/PennStateDEPENdLab/clock_analysis/tree/master/td_model)
   * (not currently used) Microstimulus temporal difference model from Ludvig and colleagues.

## Computational modeling

The code for fitting the StrategiC ExPloration/ExPloitation of Temporal Instrumental Contingencies (SCEPTIC) model to behavioral data is located here: https://github.com/DecisionNeurosciencePsychopathology/temporal_instrumental_agent/tree/master/clock_task/vba_fmri.

The clock_analysis repository uses the outputs of the SCEPTIC pipeline at several points to conduct model-based fMRI analyses linking BOLD activity with model-based decision signals such as entropy of the value distribution, reward prediction error, or expected value. The temporal_instrumental_agent repository contains all of the data and computational modeling code used in Hallquist & Dombrovski (2019), *Cognition*.