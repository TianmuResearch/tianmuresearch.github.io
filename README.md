<p align="center">
  <a href="https://tianmuresearch.github.io/"><img src="https://avatars.githubusercontent.com/u/358755502?s=144&amp;v=4" width="72" height="72" alt="Tianmu Research"></a>
</p>

<h1 align="center">Tianmu Research</h1>

<p align="center">
  <strong>Multimodal AI for commerce at Kuaishou</strong>
</p>

<p align="center">
  <a href="https://tianmuresearch.github.io/">Website</a> ·
  <a href="https://tianmuresearch.github.io/#updates">Latest updates</a> ·
  <a href="https://huggingface.co/TianmuResearch">Hugging Face</a> ·
  <a href="https://github.com/TianmuResearch">GitHub</a>
</p>

When a livestream host says “this one,” which product do they mean? A shopping assistant needs to connect speech with what appears on screen, find the right item in a catalog, and point to the moment that supports its answer.

At Tianmu Research, we study how AI systems understand these signals, carry out tasks over many steps, and respond when people change their minds.

## Research areas

### Tianmu-Omni · Omnimodal foundation models

We bring text, images, audio, and video together in a single model. We study how to interpret live video as it arrives and ground product claims in reviews and demonstrations.

### Tianmu-Agent · Long-horizon agent learning

We use reinforcement learning to study how agents complete complex shopping tasks and manage stores across devices and tools. We investigate how agents recover from mistakes, learn which actions led to success, and decide when to wait.

### Tianmu-Next · Full-duplex multimodal interaction

We explore how an assistant can keep listening while speaking, respond to interruptions, and revise a live video demonstration while a task runs in the background.

## Papers and benchmarks

| Work | Research highlights |
| --- | --- |
| [TianMu-Video](https://arxiv.org/abs/2612.10308) | In an ablation study on 100 matched video briefs, 90% of outputs passed review with both agent orchestration and model post-training, compared with 18% with neither. [Agent code](https://github.com/TianmuResearch/Tianmu-Video-Agent) · [LTX-2.5 LoRA adapter](https://huggingface.co/TianmuResearch/Tianmu-Video-LTX-2-5) |
| [SERA](https://arxiv.org/abs/2612.01812) | SERA selects visual tokens and allocates them across frames. With 32 frames and 5% of visual tokens retained, it preserved 90.5% of uncompressed accuracy on average across 11 benchmarks. |
| [Livestream Product QA](https://arxiv.org/abs/2612.01363) | Across 401 questions from 167 livestreams, agents benefited most from video search when the transcript lacked key visual evidence. |
| [EAU](https://arxiv.org/abs/2610.16523) | The training environment, agent, and simulated user evolve together during reinforcement learning. EAU won the **Best Paper Award** at the [NeurIPS 2026 Meta-Agents Workshop](https://meta-agents-workshop.github.io/), where it was [presented orally](https://neurips.cc/virtual/2026/169834). |
| [GPUB](https://arxiv.org/abs/2609.20508) | The Grounded Product Understanding in Livestream Videos benchmark asks models to identify an item in a catalog of over 31,000 fashion products and locate the moments in the livestream that support their choice. |

## Open models

- [**Tianmu-Emb-Uni**](https://huggingface.co/TianmuResearch/Tianmu-Emb-Uni) embeds text, images, video, audio, and visual documents in a shared space.
- [**Tianmu-MERE**](https://huggingface.co/TianmuResearch/Tianmu-MERE) matches Chinese text with product images for fine-grained fashion retrieval.

## About this repository

GitHub Pages serves [the Tianmu Research website](https://tianmuresearch.github.io/) from [`index.html`](./index.html) on the `main` branch. The page includes its styles and scripts, so there is no build step.

To preview the site locally, run the following command from the repository root and open `http://127.0.0.1:8000/`.

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```
