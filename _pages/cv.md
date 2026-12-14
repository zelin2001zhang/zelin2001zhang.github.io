---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

Education
======
* **PhD in Electronic and Electrical Engineering**, University College London, UK, Oct 2026 – present
* **M.E.Sc. in Electrical and Computer Engineering** (thesis-based), Western University, Canada, 2024 – 2026
  * Supervisor: Dr. Yili Kelly Tang
  * Thesis: *A Deep Learning Framework for Automated Railway Inspection of Track Environments*
  * Full scholarship (CA$43,000), supported by an NSERC Discovery Grant and the Canada Research Chairs Program
* **M.Eng. in Electrical and Computer Engineering** (course-based), Western University, Canada, 2023 – 2024
  * GPA: 3.86/4.0
* **B.Sc. in Telecommunications Engineering**, Queen Mary University of London, 2019 – 2023
  * Joint programme with Beijing University of Posts and Telecommunications (BUPT)

Research experience
======
* **Master's research: AI for industrial and infrastructure sensing**, Western University, Apr 2024 – Jun 2026
  * Project funded by National Railway Canada
  * Applied mmWave FMCW radar to ground-level railway inspection, detecting foreign objects and obstacles protruding above the track surface
  * Reconstructed track in 3D from LiDAR point clouds
  * Developed a two-stage, detection-then-classification deep learning pipeline for fine-grained inspection of missing and loose spikes in field images with uneven lighting
  * Analysing a high-resolution region of interest instead of the downsampled frame improved accuracy for every network tested (up to 29% relative gain; 87% per-spike accuracy with limited labelled data)
  * Benchmarked 14 real-time detectors (YOLO, Faster R-CNN, DETR) on 2,000+ annotated images from a rail-mounted camera system
  * Developed a semi-supervised deep learning framework for vegetation-aware railway inspection
* **Bachelor's dissertation: AI for diagnostic medical imaging**, Queen Mary University of London, Dec 2022 – Jun 2023
  * Designed a multi-label classification model that detects more than 10 lung diseases simultaneously
  * Addressed severe class imbalance and improved AUROC with a weighted loss and data augmentation

Other experience
======
* **Research Assistant**, ApoSys Technologies, Mississauga, Canada, Sep 2024 – Jun 2026
  * ML algorithm engineer and multi-sensing system engineer
* **Teaching Assistant**, Western University, Sep 2024 – Apr 2026
  * Software Engineering; Digital Signal Processing; Java Program Design; Data Application and Management

Skills
======
* Programming: Python, PyTorch, Java
* Sensors and data: cameras, LiDAR point clouds, mmWave FMCW radar

Publications
======
  <ul>{% for post in site.publications reversed %}
    {% include archive-single-cv.html %}
  {% endfor %}</ul>
