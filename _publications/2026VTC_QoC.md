---
title: "Modeling and Validation of Quality of Control for Edge-Offloaded Collaborative Navigation"
collection: publications
type: "conference" # "journal", "conference", "other"
authors: "Roy N., Hammarling M., <b>Nan Fernandez-Ayala V.</b>, Sharma G. P., Dhullipalla M. H., Dimarogonas D. V. and Gross J."
date: 2026-09-06
venue: 'IEEE Vehicular Technology Conference (VTC-Fall)'
# citation: 'Your Name. &quot;Paper Title.&quot; <i>Journal 1</i>.' # If not defined, the recommended citation is automatically generated
paperurl: 'https://ieeexplore.ieee.org/document/11758072' #.pdf file link, can be "http://..." or a file name inside files/
# permalink: /publication/paper-title-number-1
extra_links:
  - text: Open version
    url: "https://arxiv.org/abs/2607.14853"
  - text: Bibtex
    url: "#bibtex"
---
{% include base_path %}
## Abstract

Collaborative control in complex environments is severely challenged by stochastic wireless delay and reliability variations, which can degrade navigation, tracking, and collision avoidance. These network-induced uncertainties complicate the maintenance of energy efficiency during collaborative tasks, and can potentially lead to over-provisioning of resources. In this paper, for a navigation setup with dynamic collision avoidance, we address this challenge by expanding the quality of control (QoC) framework from prior works to practical robotic models. Our approach (i) models end-to-end network effects on closed-loop performance, (ii) systematically explores the impact of various control parameters dictating robotic motion on network latency-reliability (iii) validates these models through experiments on a private 5G testbed across varying delay, reliability and control configurations. Our analysis indicates the optimal control-communication co-design operating regimes for practical robots and also compares the QoC performance of standard ROS 2 quality of service (QoS) policies under real-world conditions and showing how RELIABLE QoS offers 51.5% better QoC than BEST-EFFORT under certain experimental settings.
{: .text-justify}

## Media
5G Multi-robot connection.

![5G Multi-robot connection]({{base_path}}/images/neel/MPPI_new.png){: width="1000" }

## BibTex

```bibtex
@inproceedings{roy2026modeling,
  author={Neelabhro Roy and Mikael Hammarling and Victor Nan Fernandez-Ayala and Gourav Prateek Sharma and Mani H. Dhullipalla and Dimos V. Dimarogonas and James Gross},
  title={Modeling and Validation of Quality of Control for Edge-Offloaded Collaborative Navigation},
  booktitle={2026 IEEE 104th Vehicular Technology Conference (VTC2026-Fall)},
  year={2026},
  pages={1-7},
  doi={10.1109/VTC2026-Fall68024.2026.11758072}
}
```