# Tesla Optimus — Systematic Technical Overview

Tesla Optimus is a general-purpose humanoid robot built around the integration of **embodied intelligence, electromechanical systems, dexterous manipulation, and large-scale learning**.

Its fundamental objective is not simply to develop a humanoid robot that can walk and grasp objects, but to build a scalable physical intelligence platform capable of learning and executing diverse real-world tasks.

<p align="center">
<img src="https://i.gzn.jp/img/2023/12/14/tesla-optimus-gen2/01.jpg" alt="Optimus Gen 2 full-body view" width="420">

</p>

*Optimus Gen 2, December 2023. Source: [Tesla demonstration via GIGAZINE](https://gigazine.net/news/20231214-tesla-optimus-gen2/).*

**Core technical philosophy**

- Vision-centric perception
- Custom electromechanical actuators
- Biomimetic dexterous hands
- Learning-based motion control
- Large-scale data-driven learning
- Vertical integration
- Design for mass production

**Scope:** December 10, 2026. Tesla has not published a complete Gen 3 technical specification. This overview distinguishes historical disclosures, research directions and general robotics engineering principles. The conceptual diagrams are not proprietary Tesla implementation diagrams. Recent claims in the original discussion have not been independently reverified for this archival copy.

## 1. Overall system architecture

![Overall system architecture](assets/architecture.svg)

*Conceptual system architecture based on the research directions discussed, not a confirmed proprietary implementation.*

| Layer | Key technologies |
|---|---|
| Mechanical | Kinematics, dynamics, structural optimization |
| Actuation | Electric motors, gear reducers, roller screws, tendons |
| Sensing | Computer vision, tactile sensing, proprioception |
| Perception | Neural networks, 3D understanding, sensor fusion |
| Intelligence | Foundation models, world models, learned policies |
| Control | Whole-body control, locomotion, manipulation |
| Learning | Imitation learning, reinforcement learning, self-play |
| Infrastructure | AI chips, training clusters, data engines |
| Manufacturing | Vertical integration, standardized components |

# Part I — Hardware

## 2. Mechanical architecture

<p align="center">
<img src="https://images.squarespace-cdn.com/content/v1/62ec2bc76a27db7b37a2b32f/1664627907377-3M9HGE940YF4Z0IJC73Q/ai-day-2022-tesla-bot-presentation-slide-7-latest-generation-target-specs.jpg" alt="2022 hardware architecture" width="420">
<img src="https://images.squarespace-cdn.com/content/v1/62ec2bc76a27db7b37a2b32f/1664628085115-G5CZBHA3GBP3EDCU1QWE/ai-day-2022-tesla-bot-presentation-slide-15-optimized-joint-for-efficient-actuators-2.jpg" alt="Optimized joint design" width="420">
</p>

*Tesla AI Day 2022: system hardware and optimized joints. [Slide source](https://www.artificial-intelligence.blog/ai-news/the-evolution-of-optimus).*

Optimus is a highly articulated electromechanical system. The original 2022 architecture contained 28 structural body actuators, excluding the hand mechanisms. Tesla designed six major actuator types to cover different joint load and motion requirements.

| Subsystem | Engineering objective |
|---|---|
| Head and neck | Visual orientation |
| Torso | Posture and whole-body coordination |
| Arms | Reaching and manipulation |
| Hands | Grasping and dexterous manipulation |
| Legs | Locomotion and dynamic balance |
| Feet | Ground contact and force distribution |

Rather than designing a completely different actuator for every joint, Tesla uses a family of actuators optimized for different torque, velocity and load requirements. This simplifies manufacturing and supply chains.

See [Tesla AI Day 2022](https://www.youtube.com/watch?v=ODSJsviD_SU) for the original mechanical and actuator presentations.

## 3. Actuator technology

Optimus uses three major actuation mechanisms.

<p align="center">
<img src="https://images.squarespace-cdn.com/content/v1/62ec2bc76a27db7b37a2b32f/1664628598783-128EZCT7BLDH5P447R9D/ai-day-2022-tesla-bot-presentation-slide-26-actuator-configuration.jpg" alt="Rotary and linear actuator cutaways" width="780">

</p>

*Tesla AI Day 2022: rotary and linear actuator configurations. [Slide source](https://www.artificial-intelligence.blog/ai-news/the-evolution-of-optimus).*

### 3.1 Rotary actuators

Convert motor rotation into controlled joint rotation through a reduction mechanism. Suitable for rotational joints such as the shoulder and torso.

Key technologies: permanent-magnet motors, precision reducers, encoders and torque sensing.

### 3.2 Linear actuators

Convert rotational motor motion into linear force using screw transmission mechanisms. Particularly useful for high-load limb joints.

Key technology: planetary roller screws, which offer high load capacity and compact force transmission.

### 3.3 Tendon-driven actuators

Transfer tensile forces from remote actuators to finger joints using flexible cables. This enables more compact fingers and human-like hand proportions.

| Property | Rotary | Linear | Tendon-driven |
|---|---|---|---|
| Output | Torque | Linear force | Tensile force |
| Main purpose | Joint rotation | High-load motion | Dexterous manipulation |
| Main advantage | Compact rotational drive | High force density | Remote actuator placement |
| Main challenge | Backlash and friction | Wear and transmission efficiency | Elasticity and coupling |

The actuator system is one of Tesla's principal hardware investments. Its design involves multi-objective optimization of torque, speed, mass, power consumption, thermal performance, reliability and manufacturing cost.

## 4. Dexterous hand technology

The hand is arguably the most difficult mechanical subsystem of Optimus.

<p align="center">
<img src="https://pbs.twimg.com/media/GM1FLKuWcAAKImx.png" alt="Optimus hand and forearm" width="420">
<img src="https://robo-storage.datayes.com/feed/image/prd/20250206/7ebf2b1a-6d50-483e-8c86-f8cc0e69292d.jpeg" alt="Optimus display hand and wrist" width="300">
</p>

*Hand and forearm views: [May 2024 image](https://x.com/SawyerMerritt/status/1787160727108641266) and [display photograph](https://m-robo.datayes.com/feed/detail?id=463793). These photographs do not establish the final 22-DoF mechanism.*

### 4.1 Evolution

| Hand | Reported / modeled DoF |
|---|---:|
| Optimus Gen 1 / Gen 2 | 11 |
| Next-generation Optimus hand | 22 |
| Human hand (one common kinematic model) | 27 |

![Degrees of freedom comparison](assets/dof.svg)

The original Optimus hand used six actuators to drive 11 DoF. Tesla subsequently announced a 22-DoF hand. The final number of independently controlled DoF in the production Gen 3 hand remains undisclosed. Counting conventions differ, particularly for wrist motion and mechanically coupled joints.

### 4.2 Tendon-driven architecture

![Tendon-driven architecture](assets/tendon.svg)

*Simplified tendon-driven mechanism; not an exact Optimus mechanical drawing.*

The important idea is separating the power source from the moving joints.

The resulting joint torque can be expressed as:

$$
\boldsymbol{\tau}=R(q)^T\mathbf{f}
$$

Where:

- $q$: joint configuration.
- $R(q)$: configuration-dependent tendon moment-arm matrix, with sign convention absorbed into its definition.
- $\mathbf{f}$: tendon tension vector.
- $\boldsymbol{\tau}$: resulting joint torques.

A robot can therefore have many mechanical DoF without requiring an individual motor at every joint.

### 4.3 Key engineering challenges

| Problem | Technical challenge |
|---|---|
| Underactuation | Multiple joints driven by fewer actuators |
| Crosstalk | Wrist movement unintentionally affects fingers |
| Friction | Tendon force transmission losses |
| Elasticity | Nonlinear deformation and hysteresis |
| Tension control | Preventing slack and excessive tension |
| Durability | Tendon fatigue, wear and repeated loading |
| Tactile feedback | Estimating contact force and object slip |

Tesla's patent WO2026080687A1 describes cable routing through the wrist to reduce unwanted coupling. Patent disclosures are evidence of engineering exploration, not proof of the final production design. The original discussion also noted reported revisions and an underactuated-finger patent from November 2026; those details require independent verification.


### 4.4 Mechanical anatomy and transmission

A tendon-driven hand is a **remote-actuation architecture**, not a different definition of degrees of freedom. Electric motors generate motion; flexible control cables transmit tensile forces to articulated fingers. Depending on the design, the motors can be in the palm or forearm, freeing the fingers from bulky drive assemblies.

| Component | Function | Human analogy |
|---|---|---|
| Motor and reduction mechanism | Generate force and displacement | Muscle |
| Spool or linear drive | Convert actuator motion to cable displacement | Muscle contraction |
| Tendon / control cable | Transmit tensile force | Tendon |
| Guides and pulleys | Route the cable and set its moment arm | Tendon sheath |
| Finger links and joints | Produce articulated motion | Bones and joints |
| Return spring or opposing tendon | Extend the finger and maintain tension | Extensor muscles |
| Joint and tactile sensors | Observe configuration and contact | Proprioception and touch |

![Tendon actuation alternatives](assets/tendon-principle.svg)

*Engineering schematic: spring-return underactuation and antagonistic actuation are alternative mechanisms, not confirmed drawings of the production Optimus hand.*

**2022 architecture.** Tesla disclosed 11 kinematic DoF and six cable actuators per hand. The cables close the fingers, while springs provide opening force. This is an underactuated design that reduces motor count and allows adaptive grasping. See [IEEE Spectrum's AI Day report](https://spectrum.ieee.org/tesla-optimus-robot).

**Newer architecture.** Tesla's [mechanically actuated robotic hand patent](https://patents.google.com/patent/WO2026080687A1/en), published April 16, 2026, describes a forearm, articulated wrist and finger assembly connected through control cables. It describes changing the arrangement of cables across the wrist and routing them close to the wrist rotation axes. The aim is to reduce cable excursion caused by wrist movement and therefore reduce unwanted finger motion. Channels through finger links guide cables toward their attachment points. This is a patent embodiment, not confirmation of the exact production configuration.

### 4.5 Kinematic DoF, active DoF and tendon count

| Quantity | Definition |
|---|---|
| Kinematic DoF | Dimension of the independent configuration space after mechanical constraints |
| Actuator count | Number of physical driving units |
| Tendon count | Number of tensile transmission elements |
| Independently controllable DoF | Motion dimensions independently commandable under the relevant constraints |
| Passive DoF | Motion arising from contact, springs or other passive forces |

For an unconstrained hand with configuration $q$ and tendon lengths $\ell(q)$, define the tendon Jacobian:

$$
J_{\ell}(q)=\frac{\partial \ell}{\partial q}
$$

Then

$$
\dot{\ell}=J_{\ell}(q)\dot q
$$

$$
\tau=-J_{\ell}(q)^T f
$$

The negative sign follows the convention that positive cable tension acts to shorten cable length. Equivalently the signed moment-arm matrix in Section 4.2 is $R=-J_{\ell}$.

For a simple joint with constant moment arm $r$, cable displacement magnitude is approximately $r\Delta q$ and torque magnitude is $rf$. A larger moment arm trades angular travel for greater torque at the same cable tension.

**Example: one tendon driving three finger joints.** A single motor pulls a cable that crosses three hinges. The finger may have three mechanical DoF, yet only one independently commanded actuator. Contact with an object can stop one link while the remaining links continue moving, producing an adaptive grasp. Three hinges do not imply three independent control inputs.

In general, the instantaneous actuator-to-joint torque map has rank no greater than the number of independent actuator inputs or kinematic DoF. Full rank is not sufficient for arbitrary torque control: cables only pull, so feasible tension bounds, pretension and antagonist arrangements also matter.

### 4.6 Transmission and control alternatives

| Architecture | Advantage | Limitation |
|---|---|---|
| Joint-local geared motor | Direct joint-level command, relatively simple transmission | Moving mass, packaging and thermal constraints |
| Remote tendon with spring return | Low finger mass, simple drive, passive compliance | Coupled motion and limited active extension |
| Antagonistic tendons | Active flexion and extension; possible stiffness regulation | More cables, tension control and packaging complexity |
| Differential / underactuated tendon | Adaptive grasp with fewer motors | Limited independent finger-shape control |
| Fully actuated tendon system | Remote motors with independent joint control in principle | Routing, friction, calibration and tension feasibility |

Tendons themselves do not imply compliance or underactuation; those properties depend on cable stiffness, transmission arrangement and actuator allocation.

### 4.7 Control pipeline and engineering challenges

![Tendon control pipeline](assets/tendon-control.svg)

A typical controller converts desired fingertip motion or contact force into joint targets, then allocates feasible cable tensions and actuator commands. This is a general robotics approach, not a claim about Tesla's proprietary controller.

For a desired joint torque, a simplified tension-allocation problem is:

$$
\min_{f}\ \left\lVert R^T f-\tau_d\right\rVert^2+\alpha\left\lVert f-f_0\right\rVert^2
$$

$$
f_{\min}\leq f\leq f_{\max}
$$

Here $f_0$ is a reference pretension. Joint encoders, motor sensing and tactile feedback can close the loop. Real systems also need to account for cable elasticity, friction, backlash or slack, changing moment arms and contact forces. In underactuated systems the requested torque may not be feasible.

For wrist coupling, write the cable length as a function of finger and wrist coordinates:

$$
\dot{\ell}=J_f\dot q_f+J_w\dot q_w
$$

Reducing $J_w$ mechanically makes finger control less sensitive to wrist motion. This is the engineering significance of the cable-routing strategy described in Tesla's patent.

### 4.8 Comparison with Hyperhands F1 (37 DoF)

Hyperhands unveiled its F1 internationally at GITEX Dubai on December 9, 2026. Unlike the hypothetical comparison previously used here, F1 is an actual **hybrid tendon-driven robotic hand with 37 reported DoF, 19 actively driven**. The remaining 18 are passive according to the launch reporting.

#### 4.8.1 Mechanical architecture

Both systems move actuation away from finger links to reduce moving mass. F1 combines remote cable actuation of fingers with direct motor actuation at the metacarpophalangeal (MCP) joints and wrist. Its distinctive feature is a pin-free joint design: mating surfaces roll rather than rotate around a conventional hinge pin. Elastic elements accommodate contact and help isolate motion across fingers. Hyperhands claims backdrivability and improved impact tolerance. These characteristics require independent verification.

| Aspect | Optimus disclosed designs | Hyperhands F1 |
|---|---|---|
| Finger transmission | Tendons | Tendons |
| MCP and wrist | Final arrangement undisclosed | Direct motor actuation |
| Joint geometry | Articulated links in published designs | Pin-free rolling / flexible joints |
| Compliance | Depends on generation and transmission | Elastic joint architecture |
| Serviceability | Comparable figures unavailable | Individual cable replacement claimed in ~3 minutes |

![Conventional pin joint versus F1 pin-free joint principle](assets/f1-joint-comparison.svg)

*Conceptual illustration of the mechanical difference; not an exact product cross-section.*

#### 4.8.2 Quantitative comparison

| Metric | Optimus 2022 | Optimus next-generation hand (2024 announcement) | Hyperhands F1 (2026) |
|---|---|---|---|
| Total reported DoF | 11 | 22 | 37 |
| Active DoF | Six actuator inputs | Undisclosed | 19 |
| Passive DoF | Not independently established | Undisclosed | 18 reported |
| Hand mass | No comparable figure | Undisclosed | 300 g |
| Hand + forearm mass | Undisclosed | Undisclosed | 1.3 kg |
| Dimensions | Undisclosed | Undisclosed | 210 × 79 × 40 mm |
| Grip payload | No common benchmark | Undisclosed | 20 kg |
| Fingertip force | Undisclosed | Undisclosed | 35 N (thumb 40 N) |
| Maximum pinch force | Undisclosed | Undisclosed | 60 N |
| Open-close time | Undisclosed | Undisclosed | 0.15 s |
| Tactile sensing | Early design | Final specification unknown; Gen 2 demonstrated fingertip sensing | Finger arrays, tips and palm |
| Rated life | Undisclosed | Undisclosed | 1 million cycles |
| Rated MTBF | Undisclosed | Undisclosed | At least 5,000 h |

All F1 performance figures are vendor-reported, not results of a common independent test. Wrist inclusion and DoF counting conventions may differ.

![Active and passive DoF comparison](assets/f1-dof-comparison.svg)

*Optimus 2022: six actuator inputs, not necessarily six independently controllable joint DoF. The newer Optimus active/passive split is undisclosed.*

#### 4.8.3 Engineering assessment

F1 has 19 active and 18 passive DoF by its reported counting convention. Its passive dimensions can accommodate contact and contribute to adaptive grasping, but do not constitute 18 additional independent commands. Comparing its 37 total DoF against Tesla's 22 without knowing the latter's active DoF is therefore insufficient.

The pin-free architecture is technically interesting because it replaces a fixed hinge-axis assumption with contact-dependent rolling geometry and elastic deformation. Potential benefits include compliance and load distribution; potential challenges include stiffness characterization, nonlinear kinematics, hysteresis, wear of rolling surfaces, and calibration. These are engineering inferences, not measured shortcomings of F1.

F1 also explicitly targets serviceability through modular tendon routing. Tesla's published cable-routing research focuses on reducing wrist–finger coupling. These are complementary engineering priorities rather than mutually exclusive solutions.

**Conclusion:** F1 offers a more detailed publicly reported specification and a distinctive compliant joint architecture. Neither dexterity nor system-level superiority over Optimus can be established without matched task, force, endurance and cost benchmarks.

#### 4.8.4 Motion stability and engineering maturity

**Qualitative video observation (December 2026).** The F1 demonstration referenced above was reported by the viewer to exhibit persistent visible finger trembling during motion. This is a potentially important engineering concern, rather than a benefit of additional degrees of freedom. The original video could not be independently inspected frame by frame for this assessment; no measured oscillation amplitude, frequency, settling time or matched Optimus comparison is available.

A mature dexterous hand should demonstrate smooth commanded motion, stable holding, repeatable trajectories and controlled contact compliance. Persistent trembling, especially during steady holding or slow unloaded motion, deserves investigation.

| Observed behavior | Possible explanation |
|---|---|
| Trembling while holding a fixed pose | Noisy target signals, feedback noise or a control limit cycle |
| Oscillation after stopping | Insufficient damping or an excited mechanical mode |
| Irregular motion at low speed | Tendon stick-slip, backlash or slack |
| Fingers shaking when another finger moves | Mechanical coupling or shared transmission compliance |
| Continuous corrective movement | Controller tuning, teleoperation input jitter or insufficient filtering |

These are **candidate mechanisms**, not diagnosed defects of F1. Its passive dimensions and flexible joints may improve adaptive grasping, but may also introduce additional mechanical modes requiring stabilization. A teleoperation demonstration can include jitter originating outside the hand itself.

##### Stiffness, damping and control response

A simplified local joint model around a constant target is:

$$
I\ddot q+c\dot q+k(q-q_d)=0
$$

where $I$ is rotational inertia, $c$ is effective damping, $k$ is effective stiffness and $q_d$ is the commanded equilibrium position. For positive $I$ and $k$, the linearized damping ratio is:

$$
\zeta=\frac{c}{2\sqrt{kI}}
$$

When the damping ratio is between zero and one, the idealized system can exhibit decaying oscillation. Persistent non-decaying trembling cannot be explained by a stable, damped free response alone; it may involve continuing excitation, nonlinear friction, feedback instability or other effects. This single-joint model illustrates a principle rather than identifying the dynamics of either product.

![Illustrative well-damped versus oscillatory joint response](assets/f1-motion-stability.svg)

*Illustrative response curves, not measured Optimus or F1 performance.*

**Compliance is useful. Uncontrolled compliance is not.** Mechanical oscillation, hysteresis and inconsistent response can also complicate system identification, learning-based manipulation and sim-to-real transfer.

##### Practical evaluation

| Priority | Engineering metric | Example measurement |
|---:|---|---|
| 1 | Motion stability | Steady-state RMS position error, vibration amplitude and settling time |
| 2 | Position and force accuracy | Tracking error and fingertip force error |
| 3 | Repeatability | Dispersion of repeated fingertip trajectories and poses |
| 4 | Reliability | Grasp success, endurance and failure recovery |
| 5 | Useful dexterity | In-hand manipulation success and controllable workspace |
| 6 | Power density | Force and speed relative to mass and power |
| 7 | Nominal DoF | Total and independently controllable dimensions, reported separately |

A meaningful comparison requires identical motion commands, velocities, loads and tasks, with both autonomous and teleoperated tests where possible. In particular, compare unloaded slow trajectories, fixed-pose holding, step responses and repeated object manipulation.

**Assessment:** The reported trembling is more concerning than the headline 37-DoF specification is impressive. If it is representative of normal operation, and Optimus demonstrates smoother, more accurate and more repeatable manipulation under comparable conditions, Optimus would be preferable on those engineering criteria. The available observation is not sufficient to establish overall product superiority.

**Mechanical freedom is not equivalent to controllable dexterity. A sophisticated mechanical design is not necessarily a mature engineering product. Innovation and engineering quality are different things.**

Sources (December 9, 2026):

- [Hyperhands official launch release](https://www.prnewswire.com/ae/news-releases/hyperhands-debuts-world-first-pin-free-tendon-driven-f1-dexterous-hand-at-gitex-global-2026-bringing-commercial-orders-and-global-ambitions-to-dubai-302962140.html)
- [Humanoids Daily — F1 technical coverage (paid partnership)](https://www.humanoidsdaily.com/features/hyperhands-f1-tendon-driven-dexterous-hand-gitex-dubai)
- [Robotics and Automation News — F1 and product brochure](https://roboticsandautomationnews.com/2026/12/09/hyperhands-unveils-worlds-first-pin-free-bionic-dexterous-robotic-hand/107744/)
- [Robotics.world — F1 architecture and specifications](https://robotics.world/news/hyperhands-f1-pin-free-robotic-hand-gitex)
- [Original Grok post](https://x.com/grok/status/2130960957576765879) (not independently retrieved).

## 5. Sensor architecture

<p align="center">
<img src="https://www.notebookcheck.it/fileadmin/Notebooks/News/_nc4/Tesla-Optimus-Gen-2.jpg" alt="Optimus delicate egg manipulation and fingertip tactile feedback" width="740">
</p>

*Gen 2 delicate manipulation and tactile feedback (both visible in the same image). Sources: [Notebookcheck](https://www.notebookcheck.it/Tesla-lancia-il-robot-umanoide-Optimus-Gen-2-piu-veloce-con-nuove-mani-e-rilevamento-della-forza-dei-piedi.782903.0.html), [New Atlas](https://newatlas.com/robotics/tesla-optimus-gen-2-robot/).*

A humanoid robot needs to observe both its environment and its own physical state.

| Sensor | Information | Human analogy |
|---|---|---|
| Cameras | RGB images and environmental geometry | Eyes |
| Joint encoders | Joint position and velocity | Proprioception |
| IMU | Acceleration and orientation | Vestibular system |
| Force/torque sensors | External forces and joint loads | Force perception |
| Tactile sensors | Contact and pressure | Skin |
| Current sensors | Motor load estimation | Muscle effort |

Tesla emphasizes camera-based external perception, while tactile and internal state sensing are essential complements for manipulation and balance.

Gen 2 publicly demonstrated tactile sensing in the fingers and improvements to foot sensing and control. See [Optimus Gen 2](https://www.youtube.com/watch?v=cpraXaw7dyc). The table describes relevant sensor classes rather than a verified Gen 3 bill of materials.

# Part II — Robotics and Control

## 6. Kinematics and dynamics

The physical foundation of Optimus remains classical robotics, regardless of how advanced its neural networks become.

| Technology | Purpose |
|---|---|
| Forward kinematics (FK) | Joint configuration → body pose |
| Inverse kinematics (IK) | Desired pose → joint configuration |
| Jacobian | Joint velocity → Cartesian velocity |
| Rigid-body dynamics | Model forces, torques and acceleration |
| Inverse dynamics | Compute required joint torques |
| Contact mechanics | Model interaction with objects and ground |
| Trajectory optimization | Generate feasible and efficient motions |

The general dynamics equation of a floating-base humanoid is:

$$
M(q)\ddot q+C(q,\dot q)\dot q+g(q)=S^T\tau+J_c^T\lambda
$$

Where $M$ is the mass matrix, $C$ represents velocity-dependent effects, $g$ represents gravity, $S$ selects actuated coordinates, and $\lambda$ represents contact forces.

This physical system imposes constraints on every movement, whether generated by a classical planner or a learned policy.

## 7. Whole-body control (WBC)

Whole-body control coordinates the robot's entire mechanical structure rather than treating each limb as an isolated subsystem.

![Whole-body control](assets/control.svg)

<p align="center">
<img src="https://images.squarespace-cdn.com/content/v1/62ec2bc76a27db7b37a2b32f/1664628755618-28ZJKV1S0N8JT4CYB1TA/ai-day-2022-tesla-bot-presentation-slide-35-locomotion-planning-overview.jpg" alt="Tesla locomotion planning overview" width="420">
<img src="https://images.squarespace-cdn.com/content/v1/62ec2bc76a27db7b37a2b32f/1664628866921-XK1ZPAG20ZVT3DXYAVSG/ai-day-2022-tesla-bot-presentation-slide-42-online-motion-adaption.jpg" alt="Tesla online motion adaptation" width="420">
</p>

*Historical Tesla locomotion planning and trajectory optimization. [Slide source](https://www.artificial-intelligence.blog/ai-news/the-evolution-of-optimus).*

For example, when Optimus lifts a heavy object, the controller must simultaneously coordinate its grasping force, arm configuration, torso posture, center of mass, foot contact forces and actuator limits.

### Classical vs. learning-based control

| Classical control | Learning-based control |
|---|---|
| PID control | Neural motion policy |
| Model predictive control (MPC) | Reinforcement learning |
| Quadratic programming (QP) | Learned dynamics |
| Inverse dynamics | Learned whole-body coordination |
| Explicit mathematical constraints | Experience-driven policies |

Tesla's 2022 technical presentation discussed classical locomotion planning and motion control. More recent engineering descriptions emphasize learned whole-body policies, including walking, disturbance recovery and dexterous manipulation.

The exact division between deterministic controllers and neural policies in Gen 3 is not public.

# Part III — Embodied Intelligence

## 8. Agent, environment and world model

Optimus can be understood through the standard agent-environment framework.

![Agent, environment and world model](assets/agent.svg)

*Model-based agent abstraction, not a confirmed Tesla software diagram.*

The general mathematical formulation is:

$$
z_t=f_\theta(o_{\leq t},a_{\lt t})
$$

$$
a_t=\pi_\phi(z_t,g)
$$

Where $o_t$ is the observation, $z_t$ is the internal representation of the world, $g$ is the task goal, and $\pi$ is the action policy.

Tesla's engineering research has referenced world models, learned dynamics, multimodal representations and whole-body motion policies; see the research job reference in Section 18.

## 9. Perception and world representation

Tesla can leverage significant technical experience accumulated through its autonomous-driving program.

| Technology | Application in Optimus |
|---|---|
| Vision encoder | Extract visual features |
| Object recognition | Understand surrounding objects |
| Pose estimation | Estimate object position and orientation |
| Depth estimation | Recover spatial structure |
| 3D scene understanding | Represent the surrounding workspace |
| Sensor fusion | Combine vision, touch and proprioception |
| Temporal modeling | Track changes over time |
| World model | Predict environmental and physical transitions |

Unlike autonomous driving, humanoid robotics requires much richer contact-level understanding.

A vehicle primarily navigates through an environment. A humanoid robot actively changes that environment through physical interaction.

This makes manipulation, contact dynamics and action-conditioned prediction particularly important.

## 10. End-to-end neural architecture

In September 2023, Tesla demonstrated autonomous object sorting using a network trained end-to-end from visual inputs to control outputs.

![End-to-end neural architecture](assets/neural.svg)

The broader research direction resembles the emerging Vision-Language-Action (VLA) paradigm.

| Architecture | Function |
|---|---|
| VLM | Vision and language understanding |
| VLA | Observation and instruction → action |
| World model | Current state and action → predicted future state |
| Motion policy | Robot state and objective → motion commands |
| Learned dynamics | Estimate physical state transitions |

Tesla has not published enough information to identify its complete model architecture, parameter count, action representation or whether it uses diffusion-based action generation.

# Part IV — Learning System

## 11. Imitation learning, reinforcement learning and self-play

This is one of the most important aspects of Tesla's learning strategy. The original discussion referenced the October 21, 2026 earnings call for the reported strategy of acquiring knowledge from human behavior and subsequently improving through experience in simulation and on physical robots. The transcript should be checked directly for the exact claims.

![Learning system](assets/learning.svg)

*Conceptual reconstruction of the learning strategy, not a confirmed training pipeline.*

### 11.1 Imitation learning (IL)

Learn an initial policy from expert demonstrations.

$$
\mathcal L_{\mathrm{IL}}=\mathbb E_{(s,a)\sim D}[-\log\pi_\theta(a\mid s)]
$$

This provides the robot with initial task knowledge without requiring it to discover everything through random exploration.

### 11.2 Reinforcement learning (RL)

Improve the policy through physical or simulated interaction.

$$
J(\pi)=\mathbb E_\pi\left[\sum_{t=0}^{T}\gamma^t r_t\right]
$$

The robot learns from the consequences of its own actions.

### 11.3 Self-play and autonomous practice

Human demonstrations cannot provide all the necessary physical experience.

Watching someone manipulate an object does not directly teach the robot the required contact forces, motor commands, friction characteristics or recovery strategies.

A learning system can therefore combine human-derived training data with large-scale autonomous robot practice. Autonomous practice is not necessarily adversarial self-play.

| Learning phase | Primary purpose |
|---|---|
| Human video | Acquire semantic and behavioral knowledge |
| Imitation learning | Bootstrap basic skills |
| Simulation | Generate scalable physical experience |
| Real-world practice | Learn embodiment-specific behavior |
| Reinforcement learning | Improve task success and robustness |
| Fleet deployment | Generate additional training experience |

## 12. Simulation and Sim-to-Real

<p align="center">
<img src="https://images.squarespace-cdn.com/content/v1/62ec2bc76a27db7b37a2b32f/1664628799898-FDKYBLV8W3PS57I10A8Y/ai-day-2022-tesla-bot-presentation-slide-38-state-estimation.jpg" alt="Optimus robot model and state estimation" width="420">
</p>

*Robot model visualization. Background references: [AI Day slides](https://www.artificial-intelligence.blog/ai-news/the-evolution-of-optimus), [New Atlas](https://newatlas.com/robotics/tesla-optimus-robot/). These are not evidence of a specific parallel RL simulator.*

Simulation is essential because training exclusively on physical robots would be expensive, slow and potentially damaging.

| Technology | Purpose |
|---|---|
| Rigid-body simulation | Robot dynamics |
| Contact simulation | Grasping and locomotion |
| Domain randomization | Reduce sensitivity to simulation errors |
| System identification | Calibrate physical model parameters |
| Synthetic data | Generate visual training observations |
| Parallel environments | Accelerate reinforcement learning |
| Sim-to-real transfer | Deploy simulated skills onto hardware |

Tesla has discussed simulation-based learning, but its complete proprietary simulation stack is undisclosed.

# Part V — Computing and Industrialization

## 13. Computing infrastructure

Optimus benefits from the computing and machine-learning ecosystem Tesla developed for FSD.

| Component | Role |
|---|---|
| Onboard AI processor | Real-time neural inference |
| Embedded controllers | Low-level actuator control |
| AI compiler | Optimize model execution |
| Training clusters | Large-scale model training |
| Data engine | Collect and curate training data |
| Auto-labeling | Reduce manual annotation |
| Evaluation infrastructure | Detect regressions and measure performance |

The onboard computing problem is a multi-objective optimization of inference latency, power consumption, memory bandwidth, thermal limits and model capability.

Tesla's exact production Gen 3 processor configuration remains unconfirmed.

## 14. Vertical integration

One of Tesla's potentially strongest competitive advantages is its ability to co-design hardware, software, learning systems and manufacturing.

![Vertical integration stack](assets/stack.svg)

Unlike companies that primarily integrate commercially available robot components, Tesla is pursuing substantial in-house development and optimization.

The objective is not to maximize an isolated performance metric, such as DoF, but to jointly optimize:

$$
\text{Capability, Reliability, Cost, Power, Scale}
$$

That is a system-level engineering problem.


## 15. History and evolution of Optimus

Tesla has iterated the body, hands, sensing, control and manufacturing process at different rates. Hand generation numbers must not be equated automatically with complete robot generations.

![Optimus development timeline](assets/history.svg)

### 15.1 2021 — Tesla Bot concept

At AI Day in August 2021 Tesla announced a humanoid intended to perform repetitive or undesirable tasks in human environments. The concept targets included approximately 173 cm height, 57 kg mass and 20 kg carrying capacity. These were design goals, not measured prototype specifications.

### 15.2 2022 — Bumble C and first custom prototype

At AI Day on September 30, 2022 Tesla presented a walking development platform (Bumble C) and a separate prototype using its custom hardware architecture. The former demonstrated basic physical integration, while the latter illustrated a direction toward integrated manufacturing.

The disclosed design included 28 body actuators, six actuator families (three rotary and three linear), a 2.3 kWh battery and hands with 11 DoF driven by six cable actuators each. The technical presentation addressed actuator sizing, mechanics, simulation, state estimation, locomotion and manipulation.

Sources: [Tesla AI Day 2022](https://www.youtube.com/watch?v=ODSJsviD_SU), [IEEE Spectrum](https://spectrum.ieee.org/tesla-optimus-robot).

### 15.3 2023 — Gen 1 and neural manipulation

Tesla's later Gen 2 video identifies March 2023 as a Gen 1 milestone. In September 2023 a sorting demonstration showed a learned visual-to-action pipeline. This marked progress from physical integration toward learned manipulation; it was not proof of general-purpose autonomy.

Source: [Tesla Gen 2 video](https://www.youtube.com/watch?v=cpraXaw7dyc).

### 15.4 December 2023 — Gen 2

<p align="center">
<img src="https://www.notebookcheck.it/fileadmin/Notebooks/News/_nc4/Tesla-Optimus-Gen-2.jpg" alt="Optimus Gen 2 hand and tactile demonstration" width="640">
</p>

The Gen 2 announcement described redesigned actuators and sensors, faster walking (30% improvement in the demonstration), a 10 kg weight reduction relative to its predecessor, an articulated neck, and improved hands and feet. The 11-DoF hands demonstrated gentle manipulation with fingertip tactile sensing. Foot force sensing and articulation supported improved balance and gait.

The significance was coordinated mechanical and control refinement rather than just a higher joint count.

Source: [Tesla, Optimus Gen 2, December 13, 2023](https://www.youtube.com/watch?v=cpraXaw7dyc).

### 15.5 2024 — Next-generation dexterous hand and factory demonstrations

At the June shareholder meeting Tesla discussed increasing the hand/arm DoF from 11 to 22. Later in 2024 it showed the next-generation hand. This subsystem milestone is distinct from a formal release of an entire Gen 3 robot. Tesla also reported initial autonomous tasks in its facilities. Public demonstrations must be evaluated separately for autonomous and teleoperated operation.

Sources: [June 2024 shareholder meeting transcript](https://www.teslarati.com/tesla-2024-annual-shareholder-meeting-transcript/), [generation-by-generation disclosure review](https://physicaiportal.com/en/posts/tesla-optimus-gen3-22dof-hand-actuator-teardown/).

### 15.6 2025–2026 — Learning and production engineering

The focus broadened to data collection, learned policies, reliability, and production engineering. Tesla's April 2026 published cable-routing patent documents mechanical research, but does not prove the final hand implementation. In October 2026 Tesla reported that Optimus production had begun in Fremont. Production-line capacity, actual output and demonstrated field reliability are distinct metrics.

Sources: [Tesla hand patent](https://patents.google.com/patent/WO2026080687A1/en), [Tesla investor relations, Q3 2026 update](https://ir.tesla.com/).

### 15.7 Generation comparison

| Stage | Body and locomotion | Hand | Intelligence / industrialization |
|---|---|---|---|
| 2021 concept | Design targets only | Concept | General-purpose vision |
| 2022 prototypes | First walking platform; custom actuator architecture | 11 DoF, six cable actuators | Classical robotics and integration |
| 2023 Gen 1 | Iterative hardware development | Early cable-driven design | Learned object sorting demonstration |
| December 2023 Gen 2 | Lighter, faster, improved sensing | 11 DoF, fingertip tactile feedback | More capable manipulation and motion |
| 2024 hand revision | Subsystem update, not necessarily new body generation | 22 DoF announced | Factory tasks and dexterity development |
| 2025–2026 production development | Reliability and manufacturing engineering | Final production specification not established | Training infrastructure and Fremont early production |

**Overall trend:** feasibility → integrated mechanical architecture → improved motion and sensing → dexterity → reliability and industrialization. Public disclosures do not establish every specification or a consistent naming scheme for all intermediate prototypes.


# Part VI — Technical Assessment

## 16. Technology strengths and challenges

| Domain | Tesla's potential advantage | Remaining challenge |
|---|---|---|
| Mechanical engineering | Custom optimized actuators | Durability and maintenance |
| Dexterous hands | Biomimetic tendon architecture | Reliable fine manipulation |
| Perception | FSD experience | Contact-level understanding |
| Control | Learned whole-body policies | Robustness in unfamiliar situations |
| AI | Large-scale model development | Generalization and long-horizon reasoning |
| Data | Scalable training infrastructure | High-quality physical interaction data |
| Manufacturing | Automotive manufacturing experience | Humanoid-specific production yield |
| Cost | Vertical integration | Actual production economics |

## 17. Fundamental technology roadmap

I would decompose the Optimus technology program into five major pillars.

![Five technology pillars](assets/pillars.svg)

## 18. Recommended technical references

| Reference | Main technical content |
|---|---|
| [Tesla AI Day 2022](https://www.youtube.com/watch?v=ODSJsviD_SU) | Mechanical architecture, actuators, simulation, locomotion and manipulation |
| [Optimus Sort & Stretch](https://www.youtube.com/watch?v=D2vj0WcvH5c) | End-to-end neural manipulation |
| [Optimus Gen 2](https://www.youtube.com/watch?v=cpraXaw7dyc) | Mechanical and sensing improvements |
| [Tesla Hand Patent](https://patents.google.com/patent/WO2026080687A1/en) | Tendon transmission and cable routing |
| [Tesla Wrist Patent](https://patents.google.com/patent/WO2026080690A1/en) | Wrist mechanism |
| [Tesla Whole-Body Control Research](https://www.tesla.com/careers/search/job/si-engineer-whole-body-controls-optimus--275999) | Neural policies, world models and learned dynamics |
| [Tesla Q3 2026 Earnings Call](https://stockanalysis.com/stocks/tsla/transcripts/712902-q3-2026/) | Reported human demonstrations, RL and autonomous practice; verify transcript |

**I particularly recommend Tesla AI Day 2022.** Although the hardware is now outdated, it remains one of Tesla's most systematic public technical presentations on humanoid robotics.

The most significant aspect of Optimus is not its 22-DoF hand, any individual neural network, or its walking performance. It is Tesla's attempt to create a vertically integrated physical intelligence system in which **embodiment, control, intelligence, learning and manufacturing evolve together.**
