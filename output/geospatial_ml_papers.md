# Weekly Geospatial ML Papers

**Search window:** 2026-11-24 to 2026-12-01

**Sources:** arXiv and Semantic Scholar

**Total selected papers:** 10

This digest focuses on geospatial analysis, urban climate, urban planning, infrastructure, and geospatial problem-solving using ML, computer vision, LLMs, VLMs, foundation models, self-supervised learning, and related methods.

Only papers from the selected top journals, conferences, or workshops are included by default. The venue importance score is included in **My Score**.

## Top Papers

### 1. VLA$^3$: Towards Native Spatial Super-Sensing in Vision Language Action Model

**Authors:** Ziyang Liu, Jamie Tang, Yongyao Jiang, Tian Lan, Hongbin Xu, Yanzhao Yu, Sheng Chen, Peiyu He

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 59

**Venue importance score included:** 0

**arXiv ID:** 2611.40705v1

**Paper link:** http://arxiv.org/abs/2611.40705v1

**PDF link:** https://arxiv.org/pdf/2611.40705v1

**Abstract:**

Built upon remarkable advances in large language models (LLM) and vision-language models (VLM), vision-language-action (VLA) models have emerged as a central research paradigm, inheriting extensive visual-language knowledge to enhance robotic generalization. However, their reliance on pure 2D data inherently constrains spatial reasoning for the 3D physical world, leading to insufficient spatial understanding that hinders dexterous fine-grained manipulation in complex environments. Existing solutions (using raw 3D data, auxiliary geometric models, or text-based 3D reasoning data) remain constrained by data scarcity, architectural and feature misalignment, or limited transfer to real-world interaction. In this work, we present VLA$^3$, a minimally invasive VLA model that achieves native spatial supersensing. Departing from intricate architectural engineering with dedicated designs, we unlock the inherent geometric potential of a standard mixture-of-transformer VLA backbone via lightweight extensions: an understanding expert for unified multimodal perception and geometric reasoning, and an action expert for continuous robot manipulation. The model is jointly optimized under a unified single-stage multi-task paradigm with three complementary objectives: multimodal semantic understanding, metric-space dense geometric reconstruction, and continuous robotic action generation. Comprehensive experiments across three core dimensions validate the effectiveness of VLA$^3$: it obtains competitive dense reconstruction results compared to specialized geometric models, and delivers notable improvements in real-robot manipulation success rates over VLA baselines, while retaining strong general multimodal reasoning capabilities.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis. It may be useful for multimodal geospatial understanding using image-text models. It may help with cross-city, cross-region, or cross-sensor generalization.

---

### 2. HyperGPT: Toward Hyperspectral Image Understanding via Multimodal Large Language Models

**Authors:** Mingzhen Xu, Chunyao Wu, Liqing Yang, Dongchen Si, Di Wang, Haonan Guo, Bo Du

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 46

**Venue importance score included:** 0

**arXiv ID:** 2611.40521v1

**Paper link:** http://arxiv.org/abs/2611.40521v1

**PDF link:** https://arxiv.org/pdf/2611.40521v1

**Abstract:**

Multimodal large language models (MLLMs) have made substantial advances in visual understanding and natural language interaction, but they make limited use of the rich spectral information in hyperspectral imagery (HSI). Existing models cannot directly process HSI and typically rely on a three-channel input or a compressed spectral representation. Such adaptations weaken fine-grained spectral features and obscure their correspondence with spatial locations, thereby hindering accurate HSI interpretation. We introduce HyperGPT, an MLLM for HSI understanding, together with HyperInstruct (100,918 training QA pairs) and HyperBench (20,000 QA pairs). The dataset comprises 34 fine-grained task groups that assess models' abilities to interpret spectral characteristics, reason about scene semantics and spatial relationships, and infer material composition and abundance. HyperGPT treats HSIs as video data varying along the spectral-channel dimension. It models spectral variation and spatial structure through wavelength-aware spectral positional encoding, spectral-difference residual embeddings, and cross-spectral attention that preserves spatial correspondence. Experimental results show that HyperGPT outperforms existing general-purpose and remote sensing MLLMs on both HyperBench and public benchmarks. Code will be released at https://github.com/Azhenmiddleblock/HyperGPT.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis. It is directly related to remote sensing or Earth observation workflows.

