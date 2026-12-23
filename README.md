<h1 align="center">TRACE: Reconnecting Fractured Tubular Structures in Point Clouds with Anatomical Image Evidence</h1>

<div align="center">

[![AAAI 2027](https://img.shields.io/badge/AAAI_2027-Accepted-4e8c45.svg)](https://github.com/yang-yanxin/TRACE)
[![Code](https://img.shields.io/badge/Code-Coming_Soon-2f80a8.svg)](#code)
[![GitHub stars](https://img.shields.io/github/stars/yang-yanxin/TRACE)](https://github.com/yang-yanxin/TRACE)

</div>

<p align="center">
Yanxin Yang<sup>1,2</sup>, Yaolei Qi<sup>1,2</sup>, Yiyang Zhang<sup>1,2</sup>, Shumei Miao<sup>3,1✉</sup>, Guanyu Yang<sup>1,2✉</sup><br>
<sup>1</sup> Key Laboratory of New Generation Artificial Intelligence Technology and Its Interdisciplinary Applications (Southeast University), Ministry of Education<br>
<sup>2</sup> Jiangsu Province Joint International Research Laboratory of Medical Information Processing<br>
<sup>3</sup> Department of Information, The First Affiliated Hospital of Nanjing Medical University<br>
<strong>AAAI Conference on Artificial Intelligence (AAAI), 2027</strong>
</p>

## 📢 News
- [**Dec, 2026**] Our paper **TRACE** has been accepted by **AAAI 2027**! Code is **coming soon**.

## ⚡ Abstract
Reconnecting fractured tubular structures is a long-standing problem in medical image analysis. Tubular structures such as blood vessels and airways are essential to many clinical analyses, but modern segmentation networks often fail in regions affected by stenosis, calcification, or imaging artifacts, introducing discontinuities that propagate into the extracted point cloud. Existing approaches follow two largely independent directions: voxel-based reconnection repairs continuity in image, mask, or probability space, while point-cloud completion recovers missing geometry from learned priors. Neither is sufficient: voxel continuity need not survive centerline extraction, while the point cloud has no observation where its points are missing and must extrapolate from priors, exactly where the image still retains anatomical evidence. We propose **Topology Recovery via Anatomy-guided Cross-modal Evidence (TRACE)**, a framework that reconnects directly on the point cloud, guided by image evidence rather than shape priors: it first recovers connectivity by growing a densified structure through the fracture, then refines local geometry by drawing each point toward the true vessel center. Experiments on three vascular benchmarks (tree-like, cyclic, and large-scale) and real segmentation failures from a private clinical cohort show that TRACE consistently improves geometric accuracy and topological consistency over both voxel- and point-cloud-based baselines.

## 🚀 Motivation

### Clinical Background
In clinical coronary CT angiography (CCTA) analysis, vessel centerlines extracted from segmentation masks are mapped back to the 3D CT volume to construct curved planar reformation (CPR) views for plaque diagnosis. When segmentation breaks at artifacts or stenotic lesions, the extracted centerline is incomplete and lesions along the missing segment are missed.

<div align="center">
  <img src="assets/fig1_bg.png" width="82%" alt="Clinical motivation for coronary centerline reconnection" />
</div>

### Cross-Modal Reconnection Insight
Voxel-based repair operates only on local image evidence and gaps frequently remain after centerline extraction; point-cloud completion preserves global branch organization but lacks observation inside the fracture and drifts off-vessel. **TRACE** bridges both by querying volumetric image evidence directly in the point-cloud domain.

<div align="center">
  <img src="assets/motivation.png" width="82%" alt="Motivation for evidence-grounded tubular reconnection" />
</div>

## 🧩 Method

<div align="center">
  <img src="assets/method.png" width="100%" alt="Overview of the TRACE framework" />
</div>

<br>

**TRACE** queries the volumetric image twice—once per fracture to recover connectivity, and once per densified point to refine local centerline geometry:

- **Structure-Aware Branch Encoding**: decomposes the fractured point cloud into ordered branch sequences and models proximal-to-distal continuity with bidirectional selective state-space layers (Mamba), followed by cross-branch attention to exchange global tree context.
- **Image-Anchored Topology Recovery**: computes a minimum-cost image-supported topology curve across each fracture from a 3D vessel probability field, samples explicit anchors, and grounds them onto observed branch geometry via cross-attention with bounded offsets.
- **Image-Guided Local Geometry Refinement**: resamples normal 2D cross-sectional slices at each densified point to regress an in-plane center offset, followed by context-modulated consolidation to align recovered points with the true vessel center.

## 📊 Results & Visualization

### Quantitative Comparison

| Benchmark / Setting | CD<sup>&ell;1</sup> (10<sup>&minus;3</sup>) &darr; | F1 (%) &uarr; | Betti Error &darr; |
| :--- | :---: | :---: | :---: |
| **ImageCAS** (Tree-like) | 2.30 &rarr; **1.32** | 97.14 &rarr; **99.65** | 0.24 &rarr; **0.03** |
| **TopCoW** (Cyclic) | 2.52 &rarr; **1.51** | 98.57 &rarr; **99.14** | 0.08 &rarr; **0.05** |
| **COSTA** (Large-scale) | 2.56 &rarr; **2.26** | 97.05 &rarr; **97.62** | 0.37 &rarr; **0.04** |
| **Clinical Plaque Failures** (N = 115, cross-center) | 2.64 &rarr; **1.98** | 98.01 &rarr; **99.00** | 0.42 &rarr; **0.07** |

*Each cell reports `Best Baseline → TRACE (Ours)`.*

### Visual Comparisons Across Benchmarks

<div align="center">
  <img src="assets/main_results.png" width="100%" alt="Visual comparison across ImageCAS, TopCoW, and COSTA" />
</div>

### Real Clinical Segmentation Failures

<div align="center">
  <img src="assets/real_clinical.png" width="76%" alt="Visual comparison on real clinical segmentation failures" />
</div>

## 💻 Code

Code is **coming soon**.

## 📖 Citation

```bibtex
@inproceedings{yang2027trace,
  title     = {Reconnecting Fractured Tubular Structures in Point Clouds with Anatomical Image Evidence},
  author    = {Yang, Yanxin and Qi, Yaolei and Zhang, Yiyang and Miao, Shumei and Yang, Guanyu},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence (AAAI)},
  year      = {2027}
}
```

## 🙏 Acknowledgments

This research was supported by the National Natural Science Foundation of China (82441021), the National Key Research and Development Program of China (2024YFC2417803), and the Jiangsu Province Cutting-edge Technology R&D Program (BF2025628). We thank the Big Data Computing Center of Southeast University for providing facility support.
