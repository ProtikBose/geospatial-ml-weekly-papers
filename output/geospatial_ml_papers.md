# Weekly Geospatial ML Papers

**Search window:** 2026-11-17 to 2026-11-24

**Sources:** arXiv and Semantic Scholar

**Total selected papers:** 10

This digest focuses on geospatial analysis, urban climate, urban planning, infrastructure, and geospatial problem-solving using ML, computer vision, LLMs, VLMs, foundation models, self-supervised learning, and related methods.

Only papers from the selected top journals, conferences, or workshops are included by default. The venue importance score is included in **My Score**.

## Top Papers

### 1. Recurrent Point Transformer via Test-Time Training

**Authors:** Wentao Zhou, Xuweiyi Chen, Charles Saunders, Aruni RoyChowdhury, Zezhou Cheng

**Published:** 2026-11-21

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 39

**Venue importance score included:** 0

**arXiv ID:** 2611.29059v1

**Paper link:** http://arxiv.org/abs/2611.29059v1

**PDF link:** https://arxiv.org/pdf/2611.29059v1

**Abstract:**

Real-world point clouds are not naturally bounded: 3D scans grow as sensors move through rooms, LiDAR surveys extend across forest plots, and 4D captures can span thousands of frames. Yet most point-cloud encoders are designed for fixed-size inputs, forcing inference-time cropping or tiling that loses long-range context and requires ad-hoc output stitching. We formulate arbitrary-extent point-cloud segmentation as recurrent sequence-of-chunks processing and introduce PoinTTT, a recurrent point-cloud encoder built on Point Transformer V3 (PTv3). PoinTTT augments PTv3 with residual Large Chunk Test-Time Training (LaCT) layers in both the encoder and decoder. Each LaCT layer maintains compact fast weights as recurrent state: tokens from each chunk update the fast weights, which are then applied to produce chunk features and passed to the next chunk. This design allows PoinTTT to train on fixed-size chunks while processing scenes of arbitrary spatial or temporal extent, with activation memory bounded by the chunk size. A pilot study on ScanNet and nuScenes shows that recurrent TTT improves segmentation over PTv3 baselines. On FOR-instanceV2, PoinTTT achieves state-of-the-art forest semantic segmentation of 87.9 mIoU with nearly constant memory. On HOI4D, online full-sequence recurrent inference carries state across clips rather than resetting at benchmark boundaries, reaching 42.6 mIoU; a matched full-sequence Mamba control reaches approximately 39.9. These results suggest that test-time training is a practical primitive for scalable spatial and temporal point-cloud understanding.

**Why this may be relevant:**

It may be useful for LiDAR-based tree inventory, urban structure mapping, or 3D geospatial analysis.

---

### 2. Unleashing the Value of Raw Point Clouds for 3D Understanding with LLMs

**Authors:** Tailai Chen, Jiawei Yu, Yiming Cheng, Ping Nie, Yongyong Chen, Tao Zhou, Zheng Zhu, Ming Li

**Published:** 2026-11-22

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 37

**Venue importance score included:** 0

**arXiv ID:** 2611.29194v1

**Paper link:** http://arxiv.org/abs/2611.29194v1

**PDF link:** https://arxiv.org/pdf/2611.29194v1

**Abstract:**

Standard 3D point cloud language models typically rely on pretrained point encoders to extract 3D features and project them into representations processable by large language models (LLMs). However, these encoders are often originally optimized for pre-defined tasks, resulting in a representation bottleneck that may lead to a substantial mismatch with downstream 3D understanding. Moreover, existing models largely follow a single pass closed-book generation, limiting their ability to actively inspect task-relevant 3D regions or retrieve necessary external knowledge. In this work, we present PointTool, an encoder-free and tool-augmented framework for 3D reasoning. PointTool introduces Alignment-Free Patch Tokenization (AFPT) to locally aggregate raw point clouds while preserving fine-grained geometric structure, and Decoupled Point-Text LoRA (DPL) to facilitate global aggregation and 3D knowledge internalization within a frozen LLM. Building upon these designs, Program-Supervised Tool Reasoning (PSTR) enables the model to explicitly operate on raw 3D data and external resources through executable tools, supporting interactive 3D reasoning grounded in spatial evidence. We further introduce PointCloud-TR, a benchmark comprising 13K 3D objects, 39.8K questions, and 35.6K tool trajectories to facilitate training and evaluation of complex 3D reasoning. Experiments demonstrate that PointTool achieves strong performance on both standard and complex 3D understanding tasks, validating the effectiveness of the proposed framework.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis. It may be useful for LiDAR-based tree inventory, urban structure mapping, or 3D geospatial analysis.

