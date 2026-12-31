# AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills

**AF-JEV** is an audio-faithful JEV model: it makes fast audio decisions — who is speaking, how, and where — in a single forward pass, without decoding a transcript, and it keeps *listening to the audio* rather than relying on text priors as new skills are added.

📄 Paper: [arXiv:2612.38166](https://arxiv.org/abs/2612.38166)
👤 First author: [Yang Liu](https://yangliuav.github.io/) (Meta Reality Labs)

## Why AF-JEV

Many audio applications need fast decisions rather than transcripts. JEV models make those decisions in one forward pass through three typed primitives:

- **Choice** — selection among options
- **Noul** — binary judgement
- **Score** — scoring

The catch: when new skills are added with adapters and no replay, the model stops listening and starts guessing from text. AF-JEV fixes this with **Prosody-Contrast Replay (PCR)**, which replays stress-labelled contrast sets where only the emphasised word — and with it the correct answer — changes. Same sentence, different emphasis, different answer: the model has to actually hear it.

AF-JEV covers **53 tasks** and matches or outperforms prior audio JEV systems on all directly comparable benchmark configurations.

A label control (A7) — the same contrast audio with one gold answer for all versions of a sentence — is not distinguished from matched replay (A7 − A0 −1.1 points) and falls below AF-JEV (A1 − A7 **+6.2 points**, 3 of 3 seeds): the improvement comes from labels that follow the emphasis, not from hearing several versions. PCR also replicates on Qwen2-Audio, and on Qwen3-Omni (which starts near ceiling) a follow-up with another option pool meets the rule.

## Citation

```bibtex
@article{liu2026afjev,
  title   = {AF-JEV: Audio-Faithful JEV Models That Keep Listening as They Learn New Skills},
  author  = {Liu, Yang and Fan, Yifeng and Wan, Li and Huang, Yiteng and Pinel, Florian and Xu, Yong and Guo, Jinxi and Appini, Surya and Bansal, Ankur and Shi, Yangyang and Adya, Saurabh and Sun, Ming and Metze, Florian and Aly, Ahmed},
  journal = {arXiv preprint arXiv:2612.38166},
  year    = {2026}
}
```

## Links

- [arXiv](https://arxiv.org/abs/2612.38166)
- [Yang Liu — personal webpage](https://yangliuav.github.io/)
- [Google Scholar](https://scholar.google.com/citations?user=oC54ovYAAAAJ)
