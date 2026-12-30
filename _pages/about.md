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
# Research Highlights

<div style="margin:1rem 0 1.2rem;">
  <section aria-labelledby="research-theme-1" style="margin:0 0 1.8rem;">
    <h2 id="research-theme-1" style="font-size:1.15em;margin:0 0 .35rem;padding:0 0 .3rem;border-bottom:1px solid #dce0e4;">Learning-Based Navigation</h2>
    <p style="font-size:.9em;line-height:1.5;margin:0 0 .6rem;color:#555;">Learning from demonstrations, efficient reinforcement learning, and physically interpretable policies for precise autonomous navigation.</p>
    <article style="display:flex;flex-wrap:wrap;align-items:center;gap:1rem;padding:.9rem 0;border-bottom:1px solid #eaeced;">
      <figure style="flex:0 1 260px;min-width:0;max-width:100%;margin:0 auto;text-align:center;align-self:center;">
        <a href="{{ '/images/research/tase-framework.png' | relative_url }}" aria-label="Enlarge research figure: Learning-based navigation and closed-loop control architecture"><img src="{{ '/images/research/tase-framework.png' | relative_url }}" alt="Learning-based navigation and closed-loop control architecture" loading="lazy" style="width:100%;height:155px;object-fit:contain;display:block;background:#fff;border:1px solid #e4e7eb;border-radius:5px;padding:3px;box-sizing:border-box;"></a>
        <figcaption style="font-size:.72em;line-height:1.4;margin:.22rem 0 0;color:#62686d;">T-ASE, Fig. 1 · © IEEE</figcaption>
      </figure>
      <div style="flex:1 1 260px;min-width:0;">
        <h3 style="font-size:1em;line-height:1.35;margin:0 0 .25rem;"><a href="https://doi.org/10.1109/TASE.2026.3650946" style="color:inherit;text-decoration:none;">Machine Learning Achieves Accurate and Smooth Navigation Control for Microrobots</a></h3>
        <p style="font-size:.82em;line-height:1.45;margin:0 0 .23rem;"><strong>Yamei Li</strong>, Ruijian Ge, Yun Wang, Yangmin Li, Lidong Yang</p>
        <p style="font-size:.83em;line-height:1.4;margin:0 0 .35rem;color:#3e5c78;font-weight:600;">IEEE Transactions on Automation Science and Engineering (T-ASE), 2026</p>
        <p style="font-size:.87em;line-height:1.5;margin:0 0 .3rem;">Learns smooth, precise control from expert demonstrations using a time-series network that captures historical states and actions. Validated in simulation and closed-loop microrobot experiments.</p>
        <p style="font-size:.85em;margin:0;"><a href="https://doi.org/10.1109/TASE.2026.3650946">Paper</a></p>
      </div>
    </article>
    <article style="display:flex;flex-wrap:wrap;align-items:center;gap:1rem;padding:.9rem 0;border-bottom:1px solid #eaeced;">
      <figure style="flex:0 1 260px;min-width:0;max-width:100%;margin:0 auto;text-align:center;align-self:center;">
        <a href="{{ '/images/research/iros-framework.png' | relative_url }}" aria-label="Enlarge research figure: Offline learning from human demonstrations and online trajectory tracking"><img src="{{ '/images/research/iros-framework.png' | relative_url }}" alt="Offline learning from human demonstrations and online trajectory tracking" loading="lazy" style="width:100%;height:155px;object-fit:contain;display:block;background:#fff;border:1px solid #e4e7eb;border-radius:5px;padding:3px;box-sizing:border-box;"></a>
        <figcaption style="font-size:.72em;line-height:1.4;margin:.22rem 0 0;color:#62686d;">Author’s research presentation · LfD scheme</figcaption>
      </figure>
      <div style="flex:1 1 260px;min-width:0;">
        <h3 style="font-size:1em;line-height:1.35;margin:0 0 .25rem;"><a href="https://doi.org/10.1109/IROS60139.2025.11247424" style="color:inherit;text-decoration:none;">Learning-Based Motion Controller for Reconfigurable Microswarms</a></h3>
        <p style="font-size:.82em;line-height:1.45;margin:0 0 .23rem;"><strong>Yamei Li</strong>, Yunxi Tang, Yun Wang, Yangmin Li, Lidong Yang</p>
        <p style="font-size:.83em;line-height:1.4;margin:0 0 .35rem;color:#3e5c78;font-weight:600;">IEEE/RSJ International Conference on Intelligent Robots and Systems (IROS), 2025 · Oral</p>
        <p style="font-size:.87em;line-height:1.5;margin:0 0 .3rem;">Develops a demonstration-driven motion controller to adapt to unmodeled dynamics and disturbances in reconfigurable microswarms.</p>
        <p style="font-size:.85em;margin:0;"><a href="https://doi.org/10.1109/IROS60139.2025.11247424">Paper</a></p>
      </div>
    </article>
    <article style="display:flex;flex-wrap:wrap;align-items:center;gap:1rem;padding:.9rem 0;border-bottom:1px solid #eaeced;">
      <figure style="flex:0 1 260px;min-width:0;max-width:100%;margin:0 auto;text-align:center;align-self:center;">
        <a href="{{ '/images/research/learning-navigation.png' | relative_url }}" aria-label="Enlarge research figure: Parallel simulation and PPO policy training framework"><img src="{{ '/images/research/learning-navigation.png' | relative_url }}" alt="Parallel simulation and PPO policy training framework" loading="lazy" style="width:100%;height:155px;object-fit:contain;display:block;background:#fff;border:1px solid #e4e7eb;border-radius:5px;padding:3px;box-sizing:border-box;"></a>
        <figcaption style="font-size:.72em;line-height:1.4;margin:.22rem 0 0;color:#62686d;">NMI project framework</figcaption>
      </figure>
      <div style="flex:1 1 260px;min-width:0;">
        <h3 style="font-size:1em;line-height:1.35;margin:0 0 .25rem;"><a href="https://doi.org/10.1038/s42256-026-01305-w" style="color:inherit;text-decoration:none;">Minute-Scale Training for Microrobot Navigation</a></h3>
        <p style="font-size:.82em;line-height:1.45;margin:0 0 .23rem;">Yinghan Sun, Aoji Zhu, Xiang Ji, <strong>Yamei Li</strong>, et al.</p>
        <p style="font-size:.83em;line-height:1.4;margin:0 0 .35rem;color:#3e5c78;font-weight:600;">Nature Machine Intelligence, 2026</p>
        <p style="font-size:.87em;line-height:1.5;margin:0 0 .3rem;">The team combines vectorized simulation and reward design to train effective navigation policies in under ten minutes, with zero-shot transfer across microrobot types. My contribution: experimental validation.</p>
        <p style="font-size:.85em;margin:0;"><a href="https://doi.org/10.1038/s42256-026-01305-w">Paper</a> · <a href="https://github.com/yinghansun/mr-nav">Code</a> · <a href="https://doi.org/10.5281/zenodo.21719761">Dataset</a></p>
      </div>
    </article>
    <article style="display:flex;flex-wrap:wrap;align-items:center;gap:1rem;padding:.9rem 0;">
      <figure style="flex:0 1 260px;min-width:0;max-width:100%;margin:0 auto;text-align:center;align-self:center;">
        <a href="{{ '/images/research/sa-framework.png' | relative_url }}" aria-label="Enlarge research figure: Physics-constrained image processing, global and local planning, and explainable motion control"><img src="{{ '/images/research/sa-framework.png' | relative_url }}" alt="Physics-constrained image processing, global and local planning, and explainable motion control" loading="lazy" style="width:100%;height:155px;object-fit:contain;display:block;background:#fff;border:1px solid #e4e7eb;border-radius:5px;padding:3px;box-sizing:border-box;"></a>
        <figcaption style="font-size:.72em;line-height:1.4;margin:.22rem 0 0;color:#62686d;">Science Advances, Fig. 1B · CC BY-NC 4.0</figcaption>
      </figure>
      <div style="flex:1 1 260px;min-width:0;">
        <h3 style="font-size:1em;line-height:1.35;margin:0 0 .25rem;"><a href="https://doi.org/10.1126/sciadv.aef7326" style="color:inherit;text-decoration:none;">Physics-Constrained Learning Framework for Trustworthy Microrobot Navigation Autonomy</a></h3>
        <p style="font-size:.82em;line-height:1.45;margin:0 0 .23rem;">Jiachi Zhao, <strong>Yamei Li</strong>, Yinghan Sun, et al.</p>
        <p style="font-size:.83em;line-height:1.4;margin:0 0 .35rem;color:#3e5c78;font-weight:600;">Science Advances, 2026</p>
        <p style="font-size:.87em;line-height:1.5;margin:0 0 .3rem;">The framework embeds kinematic monotonicity and safety rules into neural planning and control, producing interpretable navigation decisions. My contribution: software and validation.</p>
        <p style="font-size:.85em;margin:0;"><a href="https://doi.org/10.1126/sciadv.aef7326">Paper</a> · <a href="https://github.com/jiachizhao/PhysicsConstrainedLearningforMicrorobots">Code</a></p>
      </div>
    </article>
  </section>
  <section aria-labelledby="research-theme-2" style="margin:0 0 1.8rem;">
    <h2 id="research-theme-2" style="font-size:1.15em;margin:0 0 .35rem;padding:0 0 .3rem;border-bottom:1px solid #dce0e4;">Safe and Constrained Navigation</h2>
    <p style="font-size:.9em;line-height:1.5;margin:0 0 .6rem;color:#555;">Real-time motion planning and control under physical constraints, with adaptive replanning in dynamic environments.</p>
    <article style="display:flex;flex-wrap:wrap;align-items:center;gap:1rem;padding:.9rem 0;border-bottom:1px solid #eaeced;">
      <figure style="flex:0 1 260px;min-width:0;max-width:100%;margin:0 auto;text-align:center;align-self:center;">
        <a href="{{ '/images/research/constrained-framework.png' | relative_url }}" aria-label="Enlarge research figure: Constrained DDP trajectory planner and nonholonomic MPC feedback controller"><img src="{{ '/images/research/constrained-framework.png' | relative_url }}" alt="Constrained DDP trajectory planner and nonholonomic MPC feedback controller" loading="lazy" style="width:100%;height:155px;object-fit:contain;display:block;background:#fff;border:1px solid #e4e7eb;border-radius:5px;padding:3px;box-sizing:border-box;"></a>
        <figcaption style="font-size:.72em;line-height:1.4;margin:.22rem 0 0;color:#62686d;">IJRR, Fig. 5 · CC BY-NC 4.0</figcaption>
      </figure>
      <div style="flex:1 1 260px;min-width:0;">
        <h3 style="font-size:1em;line-height:1.35;margin:0 0 .25rem;"><a href="https://doi.org/10.1177/02783649261462583" style="color:inherit;text-decoration:none;">Actuation-Constrained Control Framework for Optimal Microswarm Navigation with Swarm Stability Guarantee</a></h3>
        <p style="font-size:.82em;line-height:1.45;margin:0 0 .23rem;">Xiangyu Chu†, <strong>Yamei Li†</strong>, Yunxi Tang, Yangmin Li, Lidong Yang</p>
        <p style="font-size:.83em;line-height:1.4;margin:0 0 .35rem;color:#3e5c78;font-weight:600;">The International Journal of Robotics Research (IJRR), 2026 · Co-first author</p>
        <p style="font-size:.87em;line-height:1.5;margin:0 0 .3rem;">Integrates coarse-to-fine constrained DDP planning with nonholonomic MPC and disturbance observation to optimize motion while respecting actuation limits and maintaining swarm stability.</p>
        <p style="font-size:.85em;margin:0;"><a href="https://doi.org/10.1177/02783649261462583">Paper</a></p>
      </div>
    </article>
    <article style="display:flex;flex-wrap:wrap;align-items:center;gap:1rem;padding:.9rem 0;">
      <figure style="flex:0 1 260px;min-width:0;max-width:100%;margin:0 auto;text-align:center;align-self:center;">
        <a href="{{ '/images/research/ral-framework.png' | relative_url }}" aria-label="Enlarge research figure: Schematic of dynamic step-size adjustment, local target selection and D-RRT* path generation"><img src="{{ '/images/research/ral-framework.png' | relative_url }}" alt="Schematic of dynamic step-size adjustment, local target selection and D-RRT* path generation" loading="lazy" style="width:100%;height:155px;object-fit:contain;display:block;background:#fff;border:1px solid #e4e7eb;border-radius:5px;padding:3px;box-sizing:border-box;"></a>
        <figcaption style="font-size:.72em;line-height:1.4;margin:.22rem 0 0;color:#62686d;">RA-L, Fig. 1 · © IEEE</figcaption>
      </figure>
      <div style="flex:1 1 260px;min-width:0;">
        <h3 style="font-size:1em;line-height:1.35;margin:0 0 .25rem;"><a href="https://doi.org/10.1109/LRA.2026.3662530" style="color:inherit;text-decoration:none;">A Hierarchical Framework for Real-Time Path Planning of Microswarm in Dynamic Environments</a></h3>
        <p style="font-size:.82em;line-height:1.45;margin:0 0 .23rem;"><strong>Yamei Li</strong>, Ruijian Ge, Aoji Zhu, et al.</p>
        <p style="font-size:.83em;line-height:1.4;margin:0 0 .35rem;color:#3e5c78;font-weight:600;">IEEE Robotics and Automation Letters (RA-L), 2026 · ICRA Poster</p>
        <p style="font-size:.87em;line-height:1.5;margin:0 0 .3rem;">Introduces hierarchical D-RRT* with adaptive step sizes, local targets and turning-aware path generation for efficient real-time replanning around dynamic obstacles.</p>
        <p style="font-size:.85em;margin:0;"><a href="https://doi.org/10.1109/LRA.2026.3662530">Paper</a></p>
      </div>
    </article>
  </section>
  <section aria-labelledby="research-theme-3" style="margin:0 0 1.8rem;">
    <h2 id="research-theme-3" style="font-size:1.15em;margin:0 0 .35rem;padding:0 0 .3rem;border-bottom:1px solid #dce0e4;">Swarm Shape Control</h2>
    <p style="font-size:.9em;line-height:1.5;margin:0 0 .6rem;color:#555;">Online distribution planning and adaptive data-driven control of reconfigurable robotic morphology.</p>
    <article style="display:flex;flex-wrap:wrap;align-items:center;gap:1rem;padding:.9rem 0;">
      <figure style="flex:0 1 260px;min-width:0;max-width:100%;margin:0 auto;text-align:center;align-self:center;">
        <a href="{{ '/images/research/shape-framework.png' | relative_url }}" aria-label="Enlarge research figure: CMA-ES distribution planner, static MLP and dynamic Transformer shape controller"><img src="{{ '/images/research/shape-framework.png' | relative_url }}" alt="CMA-ES distribution planner, static MLP and dynamic Transformer shape controller" loading="lazy" style="width:100%;height:155px;object-fit:contain;display:block;background:#fff;border:1px solid #e4e7eb;border-radius:5px;padding:3px;box-sizing:border-box;"></a>
        <figcaption style="font-size:.72em;line-height:1.4;margin:.22rem 0 0;color:#62686d;">T-MECH, Fig. 7 · Author manuscript; © IEEE</figcaption>
      </figure>
      <div style="flex:1 1 260px;min-width:0;">
        <h3 style="font-size:1em;line-height:1.35;margin:0 0 .25rem;"><a href="https://doi.org/10.1109/TMECH.2026.3761948" style="color:inherit;text-decoration:none;">Rapid Online Distribution Planning and Data-Driven Shape Control for Reconfigurable Magnetic Microswarms</a></h3>
        <p style="font-size:.82em;line-height:1.45;margin:0 0 .23rem;"><strong>Yamei Li</strong>, Jiachi Zhao, Danjing Shi, Yun Wang, Yangmin Li, Lidong Yang</p>
        <p style="font-size:.83em;line-height:1.4;margin:0 0 .35rem;color:#3e5c78;font-weight:600;">IEEE/ASME Transactions on Mechatronics (T-MECH), 2026 · Accepted</p>
        <p style="font-size:.87em;line-height:1.5;margin:0 0 .3rem;">Combines online CMA-ES optimization with an MLP and a history-aware Transformer to adapt swarm shape and orientation to complex geometries without task-specific planning datasets.</p>
        <p style="font-size:.85em;margin:0;"><a href="https://doi.org/10.1109/TMECH.2026.3761948">DOI</a></p>
      </div>
    </article>
  </section>
  <small>† Equal contribution. <a href="#publications">Full selected publication list</a> · <a href="{{ '/images/research/credits.txt' | relative_url }}">Figure sources and licenses</a></small>
</div>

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
