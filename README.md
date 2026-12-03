# Paper Review Slides

Slides from paper reviews I presented at **Heart Lab, Sejong University** and **SVM Lab, Sogang University**, as well as independent self-study reviews.

The papers build foundations relevant to my work on **driver behavior understanding from skeleton sequences** (ST-GCN backbone), and span broader topics in **multimodal representation learning**, **self-supervised learning**, and **tabular in-context learning**.

## Slides

| #   | Topic                         | Paper                                                                                                              | Slides                         |
| --- | ----------------------------- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------ |
| 1   | Classical ML                  | Support Vector Machines (SVM) — fundamentals                                                                       | [01_SVM.pdf](01_SVM.pdf)       |
| 2   | Deep CV Foundations           | _Deep Residual Learning for Image Recognition (ResNet)_ — He et al., CVPR 2016                                     | [02_ResNET.pdf](02_ResNET.pdf) |
| 3   | Graph Neural Networks         | _Semi-Supervised Classification with Graph Convolutional Networks_ — Kipf & Welling, ICLR 2017                     | [03_GCN.pdf](03_GCN.pdf)       |
| 4   | Self-Supervised Learning      | _Bootstrap Your Own Latent (BYOL)_ — Grill et al., NeurIPS 2020                                                    | [04_BYOL.pdf](04_BYOL.pdf)     |
| 5   | Multimodal Learning           | _Learning Transferable Visual Models From Natural Language Supervision (CLIP)_ — Radford et al., ICML 2021         | [05_CLIP.pdf](05_CLIP.pdf)     |
| 6   | Tabular / In-Context Learning | _TabPFN: A Transformer That Solves Small Tabular Classification Problems in a Second_ — Hollmann et al., ICLR 2023 (presented June 2026) | [06_TabPFN.pdf](06_TabPFN.pdf) |
| 7   | Skeleton-based Action Recognition | _Revealing Key Details to See Differences: A Novel Prototypical Perspective for Skeleton-based Action Recognition_ — Liu et al., CVPR 2025 | [PDF](ProtoGCN%20Seminar%20%EC%B5%9C%EC%A2%85%EB%B3%B8.pdf) · [PPTX](ProtoGCN%20Seminar%20%EC%B5%9C%EC%A2%85%EB%B3%B8.pptx) |

## Featured: ProtoGCN seminar at Sogang University

I created the ProtoGCN presentation for a seminar at **SVM Lab (Smart Vision & Media Lab), Sogang University**. It introduces skeleton-based action recognition and graph convolution, then walks through the motivation, method, and experiments of _Revealing Key Details to See Differences: A Novel Prototypical Perspective for Skeleton-based Action Recognition_ (CVPR 2025).

The slide below is one of my favorite examples of the presentation: it illustrates how stacked graph convolutions expand a node's receptive field, alongside a CNN comparison and the corresponding feature update equation.

![ProtoGCN seminar slide 5: graph convolution and receptive field visualization](assets/protogcn-slide-5.png)

*Slide 5 of the ProtoGCN seminar presentation. [View the complete presentation](ProtoGCN%20Seminar%20%EC%B5%9C%EC%A2%85%EB%B3%B8.pdf).*

## Notes

- These presentations focused on building intuition for graph-based and multimodal architectures, which directly informed my capstone work on driver abnormal behavior detection under domain shift.
- Detailed write-ups for selected papers are being published on my [tech blog](https://yg2127.github.io).
