---
title: "Estimating unknown dynamics and cost as a bilinear system with Koopman-based Inverse Optimal Control"
collection: publications
type: "journal" # "journal", "conference", "other"
authors: "<b>Nan Fernandez-Ayala V.</b>, Deka S. A. and V. Dimarogonas D."
date: 2027-01-01
venue: 'Control Engineering Practice (submitted)'
# citation: 'Your Name. &quot;Paper Title.&quot; <i>Journal 1</i>.' # If not defined, the recommended citation is automatically generated
paperurl: 'https://arxiv.org/pdf/2501.18318' #.pdf file link, can be "http://..." or a file name inside files/
# permalink: /publication/paper-title-number-1
extra_links: # Can have a url with "https://..." or "#section-name" for a reference to a section in this .md page, e.g #media
  - text: Open version
    url: "https://arxiv.org/abs/2501.18318"
  - text: Pictures
    url: "#media"
  - text: Bibtex
    url: "#bibtex"
---
{% include base_path %}
## Abstract

In this work, we address the challenge of approximating unknown system dynamics and cost functions through a Koopman-based Inverse Optimal Control (IOC) framework. Using optimal trajectories, a modified Extended Dynamic Mode Decomposition with control (EDMDc) constructs a bilinear control system in lifted coordinates. Pontryagin's Maximum Principle (PMP) conditions are then derived, revealing structural similarities to the inverse Linear Quadratic Regulator (LQR) problem. This allows tractable cost recovery without resorting to nonlinear IOC formulations. The bilinear representation also inherits the analytical advantages of linear systems. Simulation and robotic experiments validate the approach, showing accurate estimation of both dynamics and costs, and illustrating its potential for general control and modeling applications.
{: .text-justify}

## Media
Picture of the robot used and recorded trajectories for prediction.

![robots predictions]({{base_path}}/images/tac25/robots_prediction.png){: width="1000" }

## BibTex

```bibtex
@misc{fernandezayala2025estimatingunknowndynamicscost,
      title={Estimating unknown dynamics and cost as a bilinear system with Koopman-based Inverse Optimal Control}, 
      author={Victor Nan Fernandez-Ayala and Shankar A. Deka and Dimos V. Dimarogonas},
      year={2025},
      eprint={2501.18318},
      archivePrefix={arXiv},
      primaryClass={eess.SY},
      url={https://arxiv.org/abs/2501.18318}, 
}
```