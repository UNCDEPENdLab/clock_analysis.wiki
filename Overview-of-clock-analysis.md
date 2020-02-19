# Clock analysis repository

## Overview

This repository contains analyses of behavior, fMRI, and MEG data for the emotional clock paradigm. The paradigm and normative computational modeling findings are described in Hallquist & Dombrovski (2019): https://www.sciencedirect.com/science/article/pii/S0010027718302907.

## Subfolders

- behavioral_pilot/
   * contains pilot data and analyses using the Frank TC model for n = 36 subjects.
- coxme/
   * contains multilevel Cox proportional hazard models for modeling within-trial dynamics such as effect of value or uncertainty on probability of responding at that moment.
- fmri/
   * contains all scripts for model-based fMRI processing and analysis of clock task data, as well as brain-to-behavior analyses of GLM clusters and hippocampal voxelwise time series
- meg/
   * contains scripts and data for analyzing data from the MEG session
- td_model/
   * (not currently used) Microstimulus temporal difference model from Ludvig and colleagues.

## Computational modeling

The code for fitting the StrategiC ExPloration/ExPloitation of Temporal Instrumental Contingencies (SCEPTIC) model to behavioral data is located here: https://github.com/DecisionNeurosciencePsychopathology/temporal_instrumental_agent/tree/master/clock_task/vba_fmri.

The clock_analysis repository uses the outputs of the SCEPTIC pipeline at several points to conduct model-based fMRI analyses linking BOLD activity with model-based decision signals such as entropy of the value distribution, reward prediction error, or expected value. The temporal_instrumental_agent repository contains all of the data and computational modeling code used in Hallquist & Dombrovski (2019), **Cognition**.