---

### 3. A Bayesian Mechanistic Model of Spatiotemporal Dynamics in Invasive Tree Species

**Authors:** Jiaqi Chen, Huijing Du, Yawen Guan

**Published:** 2026-11-21

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 35

**Venue importance score included:** 0

**arXiv ID:** 2611.28432v1

**Paper link:** http://arxiv.org/abs/2611.28432v1

**PDF link:** https://arxiv.org/pdf/2611.28432v1

**Abstract:**

Modeling the spatiotemporal dynamics of invasive species requires frameworks that represent spread and growth mechanisms explicitly while accommodating the distributional features of ecological data. We propose a Bayesian mechanistic framework for invasive tree cover that combines an ecological diffusion--logistic growth partial differential equation (PDE) with a zero-inflated binomial observation model. The diffusion and growth coefficients are modeled as functions of environmental covariates, enabling direct inference on the ecological processes driving encroachment, and the zero-inflation component separates structural absence from low observed cover. To enable scalable Bayesian inference on satellite-resolution grids, we derive a homogenized equation for ecological diffusion with spatially varying diffusion and growth coefficients, which reduces computation while preserving large-scale spatial structure. Applied to satellite-derived tree cover in a subregion of the Nebraska Sandhills, where eastern redcedar is encroaching on grassland, the model indicates that elevation is strongly associated with where tree cover accumulates but only weakly with its local growth rate, whereas distance to the nearest stream is associated with both. Compared with a generalized additive model, a spatial hierarchical model fitted via INLA, and a regression tree, the proposed method directly estimates these processes as interpretable functions of environmental covariates and gives the best-calibrated predictive uncertainty.

**Why this may be relevant:**

It is directly related to remote sensing or Earth observation workflows. It connects to urban tree detection, canopy mapping, or vegetation analysis.

---

### 4. VeriLadder: A Multi-Agent Specification Refinement System for Tool-Verified Verilog Datasets

**Authors:** Saeid Rajabi, Chengmo Yang, Satwik Patnaik

**Published:** 2026-11-21

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 26

**Venue importance score included:** 0

**arXiv ID:** 2611.28617v1

**Paper link:** http://arxiv.org/abs/2611.28617v1

**PDF link:** https://arxiv.org/pdf/2611.28617v1

**Abstract:**

Training data is a bottleneck in AI, especially for large language models (LLMs) that write Verilog, because register-transfer-level (RTL) code is rarely published and existing datasets mostly check code for syntax, not instruction correctness. This paper presents VeriLadder, a five-level Verilog dataset, and the multi-agent framework that builds it, in which LLM agents write and revise specifications, and EDA tools (a synthesizer and a formal equivalence checker) decide what is accepted. Its levels follow an engineer's checks. Level 1 labels designs from two large Verilog corpora, namely RTLCoder and PyraNet, with synthesis results, failure causes, critical warnings and post-synthesis metrics. 28% of RTLCoder designs fail synthesis and are kept as negatives. Level 2 grades each instruction on four specification qualities, and low grades predict failed rebuilds. Level 3 rewrites each instruction into a refined specification and accepts it only if an LLM from another model family, reading only that specification, writes a circuit formally equivalent to the original. This raises the share of rebuildable designs from 26.1% to 78.2%, keeping every failed specification with its counterexample. Levels 4 and 5 add verified paraphrases and one-fact variants, hard negatives that differ only in one behavior from the verified design. VeriLadder labels the synthesizability of 716,627 designs and, from RTLCoder, provides 11,247 refined specifications, 32,393 paraphrases and 8,397 one-fact variants. Fine-tuning Qwen2.5-Coder-7B-Instruct on VeriLadder raises functional pass@1 from 31.7% to 50.0% on VerilogEval v2 and from 35.0% to 45.2% on RTLLM v2. The dataset and fine-tuned models are publicly available.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis.

