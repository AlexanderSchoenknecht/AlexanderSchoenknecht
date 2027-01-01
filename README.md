# Hi, I'm Alex

Builder. Heterogeneous agent teams on local compute nodes, driving full production: design, sim, CAM, print, metal.

<p>
<a href="https://github.com/AlexanderSchoenknecht/fusion-cad-cam-agent-harness"><img src="https://raw.githubusercontent.com/AlexanderSchoenknecht/fusion-cad-cam-agent-harness/main/images/robot-simulation-part-pick.gif" alt="Simulation: a SCARA robot arm reaches into a 3D printer, grips a part and brings it out" height="200"></a>
<a href="https://github.com/AlexanderSchoenknecht/fusion-cad-cam-agent-harness"><img src="images/lower-arm-clearing-chips.gif" alt="CNC machining: compressed air blows chips off the milled aluminium lower arm of the robot" height="200"></a>
<a href="https://github.com/AlexanderSchoenknecht/fusion-cad-cam-agent-harness/tree/main/scara-robot-gripper"><img src="https://raw.githubusercontent.com/AlexanderSchoenknecht/fusion-cad-cam-agent-harness/main/images/scara-gripper/scara-robot-gripper-flip-to-top-finger-set.gif" alt="SCARA robot gripper designed with an AI agent rolls 180 degrees on J4 to switch from the 0.2 to 60 mm finger set to the 60 to 120 mm set" height="200"></a>
<a href="https://github.com/AlexanderSchoenknecht/x99-multi-gpu-build"><img src="images/x99-multi-gpu-build.jpg" alt="Multi-GPU build for local LLMs on an X99 board: two graphics cards on 3D-printed brackets outside an open PC case" height="200"></a>
<br><sub>Simulation: the arm takes a part out of the printer. Machining: the lower arm. Gripper: the 180° flip to the second clamping range (render). Compute: 48 GB of VRAM.</sub>
</p>

**What I work on**
- Mixed-model agent teams on home hardware: harnesses per model family, cross-grading, trust levels
- Scaling intelligence on a budget: 48 GB of VRAM on a ten-year-old X99 board
- Closing the loop from CAD to simulation to CNC, with agents programming the CAM and a machinist at the machine

**Out now**
- [Designing a robot gripper with an AI agent](https://github.com/AlexanderSchoenknecht/fusion-cad-cam-agent-harness/tree/main/scara-robot-gripper): a parallel gripper for the SCARA arm in Autodesk Fusion, two clamping ranges, what I decided, what the agent did and where it failed
- [An agent harness for CAD and CAM in Autodesk Fusion](https://github.com/AlexanderSchoenknecht/fusion-cad-cam-agent-harness): design, toolpath checks and a shared knowledge base, with the first machined part
- [48 GB of VRAM on an old X99 board](https://github.com/AlexanderSchoenknecht/x99-multi-gpu-build): the budget multi-GPU build, with costs and speeds for 11 local models
- [Local LLM seat checks](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks): which job would I give this model? Reports on [Qwen3.8-Flash-Next 125B on one 16 GB card](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks/blob/main/reports/qwen3.8-flash-next.md), [Qwen4 35B-A3B](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks/blob/main/reports/qwen4-35b-a3b.md) and [Muse Glimmer 1.5 30B](https://github.com/AlexanderSchoenknecht/local-llm-seat-checks/blob/main/reports/muse-glimmer-1.5-30b.md), with FRAMES, agent tasks and speed
- [Tasmota dashboard](https://github.com/AlexanderSchoenknecht/tasmota-dashboard) with MCP control and per-plug human opt-in: smart plugs without the vendor app
- [Heterogeneous agent teams](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams): model behaviour without a harness, roles, and team against single model. Latest: [No-harness behaviour of four local LLMs](https://github.com/AlexanderSchoenknecht/heterogeneous-agent-teams/blob/main/posts/04-no-harness-behaviour-local-llm-team-seats.md)

*The framework is the asset, not the brains.*
