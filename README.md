# M7

M7 is RobotEra's upper-body humanoid robot for manipulation and embodied-AI research, with two 7-DoF arms and two 12-DoF XHAND1 dexterous hands. Two versions are available: **M7** (43 DoF) and **M7.1** (42 DoF). This repository carries the overview and key specifications; the product manuals are published in the [RobotEra documentation centre](https://docs.cloud.robotera.com/en/manuals/M7.1/v1.14.0/).

[Product page](https://www.robotera.com/en/#/product/M7) · [Data collection & VLA baseline](https://github.com/roboterax/robotera_vla) · **[Downloads](DOWNLOADS.md)** · **[Purchase inquiry](https://www.robotera.com/en/#/purchase)**

<p align="center"><img src="media/m7-hero.webp" alt="M7 upper-body humanoid robot" width="360"></p>

## Highlights

- **Dexterous upper body.** M7 has 43 degrees of freedom — two 7-DoF arms, a 3-DoF waist, a 2-DoF neck and two 12-DoF hands; M7.1 has 42, with a 2-DoF waist.
- **Wide reach.** 1678 mm arm span without hands and a 2.1 m diameter workspace.
- **Ready for data collection.** Meta Quest teleoperation, with a public dataset and a VLA training and inference baseline.

## Specifications

| Item | M7 | M7.1 |
| --- | --- | --- |
| Total DoF (with dexterous hands) | 43 | 42 |
| Upper body DoF (without hands) | 19 | 18 |
| Arms | 7 DoF × 2 | 7 DoF × 2 |
| Waist | 3 DoF | 2 DoF |
| Neck | 2 DoF | 2 DoF |
| Dexterous hands | [XHAND1](https://github.com/roboterax/xhand1), 12 DoF × 2 | XHAND1, 12 DoF × 2 |
| Arm length | 584 mm | 584 mm |
| Arm span (without hands) | 1678 mm | 1678 mm |
| Workspace diameter | 2.1 m | 2.1 m |
| Height | 1585–1810 mm, adjustable | 1700 mm (1600–1760) |
| Weight | approx. 70 kg | 110 kg (with stand) |
| Single-arm payload | 10 kg (upper and forearm at 90°) · 3 kg (horizontally extended) | 5 kg (at 90°) · 3 kg (horizontally extended) |
| Power | battery or external supply | 220 VAC, mains-powered |
| Perception | binocular camera · 3D LiDAR | binocular camera |
| Teleoperation | Meta Quest | Meta Quest |
| Teleoperation vision | Intel RealSense / stereo camera | Intel RealSense / stereo camera |
| Compute | 80 TOPS (x86) + 275 TOPS (Jetson AGX Orin, optional) | 80 TOPS (x86) |
| Interfaces | Ethernet · USB 4.0 · Wi-Fi 6 | Ethernet · USB 4.0 · Wi-Fi 6 |
| ROS baseline | ROS 2 Humble | ROS 2 Humble |

<p class="note">Specifications follow the <a href="https://docs.cloud.robotera.com/en/manuals/M7.1/v1.14.0/">M7.1 user manual</a> (v1.14.0); the M7 column reflects its own payload, power and compute configuration. A specific project's configuration prevails.</p>

## Documentation

| Resource | Links |
| --- | --- |
| **M7.1 user manual** — safety, product overview, components, functions, installation, operation (XOS console, teleoperation), maintenance, troubleshooting, warranty | [EN](https://docs.cloud.robotera.com/en/manuals/M7.1/v1.14.0/) · [中文](https://docs.cloud.robotera.com/manuals/M7.1/v1.14.0/) |
| **M7 user manual** | [EN](https://docs.cloud.robotera.com/en/manuals/M7/v1.14.0/) · [中文](https://docs.cloud.robotera.com/manuals/M7/v1.14.0/) |
| **robotera_vla** — data collection workflow, dataset and interface contracts, VLA training baseline and inference example (MIT) | [GitHub](https://github.com/roboterax/robotera_vla) |
| **Data collection operation manual** — step-by-step episode collection with M7 and XHAND1 | [EN](https://github.com/roboterax/robotera_vla/blob/HEAD/data_collection/docs/OPERATION_MANUAL.en.md) · [中文](https://github.com/roboterax/robotera_vla/blob/HEAD/data_collection/docs/OPERATION_MANUAL.zh.md) |
| **M7 pick-and-place dataset** — 1,466 real-robot episodes with two XHAND1, LeRobot format (CC BY&#8209;NC&#8209;SA 4.0) | [Hugging&nbsp;Face](https://huggingface.co/datasets/roboterax/M7_pickplace_example) |
| **M7 pick-and-place checkpoint** — example checkpoint trained on the dataset above (CC BY&#8209;NC&#8209;SA 4.0) | [Hugging&nbsp;Face](https://huggingface.co/roboterax/M7_pickplace_example_ckpt) |
| **SDK & developer manual** — interfaces, control modes, ROS 2 | Coming&nbsp;soon |
| **Teleoperation guide** — Meta Quest | Coming&nbsp;soon |
| **FAQ** — usage, troubleshooting, maintenance | Coming&nbsp;soon |

## Contact

**Sales:** [inquiry form](https://www.robotera.com/en/#/purchase) · **General inquiries:** [MKT@robotera.com](mailto:MKT@robotera.com) · **Technical support:** [support@robotera.com](mailto:support@robotera.com) · **Research collaboration:** [research@robotera.com](mailto:research@robotera.com)

Documentation and product images © Beijing Xingdongjiyuan Co. Ltd. (RobotEra); all rights reserved.

[RobotEra on GitHub](https://github.com/roboterax) · [RobotEra website](https://www.robotera.com/) · Also see [XHAND1](https://github.com/roboterax/xhand1) · [XHAND1 Pro](https://github.com/roboterax/xhand1pro)
