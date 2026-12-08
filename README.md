# TRACE

Official repository for the AAAI 2027 paper
**"Reconnecting Fractured Tubular Structures in Point Clouds with Anatomical Image Evidence"**.

Yanxin Yang, Yaolei Qi, Yiyang Zhang, Shumei Miao, Guanyu Yang

## Overview

Segmentation networks often break tubular structures such as vessels in regions
affected by stenosis, calcification, or imaging artifacts, and the breaks carry
over into the extracted centerline point cloud. TRACE (Topology Recovery via
Anatomy-guided Cross-modal Evidence) reconnects the fractures directly on the
point cloud, guided by evidence from the image rather than by shape priors alone.
It first recovers connectivity across each fracture and then refines the local
geometry of the recovered points toward the vessel center.

## Extended version

The extended version of the paper, with additional experiments and
implementation details, will be released here.

## Citation

```bibtex
@inproceedings{yang2027trace,
  title     = {Reconnecting Fractured Tubular Structures in Point Clouds
               with Anatomical Image Evidence},
  author    = {Yang, Yanxin and Qi, Yaolei and Zhang, Yiyang and
               Miao, Shumei and Yang, Guanyu},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