---

### 3. Clay v1.5: An Open Sensor-Agnostic Earth Observation Foundation Model

**Authors:** Bruno Sánchez-Andrade Nuño, Soumya Ranjan Mohanty, D. Wiesmann, Mason Grimshaw, D. Hammer, Samuel J. Barrett, Konstantin Klemmer, A. Cohn

**Published:** 2026-11-26

**Found via:** Semantic Scholar

**My Score:** 43

**Venue importance score included:** 0

**Semantic Scholar citations:** 0

**arXiv ID:** 2611.35966

**Paper link:** https://www.semanticscholar.org/paper/4b45b1c7bcceee98348dcf984479eb329db33edc

**Abstract:**

Earth observation imagery serves environmental, climate, and humanitarian work at global scale, but turning it into actionable insights often takes specialist pipelines and large amounts of compute. Foundation models aim to provide one reusable backbone generalizing across tasks. Clay v1.5 is an open (Apache-2.0), 311M-parameter ViT-L/8 masked autoencoder for Earth observation. It is conditioned on band wavelengths and ground sample distance (GSD), so one frozen checkpoint embeds optical and SAR band combinations across resolutions. It was pretrained on 72.1M 256x256 pixel chips from seven public collections (LINZ, NAIP, Sentinel-1/2, Landsat 8/9 L1 and L2, and MODIS). The Clay project released it in November 2024 without a technical report until this one. We document the released model and its two-stage training. We evaluate the model on 43 benchmarks (0.1-300 m GSD, 2-21 bands). We take classification scores from an independent leaderboard, run Clay v1.5's segmentation through the same harness, and run the tasks the leaderboard does not cover ourselves. General RGB backbones lead on RGB scenes. Multi-temporal Sentinel models lead on seasonal crop, land-cover, and tree-genus tasks, where Clay is weakest. Clay's median score on the leaderboard's 15 classification datasets is 98% of the best model, and its median over all 43 benchmarks is 94%. With a frozen linear probe, it leads two 0.1-1 m segmentation tasks, where models with multi-scale decoders score higher. We close with four lessons from two years of use, on decoders, readout and cross-sensor alignment, dimensionality reduction, and probe choice.

**Why this may be relevant:**

It may help track foundation-model directions for Earth observation or geospatial AI. It is directly related to remote sensing or Earth observation workflows. It connects to urban tree detection, canopy mapping, or vegetation analysis.

---

### 4. SynSAR: A Scene-Scale Physics-Based SAR Simulator and Dataset for Remote Sensing

**Authors:** Jian Song, Hongruixuan Chen, Hao Zheng, Pengyu Dai, Yafei Ou, Yuzeng Chen, Songxiao Yang, Junjue Wang

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 36

**Venue importance score included:** 0

**arXiv ID:** 2611.40899v1

**Paper link:** http://arxiv.org/abs/2611.40899v1

**PDF link:** https://arxiv.org/pdf/2611.40899v1

**Abstract:**

Synthetic aperture radar (SAR) images the Earth by day and night and through clouds, but very-high-resolution (VHR) SAR analysis remains limited by scarce reliable supervision. Synthetic data offer a remedy, but SAR appearance is determined by 3D structure, acquisition geometry, and microwave scattering: optical-to-SAR translation typically models none of these explicitly, and many physics-based simulators focus on isolated targets or predefined scenes. We present SynSAR, a scene-scale physics-based SAR simulator for generating deep-learning training data. It builds procedural 3D worlds, square synthetic scenes of terrain, buildings, roads, and vegetation, and forms X-band SAR images through GPU ray tracing, explicit coherent multi-bounce returns, statistical sub-resolution scattering, and band-limited image formation. It agrees with analytic and statistical references for layover, radar cross sections, and speckle. Each world provides paired optical imagery, land cover maps, height, and validity-aware dense SAR-optical correspondences. Our dataset comprises 11,847 worlds of 154 x 154 m for land cover mapping and height estimation and 198 of 512 x 512 m for registration, with typical resolutions of 0.25-1.4 m. Trained only on SynSAR and tested on real benchmarks, five SAR-optical matchers outperform their counterparts trained on co-registered real pairs by at least 3.5 points in success rate within 10 pixels, and height models outperform cross-city real-trained baselines by 0.74-1.32 m in MAE. Adding SynSAR to limited real supervision improves all three tasks. Controlled experiments reveal how imaging mechanisms affect each task, and digital twins show that SynSAR, unlike a translation baseline, follows the real acquisition geometry. We will release the synthetic dataset and the training and evaluation code.

