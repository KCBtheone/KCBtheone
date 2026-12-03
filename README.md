# KCB

I work on 3D reconstruction, geometry processing, and research software. My current focus is parametric surface reconstruction and Gaussian representations that support geometric operations beyond novel-view rendering.

[Research website](https://kcbtheone.github.io/KCB/) · [Research manuscripts](https://github.com/KCBtheone/research-manuscripts) · [Hugging Face](https://huggingface.co/KCBtheone) · [Email](mailto:kcbtheone@gmail.com)

## Research Software

**[SplatForge](https://github.com/KCBtheone/SplatForge)** — A modular framework for Gaussian Splatting and 3D reconstruction research, with reusable operators for geometry, rendering, and optimization, and implementations in PyTorch, Triton, and CUDA. Currently in development.

## Geometry & Reconstruction

**VoxelAtlas: Reconstructing Real-World Scenes as Parametric Surfaces** · *arXiv preprint*  
Reconstructs real-world scenes as connected parametric surface patches with exactly matching shared boundaries, supporting curvature queries, CAD-style trimming, and relief editing directly on the reconstructed surfaces.  
[Paper (arXiv)](https://arxiv.org/abs/2612.03438) · [Research data](https://huggingface.co/datasets/KCB1/VoxelAtlas)

**SoftGS: A Structured Gaussian Representation for Controllable Non-Rigid Editing**  
Deforms reconstructed Gaussian scenes from sparse 3D control pairs, jointly updating Gaussian positions, shapes, and view-dependent appearance.  
[Code](https://github.com/KCBtheone/SoftGS) · [Manuscript](https://github.com/KCBtheone/research-manuscripts/releases/tag/softgs) · [SoftBench dataset](https://huggingface.co/datasets/KCB1/SoftBench)

**DirectLift: Rethinking 3D Attribute Fitting through Geometric Acquisition**  
Investigates how direct geometric acquisition and subsequent fitting affect the accuracy of 3D attributes, including language features, temperature, surface normals, and part labels.  
[Project](https://github.com/KCBtheone/DirectLift) · [Manuscript](https://github.com/KCBtheone/research-manuscripts/releases/tag/lift) · [Research assets](https://huggingface.co/KCB1/Lift)

## Benchmarks & Research Resources

**SplatAtlas: A Reusable State-Level Benchmark for Gaussian Splatting** · *arXiv preprint*  
Compares **30 methods across 31 scenes (930 trained states)** and releases native scene representations and experimental records for subsequent analysis of rendering quality, geometry, and representation behavior.  
[Benchmark](https://kcbtheone.github.io/SplatAtlas/) · [Paper (arXiv)](https://arxiv.org/abs/2612.03433) · [Result tables](https://huggingface.co/datasets/KCBtheone/splatatlas-core) · [Model states](https://huggingface.co/datasets/KCBtheone/splatatlas-runs) · [Framework](https://huggingface.co/KCBtheone/SplatAtlas)

**SplatAtlas-IR**  
Evaluates **11 Gaussian Splatting inverse-rendering methods across 46 scenes**, covering appearance, material properties, surface normals, and downstream simulated robotic contact and pushing tasks.  
[Benchmark data & experimental records](https://huggingface.co/datasets/KCBtheone/splatatlas-ir)
