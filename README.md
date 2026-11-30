# PolarFog

<p align="center">
  <b>PolarFog: Physics-Informed Information Fusion for Controllable Foggy Polarization Image Generation</b>
</p>

<p align="center">
  <a href="#overview">Overview</a> |
  <a href="#video-demo">Video Demo</a> |
  <a href="#visual-results">Visual Results</a> |
  <a href="#installation">Installation</a> |
  <a href="#inference">Inference</a> |
  <a href="#citation">Citation</a>
</p>

---

## Overview

**PolarFog** is a physics-informed fusion imaging framework for controllable foggy polarization image generation from a clear intensity image.

Polarization imaging provides useful information for vision and restoration tasks in foggy environments. However, acquiring strictly pixel-aligned clear and foggy polarization image pairs in real-world scenes is difficult. PolarFog aims to alleviate this data bottleneck by generating foggy polarization-related images under controllable fog densities.

Given a clear intensity image, PolarFog can generate:

- Foggy intensity image `I`
- Maximum polarization image `Imax`
- Minimum polarization image `Imin`
- Degree of linear polarization image `DoLP`

---

## Video Demo

The demos show the clear input, the generated foggy intensity, and the corresponding degree of linear polarization (DoLP).

[Watch all three videos side by side](https://polarhi.github.io/PolarFog/demo.html)

| Clear Input | Generated Foggy Intensity | Generated DoLP |
| :---: | :---: | :---: |
| [Open MP4](https://github.com/polarhi/PolarFog/raw/main/assets/clear.mp4) | [Open MP4](https://github.com/polarhi/PolarFog/raw/main/assets/foggy_intensity.mp4) | [Open MP4](https://github.com/polarhi/PolarFog/raw/main/assets/dolp.mp4) |


---

## Visual Results

The figures below are taken from the manuscript and its supplementary material.

### Generation across fog densities

<p align="center">
  <img src="assets/figures/fig5_density.jpg" width="920">
</p>

On the polar test set, fog density increases from top to bottom. Each row shows the generated intensity image `I`, `Imax`, `Imin`, the predicted DoLP, and the reference DoLP.

### Results on GoPro and O-HAZE

<p align="center">
  <img src="assets/figures/fig7_external.jpg" width="920">
</p>

PolarFog applied to clear intensity images from external datasets. (a) GoPro. (b) O-HAZE. Purple boxes mark the enlarged regions.

### Real-world polarization defogging

<p align="center">
  <img src="assets/figures/fig11_defog.jpg" width="920">
</p>

A network trained on Polar-GoPro, tested on real aerial foggy scenes and compared with intensity-based and polarization-based defogging methods.

### Additional qualitative results

<p align="center">
  <img src="assets/figures/figs5_more.jpg" width="820">
</p>

Further generation examples on GoPro (a) and O-HAZE (b) under different fog densities.

<p align="center">
  <img src="assets/figures/figs8_defog.jpg" width="920">
</p>

Additional real-world defogging pairs. Each pair shows the foggy intensity image and the restored result.

---

## Installation

More details will be published soon.
