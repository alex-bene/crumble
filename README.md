<!-- HEADER -->
<p align="center">
    <h1 align="center">$\color{#c8763a}{𝗖\small{𝗥𝗨𝗠𝗕𝗟𝗘}}$: Large-Scale Pretraining for Human-Object Interaction Reconstruction</h1>
    <!-- authors -->
    <p align="center">
        <a href="https://abenetatos.com"><b>Alexandros Benetatos</b></a><sup>1</sup>
        &emsp;
        <a href="https://ptrvilya.github.io/"><b>Ilya A. Petrov</b></a><sup>2,3</sup>
        &emsp;
        <a href="https://virtualhumans.mpi-inf.mpg.de/people/pons-moll.html"><b>Gerard Pons-Moll</b></a><sup>2,3,4</sup>
        &emsp;
        <a href="https://gulvarol.github.io/"><b>Gül Varol</b></a><sup>1</sup>
        <br>
        <sup>1</sup>ENPC, Institut Polytechnique de Paris
        &emsp;
        <sup>2</sup>University of Tübingen
        <br>
        <sup>3</sup>Tübingen AI Center
        &emsp;
        <sup>4</sup>Max Planck Institute for Informatics
    </p>
    <!-- teaser -->
    <p align="center">
        <picture>
            <source media="(prefers-color-scheme: dark)" srcset="assets/teaser_dark.webp">
            <img src="assets/teaser.webp" alt="Project Teaser" width="100%">
        </picture>
    </p>
    <!-- badges -->
    <p align="center">
        <a href="https://arxiv.org/abs/2612.44439">
            <img src="https://img.shields.io/badge/arXiv-2612.44439-b31b1b?style=flat-square" alt="arXiv">
        </a>
        &emsp;
        <a href="https://crumble.abenetatos.com">
            <img src="https://img.shields.io/badge/Project-Page-blue?style=flat-square" alt="Project Page">
        </a>
    </p>
</p>

Crumble reconstructs the 3D human, the object and their contacts from a single image, in a single forward pass.
It is trained on HOIGen1M-3D, 1.45M in-the-wild interactions automatically pseudo-labeled with foundation models,
and outperforms state-of-the-art methods in human-object interaction reconstruction and dense 3D human contact estimation.


## TODO
- [x] [Arxiv paper](https://arxiv.org/abs/2612.44439)
- [ ] Inference code
- [ ] Training code
- [ ] Evaluation code
- [ ] Model checkpoints
- [ ] HOIGen1M-3D dataset
- [ ] Pseudo-labeling pipeline


## Citation
```bibtex
@article{benetatos2026crumble,
  title   = {{Crumble}: Large-Scale Pretraining for Human-Object Interaction Reconstruction},
  author  = {Benetatos, Alexandros and Petrov, Ilya A. and Pons-Moll, Gerard and Varol, G{\"u}l},
  journal = {CoRR},
  volume  = {abs/2612.44439},
  year    = {2026}
}
```


## Acknowledgments
We thank <a href="https://imagine.enpc.fr/~sonat.baltaci">Sonat Baltacı</a> and
<a href="https://arijit-hub.github.io/">Arijit Ghosh</a> for many interesting discussions, feedback, and stylistic
suggestions throughout the project. This work was granted access to the HPC resources of IDRIS under the allocations
2026-AD011016553R1, 2026-AD011013395R4, and 2026-AD011012269R5 made by GENCI. The authors acknowledge the Institute of
Information & Communications Technology Planning & Evaluation (IITP) grant funded by the Korean Government (MSIT)
(No. RS-2024-00457882, National AI Research Lab Project), the ANR project CorVis (ANR-21-CE23-0003-01), and the Google
Cloud Platform Credit Award enabling Gemini use. This work also benefited from Hi! PARIS and State funding managed by the
ANR under the France 2030 program (reference: ANR-23-IACL-0005). The authors also thank the International Max Planck Research
School for Intelligent Systems (IMPRS-IS) for supporting I. A. Petrov. G. Pons-Moll is a member of the Machine Learning
Cluster of Excellence, EXC number 2064/1 – Project number 390727645. The work of I. A. Petrov and G. Pons-Moll is funded
by the Deutsche Forschungsgemeinschaft (DFG) – 409792180 (Emmy Noether Programme, project: Real Virtual Humans) and by
the Carl Zeiss Foundation.
