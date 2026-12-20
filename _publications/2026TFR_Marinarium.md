---
title: "Marinarium: A Modular Experimental Facility for Reproducible Maritime and Space-Analog Field Robotics"
collection: publications
type: "journal" # "journal", "conference", "other"
authors: "Torroba I., Dorner D., <b>Nan Fernandez-Ayala V.</b>, Kartasev M., Verhagen J., Krantz E., Marchesini G., Ljung C., Roque P., Sidrane C., Van der Spaa L., De Carli N., Ogren P., Fuglesang C., Tumova J., V. Dimarogonas D. and Stenius I."
date: 2026-12-17
venue: 'IEEE Transactions on Field Robotics (TFR)'
# citation: 'Your Name. &quot;Paper Title.&quot; <i>Journal 1</i>.' # If not defined, the recommended citation is automatically generated
paperurl: 'https://ieeexplore.ieee.org/document/11852031' #.pdf file link, can be "http://..." or a file name inside files/
# permalink: /publication/paper-title-number-1
extra_links: # Can have a url with "https://..." or "#section-name" for a reference to a section in this .md page, e.g #media
  - text: Open version
    url: "https://arxiv.org/abs/2602.23053"
  - text: Pictures
    url: "#media"
  - text: Bibtex
    url: "#bibtex"
---
{% include base_path %}
## Abstract

Field robotics research in the maritime and space domains is constrained by a persistent gap between low-cost, low-fidelity simulation and costly field experimentation. Instrumented water tanks partially bridge this gap but often provide limited sensing, restricted experimental capabilities, and weak integration with simulation tools. To address these limitations, we present Marinarium, a modular, standalone experimental facility that provides a cost-effective intermediate testbed between simulation and field deployment. Marinarium combines a fully instrumented underwater and aerial operational volume with motion capture (MoCap), a retractable roof enabling both sheltered and open-air operation, a digital twin implemented in an underwater simulator, and direct integration with a planar space robotics laboratory, enabling both maritime and underwater space-analog experimentation. We present the design rationale of the facility and validate its capabilities through four representative studies in field robotics: (i) data-driven system identification of underwater vehicle dynamics; (ii) heterogeneous multi-domain robotic rendezvous; (iii) sim-to-real transfer for underwater robotics using learned dynamics residuals; and (iv) cross-domain validation of spacecraft autonomy using underwater surrogates. Together, these studies demonstrate that Marinarium enables reproducible, instrumented experimentation across multiple field robotics challenges that would otherwise require costly field deployments or be impractical to investigate using simulation alone.
{: .text-justify}

## Media
Picture of the Marinarium underwater testing facility.

![Marinarium]({{base_path}}/images/tfr26/tank_top.jpg){: width="1000" }

## BibTex

```bibtex
@article{torroba2026marinarium,
  author={Ignacio Torroba and David Dörner and Victor Nan Fernandez-Ayala and Mart Kartasev and Joris Verhagen and Elias Krantz and Gregorio Marchesini and Carl Ljung and Pedro Roque and Chelsea Sidrane and Linda Van der Spaa and Nicola De Carli and Petter Ögren and Christer Fuglesang and Jana Tumova and Dimos V. Dimarogonas and Ivan Stenius},
  title={Marinarium: A Modular Experimental Facility for Reproducible Maritime and Space-Analog Field Robotics},
  journal={IEEE Transactions on Field Robotics},
  year={2026},
  note={Early Access},
  doi={10.1109/TFR.2026.3763310}
}
```