# GPUbubble_AMR

A 3D solver for GPU simulations of bubbly flows on uniform and adaptive grids.

`GPU` `CUDA` `VOF` `AMR` `AMReX` `3D multiphase flow`

<p align="center">
  <a href="media/bubble-swarm-q.mp4"><img src="media/bubble-swarm-q.gif" width="580" alt="A rising bubble swarm with red and blue vortices in the wakes"></a>
  <br>
  Bubble swarm and wake vortices (Q-criterion) · <a href="media/bubble-swarm-q.mp4">Full video</a>
</p>

## Performance

**Nearly 20× speedup** in a bubble-swarm benchmark. The GPU solver ran on an **NVIDIA A800 (80 GB)** with a **512³ uniform grid**. The [Basilisk](https://basilisk.fr/) AMR baseline ran on **two AMD EPYC 7763 processors (128 physical cores)**. Both runs covered the same simulated interval at the same finest interface resolution.

We optimized GPU memory usage and accelerated solver iterations, making large-scale simulations possible.

**Peak GPU memory on the A800**  
Bubble swarm · **≈50.8 GiB** (estimated)  
Single-bubble AMR · **2.67 GiB** (highest sample across ten runs)

## Adaptive mesh refinement

[AMReX](https://github.com/AMReX-Codes/amrex) is an open-source framework for block-structured adaptive mesh refinement on CPUs and GPUs. GPUbubble_AMR uses it to manage grid levels, exchange data between coarse and fine grids, and solve for pressure across levels.

Across all ten single-bubble simulations, the peak recorded AMR cell count remained **below 1%** of the equivalent uniform-grid cell count at the same finest resolution.

As each bubble rises, the solver refines the mesh near its surface and coarsens it farther away. Each panel pairs a 3D bubble surface with a vertical slice through the mesh.

[![Ten air bubbles from 1 to 5 mm in separate simulations, each above its adaptive grid](media/interfaces-and-mesh.png)](single-bubble.md)

## Mean rise velocity

<p align="center">
  <a href="single-bubble.md"><img src="media/mean-rise-velocity.png" width="640" alt="Mean rise velocity for ten bubble diameters compared with the Clift et al. (1978) reference curve and Duineveld’s measurements"></a>
</p>

[View the rise velocity histories, reference data and rise paths for all ten bubbles →](single-bubble.md)

## About the project

The CUDA solver draws on numerical methods from [Basilisk](https://basilisk.fr/) and adapts parts of its interface geometry and curvature code.

This repository showcases results from ongoing simulations with GPUbubble_AMR. The code will be released under an open-source license once the solver is stable.

## Acknowledgements

<a href="https://people.ucas.ac.cn/~zgz"><img src="media/zhou-lab.png" width="260" alt="Zhou Lab, a multiphase flow research group at UCAS"></a>

[Zhou Lab](https://people.ucas.ac.cn/~zgz), led by Guangzhao Zhou at the School of Engineering Science, University of Chinese Academy of Sciences (UCAS), provided the NVIDIA A800 GPUs used in this work.

## Author and contact

[Zhilong Jin](https://github.com/JinZhiloong)  
School of Engineering Science, University of Chinese Academy of Sciences  
[jinzhiloong@gmail.com](mailto:jinzhiloong@gmail.com)

<details>
<summary>How to cite</summary>

Jin, Z. (n.d.). [*GPUbubble_AMR*](https://github.com/JinZhiloong/GPUbubble_AMR) [Project page]. GitHub.

When citing a specific figure or video, include its [permanent link](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files) and the date you accessed it. For reuse requests, please contact the author.

</details>
