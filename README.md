# Awesome Robot Datasets and Data Resources

**Website directory:** [Browse on RoboGoGoGo](https://robogogogo.com/resource/robodata/).

A curated directory of **robot datasets and data resources** for imitation
learning, offline reinforcement learning, generalist policies, world models and
adaptation. Find what the data contains, how it is packaged and where the
publisher provides access.

**36 dataset entries + 6 simulation asset/model resources.** Baseline source
review: **2026-12-02**; simulation data, generation and asset sources updated
**2026-12-05**; agent-rollout and challenge data sources checked **2026-12-06**; selected real-robot RL, evaluation and agent-trace releases checked **2026-12-07**. Dataset entries include collections, distinct release versions
and sample-data releases. Entries can
overlap; their sizes should not be added together as independent experience.

**Evaluation tip.** When a policy regresses, check that camera frames still align with actions, units match the controller and repeated episodes stay in one split. Preserve a dataset revision and a list of exclusions so another team can reproduce the comparison.

## Contents

- [Cross-robot and multitask manipulation](#cross-robot-and-multitask-manipulation) — 9
- [Household, bimanual and contact-rich manipulation](#household-bimanual-and-contact-rich-manipulation) — 8
- [Navigation and field robotics](#navigation-and-field-robotics) — 2
- [Simulation and benchmark demonstrations](#simulation-and-benchmark-demonstrations) — 10
- [Agent execution traces](#agent-execution-traces) — 2
- [Human video, hand-object interaction and motion](#human-video-hand-object-interaction-and-motion) — 5
- [Simulation assets and robot models](#simulation-assets-and-robot-models) — 6
- [How simulation demonstrations are generated](#how-simulation-demonstrations-are-generated)
- [Download a selected task](#download-a-selected-task)
- [Dataset hubs and format documentation](#dataset-hubs-and-format-documentation)
- [Choosing and using data](#choosing-and-using-data)
- [Review notes](#review-notes) · [Contributing](#contributing) · [License](#license)

Robot trajectories, handheld demonstrations, simulation states and human videos
provide different supervision. A shared file format does not make their robot
actions interchangeable. Publisher links below support the summaries; inclusion
does not promise a ready-made policy or compatibility with a particular trainer.

## Cross-robot and multitask manipulation

| Dataset · official source | What it contains | Access and packaging | Data / documentation |
|---|---|---|---|
| [AGIBOT WORLD 2026](<https://agibot-world.com/>) | AGIBOT G2 real-world dual-arm recordings with camera views, states, actions and annotations. | LeRobot v2.1 task archives with Parquet, MP4 and metadata. The card lists CC BY-NC-SA 4.0. | [Dataset card](<https://huggingface.co/datasets/agibot-world/AgiBotWorld2026>) |
| [BridgeData V2](<https://rail-berkeley.github.io/bridgedata/>) | Robot manipulation demonstrations and scripted trajectories across tasks and scenes. | Raw JPEG/PNG/pickle recordings and a processed TFDS release; the publisher documents both loaders. | [Data and loaders](<https://github.com/rail-berkeley/bridge_data_v2#data>) |
| [DROID](<https://droid-dataset.github.io/>) | Franka manipulation with camera views, robot state and action information across real environments. | Google Cloud downloads in RLDS or raw-recording form; a small debugging subset is documented. | [Download guide](<https://github.com/droid-dataset/droid/blob/main/docs/the-droid-dataset.md>) |
| [Galaxea Open-World Dataset](<https://opengalaxea.github.io/G0/>) | R1-Lite mobile manipulation with multiple camera views, robot state/actions and bilingual subtask annotations. | Gated LeRobot v2.1 task archives. The card provides the schema and CC BY-NC-SA 4.0 terms. | [Dataset card](<https://huggingface.co/datasets/OpenGalaxea/Galaxea-Open-World-Dataset>) |
| [Open X-Embodiment (OXE)](<https://github.com/google-deepmind/open_x_embodiment>) | Collection of contributed robot datasets; observations, actions and episode metadata across embodiments. | RLDS episodes / TFDS exports. Select component datasets rather than treating the mixture as one robot schema. | [Data guide](<https://github.com/google-deepmind/open_x_embodiment#dataset-access>) |
| [RH20T](<https://rh20t.github.io/>) | Contact-rich manipulation with visual, force, audio and action information, plus human demonstration videos. | Configuration-specific archives and parsing tools. Check camera calibration, depth packaging and publisher use conditions. | [Downloads](<https://rh20t.github.io/#download>) |
| [RoboMIND](<https://x-humanoid-robomind.github.io/>) | Multi-embodiment teleoperation with robot state, camera observations, language and failure demonstrations. | HDF5-based release. The official Hugging Face repository requires accepting access conditions. | [Dataset card](<https://huggingface.co/datasets/x-humanoid-robomind/RoboMIND>) |
| [RoboMIND 2.0](<https://log2r.github.io/RoboMIND2.0/>) | Bimanual and mobile manipulation with tactile subsets and a related digital-twin simulation release. | Publisher links a separate ModelScope release. Inspect its selected archives and schema; do not assume the earlier release layout. | [Publisher data release](<https://modelscope.cn/datasets/X-Humanoid/RoboMIND2.0/>) |
| [RoboNet](<https://www.robonet.wiki/>) | Robot interaction recordings across several robot platforms for prediction and control research. | HDF5 recordings with metadata and TensorFlow loaders; a small sampler is documented. | [Download and format guide](<https://github.com/SudeepDasari/RoboNet/wiki/Getting-Started>) |

## Household, bimanual and contact-rich manipulation

| Dataset · official source | What it contains | Access and packaging | Data / documentation |
|---|---|---|---|
| [DexUMI](<https://dex-umi.github.io/>) | Hand-exoskeleton recordings and processed dexterous-hand targets, with optional force sensing. | Sample data and a collection/processing pipeline are documented. The authors link their full-data index separately. | [Data recording and processing](<https://github.com/real-stanford/DexUMI#-data-recording-and-processing>) |
| [Dobb-E / Homes of New York](<https://dobb-e.com/>) | Handheld household demonstrations with RGB/depth, gripper pose and gripper-opening annotations. | Separate RGB/actions and RGB-D/actions downloads. These are tracked demonstration-tool motions, requiring a robot mapping. | [Dataset setup](<https://docs.dobb-e.com/software/readme-1/setting-up-the-datasets>) |
| [Functional Manipulation Benchmark (FMB)](<https://functional-manipulation-benchmark.github.io/>) | Multi-stage manipulation and assembly with RGB-D, robot state, force/torque, actions and primitive labels. | ZIP archives of NumPy trajectory dictionaries; camera and action conventions are documented explicitly. | [Downloads and schema](<https://functional-manipulation-benchmark.github.io/dataset/index.html>) |
| [FurnitureBench](<https://clvrai.github.io/furniture-bench/>) | Real furniture-assembly demonstrations with camera observations, state, actions and skill information. | The current dataset guide points to RLDS downloads through OXE; FurnitureSim is a separate simulator component. | [Dataset guide](<https://clvrai.github.io/furniture-bench/docs/tutorials/dataset.html>) |
| [Mobile ALOHA](<https://mobile-aloha.github.io/>) | Whole-body teleoperation demonstrations for bimanual manipulation with a mobile base. | Use the project’s Datasets link and corresponding recording/visualization tools; keep real mobile data distinct from ACT’s sim examples. | [Dataset download](<https://drive.google.com/drive/folders/1FP5eakcxQrsHyiWBRDsMRvUfSxeykiDc>) |
| [RW-RL Dataset](https://huggingface.co/datasets/MINT-SJTU/RW-RL-Dataset) | Real-robot manipulation recordings spanning demonstrations, interventions and autonomous interaction; the available regimes vary by subset. | Public **CC BY 4.0** release with task-specific Parquet, camera videos and metadata. R1Lite/G2A and dual-arm SO101 releases have different schemas; inspect each task before mixing actions or labels. | [Current release and subset download guide](https://huggingface.co/datasets/MINT-SJTU/RW-RL-Dataset#current-hub-release) |
| [RW-RL Human Intervention Dataset](https://huggingface.co/datasets/BodenAI/RW-RL-HIL-Dataset) | Separately hosted R1Lite policy rollouts and human corrections, with per-frame control-authority flags. | Public **CC BY 4.0**; LeRobot v2.1 Parquet, per-camera video and JSONL metadata. Some episodes contain no intervention; this release does **not** supply scalar rewards or done flags. | [Schema and limitations](https://huggingface.co/datasets/BodenAI/RW-RL-HIL-Dataset#intervention-annotations) |
| [Universal Manipulation Interface (UMI)](<https://umi-gripper.github.io/>) | Handheld gripper demonstrations with camera video, tracked end-effector poses and gripper motion. | Raw recording/SLAM pipeline and processed Zarr training data; an example session is available. | [Data processing and example](<https://github.com/real-stanford/universal_manipulation_interface#running-umi-slam-pipeline>) |

## Navigation and field robotics

| Dataset · official source | What it contains | Access and packaging | Data / documentation |
|---|---|---|---|
| [SCAND](<https://doi.org/10.18738/T8/0PRYRH>) | Human-teleoperated social-navigation recordings from mobile robots, including sensors and joystick commands. | ROS bag downloads through Texas Data Repository; use its file selection or the publisher’s download utility. | [Dataset repository](<https://doi.org/10.18738/T8/0PRYRH>) |
| [TartanDrive 2.0](<https://theairlab.org/TartanDrive2/>) | Off-road vehicle recordings with cameras, LiDAR, inertial, GPS and proprioceptive signals. | Publisher collection/processing tools and sensor recordings for self-supervised learning and dynamics research. | [Data tools](<https://github.com/castacks/tartan_drive_2.0>) |

## Simulation and benchmark demonstrations

This section groups simulation-oriented benchmark resources. The original
robomimic suite also includes real-robot data, as noted below.

| Dataset · official source | What it contains | Access and packaging | Data / documentation |
|---|---|---|---|
| [RoboSynChallenge data](https://huggingface.co/RoboSynChallenge/datasets) | Per-task simulation and physical manipulation collections for the synthetic-data challenge. | Publisher datasets and collection tooling; the inspected physical-task release uses Parquet episode tables. Match the selected task/release and inspect its data terms rather than inheriting the code license. | [Collection and access guide](https://github.com/EDEM-AI/RoboSynChallenge#datasets) |
| [ALOHA / ACT simulation demonstrations](<https://tonyzhaozh.github.io/aloha/>) | Scripted and human demonstrations for simulated bimanual cube transfer and insertion. | HDF5 demonstration files linked from ACT. This entry refers to the released sim examples, not all real ALOHA recordings. | [Data and usage](<https://github.com/tonyzhaozh/act#updates>) |
| [CALVIN](<https://calvin.cs.uni-freiburg.de/>) | Language-conditioned, long-horizon manipulation in several simulated environments. | NumPy transition files and language annotations; publisher downloads include environment splits and a debug subset. | [Download instructions](<https://github.com/mees/calvin>) |
| [DexMimicGen](<https://dexmimicgen.github.io/>) | Generated bimanual and dexterous simulation demonstrations. | HDF5 downloads through the official dataset host and a publisher download/playback script. | [Dataset download guide](<https://github.com/NVlabs/dexmimicgen#datasets>) |
| [LIBERO](<https://libero-project.github.io/>) | Teleoperation demonstrations for simulated manipulation and lifelong-learning task suites. | Publisher demonstration downloader and suite-specific datasets; match the task and simulator versions. | [Dataset instructions](<https://github.com/Lifelong-Robot-Learning/LIBERO#datasets>) |
| [ManiSkill demonstrations](<https://www.maniskill.ai/>) | Simulation demonstrations collected through motion planning, teleoperation or trained policies; inspect the chosen dataset metadata. | HDF5 trajectories plus JSON metadata. Compact releases may require native replay to render observations; controller and simulator backend are recorded. | [Downloads and trajectory format](<https://maniskill.readthedocs.io/en/latest/user_guide/datasets/demos.html>) |
| [MimicGen](<https://mimicgen.github.io/>) | Source human demonstrations and generated robot-manipulation datasets across task-reset distributions. | Released simulation datasets plus generation tooling; distinguish source demonstrations from generated trajectories. | [Released dataset guide](<https://mimicgen.github.io/docs/datasets/mimicgen_corl_2023.html>) |
| [RoboCasa365](<https://robocasa.ai/>) | Kitchen manipulation with human-collected and MimicGen-generated simulation demonstrations. | Current docs describe LeRobot datasets with Parquet/video plus replay extras. Keep pretraining and target splits distinct. | [Using datasets](<https://robocasa.ai/docs/build/html/datasets/using_datasets.html>) |
| [robomimic original demonstration suite](<https://robomimic.github.io/>) | Original demonstration benchmarks covering simulated and real robot manipulation. | HDF5 datasets with observations/actions and optional environment states; some releases need observation extraction. | [Dataset overview and schema](<https://robomimic.github.io/docs/datasets/overview.html>) |
| [RoboTwin 2.0 demonstrations](https://robotwin-platform.github.io/) | Bimanual simulation trajectories from task scripts, motion planning and configured scene/embodiment variation. | Current collection guide uses XPolicyLab HDF5, with task-selective downloads and optional LeRobot v2.1/v3 conversion. Legacy raw HDF5 has a separate migration path. | [Dataset host](https://huggingface.co/datasets/TianxingChen/RoboTwin2.0) · [Download, collection and conversion](https://robotwin-platform.github.io/doc/usage/collect-data.html) |

## Agent execution traces

These recordings include agent collection and evaluation behavior. They are not automatically expert demonstrations. Preserve the collection/evaluation split and any target-task exposure when using them for training.

| Dataset · official source | What it contains | Access and packaging | Data / documentation |
|---|---|---|---|
| [Agent as Policy · simulation traces](https://huggingface.co/datasets/Agent-as-Policy/agent-as-policy-sim) | Collection and evaluation episodes across RoboDojo, LIBERO, VLA-Arena, RoboTwin and RoboCasa, with observations, agent/tool traces and outcomes. | Public publisher dataset with **CC BY 4.0** model-card terms. The former RoboDojo dataset address redirects here; retain the benchmark, split, model and execution history. | [Canonical dataset card](https://huggingface.co/datasets/Agent-as-Policy/agent-as-policy-sim) |
| [RoboColosseum-25K](https://huggingface.co/datasets/RoboColosseum/RoboColosseum-25K) | Real-robot evaluation rollouts, including unsuccessful behavior, from Open and Fine-tune tracks. | Public **Apache-2.0** dataset. Open-track robot folders use LeRobot v3.0 with state/actions, camera video and evaluation metadata. Fine-tune folders vary: some trials provide video/scores without action-aligned data. | [Folder formats and track-specific coverage](https://huggingface.co/datasets/RoboColosseum/RoboColosseum-25K) |

## Human video, hand-object interaction and motion

These resources support representation learning, activity understanding or
motion retargeting. Human action labels and body/hand poses are not robot
actuator commands.

| Dataset · official source | What it contains | Access and packaging | Data / documentation |
|---|---|---|---|
| [AMASS](<https://amass.is.tue.mpg.de/>) | Human motion-capture sequences represented through body-model parameters. | Registration and dataset terms apply. Retargeting and any required body-model access are separate steps. | [Downloads](<https://amass.is.tue.mpg.de/download.php>) |
| [DexYCB](<https://dex-ycb.github.io/>) | Human hand-object interaction with RGB-D and hand/object annotations. | Publisher archives include recordings, models and calibration. The data page states CC BY-NC 4.0. | [Data and terms](<https://dex-ycb.github.io/#data>) |
| [Ego-Exo4D](<https://ego-exo4d-data.org/>) | Synchronized first- and third-person recordings of skilled human activities, with multimodal annotations. | Agreement and access credentials required; its CLI supports choosing data parts. | [Getting started](<https://docs.ego-exo4d-data.org/getting-started/>) |
| [Ego4D](<https://ego4d-data.org/>) | Egocentric human activity recordings and task-specific annotations. | Agreement and access credentials required. Use the official downloader to select subsets. | [Access guide](<https://ego4d-data.org/docs/start-here/>) |
| [EPIC-KITCHENS-100](<https://epic-kitchens.github.io/>) | Egocentric kitchen video with human activity/action annotations. | Select the core EPIC-KITCHENS-100 release from the official dataset landing page. | [Dataset selector](<https://epic-kitchens.github.io/>) |

## Simulation assets and robot models

These six resources provide geometry, scenes or robot descriptions. They are
counted separately from trajectory/video datasets above. A textured mesh or a
robot MJCF does not itself supply demonstrations or a trained controller.

| Resource · official source | Origin and available artifacts | Access, format and terms |
|---|---|---|
| [MuJoCo Menagerie](https://github.com/google-deepmind/mujoco_menagerie) | Curated robot/sensor models derived from third-party descriptions, with model-specific provenance and conversion notes. | MJCF, meshes and example scenes; licenses are per model. This is a model collection, not a general action-demonstration dataset. |
| [NVIDIA kitchen manipulation MJCF assets](https://huggingface.co/datasets/nvidia/PhysicalAI-Robotics-Manipulation-Objects-Kitchen-MJCF) | Publisher-provided kitchen objects and fixtures, including appliances and container models. | Category ZIPs contain self-contained MJCF, visual meshes, textures and decomposed collision meshes. The dataset card declares CC BY 4.0. |
| [Objaverse-XL](https://github.com/allenai/objaverse-xl) | Object discovery and download tooling across contributed/source collections. | Inspect original per-object licenses and metadata. Visual geometry needs metric scale, collision and physical-property preparation before robot interaction. |
| [RoboCasa object library](https://robocasa.ai/docs/build/html/assets/objects.html) | Objects sourced from Objaverse, Lightwheel and AI generation; scenes/fixtures are separate resource categories. | Use the [asset installation guide](https://robocasa.ai/docs/build/html/introduction/installation.html) and selected release notices. The [repository](https://github.com/robocasa/robocasa) distinguishes MIT code from CC BY 4.0 assets/datasets. |
| [RoboTwin-OD](https://robotwin-platform.github.io/doc/objects/) | Publisher object models and task-oriented metadata used by the RoboTwin environments. | The [asset downloader](https://github.com/RoboTwin-Platform/RoboTwin/blob/main/assets/_download.py) selects object, embodiment and background archives from its dataset host. Preserve release and third-party notices. |
| [YCB Object and Model Set](https://ycb-benchmarks.s3.amazonaws.com/index.html) | Scanned household objects, with textured meshes and separate image/point-cloud resources. | Per-object downloads include Google 16k/64k/512k scans where available. Dataset CC BY 4.0; downloader code MIT. Select the required representation and preserve attribution. |

## How simulation demonstrations are generated

| Project | Source of robot behavior | What can be reused |
|---|---|---|
| [ManiSkill](https://maniskill.readthedocs.io/en/latest/user_guide/data_collection/index.html) | Motion-planning programs, teleoperation and policy-generated rollouts. | Released demonstrations and collection scripts; use native replay when compact data omits observations. |
| [MimicGen](https://mimicgen.github.io/docs/datasets/mimicgen_corl_2023.html) | Adapts source human demonstrations to new task-reset conditions, with an environment-specific interface. | Source demonstrations and generated datasets. A new task needs its own interface/subtask information; generation is not demonstration-free. |
| [RoboCasa](https://robocasa.ai/docs/build/html/datasets/using_datasets.html) | Human demonstrations plus MimicGen augmentation. | Published human/generated data and matching task/scene splits; retain which source produced each episode. |
| [RoboTwin](https://robotwin-platform.github.io/doc/usage/collect-data.html) | Task programs and native planning; [optional expert-code generation](https://robotwin-platform.github.io/doc/usage/expert-code-gen.html) can author/refine control logic. | Pre-collected trajectories or rerun the generator under chosen configs. Record seed-search/filtering and attempted failures when evaluating collection efficiency. |

[EmbodiedGen](https://github.com/HorizonRobotics/EmbodiedGen) generates assets and
worlds from images/text; its asset output still needs robot execution to become
a demonstration. Conversion to another file format must preserve the robot,
controller, coordinate frames, gripper convention, time base and camera streams.
An ALOHA action vector does not become a Panda action vector through renaming.

## Download a selected task

These are upstream commands, run from the corresponding installed project;
check its pinned release and configure storage before downloading:

```sh
# RoboCasa: one task; its downloader supports human/MimicGen and split selection.
python -m robocasa.scripts.download_datasets --tasks PickPlaceCounterToCabinet

# RoboTwin: one task in the documented XPolicyLab release layout.
bash scripts/download_xpolicylab_data.sh adjust_bottle

# ManiSkill: one environment; replay may be needed to produce visual observations.
python -m mani_skill.utils.download_demo PickCube-v1
```

Use the linked guides for release-specific flags, replay and conversions. Keep
original downloads alongside a separately versioned processed view; retain
source hashes, collection method, embodiment and native train/evaluation split.

## Dataset hubs and format documentation

| Resource | What it helps with | Documentation |
|---|---|---|
| [LeRobot](https://huggingface.co/lerobot) | Discover robot datasets and read their cards. Formats vary by release; v3 uses Parquet, video and metadata with different sharding from v2.1. | [LeRobotDataset v3](https://huggingface.co/docs/lerobot/lerobot-dataset-v3) |
| [RLDS](https://github.com/google-research/rlds) | Understand episodic steps and metadata used by OXE and other reinforcement/imitation datasets. | [Dataset format](https://github.com/google-research/rlds#dataset-format) |
| [Minari](https://minari.farama.org/) | Find versioned offline-RL datasets, including simulated locomotion and manipulation, with Gymnasium-oriented episode handling. | [Dataset catalog and usage](https://minari.farama.org/) |

## Choosing and using data

Start with a publisher-provided sample or a single task. DROID documents a small
RLDS debugging subset; RoboNet offers a sampler; CALVIN provides a debug split.
Their linked guides give the corresponding download routes.

Before training, inspect one complete episode and establish its robot, controller,
action units and coordinate frames, camera names, timestamps and task labels.
Keep raw recordings separate from processed training views. A LeRobot v2.1
release, LeRobot v3 release, RLDS export and HDF5 trajectory each need a matching
reader; a conversion should preserve episode boundaries and source provenance.
For compact simulation data, use the matching simulator/replay pipeline to
produce required observations.

For transfer studies, split by the intended generalization axis—such as task,
scene, object or robot—and keep whole episodes together. Track success, failure
and intervention labels where actually supplied. Missing labels should remain
unknown. Check for overlap between collections such as OXE and their original
contributors before building evaluation sets.

Record the publisher, dataset revision, selected tasks/episodes, preprocessing
and applicable data terms with each experiment. Keep downloaded training data,
credentials and generated caches outside this source repository.

## Review notes

This is a directory of publisher-described resources. Official overviews,
dataset cards, download documentation and selected loader descriptions were
screened on **2026-12-02**. Dataset payloads were not downloaded, decoded or
verified end to end for this directory. The simulation/generation and asset
resources added or clarified on **2026-12-05** were checked against publisher
collection, download and format guides; this does not re-review every older row.

- **Targeted update, 2026-12-07:** publisher cards and public release metadata
  were inspected for RW-RL, its separately hosted intervention subset,
  RoboColosseum-25K and the renamed Agent as Policy simulation collection.
  Broad program-level hour counts do not establish the contents of a selected
  download. No dataset payload was downloaded or tested.
- **Access:** public documentation can describe gated data. RoboMIND and Galaxea
  require accepting their Hugging Face access conditions. Ego4D/Ego-Exo4D require
  an agreement and credentials; AMASS requires registration. Check the selected
  release for current conditions.
- **Data terms:** a software or website license does not establish dataset terms.
  License names in the tables describe the cited publisher declarations. Other
  entries require checking their dataset-specific terms; public access alone
  does not imply unrestricted reuse.
- **Release identity:** RoboMIND 2.0 is linked as its own release. AGIBOT WORLD
  2026 is not silently treated as the older Alpha/Beta datasets. Current
  RoboCasa365 documentation describes LeRobot packaging; older RoboCasa
  releases may differ.
- **Samples and collection tools:** UMI documents an example session and a
  processing pipeline. DexUMI documents sample data and links the authors' full
  collection through a separate index. Neither should be read as a guarantee
  that every demonstrated task has a verified bulk download here.
- **Robomimic and simulation:** a dataset registry, demonstration file and
  simulator asset download serve different purposes. Task availability alone
  does not establish that a compatible expert policy or rendered dataset exists.

## Contributing

Keep this directory in the single root README.

- Add a dataset with an official release page and a data/download or format link.
- State whether it contains real robot trajectories, human/handheld recordings,
  simulation demonstrations or auxiliary annotations.
- Record access gates and the actual format/version when documented. Avoid
  inferring data availability or permissions from a code repository alone.
- Check renamed releases, duplicate mirrors and collection overlap. Describe
  material changes and update the review date when sources are rechecked.
- Keep entries brief and useful; literature reviews and individual paper lists
  are outside this directory's scope.

## License

The original directory content in this repository is licensed under the
[MIT License](LICENSE). Linked datasets, software, models and other third-party
materials retain their respective publishers' licenses and access conditions.

## Licensing of original work

Original software is available under [Apache-2.0](LICENSE-APACHE); original
documentation and media are available under [CC BY 4.0](LICENSE-CONTENT).
See [LICENSING.md](LICENSING.md) for scope, existing licenses and third-party
exceptions.
