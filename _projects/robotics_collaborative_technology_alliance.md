---
title: Robotics Collaborative Technology Alliance
subtitle: Soldier-robot teaming, multimodal interfaces, and simulation-based human factors research
description: Human factors research on soldier-robot teaming, multimodal interfaces, situational awareness, trust calibration, and simulation-based evaluation in operational contexts.
img: /assets/img/projects/robotics-collaborative-technology-alliance-tile-image.png
importance: 10
category: human-ai interaction
filters:
  - AI Systems & Development
  - Engineering & Design
canonical: true
featured: true
permalink: /projects/robotics-collaborative-technology-alliance/
---

{% include project_back_button.html %}

## Project Overview

{% include project_overview_figure.html %}


The Robotics Collaborative Technology Alliance (RCTA) was a U.S. Army Research Laboratory program established in 2009 to accelerate the science required for future soldier-robot teaming. Built as a collaboration across government, academia, and industry, the alliance pursued three linked objectives: advancing robotic perception, developing intelligent control architectures for autonomous operation in complex tactical environments, and creating human-machine interfaces that let Soldiers task robots effectively without adding unnecessary workload. RCTA was not only about improving robot autonomy in isolation; it was about developing robots that could function as operational teammates.

My contribution focused on the human side of that teaming problem. I worked on research examining how multimodal interface design, situational awareness, trust, and reliance shape team effectiveness in high-workload conditions. The aim was to help move military robots from tools requiring constant management toward teammates that could communicate naturally, support mission understanding, and be relied on appropriately under uncertainty. This work aligned directly with RCTA priorities in situation awareness, distributed mission execution, and human-robot interface design.

## Field Study

A major line of effort assessed Dr. Daniel Barber’s Multi-Modal Interface (MMI) for soldier-robot teaming in realistic field conditions. The MMI supported real-time, bi-directional communication between a human operator and an autonomous robot through speech, gesture, and visual display. Public descriptions of the prototype identified an integrated setup consisting of a Panasonic Toughpad tablet, a Bluetooth headset, and a gesture-recognition glove, enabling users to issue semantic commands, monitor robot status, and receive both visual and auditory feedback.

In field testing, the core question was whether a naturalistic multimodal interface could make human-robot interaction both more usable and more operationally meaningful in outdoor mission contexts. Published assessment materials described a Husky robot platform, semantic-command navigation tasks, and ambiguity-resolution episodes in which the robot requested human assistance through the interface. Results showed generally positive user response, particularly around multi-modality and portability, while also identifying specific design issues such as gesture precision and object representation. Army Research Laboratory coverage later documented Dr. Barber testing additional MMI improvements with a Husky platform at Camp Lejeune, North Carolina.

## Simulation Studies

To investigate these issues under controlled but immersive conditions, I built Unreal Engine simulation environments used in two human-subjects studies and helped design and execute both experiments. These studies were developed in FIRE (Framework for Interactive Reality Experimentation), an RCTA-supported virtual reality testbed built in Unreal Engine 4 for research in human factors and cognitive psychology in human-robot interaction. In both experiments, the simulation environment preserved experimental control while approximating the workload, attention switching, and communication demands of dismounted soldier-robot teaming.

The first simulation study examined situational awareness and communication design. Participants performed a visually demanding threat-monitoring task while receiving robot updates through a virtual MMI rendered inside FIRE. We manipulated report modality (text versus speech) and report timing (immediate versus interval transmission) to evaluate effects on performance, workload, and awareness of the robotic teammate. Findings showed a clear pattern: spoken reports supported better performance on the visual monitoring task, interval-based reporting improved image-review accuracy, and participants generally preferred speech over text when multitasking. The resulting design implications emphasized matching communication modality to current task demands, preserving operator control over interface settings, supporting adjustable alert timing, and maintaining an accessible communication history.

The second simulation study focused on trust, mental models, and appropriate reliance. Again using FIRE, we created a virtual cordon-and-search mission where the human participant monitored the perimeter while an autonomous robot teammate searched buildings and sent image reports through the MMI. Key manipulations varied how much reliability information participants received about the robot and whether robot error consequences were framed as low risk or high risk. Results showed that when participants received richer, situation-specific reliability information, they formed better mental models and relied on the robot more appropriately. Risk framing shifted perceived risk, but did not significantly alter reliance behavior in the same way. The broader implication was that calibrated trust in human-robot teams depends not only on robot capability, but also on how transparently that capability is communicated.

Across both simulation studies, the overarching goal remained consistent: understanding how interface design and information structure shape operationally relevant human-robot teaming. Together, this work produced empirical findings and practical guidance for building robot teammates that communicate more effectively, support stronger situational awareness, and foster calibrated trust rather than blind reliance.

## Related Publications

- Howard et al. (2022). [An Intelligence Architecture for Grounded Language Communication with Field Robots](https://doi.org/10.55417/fr.2022017).
- Sasser et al. (2020). [Exploring the Effect of Virtual Robot Acceleration on Perceived Competitiveness/Cooperativeness, Animacy, and Intelligence](https://doi.org/10.1177/1071181320641382).
- Barber & Bendell (2019). [Design Approach for Investigating Multimodal Communication in Dismounted Soldier-Robot Interaction](https://doi.org/10.1007/978-3-030-30033-3_1).
- Bendell, Vasquez, & Jentsch (2019). Human Performance with Autonomous Robotic Teammates: Research Methodologies and Simulations. *Book chapter in Human Performance in Automated and Autonomous Systems.*
- Bendell, Vasquez, & Jentsch (2019). [The Influence of Signal Presentation Factors on Performance of an Immersive, Continuous Signal Detection Task](https://doi.org/10.1007/978-3-030-20148-7_4).
- Bendell & Jentsch (2019). [Sex-related Differences in Spatial Ability and Signal Detection Task Performance](https://doi.org/10.1177/1071181319631059).
- Williams et al. (2019). [Exploring the Effect of Stimuli Characteristics on Signal Detection Performance: Sex Influenced Targeting Bias](https://doi.org/10.1177/1071181319631476).
- Bendell, Vasquez, & Jentsch (2019). [Multiple Resource Loading and Auditory Preemption during a Continuous Signal Detection Task](https://doi.org/10.1177/1071181319631478).
- Vasquez, Bendell, Talone, & Jentsch (2019). [Exploring the Utility of Subjective Workload Measures for Capturing Dual-Task Resource Loading](https://doi.org/10.1177/1071181319631470).
- Bendell, Vasquez, Talone, & Jentsch (2018). [Evaluation and Benefits of Head-Mounted Display Systems for HRI Research](https://doi.org/10.1177/1541931218621336).
- Vasquez et al. (2018). [Development of a Signal Detection-Based Task for Research on Distributed Human-Robot Teaming within Immersive Virtual Reality](https://stars.library.ucf.edu/scopus2015/8927/).
- Vasquez et al. (2018). [The Use of Immersive Virtual Reality for the Test and Evaluation of Interactions with Simulated Agents](https://doi.org/10.1007/978-3-319-94223-0_2).
