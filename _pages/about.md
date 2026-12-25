---
permalink: /
# title: "About me"
excerpt: "About me"
author_profile: true
content_class: text-justify
redirect_from: 
  - /about/
  - /about.html
  - /home/
---
{% if page.author and site.data.authors[page.author] %}
  {% assign author = site.data.authors[page.author] %}{% else %}{% assign author = site.author %}
{% endif %}
![wide image of me](images/collage.jpg)

# About me

I am a PhD Student at the KTH Royal Institute of Technology in Stockholm associated with the Division of Decision and Control Systems (DCS) and supervised by Prof. [Dimos Dimarogonas](https://people.kth.se/~dimos/). I am also an affiliated student with the Wallenberg AI, Autonomous Systems and Software Program ([WASP](https://wasp-sweden.org/)). My primary research interests lie in underwater robotics, subsea engineering, multi-agent systems, safety-critical control and Human-In-the-Loop (HIL) autonomy. My current research focuses on perception, navigation, control and collaboration of underwater robots in challenging environments. I am currently involved in the underwater HRI project [SHARCEX](https://www.digitalfutures.kth.se/project/sharcex-synergistic-human-robot-collaboration-in-extreme-environments-simulation-to-experimental-validation/) and the [I-SEE](https://www.vinnova.se/en/p/integrated-aerialsurfacesubsurface-autonomy-for-extreme-environments-i-see) project. I have also worked on the precision agriculture [EU CANOPIES](https://canopies.inf.uniroma3.it/) project and the [Digital Futures Smart Construction](https://www.digitalfutures.kth.se/project/towards-safe-smart-construction-algorithms-digital-twins-and-infrastructures/) project.

I'm also the Co-Founder and CTO of [Datlantis](https://datlantis.eu/), a deep-tech startup developing modular underwater data centres and the robotic infrastructure required for their deployment, maintenance and recovery.

Furthermore, I'm an active member and contributor to [PX4](https://github.com/PX4/PX4-Autopilot), an open-source autopilot software platform for autonomous vehicles, particularly contributing to underwater and space vehicles and the Software-In-The-Loop (SITL) simulation pipeline.

I'm always looking for motivated students interested in underwater robotics, subsea engineering, Computational Fluid Dynamics (CFD), electronics and systems engineering. If you are interested in collaborating on your Master's thesis or independent work, feel free to [drop me an email](mailto:vnfa@kth.se).
<!-- {: .text-justify} -->

Before coming to Stockholm, I obtained my bachelor's degree in aerospace engineering from Universidad Carlos III de Madrid (Spain). I subsequently obtained my master's degree in aerospace engineering from KTH Royal Institute of Technology (Sweden). During my MSc, I also worked as a research engineer at KTH's Smart Mobility Lab (SML) in Professor [Dimos Dimarogonas’s](https://people.kth.se/~dimos/) group.
<!-- {: .text-justify} -->

## News

- **December 2026.** Our paper [Marinarium: A Modular Experimental Facility for Reproducible Maritime and Space-Analog Field Robotics](https://doi.org/10.1109/TFR.2026.3763310) was published in IEEE Transactions on Field Robotics (TFR).
- **March 2026.** I co-founded [Datlantis](https://datlantis.eu/), a Deep Tech startup focused on developing, operating and servicing underwater data centres.
- **February 2026.** I attended the SeaClear2.0 Winter School.
- **January 2026.** I attended the 2026 WASP winter conference.
- **June 2025.** I attended the ECC2025 conference.
- **January 2025.** I attended the 2025 WASP winter conference.
- **July 2024.** I co-founded [Animum](https://www.animum.ai/), a robotic startup focused on autonomous stocking and fronting of supermarket shelves at night.
- **May 2024.** I attended the 2024 International Conference on Robotics and Automation (ICRA).
- **January 2024.** I attended the 2024 WASP winter conference.
- **June 2023.** I attended the 2023 International Conference on Robotics and Automation (ICRA).
- **May 2023.** I attended the course "IGSC2023‐M17 DELFT Multi‐agent control under spatiotemporal logic constraints" held by Prof. Lars Lindemann.
- **January 2023.** I attended the 2023 WASP winter conference.
- **September 2022.** I started my PhD with Prof. Dimos Dimarogonas at KTH.
