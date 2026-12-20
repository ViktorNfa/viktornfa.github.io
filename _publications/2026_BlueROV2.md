---
title: "Onboard Vision and MPC Navigation for Underwater Robots: An Open BlueROV2 Platform for Multi-Robot Experiments & Docking"
collection: publications
type: "journal" # "journal", "conference", "other"
authors: "<b>Nan Fernandez-Ayala V.</b>, Kowalczyk W., Banaszek C. and Dimarogonas D. V."
date: 2026-09-29
venue: 'Elsevier Applied Ocean Research (submitted)'
# citation: 'Your Name. &quot;Paper Title.&quot; <i>Journal 1</i>.' # If not defined, the recommended citation is automatically generated
paperurl: 'https://arxiv.org/pdf/2609.38511' #.pdf file link, can be "http://..." or a file name inside files/
# permalink: /publication/paper-title-number-1
extra_links:
  - text: Open version
    url: "https://arxiv.org/abs/2609.38511"
  - text: Hardware
    url: "https://github.com/KTH-DHSG/BlueROV-Setup"
  - text: ROS2
    url: "https://github.com/KTH-DHSG/BlueROV-ROS-Modules"
  - text: Control
    url: "https://github.com/KTH-DHSG/bluerov2_control"
  - text: Bibtex
    url: "#bibtex"
---
{% include base_path %}
## Abstract

Autonomous underwater robots require robust perception, estimation and control to operate in confined environments. This paper presents an open-source BlueROV2 platform combining onboard vision with nonlinear Model Predictive Control (NMPC) for autonomous navigation and docking. The platform integrates an NVIDIA Jetson Orin NX and an Intel RealSense D435i stereo camera in a modular pressure housing. Underwater-calibrated stereo depth and real-time object detection provide relative position measurements of nearby BlueROV2 vehicles in the camera and body frames. A quaternion-based estimator fuses external pose and inertial measurements, while an NMPC controller based on a nonlinear six-degree-of-freedom model tracks planned navigation and docking trajectories. To support reproducible development, we also provide open-source physics-based PX4 SITL and Gazebo environments, multi-robot simulation tools and a low-cost physical docking station. Experiments evaluate underwater perception, onboard computational performance, state estimation, trajectory tracking and autonomous docking.
{: .text-justify}

## Media

BlueROV2 Heavy with the custom autonomy tube and RGB-D camera.

![BlueROV2]({{base_path}}/images/brov2/blue_rov_tube_edited_v4.png){: width="1000" }

Underwater object detection and depth estimation.

![Underwater perception]({{base_path}}/images/brov2/depth_and_yolo2.png){: width="1000" }

Autonomous underwater docking sequence.

![Docking sequence]({{base_path}}/images/brov2/docking_sequence_res_cleaned2.png){: width="1000" }

## BibTex

```bibtex
@misc{fernandezayala2026onboard,
  title={Onboard Vision and MPC Navigation for Underwater Robots: An Open BlueROV2 Platform for Multi-Robot Experiments \& Docking},
  author={Victor Nan Fernandez-Ayala and Wiktor Kowalczyk and Cezary Banaszek and Dimos V. Dimarogonas},
  year={2026},
  eprint={2609.38511},
  archivePrefix={arXiv},
  primaryClass={cs.RO},
  url={https://arxiv.org/abs/2609.38511}
}
```