**Why this may be relevant:**

It is directly related to remote sensing or Earth observation workflows. It connects to urban tree detection, canopy mapping, or vegetation analysis.

---

### 5. TellusLoom: Weaving Knowledge into Synthetic Worlds for Dense Prediction in Remote Sensing

**Authors:** Jian Song, Hongruixuan Chen, Pengyu Dai, Yuzeng Chen, Yafei Ou, Weihao Xuan, Jiaqi Yang, Yiming Zhang

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 33

**Venue importance score included:** 0

**arXiv ID:** 2611.40887v1

**Paper link:** http://arxiv.org/abs/2611.40887v1

**PDF link:** https://arxiv.org/pdf/2611.40887v1

**Abstract:**

Dense prediction in very-high-resolution (VHR) optical remote sensing requires costly manual annotations. Synthetic worlds provide scalable supervision, yet indiscriminate 3D asset and rendering complexity is costly and does not alone guarantee transfer to real imagery. We introduce TellusLoom, a knowledge-driven framework that encodes domain knowledge as executable world rules--priors, conditional dependencies, and constraints--across five coupled dimensions of world design. Two independent generators, the asset-rich TellusLoom-Detailed (TL-D) and the lightweight, CPU-only TellusLoom-Mini (TL-M), generate imagery with aligned labels for land-cover mapping, height estimation, building change detection, and building instance segmentation, at approximately 9.7x and 382x the generation throughput of SynRS3D, respectively. Their equal mixture (TL-Mix) improves synthetic-only transfer over SynRS3D by 9.15 mIoU in land-cover mapping, reduces height mean absolute error (MAE) by 1.252 m, improves building-change F1 by 10.99 points, and reaches 37.11 mask AP for building instances; it also improves downstream performance when real training labels are scarce. Beyond a fixed dataset, the throughput of TL-M turns procedural generation into an extensible and controllable platform. Extensibility: when new object categories are requested, lightweight category cards generate supervision on demand within hours, without manual 3D modeling or real labels; specialists for 15 such categories exceed the per-category best training-free open-vocabulary method by 13.0 mean IoU on iSAID. Controllability: rule ablations and targeted interventions show how executable rules, texture strength, scene-composition coverage, and observation geometry shape transfer. Together, these findings favor preserving task-relevant world structure over indiscriminately scaling asset complexity. Code and datasets will be released.

**Why this may be relevant:**

It is directly related to remote sensing or Earth observation workflows.

---

### 6. Towards True Multispectral Vision-Language Models for Earth Observation

**Authors:** Filip Wolf, Blaž Rolih, Luka Čehovin Zajc

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 32

**Venue importance score included:** 0

**arXiv ID:** 2611.40970v1

**Paper link:** http://arxiv.org/abs/2611.40970v1

**PDF link:** https://arxiv.org/pdf/2611.40970v1

**Abstract:**

