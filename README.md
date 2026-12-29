# Robotics Research Technology and Methods (RRTM)

MSc Robotics, University of Bristol and UWE Bristol (2023-2024)

Two pieces of coursework: a portfolio of critical evaluations of robotics research, and a dissertation proposal on SLAM for autonomous mobile robots.

## Contents

| File | What it is |
|---|---|
| [Portfolio](Submission/RRTM_Portfolio.pdf) | Assessment 1: critical evaluations of seminars and reading group papers |
| [Dissertation proposal](Submission/RRTM_Assignment_2_Dissertation_Proposal_%20.pdf) | Assessment 2: SentryMax, March 2024 |
| [Specifications](Assessment%20%201%20%26%202%20Specification) | Assessment guidelines from the module |

## Assessment 1: research portfolio

Weekly evaluations of robotics research from 18 seminars and the reading group sessions. Topics include:

- Dexterous manipulation, soft robotics and morphological computation
- Aerial, multi-robot and swarm systems
- Tactile sensing for prosthetics, assistive and rehabilitation robotics
- Robot learning, computer vision and autonomous driving
- Collaborative robots and robots for nuclear environments

## Assessment 2: SentryMax proposal

**SentryMax: Mapping and Navigation Guiding Through the Labyrinth of Machinery.** A proposed SLAM framework that lets mobile robots map and move through indoor spaces crowded with machinery, and share the maps with each other.

This is a research proposal. The repository contains the plan, not an implementation or results.

```mermaid
flowchart LR
    A[CAD model of the space] --> B[Gazebo simulation and teleoperation]
    B --> C[SLAM with LiDAR and depth cameras]
    C --> D[Exploration of unknown areas with RRT]
    D --> E[Dynamic obstacle avoidance and map updates]
    E --> F[Map sharing between robots]
    F -.stretch goal.-> G[Testing on real hardware]
```

The proposal also includes a literature review, an impact assessment, a risk register, a timeline and a sustainability assessment.

**Timeline**

![Task timeline for the proposed dissertation, May to September 2024](images/timeline.png)

**Risk heat map**

<img src="images/risk-heatmap.png" width="60%" alt="Heat map of likelihood, impact and risk score"/>

## About me

I'm **Pruthvi Geedh**, a robotics and physical AI engineer in London. I studied MSc Robotics at the University of Bristol, lead solutions engineering at Neuracore and founded ARTHÉ, an open-source robotics community.

[Website](https://pruthvigeedh.com) · [LinkedIn](https://linkedin.com/in/pruthvigeedh) · [X](https://x.com/pgeedh99) · [Newsletter](https://pruthvigeedh.substack.com)

## Academic integrity

This repository is for learning and reference. Do not submit any of it as your own assessed work. Cite what you use and follow your university's rules on plagiarism, collusion and the use of AI tools. It is not official University of Bristol or UWE Bristol material.

## Licence

[MIT](LICENSE). It does not cover the module specifications, university logos or figures from third-party sources.
