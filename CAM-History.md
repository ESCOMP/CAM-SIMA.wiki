CAM History is the mechanism for configuring and generating diagnostic output from a model run. It is also used to generate initial-data files and aids in the model-restart process by saving the state of diagnostic fields whose processing window (e.g., averaging, standard deviation) crosses a restart-write cycle.

This document describes the implementation of CAM history in CAM. For information on configuring CAM diagnostic output, please consult (_for the love of Barney, someone please write a configuration document_).

## Table of Contents
- [History initialization](#History-initialization)
    - [Reading and processing the history configuration](#Reading-and-processing-the-history-configuration)
    - [Setting up the history data structures](#Setting-up-the-history-data-structures)
- [Capturing history output](#Capturing-history-output)
- [Defining new history files](#Defining-new-history-files)
- [Writing a history file](#Writing-a-history-file)
- [Defining history restart files](#Defining-history-restart-files)
- [Writing a history restart file](#Writing-a-history-restart-file)
- [Reading a history restart file](#Reading-a-history-restart-file)

## History initialization

### Reading and processing the history configuration
- The allowable history configuration keywords are defined in cime_config/hist_config.py in `_HIST_CONFIG_ENTRY_TYPES`.

### Setting up the history data structures

## Capturing history output

## Defining new history files

## Writing a history file

## Defining history restart files

## Writing a history restart file

## Reading a history restart file