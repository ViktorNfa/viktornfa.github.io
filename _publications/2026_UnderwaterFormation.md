---
title: "Vision-based Underwater Formation Control With Input Saturations via Barrier Lyapunov Functions"
collection: publications
type: "conference" # "journal", "conference", "other"
authors: "De Carli N., Zenário J., <b>Nan Fernandez-Ayala V.</b> and Dimarogonas D. V."
date: 2027-01-01
venue: 'International Conference on Robotics and Automation (ICRA)'
# citation: 'Your Name. &quot;Paper Title.&quot; <i>Journal 1</i>.' # If not defined, the recommended citation is automatically generated
paperurl: 'https://arxiv.org/pdf/2609.25917' #.pdf file link, can be "http://..." or a file name inside files/
# permalink: /publication/paper-title-number-1
extra_links:
  - text: Open version
    url: "https://arxiv.org/abs/2609.25917"
  - text: Bibtex
    url: "#bibtex"
---
{% include base_path %}
## Abstract

In this work, we propose a communication-free framework for vision-based formation control of fully actuated underwater robots subject to sensing constraints, collision-avoidance requirements, and input saturations. Recentered barrier Lyapunov functions encode sensing and collision-avoidance constraints, while command-filtered backstepping extends the design to the second-order vehicle dynamics. The resulting control objective is enforced through a quadratic program that explicitly accounts for actuator limits. Conservative sensing domains provide margins from the physical limits and are adaptively relaxed when necessary, allowing temporary violation of the conservative bounds. The proposed approach is validated through realistic Software-in-the-Loop (SITL) simulations in Gazebo.
{: .text-justify}

## Media
V-formation for a group of BlueROV2s.

![BlueROV2s V-formation]({{base_path}}/images/icra27/Gazebo_sim.png){: width="1000" }

## BibTex

```bibtex
@misc{decarli2026vision,
  title={Vision-based Underwater Formation Control With Input Saturations via Barrier Lyapunov Functions},
  author={Nicola De Carli and João Zenário and Victor Nan Fernandez-Ayala and Dimos V. Dimarogonas},
  year={2026},
  eprint={2609.25917},
  archivePrefix={arXiv},
  primaryClass={cs.RO},
  url={https://arxiv.org/abs/2609.25917}
}
```