Vision-language models (VLMs) are highly attractive for Earth Observation (EO), where labeled data are scarce and tasks are diverse, as they allow downstream tasks to be specified in natural language. However, general-purpose VLMs such as dino.txt operate only on RGB inputs, ignoring the rich spectral information captured by EO sensors. Moreover, we show that existing multispectral (MS) EO VLMs perform no better with MS than with RGB inputs alone. To address this, we propose LEO, a multispectral EO VLM. We first train an MS visual backbone aligned with DINOv3 during pretraining, so that its MS features can be interpreted by the frozen dino.txt text encoder without any image-text alignment. We then adapt only the vision-side class projection heads on MS image-text pairs, improving zero-shot classification while preserving dense capabilities. Optionally, a patch loss derived from land-cover maps adds dense guidance, yielding LEO$_\text{LC}$. On seven MS open-vocabulary semantic segmentation and zero-shot classification datasets, LEO outperforms the best competing method trained without auxiliary semantic guidance by 7.8 points and DOFA-CLIP, the best competing method trained with it, by 3.1 points, while gaining 5.2 points from MS over RGB inputs. LEO$_\text{LC}$ further extends this lead. Code and models will be released upon acceptance.

**Why this may be relevant:**

It may be useful for multimodal geospatial understanding using image-text models. It is directly related to remote sensing or Earth observation workflows.

---

### 7. DALIO: Degeneracy-Aware, Efficient LiDAR-Inertial Odometry with Adaptive Multi-Resolution Mapping

**Authors:** Haoda Zhu, Fangcheng Zhu, Yuhao Fang, Jiale Han, Yunfan Ren, Siqi Liang, Longji Yin, Jie Mei

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 27

**Venue importance score included:** 0

**DOI:** 10.1109/TMECH.2026.3743676

**arXiv ID:** 2611.40511v1

**Paper link:** http://arxiv.org/abs/2611.40511v1

**PDF link:** https://arxiv.org/pdf/2611.40511v1

**Abstract:**

This paper presents DALIO, a novel LiDAR-inertial odometry (LIO) framework that achieves robust localization across diverse environments while significantly reducing computational complexity. Embodying a ``Computation on Demand" philosophy, DALIO introduces a degeneracy-aware batch selection module that dynamically adjusts the number of points used for scan registration based on real-time assessments of environmental constraints. Additionally, DALIO incorporates a degeneracy suppression method that filters out the influence of measurements along poorly constrained directions, thereby preventing noise in degenerate modes from corrupting the state update and improving overall estimation stability. Furthermore, DALIO employs MultiMap, an adaptive multi-resolution mapping strategy that preserves essential raw point data while selectively refining map resolution, effectively reducing memory usage and enabling accurate localization in both large-scale and small-scale settings. Extensive evaluations on public datasets, multiple UAV platforms, and resource-constrained embedded systems show that DALIO maintains competitive localization accuracy while reducing runtime by up to 68% compared with FAST-LIO2 and preserving real-time performance across diverse hardware platforms.

**Why this may be relevant:**

It may be useful for LiDAR-based tree inventory, urban structure mapping, or 3D geospatial analysis.

---

### 8. Youtu-VL 2.0: Unlocking Native Multimodal Intelligence with Modality-Aware Capacity, Routing, and Memory

**Authors:** Qinglong Zhang, Yun Liu, Yunjia Xi, Junru Lu, Lingfeng Qiao, Xinyi Dai, Qianwen Zhang, Haoyu Cao

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 23

**Venue importance score included:** 0

**arXiv ID:** 2611.40926v1

**Paper link:** http://arxiv.org/abs/2611.40926v1

**PDF link:** https://arxiv.org/pdf/2611.40926v1

**Abstract:**

We introduce Youtu-VL 2.0, a native multimodal Mixture-of-Experts architecture, and pre-train Youtu-VL2.0-32B-A4B-Base on this design. Visual features from a Qwen3-VL vision transformer enter a shared autoregressive decoder that interleaves KDA and gated DSA layers at a 3:1 ratio. The backbone pairs fixed-size recurrent states with sparsely attended, latent-compressed key-value caches, and four-stream Gated Residual connections regulate information flow across depth. To balance cross-modal fusion with modality-specific specialization, a single token-level modality label coordinates three mechanisms. Specifically, MMoE partitions always-active shared experts by modality while preserving a common routed pool, modality-aware Quantile Balancing regulates routed capacity using independent text and vision bias states without auxiliary losses, and text-selective Engram provides lexical N-gram memory while zeroing lookup residuals at visual positions. We train the model on 15.2T tokens using a multi-stage curriculum that enforces exact per-step vision-language sample quotas per data-parallel rank, scaling to a 256K context window with square-root sample-length reweighting and a warm-up transition to sparse DSA. A co-designed training stack fuses routing, shared-expert packing, and node-local memory lookups, complemented by continuous telemetry and event-triggered loss-spike attribution. Across standard text protocols, continuation-based multimodal benchmarks, and 256K long-context evaluations, Youtu-VL2.0-32B-A4B-Base achieves strong performance.

