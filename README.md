<div align="center">

# SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing

Leo Keber, &nbsp;
[Matthias Nießner](https://niessnerlab.org), &nbsp;
[Yu Chi](https://ychgoaround.github.io/)

Technical University of Munich

[![Project Page](https://img.shields.io/badge/Project-Page-blue?logo=googlechrome&logoColor=white)](https://leokeber.github.io/projects/SceneRoll/)
[![arXiv](https://img.shields.io/badge/arXiv-2612.29054-b31b1b?logo=arxiv&logoColor=white)](https://arxiv.org/abs/2612.29054)

![Teaser](assets/teaser.jpg)

</div>

## Abstract

We propose SceneRoll, a Diffusion Forcing model for unbounded indoor 3D Gaussian scene generation. Existing methods for large-scale 3D scene generation generate scenes by conditioning each new window on previously generated content that remains fixed. Errors in earlier windows therefore cannot be corrected and propagate to later ones. To generate scenes of arbitrary size, we apply Diffusion Forcing to a dense latent canvas of 3D scenes, assigning an individual noise level to every token. This allows overlapping regions to remain partially noisy, such that existing content can still be refined while new windows are generated. To this end, we introduce a wavefront sampler that traverses the scene at a constant cost per window, together with Wavefront Forcing, a training scheme that matches the noise levels seen during training to those of the sampler. As a result, a single model supports unconditional generation, scene completion, and scene extension. Through extensive experiments, we demonstrate that SceneRoll significantly improves visual quality over prior work, with substantially reduced drift over the evaluated distances from the initial window.

## Timeline

✅ Paper release (18.12.2026)  
⬜ Code release (coming soon)

## Citation

```bibtex
@misc{keber2026scenerollstableunbounded3d,
      title={SceneRoll: Stable Unbounded 3D Gaussian Scene Generation with Diffusion Forcing},
      author={Leo Keber and Matthias Nießner and Yu Chi},
      year={2026},
      eprint={2612.29054},
      archivePrefix={arXiv},
      primaryClass={cs.CV},
      url={https://arxiv.org/abs/2612.29054},
}
```