---

### 5. When to Test, Repair, or Regenerate: Decision-Guided Efficient RTL Generation

**Authors:** Feiyang Pan, Shenghe Zheng, Pengfei Xiao, Chunyan Yin, Guangbin Dou

**Published:** 2026-11-21

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 26

**Venue importance score included:** 0

**arXiv ID:** 2611.28667v1

**Paper link:** http://arxiv.org/abs/2611.28667v1

**PDF link:** https://arxiv.org/pdf/2611.28667v1

**Abstract:**

Large language models (LLMs) can generate register-transfer-level (RTL) designs from natural-language specifications. To improve functional correctness, many RTL agents use simulation feedback to guide refinement. However, without a reference testbench, generating one for every initial implementation incurs inference cost even when the RTL is correct. We therefore introduce an adaptive harness that uses a specialized decision model to orchestrate testing, refinement, and candidate selection. It accepts high-scoring initial implementations and generates testbenches for the rest. When further search is needed, the initial score guides repair--regeneration allocation, while defect rankings and simulation feedback guide repair. For final selection, the harness prioritizes test-passing candidates and ranks them using decision-model scores. Across three benchmarks, the harness with DeepSeek improves mean Pass@1 by 5.4--7.1 percentage points over initial implementations and reduces aggregate estimated inference cost by 11.0--14.3% relative to a testbench-guided repair baseline with the same candidate cap.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis.

---

### 6. SatMend: LLM Agents for Automated Software Repair in Satellite Constellations with Intermittent Ground Contact

**Authors:** Pengcheng Luo, Zenghui Zhang, Genke Yang, Jian Chu

**Published:** 2026-11-22

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 26

**Venue importance score included:** 0

**arXiv ID:** 2611.29227v1

**Paper link:** http://arxiv.org/abs/2611.29227v1

**PDF link:** https://arxiv.org/pdf/2611.29227v1

**Abstract:**

Satellite constellations rely on onboard software to sustain services across cooperating spacecraft. Maintaining this software requires handling related component versions and different failure causes while delivering repairs through intermittent ground contact. Automated software repair in satellite constellations remains underexplored, particularly the coordination of repairs across related versions with verified onboard recovery under intermittent ground contact. To address this gap, we propose SatMend, a software repair method driven by ground-based large language model (LLM) agents. SatMend organizes related versions into persistent sessions to retain diagnostic context and combines source and runtime evidence to select code repair or state recovery actions. It validates each version separately and submits ready candidates during continued repair, allowing ground preparation to overlap with onboard delivery and verification. Experimental results show that across configurations with 16 to 64 satellites, SatMend restores 192 of 224 faulty applications within 600 s, compared with 40 for SWE-agent, 77 for Agentless, 124 for RepairAgent, and 115 for SWE-Search. These results demonstrate SatMend's effectiveness in restoring applications and supporting service continuity in satellite constellations with intermittent ground contact.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis. It is directly related to remote sensing or Earth observation workflows.

---

### 7. Tenlai-TTS 2.0: Continuous-Representation LLM-Based TTS System with End-to-End Training

**Authors:** Changfeng Gao, Yong Ren, Jun Yuan, Zhengkun Tian, Ye Bai, Zhao You, Shidong Shang

**Published:** 2026-11-22

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 26

**Venue importance score included:** 0

**arXiv ID:** 2611.29226v1

**Paper link:** http://arxiv.org/abs/2611.29226v1

**PDF link:** https://arxiv.org/pdf/2611.29226v1

**Abstract:**

