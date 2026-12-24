<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/hero-dark.svg">
  <img alt="Terminal intro: Minh Pham-Dinh, PhD student at the SPARK Lab, University of Utah. Robots and agents that learn new skills from people. Open to Summer 2027 internships." src="assets/hero-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://minhphd.github.io" title="Projects, papers, and CV"><img src="https://img.shields.io/badge/website-minhphd.github.io-1F4E9E?style=flat-square&logo=googlechrome&logoColor=white"/></a>
  <a href="https://scholar.google.com/citations?user=u4Q9qJUAAAAJ&hl=en" title="All my papers"><img src="https://img.shields.io/badge/Google_Scholar-4285F4?style=flat-square&logo=googlescholar&logoColor=white"/></a>
  <a href="mailto:m.pham-dinh@utah.edu" title="m.pham-dinh@utah.edu"><img src="https://img.shields.io/badge/email-BE0000?style=flat-square&logo=gmail&logoColor=white"/></a>
  <a href="https://www.linkedin.com/in/minhphd" title="LinkedIn"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square"/></a>
</p>

### 🌟 Featured

<table>
<tr>
<td width="55%"><a href="https://miniweb-site.github.io/" title="Open the MiniWeb project page"><img src="assets/miniweb_sites.gif" alt="MiniWeb sites" width="100%"/></a></td>
<td width="45%">

**Back to Basics: A Skill-Centric Approach to Generalist Web Agents**<br/>
<sub>arXiv 2026 · first author</sub>

We train web agents on reusable skills instead of whole tasks, using **MiniWeb**, a testbed of small everyday websites.

[Paper](https://arxiv.org/abs/2610.35823 "arXiv:2610.35823") · [Project](https://miniweb-site.github.io/) · [Code](https://github.com/miniweb-site/MiniWeb) · [Live demo](https://huggingface.co/spaces/sparklabuofu/MiniWeb-demo "Try it in your browser")

</td>
</tr>
</table>

### 🗺️ Research map

```mermaid
flowchart LR
    core(("Skill learning for<br/>adaptable embodied systems"))
    core --> web["🌐 Web agents"]
    core --> bot["🦾 Robot learning"]
    core --> plan["🧠 Planning"]
    web --> mw["MiniWeb<br/>skills over tasks"]
    web --> wm["WebMix<br/>ICLR 2027"]
    bot --> rd["READ<br/>teachable VLAs"]
    bot --> hw["Stretch 4 gripper<br/>CAD + data collection"]
    plan --> dv["DAVIS<br/>EMNLP 2025"]
    classDef c fill:#1F4E9E,stroke:#1F4E9E,color:#fff
    classDef p fill:#76B900,stroke:#76B900,color:#fff
    class core c
    class mw,wm,rd,dv p
```

### 🕹️ Pick a rabbit hole

<details>
<summary><b>🦾 I'm here for robots</b></summary>
<br/>
<a href="https://read-demos-vla.github.io/"><img src="assets/read_demo.gif" alt="READ robot demo" width="70%"/></a>

**READ: What Makes a Pretrained VLA Teachable by Demonstration?** · CoRL 2026 Workshop · [Project](https://read-demos-vla.github.io/)<br/>
Swap the demonstrations and the robot changes what it does. No retraining.

I work on **Hello Robot Stretch 4**, **I2RT** YAM arms and LinearBot, and **Boston Dynamics Spot**, from CAD-designed grippers to policy deployment.
</details>

<details>
<summary><b>🌐 I'm here for web agents</b></summary>
<br/>
<a href="https://webmix-hyper.github.io/"><img src="assets/webmix_anim.gif" alt="WebMix animation" width="100%"/></a>

**Don't Retrain, Remix: Adaptation of Web Agents using Mixture Hypernetworks** · ICLR 2027 · [Paper](https://arxiv.org/abs/2610.22539) · [Code](https://github.com/sparklabutah/hyperweb)<br/>
A hypernetwork mixes LoRA adapters so agents handle new websites without retraining.
</details>

<details>
<summary><b>🧠 I'm here for planning</b></summary>
<br/>
<a href="https://minhphd.github.io/reasonplanner/"><img src="https://minhphd.github.io/davis-project-page/static/images/main_dia_detailed.png" alt="DAVIS architecture" width="85%"/></a>

**DAVIS: Planning Agent with Knowledge Graph-Powered Inner Monologue** · Findings of EMNLP 2025 · [Paper](https://aclanthology.org/2025.findings-emnlp.895/) · [Code](https://github.com/minhphd/DAVIS)<br/>
180% over prior state of the art on ScienceWorld.
</details>

<details>
<summary><b>🎮 Show me the old RL stuff</b></summary>
<br/>
From-scratch <a href="https://github.com/minhphd/PyDreamerV1">Dreamer</a> and <a href="https://github.com/minhphd/RLforDummy">classic RL</a>.<br/><br/>
<img src="https://raw.githubusercontent.com/minhphd/PyDreamerV1/main/gif/quadruped.gif" width="15%"/>
<img src="https://raw.githubusercontent.com/minhphd/PyDreamerV1/main/gif/walker.gif" width="15%"/>
<img src="https://raw.githubusercontent.com/minhphd/RLforDummy/main/media/humanoid.gif" width="15%"/>
<img src="https://raw.githubusercontent.com/minhphd/PyDreamerV1/main/gif/boxing.gif" width="15%"/>
<img src="https://raw.githubusercontent.com/minhphd/PyDreamerV1/main/gif/pacman.gif" width="15%"/>
<img src="https://raw.githubusercontent.com/minhphd/RLforDummy/main/media/breakout.gif" width="15%"/>
</details>
