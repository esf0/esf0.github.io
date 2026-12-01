---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
  - /experience/
---

{% include base_path %}

Researcher | Machine Learning & Software Engineer | AI Enthusiast

Experienced Researcher & Software Engineer with a strong background in full-cycle software development, including design, coding, testing, and deployment. Skilled in machine learning, high-performance computing and coding, with a deep understanding of math and physics. Committed to being a part of the team driving new discoveries and creating innovative technology solutions to shape a better world.
See also my [projects](/portfolio/).

Key achievements
======

* **ISO/IEC 17025 accreditation:** led a 3D-scanner metrology lab to it, from procedures and method validation to staff training.
* **4× better than OpenCV:** reached 0.005-0.03 px target accuracy with consumer-grade optics.
* **GPU digital twin:** built one from scratch for the full imaging chain, with physics models and machine learning.
* **Real-time AI in VR:** built the full production system behind talking characters, with replies in under 500 ms.
* **Up to 2000× faster simulation:** created HpCom, an open-source GPU library for optical communication.
* **2× transmission efficiency:** built an ML platform that doubled the efficiency of long-haul optical links.
* **60× faster at Huawei:** cut data processing from weeks to hours. New methods made some systems perform up to 10× better.
* **Team of 6:** led a 2-year project with a major industrial partner. Developed software that improved system performance by 125%.
* **20+ publications:** first author in Scientific Reports and Optics Letters, and co-author of an invited paper in Journal of Lightwave Technology.

Work experience
======

### Team Lead, Metrology Department
**Industrial 3D Scanning Manufacturer**, Luxembourg · 06/2024 – present

Lead the verification and certification programme for production 3D scanners, to VDI/VDE 2634-3 and ISO/IEC 17025.

* **Led the metrology lab to ISO/IEC 17025 accreditation.** Wrote the procedures, validated the test methods and trained the technical staff.
* Built from scratch **a GPU digital twin** of the full imaging chain (scene, lens and sensor) that combines physics models with machine learning in PyTorch.
* Reached **0.005-0.03 px target accuracy** with consumer-grade optics at 100-1000 mm, **about 4× better than standard OpenCV calibration**.
* Work with robots every day. Design and improve test fixtures and experimental setups, and run automated capture on robots and stands.
* Built and maintain the department's C++ and Python software for automated processing, test parametrisation, and traceable, audit-ready certificates and reports.
* Developed and productised point-cloud and geometric analysis tools that speed up investigations and make measurements more reliable.
* Lead cross-functional investigations of accuracy regressions. Test hypotheses with recalibration targets, focus and projection distance changes and optics prototypes, then turn the results into engineering decisions.
* Designed and led Repeatability & Reproducibility studies, from the experiment plan and automated capture to statistical variance decomposition and formal validation reports.
* Own metrology end to end, from physical fixtures to analysis, and defend conformance with documented procedures.
* Lead engineering day to day, including planning, refinement, PR reviews, mentoring and QMS documents. Kept critical work on schedule while key stakeholders were absent.

### AI / ML Consultant (part-time)
**Independent**, Remote · 05/2024 – present

Independent consultant for LLM systems, AI agents and applied machine learning.

* Built **LLM automation for clients** with LangChain, LlamaIndex, n8n and FastAPI, and connected it to business processes, CRM, ERP and CI/CD systems.
* Designed **multi-agent systems** (planner, executor, critic) with retrieval-augmented generation (RAG), external APIs and enterprise systems.
* Designed and deployed agents for document processing, analytics, reporting and decision support.
* Built AI-assisted development pipelines with LLM agents for code review, specifications, automated testing, documentation and refactoring.
* Built internal agent tools for PR review, architecture checks and spec-to-implementation pipelines.
* Built Telegram and WhatsApp assistants and company knowledge systems on scalable RAG, with prompt engineering for open-source and proprietary models.
* Delivered computer vision and audio models for segmentation, feature extraction, classification, detection and voice activity detection that adapts to its environment.
* Customised and fine-tuned neural networks and ML algorithms for applications in different fields.

### Principal ML Engineer
**Confidential XR/AI Startup**, Remote · 10/2023 – 05/2024

Built the full production AI system behind [talking VR characters (NPCs)](/portfolio/01-vr-npc/), from voice input to cloud deployment.

