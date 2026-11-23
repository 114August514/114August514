### Hi, I'm Jiasheng Lin (林佳胜)

Undergraduate in Data Science at the School of AI and Data Science, [USTC](https://en.ustc.edu.cn/) (expected 2028).
I like building systems where a learned or rule-based decision has to prove itself with measurements on real hardware.

**Interests:** on-device AI systems · ML systems & resource scheduling · reinforcement learning<br>
**Now:** undergraduate researcher in Prof. Chao Wang's group (recommender systems); open to full-time research internships, Jan–Jun 2027.

#### Selected work

- **[DiPECS](https://github.com/114August514/DiPECS)** · Rust, Android NDK — Local-first AIOS prototype for Android. Models only *propose* actions; a capability-based policy engine authorizes them before an HMAC-authenticated bridge runs prewarm, prefetch or memory release. I led the governance boundary and the Pixel 6a evaluation: −71.6% cold start on prewarm hits, −95.7% read latency on prefetch hits, plus a negative result (app-level KeepAlive is inert because AMS rewrites `oom_score_adj` within ~4 s). [Docs](https://114august514.github.io/DiPECS/)
- **[hok1v1-tactical-mask](https://github.com/114August514/hok1v1-tactical-mask)** · Python, PPO — Pre-sampling tactical action masks for Honor of Kings 1v1, stored with each sample so PPO's old/new policy ratio is computed on the same action support. Win rate against the built-in AI went from 0% to 100% in a 30-minute cold-start 2×2 ablation. [Report](https://github.com/114August514/hok1v1-tactical-mask/blob/main/report/main.pdf)
- **[107 Workspace](https://github.com/114August514/107-workspace)** · FastAPI, React, Slurm — Collaborative workspace for USTC's 107 HPC cluster. I designed and wrote most of the ports-and-adapters backend: immutable run snapshots, Slurm partition/QoS-aware compute plans, validated Apptainer environment releases. Third prize, USTC 107 Cup.
- **[lc3_system](https://github.com/114August514/lc3_system)** · C++17 — LC-3 two-pass assembler and VM with a sparse multi-segment binary format, an interactive debugger and a TOML-driven test harness.

Also: [ustc-saids-kg](https://github.com/114August514/ustc-saids-kg), a curriculum knowledge graph of 15 courses ([live site](https://114August514.github.io/ustc-saids-kg/)) · [lean-harness](https://github.com/114August514/lean-harness), a lightweight harness for coding agents · contributor to [USTC-XeF2/unibot](https://github.com/USTC-XeF2/unibot) · [coursework archive](https://github.com/114August514/ustc-coursework)

📫 august114514@mail.ustc.edu.cn
