---
permalink: /
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

My research focuses on **Artificial General Bio-Intelligence**, drawing insights from zoology and cognitive science to understand and develop biologically inspired intelligence.

I aim to develop AI systems that continually learn from experience, perceive the world through accumulated knowledge, and adapt their behavior to changing environments.

***Intelligence grows through experience and unfolds in the moment.***

Education
======
* **Combined MS/PhD in Biosystems Engineering**, Seoul National University, 2024.03 – Present
  * Advisor: Prof. Taehyeong Kim
* **B.S. in Animal Science and Technology**, Chung-Ang University, 2018.03 – 2024.02
  * Double Major in Electrical and Electronic Engineering
  * Cum Laude

Research Interests
======
* Lifelong Learning Machines
* Integration of Artificial Intelligence and Animal Science

Projects
======
* **Lifelong Learning Machines** \| *2025.03 – Present*<br>Humans and animals keep learning from experience without being told in advance what there is to learn. This research asks how machines can do the same, progressing from categories to objects to word meanings.
  * **Open-world continual learning:** In the real world, new categories can appear at any time, yet many models need to know their number in advance or be tuned to each dataset. Developed brain-inspired models that form new categories on their own and keep refining them as experience accumulates.
  * **Continual object-centric learning:** An object that is clear in one scene can be ambiguous in another, yet many models perceive each scene in isolation. Developed a framework that remembers which parts belong together and uses this experience to better perceive objects in new scenes.
  * **Cross-modal learning:** A word paired with a scene could refer to any of the objects in view, so its meaning must be worked out across many experiences. Investigated how word meanings emerge as images and language occur together, showing that the structure shared by vision and language enables zero-shot object–word mapping.
* **Agricultural AI** \| *2023.07 – Present*<br>Farms produce complex biological data that are often noisy, incomplete, and shaped by changing environments. This research combines AI with domain knowledge to draw reliable predictions from such data and support timely decisions on the farm.
  * **Livestock trait prediction:** Long fattening periods are costly and do not guarantee high-quality beef, yet farm records that could guide earlier decisions are often irregular and incomplete. Developed a knowledge-guided preprocessing framework that turns these records into growth and nutrition features and combines them with genomic information for early prediction of carcass traits.
  * **Livestock monitoring:** Monitoring animals by camera supports their health and welfare, but labeled farm images are scarce and large vision models are too heavy for everyday use. Distilled vision foundation models into a lightweight cow segmentation model using unlabeled farm surveillance images.
  * **Livestock price forecasting:** Cattle are raised for years before sale, leaving farmers exposed to volatile prices, yet many forecasting models overlook seasonal patterns. Incorporated seasonality into deep learning models through positional embeddings of calendar months to improve Hanwoo auction price forecasts.
  * **Plant stress diagnosis:** Bacterial diseases and drought look alike in their early stages but require different treatments, and by the time images can tell them apart it is often too late. Developed a multimodal framework that fuses leaf bioimpedance signals with plant images to identify the cause earlier.
* **Industrial AI** \| *2026.09 – Present*<br>Many industries face a gap between rapidly advancing AI and its practical use. This research extends AI beyond agriculture, building systems grounded in expert knowledge and real-world needs.
  * **Gear fault diagnosis:** Gearbox failures cause costly downtime and safety risks, so maintenance depends on knowing not only whether a gear is damaged but how far the damage has progressed. Developed vibration-based models that detect gear tooth pitting and estimate its severity from a single sensor channel.
  * **Agentic AI trading:** Markets change constantly, so a trading system must keep revising its strategies without taking on uncontrolled risk. Built an autonomous LLM-agent system that manages trading end-to-end under strict risk controls and adopts new strategies only after backtesting and staged verification.

Publications
======
* **Kyuseok Yang**, Taehyeong Kim. "Predictive Gaussian Adaptive Resonance Theory." *Manuscript in preparation*.
* **Kyuseok Yang**, Taehyeong Kim. "Perceive Objects at a Glance: Online Object-Centric Learning through Associative Memory." *Manuscript in preparation*.
* Sanghyeok Choi, Woosang Jeon, **Kyuseok Yang**, Taehyeong Kim. "[SocraticKG: Knowledge Graph Construction via QA-Driven Fact Extraction](https://arxiv.org/abs/2601.10003)." *Findings of the Association for Computational Linguistics (ACL Findings)*, 2026.
* Woosang Jeon, Taehyeong Kim, Sanghyeok Choi, **Kyuseok Yang**, Seong-Yeop Kim, Mungyeong Song. "[Bridging the Lab-to-Field Gap in Plant Disease Diagnosis through Unsupervised Domain Adaptation Enhanced by Background Recomposition](https://doi.org/10.1016/j.ecoinf.2025.103579)." *Ecological Informatics*, 2026.
