# Supplementary Material for CPAIOR 2026 Paper

This repository contains the online supplementary material for the CPAIOR 2026 paper:

**"Integrating Bayesian Optimization and Combinatorial Optimization for LEO Satellite Constellation Design"**

## Overview

Due to the page limitation of the CPAIOR 2026 proceedings, extended dataset statistics and additional experimental results are provided in this repository.

The main paper presents summarized results and representative visualizations. This repository provides complete distribution statistics and full per-instance results for all 141 benchmark instances.

## Contents

- `Supplementary.pdf`  
  Supplementary document containing:
  - Distribution of graph statistics (|V|, |E|, density)
  - Summary statistics for single and dual constellation settings
  - Performance comparison between PINCH and Gurobi

- `single_constellation_results.xlsx`  
  Full per-instance experimental results for 81 single-constellation instances.

- `dual_constellation_results.xlsx`  
  Full per-instance experimental results for 60 dual-constellation instances.

- `single_constellation_graph_data.xlsx`  
  Graph statistics for single-constellation instances.

- `dual_constellation_graph_data.xlsx`  
  Graph statistics for dual-constellation instances.

## Experimental Scope

The 141 benchmark instances are generated from constellation configurations within the parameter ranges described in the *Experimental Setting* section of the main paper.

All statistics reported in the supplementary document are directly derived from the experimental results included in this repository.

## Reproducibility

The repository contains complete per-instance objective values, runtimes, and constellation parameters for both PINCH and Gurobi, enabling full reproducibility of the reported summary statistics.