Autoregressive text-to-speech (TTS) with continuous speech latents avoids quantization-induced information loss, but typically relies on a latent space that is learned separately and then frozen before language-model training. Such a space must satisfy two competing requirements: it must retain enough acoustic detail for high-fidelity reconstruction, yet be sufficiently structured and regularized to support autoregressive prediction by a language model. We present Tenlai-TTS 2.0, which learns continuous speech representations through end-to-end training to balance acoustic detail with autoregressive predictability. The model comprises a speech encoder with a capacity-controlled Gaussian bottleneck, a large language model (LLM) with an autoregressive diffusion transformer (AR-DiT) head, a flow-matching (FM) mel-spectrogram decoder, and a multi-task recognition model (RM). With energy normalization and fixed-variance Gaussian noise, the bottleneck has a closed-form upper bound on its information rate. Through joint optimization with reconstruction, recognition, and next-patch prediction objectives, we learn continuous speech representations that suit all three tasks and train the LLM and AR-DiT for autoregressive generation. The LLM and AR-DiT are further optimized using differentiable reconstruction and recognition feedback on their predicted latents through the FM decoder and RM. On Seed-TTS-eval, this feedback-based optimization reduces character error rate (CER) from 0.82% to 0.74% on test-zh and from 8.32% to 7.08% on test-hard-zh, and word error rate (WER) from 1.32% to 1.27% on test-en, compared with joint training alone. Subsequent reinforcement learning further reduces CER to 6.29% on test-hard-zh and WER to 1.08% on test-en, with speaker similarity scores of 0.811, 0.766, and 0.784 on test-zh, test-en, and test-hard-zh, respectively.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis.

---

### 8. A Hybrid Multi-Goal Path Planning Framework for Powered Wheelchairs in Dynamic Environments: From Simulation to Real-World Validation

**Authors:** Damla Leblebicioğlu, Ege Özgül, Taşkın Padır

**Published:** 2026-11-20

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 26

**Venue importance score included:** 0

**arXiv ID:** 2611.28394v1

**Paper link:** http://arxiv.org/abs/2611.28394v1

**PDF link:** https://arxiv.org/pdf/2611.28394v1

**Abstract:**

Autonomous powered wheelchairs (PWs) operating in human-centered environments must combine efficient multi-destination path planning with continuous collision avoidance strategies in the presence of static and dynamic obstacles. This study presents a hybrid framework integrating Traveling Salesman Problem (TSP)-based global task ordering, Potential-Field (PF) guidance, and local Rapidly-exploring Random Tree (RRT) and A-star (A*) planners. PF guidance transfers global path information to local planners, helping the robot stay aligned with the global path during obstacle avoidance. Local planning is enhanced with direction-aware, extended-neighborhood A* or RRT using environment-aware sampling and two-step extension. The TSP-PF-RRT and TSP-PF-A* methods are evaluated in normal, crowded, and extra-crowded simulation environments using point-based and elliptical robot models. The elliptical model accounts for platform dimensions during collision avoidance phase. Hardware tests on the physical PW use motion capture (MoCap) for ground-truth measurements, while outside-MoCap experiments rely on onboard LiDAR and RGB-D sensing. Results show that incorporating the wheelchair geometry changes the observed collision behavior, yielding comparable collision avoidance performance between the two hybrid planners under the elliptical model.

**Why this may be relevant:**

It may be useful for LiDAR-based tree inventory, urban structure mapping, or 3D geospatial analysis. It connects to urban tree detection, canopy mapping, or vegetation analysis.

---

### 9. Projecting Beauty: Transferring Image Aesthetic Analysis onto 3D Heritage and Urban Scenes

**Authors:** Sophia Kovalenko, Alexander M. Rusnak, Vittoria Meroni, Yasmine Kroknes-Gomez, Frédéric Kaplan

**Published:** 2026-11-21

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 25

**Venue importance score included:** 0

**arXiv ID:** 2611.29071v1

**Paper link:** http://arxiv.org/abs/2611.29071v1

**PDF link:** https://arxiv.org/pdf/2611.29071v1

**Abstract:**