* Designed and built the **real-time voice pipeline**, from voice activity detection and speech recognition to the language model and speech synthesis.
* Kept the full loop **under 500 ms**, from the end of the player's sentence to the character's reply.
* Built **a full multi-agent quest system from scratch**, with procedural quest generation. It adapts to the player's speech and uses branching dialogue to emulate real conversations.
* Built a master agent, the questmaster, that adapts to the environment and helps make it more responsive.
* Built LLM dialogue control that keeps characters in role and consistent with the scenario.
* Built adaptive voice activity detection for noisy, changing environments. It detects when the player has finished speaking.
* Designed and built the distributed backend and production infrastructure, including the model layer, retrieval systems, backend services and cloud deployment.
* Owned model selection, orchestration logic, latency tuning and full-stack deployment strategy.

### Researcher & Software Engineer
**Aston Institute of Photonic Technologies**, Birmingham, UK · 10/2020 – 05/2024

Machine learning research and GPU software for long-distance optical links, supported by the EPSRC TRANSNET programme.

* Created [HpCom](https://github.com/esf0/hpcom), an open-source GPU library (TensorFlow, CUDA, JAX) for optical transmission simulation, **up to 2000× faster** than earlier tools. Optimised its memory use and GPU architecture.
* Built an ML platform (neural networks, gradient boosting, k-means, PCA) that **doubled the efficiency of long-haul optical transmission** and reduced data losses.
* Built a high-capacity data platform that generates **1,000,000+ data points per minute** for several machine learning projects.
* Co-developed a deep neural network that computes signal spectra and suppresses noise, tuned with Bayesian optimisation. **First and corresponding author** of the [Scientific Reports paper](/publication/2021-11-24-neural-networks-for-computing-and-denoising-the-continuous-nonlinear-fourier-spectrum).
* Built and benchmarked random forest, gradient boosting and XGBoost models as a lighter alternative to neural networks for signal correction.
* Modelled nonlinear signal distortion with Gaussian mixture models, together with Aston's applied mathematics department.
* Contributed to a new software model for improving optical communication.
* Parallelised numerical calculations with CUDA, OpenMP and MPI. Cleaned and prepared data and managed databases for analysis and ML.
* Co-authored **20 journal and conference papers** in this period. Presented at ECOC, CLEO/Europe, SPIE and IEEE IPC, with a live HpCom demo at ECOC 2023.
* Worked across photonics, mathematics and industry teams. Co-authors came from **Infinera, University College London** and two institutes in Kharkiv.
* Supervised several Master's research projects and taught 100+ hours of practical classes in digital signal processing, Python and mathematics.

### Visiting Researcher & Software Engineer
**Huawei (research collaboration)**, Moscow, Russia · 02/2021 – 05/2023

Signal processing, machine learning and high-performance software for long-distance data transmission.

* Built a Python data processing platform from scratch on optimised C++ libraries. It ran **60× faster** and cut computation time **from weeks to hours**.
* Developed and validated physics-informed signal processing and ML methods for links up to 2000 km. Some systems performed **up to 10× better**, with potential for higher network capacity.
* Developed solutions for **FPGA and ASIC** with oneAPI and OpenCL.
* Engineered and optimised cross-platform software for **CPUs, GPUs and TPUs**.
* Improved the software implementation process and organised data and code management, which cut deployment time.

### Researcher & Software Engineer
**Nonlinear Photonics Laboratory**, Novosibirsk, Russia · 09/2016 – 05/2022

Led research projects on high-performance design, optimisation and performance debugging.

* **Led a team of 6** scientists and software engineers in a successful 2-year project with a major industrial partner.
* Developed C++20 and Python software to analyse complex data in long-distance communication systems. It **improved system performance by 125%**.
* Introduced new methods to analyse optical channel dynamics. They are **3× more computationally efficient** and **up to 4× more accurate** in reconstruction than earlier methods.
* Developed distributed software with OpenMP and MPI for simulations and numerical calculations. Managed large data generation runs on distributed clusters.
* Published **five papers** on optical signals, including a first-author paper in Optics Letters and an **invited paper** in Journal of Lightwave Technology. Presented at five major conferences.
* Co-developed phase jump tracking, a fast method to compute signal eigenvalues.

### Teaching Assistant (part-time)
**Novosibirsk State University**, Novosibirsk, Russia · 08/2019 – 07/2020

* Taught practical classes in mathematical analysis and computational physics to Bachelor students. All of my students passed.

### Research Intern
**Argon**, Paris, France · 11/2018 – 02/2019

* Built a reinforcement learning algorithm that improved supply chain performance in a simulation and **beat traditional methods**.
* Built a web platform that shows clients how the algorithm can optimise their supply chain.

### Research Intern
**Deutsches Elektronen-Synchrotron (DESY)**, Hamburg, Germany · 06/2016 – 09/2016

* Developed multidimensional parameter optimisation to calibrate the Belle II Central Drift Chamber. It improved track reconstruction accuracy and measurement resolution.
* Built data processing and analysis software, and used statistical methods to make key equipment more accurate and reliable.

### Research Intern
**Budker Institute of Nuclear Physics**, Novosibirsk, Russia · 07/2013 – 08/2016

* Studied the radiation hardness of CsI(Tl) crystals for the Belle II calorimeter. The results are [published in Journal of Instrumentation](/publication/2017-06-26-radiation-hardness-study).
* Built a complete automated measurement setup and its software from scratch, for data collection and analysis.

Education
======

* **PhD, Machine Learning for Optical Communications**, Aston University, Birmingham, UK · 10/2020 – 12/2023  
  Thesis: *Machine learning for performance improvement of long-haul end-to-end optical transmission systems*
* **MEng, Mechanical Engineering and Materials Science**, École des Ponts ParisTech, Paris, France · 09/2017 – 08/2019  
  Diplôme d'ingénieur (double degree with Novosibirsk State University)
* **MSc with honours, Quantum Optics**, Novosibirsk State University, Russia · 09/2016 – 08/2019
* **BSc with honours, High Energy Physics**, Novosibirsk State University, Russia · 09/2012 – 06/2016
* **PhD, Advanced Theory of Optical Communication** (not completed), Novosibirsk State University, Russia · 09/2019 – 05/2022

Skills
======

* **Languages & tools:** C++ (C++20), C, Python, SQL, MATLAB, Verilog, Git, Linux, Docker, CI/CD
* **Software engineering:** Full SDLC, distributed systems, data structures and algorithms, performance optimisation, testing, code review, Agile
* **Machine learning:** PyTorch, TensorFlow, JAX, scikit-learn, XGBoost, computer vision, audio processing, Gaussian mixture models, Bayesian optimisation, big data
* **Vision & optics:** Digital twins, differentiable optical simulation, camera calibration, photogrammetry, point clouds
* **Robotics:** ROS 2, automated data capture with robots, test fixtures and stands
* **Quality & documentation:** QMS documents, test procedures, method validation, Repeatability & Reproducibility studies, validation reports
* **LLM systems:** RAG, multi-agent systems, LangChain, LlamaIndex, FastAPI, n8n, prompt engineering, AI-assisted SDLC, Claude, Cursor
* **HPC:** CUDA, OpenMP, MPI, oneAPI, OpenCL, GPU, FPGA and ASIC targets
* **Research:** Mathematical modelling, numerical methods, linear algebra, nonlinear Fourier transform, physics simulation, signal processing
* **Metrology & hardware:** ISO/IEC 17025 (accredited lab), VDI/VDE 2634, 3D scanning, 3D printing, CATIA, SolidWorks, mechanical prototyping, machine diagnostics and service
* **Leadership:** Team leadership, project management, mentoring, work across teams and with industrial partners
* **Spoken languages:** English (fluent), Russian (native), French (working proficiency)

Awards
======

* Scholarship for study abroad, Ministry of Science and Higher Education of the Russian Federation (2020, 2021)
* Hackathon winner, TensorHack (2019)
* Erasmus+ scholarship (2018)
* French Government scholarship (2017)
* BP scholarship (2014, 2015)
* PricewaterhouseCoopers scholarship (2013)

Publications and talks
======

* [Publications](/publications/): journal articles, conference papers, theses and preprints. Also on [Google Scholar]({{ site.author.googlescholar }}) and [ORCID]({{ site.author.orcid }}).
* [Talks](/talks/): conference talks and posters.

Interests
======

Drone piloting, snowboarding, travel.
