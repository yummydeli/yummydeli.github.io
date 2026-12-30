---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>
I am currently a Ph.D. Candidate at the [MRS Lab](https://www.x-mol.com/groups/lidong-yang) at the [Department of Industrial and Systems Engineering](https://www.polyu.edu.hk/ise/), The Hong Kong Polytechnic University, supervised by Prof. [Lidong Yang](https://www.polyu.edu.hk/ise/people/academic-staff/lidong-yang/). Previously, I received my Master's degree from the [School of Mechanical Engineering](https://mefaculty.tongji.edu.cn/) at [Tongji University](https://www.tongji.edu.cn/), guided by Prof. [Yutian Zhu](https://mefaculty.tongji.edu.cn/info/1296/3243.htm).

**Research focus:** AI for robot navigation and control in unstructured environments. My doctoral research uses magnetic microrobots as an experimental platform, and my broader interests include robot learning, motion planning and control, and embodied AI.

<span class="anchor" id="research"></span>
# Research Interests

<div style="display:flex;flex-direction:column;gap:16px;margin:18px 0 24px;">
  <div style="display:flex;flex-wrap:wrap;align-items:center;gap:18px;padding:14px 0;border-bottom:1px solid #e4e7eb;">
    <div style="flex:0 1 240px;min-width:180px;margin:0 auto;">
      <a href="https://doi.org/10.1038/s42256-026-01305-w"><img src="{{ '/images/research/learning-navigation.png' | relative_url }}" alt="Framework showing parallel simulation and PPO policy training" loading="lazy" style="width:100%;height:auto;display:block;border-radius:4px;"></a>
      <small>Parallel simulation and PPO training — <a href="https://github.com/yinghansun/mr-nav">NMI project</a>.</small>
    </div>
    <div style="flex:1 1 240px;min-width:180px;">
      <h3 style="margin:0 0 6px;">Learning-Based Navigation</h3>
      <p style="margin:0 0 7px;">Learning from demonstrations and reinforcement learning for precise, smooth navigation, efficient policy training, and interpretable control.</p>
      <small>Representative work: <a href="https://doi.org/10.1109/TASE.2026.3650946">T-ASE</a> · <a href="https://ieeexplore.ieee.org/abstract/document/11247424">IROS</a> · <a href="https://doi.org/10.1038/s42256-026-01305-w">Nature Machine Intelligence</a> · <a href="https://doi.org/10.1126/sciadv.aef7326">Science Advances</a></small>
    </div>
  </div>
  <div style="display:flex;flex-wrap:wrap;align-items:center;gap:18px;padding:14px 0;border-bottom:1px solid #e4e7eb;">
    <div style="flex:0 1 240px;min-width:180px;margin:0 auto;">
      <a href="{{ '/images/research/constrained-framework.png' | relative_url }}"><img src="{{ '/images/research/constrained-framework.png' | relative_url }}" alt="Actuation-constrained trajectory planning and tracking control framework" loading="lazy" style="width:100%;height:auto;display:block;border-radius:4px;"></a>
      <small>Actuation-constrained control framework — <a href="https://doi.org/10.1177/02783649261462583">IJRR, Fig. 5</a> (CC BY-NC 4.0).</small>
    </div>
    <div style="flex:1 1 240px;min-width:180px;">
      <h3 style="margin:0 0 6px;">Safe and Constrained Navigation</h3>
      <p style="margin:0 0 7px;">Real-time motion planning and control under physical actuation constraints, with adaptive replanning in dynamic environments.</p>
      <small>Representative work: <a href="https://doi.org/10.1177/02783649261462583">IJRR</a> · <a href="https://ieeexplore.ieee.org/document/11373829">RA-L</a></small>
    </div>
  </div>
  <div style="display:flex;flex-wrap:wrap;align-items:center;gap:18px;padding:14px 0;">
    <div style="flex:0 1 240px;min-width:180px;margin:0 auto;">
      <a href="{{ '/images/research/shape-framework.png' | relative_url }}"><img src="{{ '/images/research/shape-framework.png' | relative_url }}" alt="CMA-ES online distribution planning and data-driven MLP and Transformer shape control framework" loading="lazy" style="width:100%;height:auto;display:block;border-radius:4px;"></a>
      <small>Distribution planning and shape control framework — <a href="https://doi.org/10.1109/TMECH.2026.3761948">T-MECH, Fig. 7</a> (author manuscript; © IEEE).</small>
    </div>
    <div style="flex:1 1 240px;min-width:180px;">
      <h3 style="margin:0 0 6px;">Swarm Shape Control</h3>
      <p style="margin:0 0 7px;">Online distribution planning and data-driven shape control to adapt reconfigurable microrobot swarms to complex geometric environments.</p>
      <small>Representative work: <a href="https://doi.org/10.1109/TMECH.2026.3761948">T-MECH</a> (accepted)</small>
    </div>
  </div>
</div>


<small><a href="{{ '/images/research/credits.txt' | relative_url }}">Research image credits and licenses</a></small>

<span class='anchor' id='news'></span>
# 🔥 News
- *2026.12*: A paper is accepted by TMech!
- *2026.06*: A paper is accepted by IJRR!
- *2025.12*: I pass the Ph.D. confirmation test.
- *2024.01*: I start my Ph.D. journey at MRS Lab, PolyU ISE.

<span class='anchor' id='publications'></span>
# 📝 Selected Publications
(†: equal contribution)<br>

**Journal**
- **Actuation-Constrained Control Framework for Optimal Microswarm Navigation with Swarm Stability Guarantee**<br>
  Xiangyu Chu†, **Yamei Li**†, Yunxi Tang, Yangmin Li, Lidong Yang<br>
  The International Journal of Robotics Research (IJRR), 2026. (JCR Q1, IF: 5.0)<br>
  [Paper](https://doi.org/10.1177/02783649261462583)
- **Rapid Online Distribution Planning and Data-Driven Shape Control for Reconfigurable Magnetic Microswarms**<br>
  **Yamei Li**, Jiachi Zhao, Danjing Shi, Yun Wang, Yangmin Li, Lidong Yang<br>
  IEEE/ASME Transactions on Mechatronics (T-MECH), 2026 (accepted). (JCR Q1, IF: 6.3)<br>
  [DOI](https://doi.org/10.1109/TMECH.2026.3761948)
- **Machine Learning Achieves Accurate and Smooth Navigation Control for Microrobots**<br>
  **Yamei Li**, Ruijian Ge, Yun Wang, Yangmin Li, Lidong Yang<br>
  IEEE Transactions on Automation Science and Engineering (T-ASE), 2026. (JCR Q1, IF: 6.4)<br>
  [Paper](https://doi.org/10.1109/TASE.2026.3650946)
- **A Hierarchical Framework for Real-Time Path Planning of Microswarm in Dynamic Environments**<br>
  **Yamei Li**, Ruijian Ge, Aoji Zhu, Jiachi Zhao, Danjing Shi, Yinghan Sun, Yangmin Li, Lidong Yang<br>
  IEEE Robotics and Automation Letters (RA-L), 2026. (JCR Q1, IF: 5.3)<br>
  (**ICRA 2026 Poster**, <span style="color:#d32f2f">**IEEE ICRA RAS Travel Grant Award**</span>)<br>
  [Paper](https://ieeexplore.ieee.org/document/11373829)
- **Automated Magnetic Microrobot Control: From Mathematical Modeling to Machine Learning**<br>
  **Yamei Li**, Yingxin Huo, Xiangyu Chu, Lidong Yang<br>
  Mathematics, 2024. (JCR Q1, IF: 2.2)<br>
  [Paper](https://doi.org/10.3390/math12142180)
- **Minute-Scale Training for Microrobot Navigation**<br>
  Yinghan Sun, Aoji Zhu, Xiang Ji, **Yamei Li**, Jiachi Zhao, Yun Wang, Li Zhang, Huijun Gao, Lidong Yang<br>
  Nature Machine Intelligence, 2026. (JCR Q1, IF: 29.8)<br>
  [Paper](https://doi.org/10.1038/s42256-026-01305-w) · [Code](https://github.com/yinghansun/mr-nav)
- **Physics-Constrained Learning Framework for Trustworthy Microrobot Navigation Autonomy**<br>
  Jiachi Zhao, **Yamei Li**, Yinghan Sun, Yun Wang, Aoji Zhu, Danjing Shi, Xiang Li, Qing Chen, Chunhui Yuan, Antoine Ferreira, Li Zhang, Kai-Leung Yung, Lidong Yang<br>
  Science Advances, 2026. (JCR Q1, IF: 12.5)<br>
  [Paper](https://doi.org/10.1126/sciadv.aef7326) · [Code](https://github.com/jiachizhao/PhysicsConstrainedLearningforMicrorobots)

**Conference**
- **Learning-Based Motion Controller for Reconfigurable Microswarms**<br>
  **Yamei Li**, Yunxi Tang, Yun Wang, Yangmin Li, Lidong Yang<br>
  IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), Hangzhou, China, 2025. (**Oral**)
  <span style="color:#d32f2f">(**IEEE IROS RAS Travel Grant Award**)</span><br>
  [Paper](https://ieeexplore.ieee.org/abstract/document/11247424)

<span class='anchor' id='services'></span>
# 🎖 Selected Services
**Journal Reviewer**
- IEEE Transactions on Automation Science and Engineering (T-ASE) (JCR Q1, IF: 6.4)
- IEEE Robotics and Automation Letters (RAL) (JCR Q1, IF: 5.3)
- Frontiers in Robotics and AI (JCR Q2, IF: 3.7)
- Robotica (JCR Q3, IF: 2.9)
  
**Conference Reviewer**
- IEEE International Conference on Robotics and Automation (ICRA), 2026
- IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2026


<span class='anchor' id='ta'></span>
# 📖 Teaching Assistant
- ISE3018: Logistics Automation, 2025-2026 Fall.
  Guided students through a robotic spray-painting lab in RoboDK, helping them program the robot’s motion and verify the spray path in simulation.
- ISE5312: Industrial Human-Robot Systems and Automation, 2025-2026 Spring.
  Guided students through a robotic pick-and-place lab, helping them program and test the sequence for picking up, moving, and placing objects.

# 🏆 Selected Honors and Awards
- HKSAR Government Scholarship Fund - Reaching Out Award 2025/26
- IEEE ICRA RAS Travel Grant Award, Oct. 2026
- IEEE IROS RAS Travel Grant Award, May. 2025
- Outstanding Graduates of Shanghai (Postgraduate), 2022
- Tongji University Outstanding Graduate Student Scholarship (top 5%, 2 times), 2019-2021
- Tongji University Excellent Student (top 5%, 2 times), 2019-2021
- 2nd Prize in “HUAWEI Cup” The 16th National Post-Graduate Mathematical Contest in Modeling, Dec. 2019
- Outstanding Graduates of Shanghai (Undergraduate), 2019
- Outstanding Undergraduate Thesis Award of Shanghai Ocean University, Jun. 2019
- 1st Prize of Shanghai Ocean University Scholarship of Excellence (top 5%, 7 times), 2015-2019
- Shanghai Scholarship by Shanghai Municipal Education Commission (top 1%, 3 times), 2016-2018
- Zhuyuanding Scholarship of Shanghai Ocean University (top 1.02%, 3 times), 2016-2018
- Outstanding students pacesetter of Shanghai Ocean University (top 4%, 3 times), 2015-2018
- 2nd Prize in Mathematics Competition of National College Students, Dec. 2018
- 2nd Prize in National Ocean Vehicle Design and Production Competition, Feb. 2018
- 2nd Prize in National Student Mathematical Contest In Modeling (Shanghai), Dec. 2017
- 1st National Student Mechanical Innovation Design Competition (Shanghai), May. 2016


<a href="https://mapmyvisitors.com/web/1c59r" title="Visit tracker"><img src="https://mapmyvisitors.com/map.png?d=qyNluTlmNiSUKmwsVUPfZdMa9z1eNjAMIYCV208JAJY&cl=ffffff&w=600"></a>
