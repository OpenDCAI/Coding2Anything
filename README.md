# Coding2Anything

**Code as an Interface for Generation**

[arXiv:2612.11844](https://arxiv.org/abs/2612.11844) · [HTML](https://arxiv.org/html/2612.11844v1) · [PDF](https://arxiv.org/pdf/2612.11844) · [Hugging Face](https://huggingface.co/papers/2612.11844)

Coding agents can write and execute programs to create artifacts, construct environments, and operate tools. This survey examines how those programs specify what happens, how execution provides feedback, and how to evaluate whether the resulting artifact or action satisfies the user’s request.

[Paper](https://arxiv.org/abs/2612.11844) · [Domains](#read-by-domain) · [Figures](#figures) · [Citation](#citation)

## Figures

### How Coding2Anything works

![Coding2Anything framework linking user requests, executable code, domain tools, and verified outputs](https://arxiv.org/html/2612.11844v1/fig02_code2anything_overview_newlayout.png)

The framework traces how a coding agent turns task intent into programs that run in domain-specific tools and produce observable results.

<details>
<summary>Research landscape and open questions</summary>

![Research landscape across seven application domains](https://arxiv.org/html/2612.11844v1/fig01_research_landscape.png)

![Research questions on reliability, persistence, transfer, and value](https://arxiv.org/html/2612.11844v1/fig_sec6_questions.png)

</details>

## Read by domain

| Application domain | Examples covered |
| --- | --- |
| [Software engineering](https://arxiv.org/html/2612.11844v1#S5.SS1) | Repository repair, tests, and maintained projects |
| [Web applications and software operation](https://arxiv.org/html/2612.11844v1#S5.SS2) | Building web applications and controlling existing software |
| [Documents, design, and data expression](https://arxiv.org/html/2612.11844v1#S5.SS3) | Editable documents, visual design, and data visualization |
| [Audio and video](https://arxiv.org/html/2612.11844v1#S5.SS4) | Music, animation, and video editing |
| [CAD and 3D design](https://arxiv.org/html/2612.11844v1#S5.SS5) | Parametric modeling and assembly reconstruction |
| [Games, embodiment, and simulation](https://arxiv.org/html/2612.11844v1#S5.SS6) | World generation, robot control, and simulation |
| [Research software and scientific workflows](https://arxiv.org/html/2612.11844v1#S5.SS7) | Reproducible analysis, experiments, and formal reasoning |

For cross-domain comparisons, see [Methodologies](https://arxiv.org/html/2612.11844v1#S3), [Benchmarks and Empirical Performance](https://arxiv.org/html/2612.11844v1#S4), and [Discussion and Future Directions](https://arxiv.org/html/2612.11844v1#S6).


## Contribute

If you find a missing paper, benchmark, or correction, [open an issue](https://github.com/OpenDCAI/Coding2Anything/issues/new). Include the primary source and the relevant application domain.

## Authors

Ke Wang, Jingtong Tan, Chengyu Shen, Zhen Hao Wong, Runming He, Haoyuan Liang, Xi Chen, Dave Christian Thio, Yunpu Xu, Guowen Li, Qiuyan Sun, Zhen Huang, Yizhi Gao, Yukang Huo, Fanyu Lin, Xinyu Liu, Bohan Zeng, Zhou Liu, Hongcheng Gao, Shipeng Luo, Guanting Dong, Gangtao Xin, Chong Chen, Zhenyu Liu, and Wentao Zhang.

## Citation

```bibtex
@misc{wang2026coding2anything,
  title         = {Coding2Anything},
  author        = {Wang, Ke and Tan, Jingtong and Shen, Chengyu and Wong, Zhen Hao
                   and He, Runming and Liang, Haoyuan and Chen, Xi and Thio, Dave Christian
                   and Xu, Yunpu and Li, Guowen and Sun, Qiuyan and Huang, Zhen
                   and Gao, Yizhi and Huo, Yukang and Lin, Fanyu and Liu, Xinyu
                   and Zeng, Bohan and Liu, Zhou and Gao, Hongcheng and Luo, Shipeng
                   and Dong, Guanting and Xin, Gangtao and Chen, Chong and Liu, Zhenyu
                   and Zhang, Wentao},
  year          = {2026},
  eprint        = {2612.11844},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CL},
  doi           = {10.48550/arXiv.2612.11844},
  url           = {https://arxiv.org/abs/2612.11844}
}
```
