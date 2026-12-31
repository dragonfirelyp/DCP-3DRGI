# Depth confidence prediction for universal three-dimensional laser gated range-intensity correlation imaging

## Abstract

Laser range-gated 3D imaging enables long-range anti-interference perception, and range-intensity correlation allows it to efficiently recover per-pixel depth from two or three gated images. However, in complex real-world environments such as fog, rain, and snow, backscattering and ambient noise introduce substantial uncertainty into per-pixel intensity measurements, destabilizing depth recovery and creating an urgent need for physically meaningful pixel-level depth confidence estimation. Existing confidence estimation methods for this imaging modality are either developed under ideal laboratory conditions, making it difficult to reliably quantify confidence in high-noise, strongly scattering environments, or inapplicable to universal range-intensity correlation methods without explicit analytical expressions. To address this issue, we propose a physics-driven confidence estimation framework for laser range-gated 3D imaging. Starting from the error propagation law and modeling photon shot noise as a Poisson process, and further combining unbiased statistical estimation with the implicit function theorem, we establish a universal uncertainty propagation mechanism from the intensity domain to the depth domain. This mechanism enables physically meaningful pixelwise normalized confidence to be obtained even when the range-intensity correlation does not admit an explicit analytical expression. Extensive experiments on real-world data collected under complex weather conditions demonstrate that, compared with representative baseline methods, our approach provides more reliable confidence estimation. The results demonstrate that our method can accurately reflect the degree of depth jitter and the magnitude of relative confidence. On the Gated2Depth test set, our approach reduces AUSE by 29.2% at night and 7.0% during the day relative to the best-performing baseline, improves AUC by 15.1% and 11.6%, and increases the SROCC magnitude by 88.2% and 57.6%, respectively, with consistent ranking gains also observed across weather regimes on Seeing Through Fog. Overall, these results demonstrate consistent improvements in uncertainty ranking and error discrimination across the evaluated daytime and nighttime conditions, with the largest gains observed at night when photon shot noise dominates.

## Code and Model Release

> **Note:** This paper is currently under review.
>
> - ✅ **Evaluation code** is publicly available in this repository.
> - 🔒 **Pretrained weights** will be released upon acceptance of the paper.
>
> We appreciate your interest and patience. Please star ⭐ this repo to stay updated.
```[cite: 4, 5]