Judgments about the beauty of buildings and streets inform architectural design, urban planning, and heritage conservation, yet increasingly rely on scanned 3D models over material fabric. Automatic aesthetic assessment remains largely confined to 2D photographs. We ask what survives when image aesthetic assessment crosses this dimensional gap to produce dense, per-point aesthetic descriptions of heritage and urban point clouds. We examine three routes that sidestep costly, and sometimes ethically dubious, human labeling at scale: (1) lifting scalar scores from image aesthetic models (NIMA, SAAN) onto geometry; (2) training Aesthetic Visual Analysis (AVA) regression heads on frozen vision backbones (DINOv3, TIPS, SigLIP2, PE, RADSeg) or, in a 3D-native variant, a generalist point encoder on feed-forward AVA reconstructions; and (3) querying lifted vision-language features with a natural-language aesthetic label, taking similarity as a score. The two supervised routes transfer poorly: heads fitting AVA in-domain produce architectural class profiles that neither reproduce one another nor track other signals, while the 3D-native probe stays near chance due to reconstruction geometry quality. Text querying is markedly more coherent. Projecting out the class-text direction from point features raises mean cross-model agreement on architectural part profiles from +0.035 to +0.352, and from +0.113 to +0.293 per point; the four backbones passing a semantic sanity check correlate at 0.31-0.73, while the failing one remains an outlier. Since model agreement is not agreement with human aesthetic perception, we detail a part-aware rating protocol to clarify where human and automatic ratings disagree. We provide a reproducible transfer protocol, an account of which pseudo-labeling routes carry signal, and dense aesthetic pseudo-labels meant as hypotheses rather than ground truth.

**Why this may be relevant:**

It may be useful for LiDAR-based tree inventory, urban structure mapping, or 3D geospatial analysis. It connects to urban tree detection, canopy mapping, or vegetation analysis. It is related to urban planning, infrastructure, or built-environment analysis.

---

### 10. MQCODet: Modality Quality-Guided Collaborative Optimization for UAV-Based RGB-T Tiny Pedestrian Detection

**Authors:** Hui Li, Jianbo Ma, Hui Luo, Guanglin Qi, Zhixing Wang, Haorui Zuo, Jianlin Zhang

**Published:** 2026-11-21

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 23

**Venue importance score included:** 0

**arXiv ID:** 2611.28850v1

**Paper link:** http://arxiv.org/abs/2611.28850v1

**PDF link:** https://arxiv.org/pdf/2611.28850v1

**Abstract:**

Unmanned aerial vehicle (UAV)-based RGB-thermal (RGB-T) remote sensing provides complementary visual and thermal information for pedestrian perception under complex aerial observation conditions. However, detecting tiny pedestrians in UAV-based RGB-T imagery remains challenging due to cross-modal spatial heterogeneity, manifested as modality quality imbalance and spatial position misalignment. Existing RGB-T detectors primarily address these challenges at the feature fusion stage, without establishing an effective coupling between feature fusion and object localization, potentially resulting in suboptimal detection performance. To address this limitation, we introduce a Modality Quality-Guided Collaborative Optimization Detector (MQCODet), which extends modality quality from a fusion prior to a localization supervision cue. Specifically, we propose a Dynamic Calibration and Region-Aware Fusion (DCRF) module that progressively refines cross-modal spatial alignment and performs region-aware fusion to generate reliable multi-scale features and a scene-level modality quality prior. We further design an Efficient Contextual Interaction (ECI) encoder to enhance multi-scale feature interaction while preserving fine-grained spatial details. Moreover, we propose a Modality-Aware Adaptive (MAA) loss that incorporates the modality prior and object scale to adaptively balance spatial consistency and geometric similarity for localization supervision. Extensive experiments demonstrate that MQCODet surpasses state-of-the-art methods on two UAV-based RGB-T tiny pedestrian detection benchmarks while achieving real-time inference on the edge platform.

**Why this may be relevant:**

It is directly related to remote sensing or Earth observation workflows. It may connect to pedestrian infrastructure, road extraction, transportation infrastructure, or walkability mapping.

---

