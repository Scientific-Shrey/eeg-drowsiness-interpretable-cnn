# Drowsiness Detection from EEG

Summer project, Brain and Cognitive Science Club, IIT Kanpur (Jun–Aug 2024).

Model studied: Cui et al., *EEG-Based Cross-Subject Driver Drowsiness Recognition With an Interpretable Convolutional Neural Network*, IEEE TNNLS 2023 ([DOI](https://doi.org/10.1109/TNNLS.2022.3147208)).

## Problem
Tested whether an interpretable CNN for drowsiness detection relies on known neural markers, using EEG from people who drove a simulated car and reacted to lane drifts.

## Approach
Built an MNE pipeline (filtering, ICA artifact removal, epoching, spectral and time-frequency analyses), implemented the network in PyTorch, validated it on held-out subjects (leave-one-subject-out), and traced its decisions with activation maps.

## Result
Reached 77% accuracy on unseen subjects. Drowsy predictions used theta bursts and alpha spindles over centro-parietal sites, known markers of drowsiness, but alert ones leaned on eye movements.

## Contents
- `report.pdf`: project report
- Code: to be added

---
Shrey Solanki, IIT Kanpur · [github.com/Scientific-Shrey](https://github.com/Scientific-Shrey)
