# Applications of World Models in Autonomous Driving

Project website for the review **“Applications of world models in autonomous driving”** ([arXiv:2612.40879](https://arxiv.org/abs/2612.40879)).

🌐 **Website:** https://pengyi-xiao.github.io/Applications-of-World-Models-in-Autonomous-Driving/

📚 **Companion paper library:** [thu-vinlab/Awesome-Autonomous-Driving-World-Model](https://github.com/thu-vinlab/Awesome-Autonomous-Driving-World-Model) — a curated collection of world models for autonomous driving, organized by future-state representation, rollout mechanism, and system role.

## About the review

Driving world models predict how traffic scenes evolve and are increasingly used for data generation, representation learning, simulation, and planning. The requirements differ sharply by application: a simulated sequence may be useful training data yet reveal little about how surrounding traffic would respond to an alternative manoeuvre.

This review examines driving world models through three axes:

1. **Future-state representation** — sensor observations, structured scene states, or latent states determine which prediction errors are observable and assessable.
2. **Rollout mechanism** — how successive predictions are linked affects error accumulation; action-conditioned prediction and recursive rollout are separate capabilities that require separate evaluation.
3. **System role** — data generation, interactive simulation, planning and policy learning, and predictive representation learning each place different demands on the model.

Existing benchmarks show discrepancies among visual fidelity, trajectory adherence, and closed-loop performance. The review proposes reporting the **credible rollout horizon**: how long a model's predictions remain useful for a particular task. It also considers computational constraints and prediction reliability for real-time driving systems.

## Citation

```bibtex
@article{chen2026applications,
  title   = {Applications of world models in autonomous driving},
  author  = {Chen, Zhengxian and Xiao, Pengyi and Li, Boqi and Yang, Jiwei and Hu, Lechen and Guo, Wenfeng and Li, Jiapeng and Wu, Qizhang and Zhang, Yikai and Ma, Yanbiao and Hao, Xiaoshuai and Huang, Chaosheng},
  journal = {arXiv preprint arXiv:2612.40879},
  year    = {2026}
}
```