**Why this may be relevant:**

It matched the geospatial machine learning search criteria and may be worth screening.

---

### 9. SPMR: Bridging Set Prediction and Multi-Positive Recognition for Fine-Grained Object Detection in Remote Sensing Images

**Authors:** Wentao Li, Danpei Zhao, Bo Yuan, Tian Li, Zhenwei Shi

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 18

**Venue importance score included:** 0

**DOI:** 10.1109/TGRS.2026.3743901

**arXiv ID:** 2611.41003v1

**Paper link:** http://arxiv.org/abs/2611.41003v1

**PDF link:** https://arxiv.org/pdf/2611.41003v1

**Abstract:**

Fine-grained object detection (FGOD) in remote sensing requires accurate localization and fine-grained recognition under subtle visual differences. Current query-based detectors enable NMS-free inference through one-to-one set prediction, but their sparse positive supervision makes fine-grained recognition difficult. To mitigate this limitation, we propose SPMR, a framework that combines set prediction with multi-positive recognition for remote sensing FGOD. SPMR separates class-agnostic proposal generation from fine-grained recognition and applies different supervision to the two stages. The Sparse Oriented Proposal Network (SOPN) generates sparse class-agnostic oriented proposals and estimates their objectness under one-to-one set supervision. The Query-Aware Refinement Head (QARH) then performs proposal-level fine-grained recognition with quality-aware multi-positive supervision. During inference, Dual-Stage Consensus Scoring (DSCS) fuses the objectness score from SOPN with the fine-grained class score from QARH to produce final predictions without NMS. Experiments on MAR20, ShipRSImageNet, and FAIR1M show that SPMR outperforms representative NMS-free oriented detectors and remains competitive with strong two-stage FGOD methods. Specifically, SPMR obtains 85.82 AP on MAR20, 75.40 AP on ShipRSImageNet, and 52.12 AP on FAIR1M-v2.0. Code is available at: https://github.com/AIRVIC-Lab/SPMR.

**Why this may be relevant:**

It is directly related to remote sensing or Earth observation workflows.

---

### 10. ELite++: Efficient Lifelong LiDAR Mapping via Window-Based Registration and Voxel Ratio Maps

**Authors:** Geonhui Lee, Hyeonjae Gil, Ayoung Kim, Minwoo Jung

**Published:** 2026-11-30

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 15

**Venue importance score included:** 0

**arXiv ID:** 2611.40365v1

**Paper link:** http://arxiv.org/abs/2611.40365v1

**PDF link:** https://arxiv.org/pdf/2611.40365v1

**Abstract:**

Long-term LiDAR mapping requires clean and consistent static maps across repeated sessions in dynamic environments. Existing lifelong mapping pipelines combine session alignment, dynamic filtering, and map update, but repeated dense point-wise updates and candidate-dependent alignment can limit scalability. To tackle these issues, we present ELite++, an efficient extension of ELite that combines automatic window-based registration, aligned-session dynamic object removal, and compact Voxel Ratio Map integration. ELite++ removes transient objects while preserving static structures through hit-exposure voxel stability, local ground protection, and structure-aware refinement. Experiments on diverse LiDAR datasets show improved dynamic object removal over existing DOR methods, preserved multi-session alignment quality, and runtime reduced to 11% of the original pipeline.

**Why this may be relevant:**

It may be useful for LiDAR-based tree inventory, urban structure mapping, or 3D geospatial analysis.

---

