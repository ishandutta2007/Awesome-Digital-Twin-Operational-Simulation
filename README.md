# Awesome-Digital-Twin-Operational-Simulation

## Top Digital Twin & Operational Simulation Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Digital Twins, Discrete-Event & Agent-Based Simulation, Physics & Robotics Simulators, Industrial IoT State Sync & Autonomous Systems Testing*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Digital Twin & Operational Simulation**. These tools create live virtual replicas of factories, supply chains, power grids, autonomous vehicles, and smart cities—combining discrete-event simulation (DES), agent-based modeling (ABM), system dynamics, 3D physics engines, Hardware-in-the-Loop (HIL) testing, and real-time IoT telemetry synchronization to test operational decisions safely before real-world execution.



**Examples** include Palantir Simulation and Modeling, AnyLogic, Simio, FlexSim, Arena Simulation, Simul8, Applied Intuition, Ansys, MathWorks Simulink, and NVIDIA Omniverse (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, digital twin graph platforms (Eclipse Ditto), discrete-event and agent-based simulation engines (SimPy, Mesa, JaamSim), 3D robotics/autonomous driving simulators (Gazebo, CARLA), and multiphysics/system dynamics solvers — ideal for simulation engineers, operations researchers, robotics developers, and industrial IoT architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Pricing (Starting Tier) | Free Tier / Trial Limits |
| :--- | :--- | :--- | :--- |
| **[Palantir Foundry Simulation & Ontology Modeling](https://palantir.com)** | Enterprise digital twin and operational simulation platform enabling organizations to model supply chains, manufacturing plants, and logistics networks over live ERP/IoT data and run multi-variable "what-if" scenarios. | Enterprise contracts (quote-based; Developer Tier is $0) | **Developer Tier (Free forever):** Up to ~5 team members, ~50–60 ontology object/action types, strict compute/storage caps, and per-user LLM TPM/RPM rate limits. |
| **[AnyLogic](https://anylogic.com)** | Leading multi-method simulation modeling platform combining discrete-event, agent-based, and system dynamics modeling in a single environment for supply chain, manufacturing, and pedestrian/traffic twins. | University Researcher ~$699+; Commercial Professional ~$3,100–$18,900+ | **Personal Learning Edition (Free forever):** Max 10 agent types, 200 agent populations/flowchart blocks per agent, 50,000 dynamic agents, and 5 model-time hours for animated runs. |
| **[Simio](https://simio.com)** | 3D object-oriented discrete-event simulation and digital twin software engineered for real-time production scheduling, factory throughput optimization, and risk-based capacity planning. | Commercial ~$500–$3,000+/user/month (quote-based) | **30-day Free Trial:** Automatic expiration after 30 days; minor model size/run caps; models saved in trial mode cannot be opened in commercial/academic versions. |
| **[FlexSim (Autodesk)](https://flexsim.com)** | 3D discrete-event simulation and modeling software specialized in manufacturing lines, warehouse automation, material handling, and healthcare operational workflows. | ~$6,000/year standalone (or ~33 Autodesk Flex tokens/day, ~$99/day) | **FlexSim Express (Free forever):** Capped at 30 3D objects with disabled advanced logic/node-tree editing; **Student:** 50 3D objects and 125 process flow activities. |
| **[Arena Simulation (Rockwell Automation)](https://rockwellautomation.com)** | Industry-standard discrete-event simulation software built on the SIMAN engine for modeling complex industrial processes, queuing systems, and supply chain operations. | Enterprise commercial (quote-based via Rockwell Automation) | **Student / Demo Edition (Free forever):** Strictly non-commercial/educational use; capped module/entity counts for textbook-scale models only. |
| **[Simul8](https://simul8.com)** | Fast, cloud-enabled process simulation platform enabling operational teams to build visual workflow twins, test bottleneck removals, and optimize resource utilization. | Starts at ~$250/user/month (Project tier, billed annually) | **14–30 day Free Trial:** Time-limited evaluation window (extensions available on request); limits advanced enterprise collaboration, SQL integrations, and parallel processing. |
| **[Applied Intuition](https://appliedintuition.com)** | Cloud and on-premises simulation, validation, and digital twin toolchain for autonomous vehicles, defense autonomy, and software-defined vehicle perception/planning testing. | Enterprise contracts (quote-based; typically $100,000+/year) | **No self-serve free trial:** Evaluation requires contacting sales for a guided product demonstration and custom pilot. |
| **[Ansys Twin Builder & Simulation Suite](https://ansys.com)** | Comprehensive engineering simulation and hybrid digital twin platform uniting multiphysics solvers (CFD, FEA, electromagnetics) with live IIoT sensor feeds for predictive maintenance. | Enterprise commercial (quote-based via Ansys/partners) | **Student Edition (Free 12-month renewable):** Capped at 15 components per design, S-parameter matrix size of 10, and restricted Twin/FMU export & co-simulation. |
| **[MathWorks Simulink & Simscape](https://mathworks.com)** | Industry-benchmark model-based design and multidomain simulation environment for dynamical systems, control loops, digital twins, and automated embedded code generation. | Home ~$149; Student ~$99; Commercial ~$2,000–$3,000+/year | **30-day Free Trial:** Full access to MATLAB, Simulink, and 80+ toolboxes (including Simscape) for 30 days; **MATLAB Online Basic (Free forever):** 20 hours/month with limited toolboxes. |
| **[NVIDIA Omniverse](https://nvidia.com)** | Real-time 3D OpenUSD collaboration and physically accurate digital twin simulation platform powered by RTX ray tracing and PhysX for industrial factories and robotics training. | $0 (Free for development and production; NVIDIA AI Enterprise for paid SLA support) | **Free forever (Production & Dev):** Full platform and Nucleus access for teams of any size with no software license fees; community support only (forums/Discord). |



## Open-Source GitHub Projects



- **[Eclipse Ditto](https://github.com)**  

  Flagship open-source IoT Digital Twin framework managing device state, twin hierarchies, access policies, and bidirectional search/event APIs between physical assets and digital backends.



- **[SimPy](https://gitlab.com)**  

  Process-based discrete-event simulation framework in Python widely used to model manufacturing queues, logistics networks, hospital workflows, and server capacity.



- **[Mesa](https://github.com)**  

  Leading open-source agent-based modeling (ABM) framework in Python featuring browser-based visualization, spatial grids, network topologies, and batch scenario runners.



- **[JaamSim](https://github.com)**  

  Full-featured open-source discrete-event simulation software with a modern 3D drag-and-drop graphical user interface, serving as a direct open alternative to Arena, Simio, and FlexSim.



- **[Salabim](https://github.com)**  

  Open-source discrete-event simulation and 2D/3D animation library in Python inspired by Simula, ideal for modeling automated warehouses, cranes, and material handling systems.



- **[Gazebo (`gazebosim/gz-sim`)](https://github.com)**  

  Industry-standard open-source 3D robotics and physical environment simulator offering high-fidelity physics, realistic sensor plugins (LiDAR, RGB-D, IMU), and native ROS 2 integration.



- **[CARLA](https://github.com)**  

  Open-source autonomous driving simulator built on Unreal Engine providing hyper-realistic urban digital twins, dynamic weather, traffic agents, and sensor suites for ADAS/AV validation.



- **[SUMO (Eclipse Simulation of Urban MObility)](https://github.com)**  

  Microscopic, continuous-space open-source traffic and multimodal mobility simulator capable of modeling city-scale road networks, public transit, and EV charging grids.



- **[OpenModelica](https://github.com)**  

  Complete open-source Modelica-based modeling and simulation environment for complex cyber-physical, mechanical, electrical, and thermal systems (open alternative to Simulink/Simscape).



- **[Scilab & Xcos](https://gitlab.com)**  

  Open-source numerical computation suite bundling Xcos, a graphical block-diagram editor and hybrid dynamical systems simulator analogous to MATLAB/Simulink.



- **[OpenFOAM](https://github.com)**  

  Leading open-source Computational Fluid Dynamics (CFD) toolbox used in industrial and aerospace digital twins to simulate aerodynamics, heat transfer, and multiphase flows.



- **[CalculiX](https://github.com)**  

  Open-source three-dimensional structural Finite Element Analysis (FEA) solver for modeling mechanical stress, thermal expansion, and vibration in physical assets.



- **[Project Chrono](https://github.com)**  

  High-performance open-source C++ multiphysics simulation engine supporting rigid/flexible multibody dynamics, granular terrain, and off-road wheeled/tracked vehicle twins.



- **[MuJoCo (Google DeepMind)](https://github.com)**  

  Fast, accurate open-source physics engine engineered for robotics, biomechanics, reinforcement learning, and contact-rich manipulation digital twins.



- **[OpenUSD (Universal Scene Description - Pixar)](https://github.com)**  

  Foundational open-source 3D scene description framework and ecosystem enabling interoperable, large-scale industrial digital twin scenes across tools.



- **[Eclipse BaSyx](https://github.com)**  

  Open-source Industry 4.0 middleware implementing the Asset Administration Shell (AAS) standard for interoperable manufacturing and factory digital twins.



- **[ThingsBoard](https://github.com)**  

  Open-source IoT platform providing real-time device telemetry ingestion, rule-engine state synchronization, and interactive digital twin dashboards.



- **[Node-RED](https://github.com)**  

  Low-code, event-driven open-source flow programming tool frequently used to wire MQTT/OPC-UA industrial sensors into real-time digital twin state models.



- **[PyPSA (Python for Power System Analysis)](https://github.com)**  

  Open-source toolbox for simulating and optimizing modern electrical power grids, renewable generation, battery storage, and sector-coupled energy twins.



- **[GRID2OP](https://github.com)**  

  Open-source framework developed by RTE France for simulating sequential operational decisions and AI control agents on electrical transmission power grid twins.



### Additional Strong Open-Source Options



- **[PySD](https://github.com)** — Open-source Python library for running and translating Vensim and XMILE System Dynamics models into executable Python simulations.

- **[CoppeliaSim / Webots](https://github.com)** — Professional open-source 3D mobile robot simulator featuring pre-built industrial arms, drones, and warehouse environments.

- **[AirSim (Colosseum)](https://github.com)** — Open-source Unreal/Unity simulator for drones, autonomous cars, and computer-vision HIL testing.

- **[InfluxDB + Grafana](https://github.com)** — High-throughput open-source time-series database and visualization stack for storing and replaying historical digital twin sensor telemetry.
