# Weekly Geospatial ML Papers

**Search window:** 2026-12-01 to 2026-12-08

**Sources:** arXiv and Semantic Scholar

**Total selected papers:** 10

This digest focuses on geospatial analysis, urban climate, urban planning, infrastructure, and geospatial problem-solving using ML, computer vision, LLMs, VLMs, foundation models, self-supervised learning, and related methods.

Only papers from the selected top journals, conferences, or workshops are included by default. The venue importance score is included in **My Score**.

## Top Papers

### 1. Optimization and Transferability of city-wide Urban Tree Detection and Segmentation based on open VHR Remote Sensing Data

**Authors:** C. Rempfer, T. Leichtle, C. Beck, Andrea Sofía García de León, M. Wurm, J. Friesen, T. Ullmann, T. Kraus

**Published:** 2026-12-03

**Venue:** The International Archives of the Photogrammetry, Remote Sensing and Spatial Information Sciences

**Found via:** Semantic Scholar

**My Score:** 98

**Venue importance score included:** 10

**Semantic Scholar citations:** 1

**DOI:** 10.5194/isprs-archives-l-m-1-2026-469-2026

**Paper link:** https://www.semanticscholar.org/paper/597f2db29ea9329f80fc95030d309938a746d5ce

**PDF link:** https://isprs-archives.copernicus.org/articles/L-M-1-2026/469/2026/isprs-archives-L-M-1-2026-469-2026.pdf

**Abstract:**

Accurate and area-wide knowledge of urban tree populations is critical for climate change adaptation and urban climate modelling, yet comprehensive datasets are often unavailable. This study demonstrates a city-wide approach using freely available very high-resolution (VHR) remote sensing data to detect urban trees and delineate their crowns for a complete inventory.The approach combines individual tree detection (via Local Maximum filtering) and crown segmentation (using Marker-Controlled Watershed Segmentation) for two pilot cities in Germany: Augsburg (primary) and Wuerzburg (transferability test). Hyperparameters for the creation of a canopy height model (CHM; pre-processing) and the Local Maximum filter were optimized via grid search in two representative areas—a park and a street network—and validated against official tree cadastres. To overcome artifacts in the delineation of tree crowns towering building roofs, an additional input dataset – open available airborne LiDAR point clouds are added to the workflow to refine the local maxima searches.In Augsburg, tree detection with optimized hyperparameters achieved an F1-Score of 0.77 in both test areas (compared to 0.28 for parks and no detections for streets with default settings). Applying the optimized workflow without further adjustments to Wuerzburg yielded similar results: 0.80/0.82 for parks/streets F1-Score (optimized parameters) compared to 0.46 (default settings) for parks and 0.35 for the street area. The findings confirm the method’s transferability to other cities with comparable data availability, offering a scalable, low-cost solution for providing a geoinformation layer to support urban climate resilience planning.

**Why this may be relevant:**

It appears in one of the selected top journals, conferences, or workshops. It is directly related to remote sensing or Earth observation workflows. It may be useful for LiDAR-based tree inventory, urban structure mapping, or 3D geospatial analysis. It connects to urban tree detection, canopy mapping, or vegetation analysis. It is relevant to urban climate and heat-resilience research.

---

### 2. HeteroMix: A Metadata-Conditioned Mixture-of-Experts Foundation Model for Heterogeneous Earth Observation

**Authors:** Jin Sun, Xue Wang, Chao Niu, Ren-Jie Ji, Xi-Kang Yue, Jing-Yi Feng, Yu-Qing Pan, Kun Tan

**Published:** 2026-12-02

**Found via:** Semantic Scholar

**My Score:** 55

**Venue importance score included:** 0

**Semantic Scholar citations:** 0

**arXiv ID:** 2612.03257

**Paper link:** https://www.semanticscholar.org/paper/2c4f3c754484b2999e6188625ff97b93b2d58110

**Abstract:**

Earth observation (EO) data span multiple modalities and exhibit substantial heterogeneity in spatial resolution, spectral characteristics, and temporal coverage, making it challenging for existing foundation models to capture both shared cross-modal patterns and modality-specific characteristics. To address this challenge, this work introduces HeteroST-100M, a large-scale spatiotemporal pretraining dataset comprising approximately 100 million image patches. It integrates spatially aligned observations from eight distinct EO data sources across seven spatial resolution levels, ranging from 0.5 to 30 m, with diverse temporal sampling patterns and product types. Building on this dataset, HeteroMix is proposed as a metadata-conditioned mixture-of-experts framework that leverages physical observation descriptors to dynamically adapt tokenization and expert routing within a shared encoder. This design facilitates cross-modal knowledge sharing while preserving modality-specific characteristics. We pretrain HeteroMix with multimodal masked reconstruction, enabling its unified Transformer encoder to learn sensor-agnostic representations that generalize to both seen and unseen sensor configurations. Experiments on PANGAEA show that HeteroMix outperforms larger state-of-the-art models while requiring substantially fewer computational resources. The dataset, pre-trained model weights, and code are available at https://github.com/jinsun1999/HeteroMix.

**Why this may be relevant:**

It may help track foundation-model directions for Earth observation or geospatial AI. It is directly related to remote sensing or Earth observation workflows.

---

### 3. A Contact-Force-Informed Benchmark for Manipulation Relationship Detection in Cluttered Tabletop Scenes

**Authors:** Yucen Peng, Xibo Ke, Guanpeng Long, Weibang Bai

**Published:** 2026-12-07

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 32

**Venue importance score included:** 0

**arXiv ID:** 2612.10335v1

**Paper link:** http://arxiv.org/abs/2612.10335v1

**PDF link:** https://arxiv.org/pdf/2612.10335v1

**Abstract:**

Safe object retrieval from dense tabletop clutter requires robots to reason not only about feasible grasps, but also about how removing one object may affect the stability of surrounding objects. Existing manipulation datasets mainly focus on object detection or grasp pose estimation, while providing limited supervision for physics-grounded manipulation relationships in cluttered scenes. Thus, we introduce ManipRelaD, a contact-force-informed benchmark comprising a dataset, a baseline method, and an evaluation protocol for manipulation relationship detection in cluttered tabletop environments. The constructed dataset contains 3,036 cluttered tabletop scenes, each with multi-view RGB-D observations, instance segmentation masks, 6D object poses, and a manipulation relationship graph (MRG) derived from inter-object contact force information in the simulator. The proposed geometry-aware MRG detection baseline method contains two stages. Stage-1 performs RGB-D object detection using DFormerV2-S and Deformable DETR, while Stage-2 uses the predicted bounding boxes to crop object point clouds, encodes them with PointNet++, and detects MRG edges by aggregating multi-level relation features from a geometry-aware Transformer. Based on the adopted evaluation protocol, the proposed baseline method achieves a detection mAP@0.5 of 90.00\% and an F1 score of 26.37\%, outperforming all other evaluated methods on these two metrics.

**Why this may be relevant:**

It may be useful for LiDAR-based tree inventory, urban structure mapping, or 3D geospatial analysis.

---

### 4. SiliconCoder: Learning to Code Professionally across the Semiconductor Design Flow

**Authors:** Hongcheng Gao, Yipeng Wei, Hongda Li, Xinyi Zhou, Jianwei Wen, Yi Li, Shuo Sun, Yu Lei

**Published:** 2026-12-06

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 32

**Venue importance score included:** 0

**arXiv ID:** 2612.09384v1

**Paper link:** http://arxiv.org/abs/2612.09384v1

**PDF link:** https://arxiv.org/pdf/2612.09384v1

**Abstract:**

Large language models (LLMs) are adept at generating general-purpose code but struggle in semiconductor engineering, where programs must follow the interfaces and conventions of specific industrial software, and such code is scarce in general training data. We present SiliconCoder, a 27B code LLM for semiconductor engineering that improves domain coding ability through a knowledge-tree-driven data flywheel and two-stage training. The flywheel maps industrial workflow stages to software packages and organizes each package's functions into a knowledge tree. Model performance on held-out tree-anchored tasks identifies evolving knowledge and capability gaps, guiding multiple rounds of targeted data collection and synthesis of automatically verifiable coding tasks with ground-truth answers. We first distill verified teacher responses, then train on the model's own verified responses once distillation gains plateau. When all samples for a task fail verification, its ground-truth answer guides error diagnosis and repair, yielding verified repair trajectories for training. Across 10 coding benchmarks spanning register-transfer-level (RTL) design, VHDL, Python hardware description languages (HDLs), SPICE netlists, and design-rule scripting, SiliconCoder scores higher than its base model on every benchmark, averaging 70.93% versus 52.47% while generating 37.2% fewer output tokens on average. With about 100$\times$ fewer parameters, it performs on par with its 2.8T-parameter distillation teacher Kimi K3 and beats it on five benchmarks, and outperforms Gemini 3.0 Flash and Claude Sonnet 5.0.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis. It connects to urban tree detection, canopy mapping, or vegetation analysis.

---

### 5. GeoScaleSeg: Scale-Consistent Instruction-Driven Segmentation for Remote Sensing

**Authors:** Dongchen Si, Di Wang, Mingzhen Xu, Erzhong Gao, Jing Zhang, Bo Du

**Published:** 2026-12-06

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 22

**Venue importance score included:** 0

**arXiv ID:** 2612.09637v1

**Paper link:** http://arxiv.org/abs/2612.09637v1

**PDF link:** https://arxiv.org/pdf/2612.09637v1

**Abstract:**

Remote sensing (RS) imagery exhibits wide-ranging ground sampling distances (GSDs), leading to drastic differences in object scales and spatial details. However, existing instruction-driven segmentation models largely overlook GSD variations, limiting their cross-resolution localization and boundary delineation capabilities. To bridge this gap, we introduce GeoScaleSeg-1M, the first million-scale multi-GSD instruction segmentation dataset curated via an automated mask-filtering and reasoning-guided generation pipeline. Spanning GSDs from 0.05m to 153m, GeoScaleSeg-1M contains 768K images, 50 categories, 2.24M mask instances, and 1M image-mask-instruction triplets, alongside GeoScaleSeg-Bench for holistic cross-scale evaluation. Furthermore, we propose GeoScaleSeg, a scale-aware vision-language model employing a dual-branch teacher-student training paradigm with single-branch inference. To align cross-scale representations, GeoScaleSeg incorporates Hierarchical Region-Balanced Spatial Consistency (HRSC) to stabilize macro-level backbone features for small and multi-scale targets, and Semantic-Conditioned Affinity Distillation (SCAD) to preserve micro-level boundary structures within the pixel decoder. Extensive experiments show that GeoScaleSeg achieves state-of-the-art performance on GeoScaleSeg-Bench and demonstrates strong zero-shot and multi-task generalization. Codes will be available at https://github.com/Dongtcs/GeoScaleSeg.

**Why this may be relevant:**

It is directly related to remote sensing or Earth observation workflows. It may help with cross-city, cross-region, or cross-sensor generalization.

---

### 6. AI Token Economics: A Cross-Layer Cost Model for LLM Inference on GPU, Optical, and CXL Memory Infrastructure

**Authors:** Guang, Yuan, Qisheng, Yang

**Published:** 2026-12-07

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 21

**Venue importance score included:** 0

**arXiv ID:** 2612.10291v1

**Paper link:** http://arxiv.org/abs/2612.10291v1

**PDF link:** https://arxiv.org/pdf/2612.10291v1

**Abstract:**

Investment in AI serving infrastructure is justified by two outcomes: the productivity generative AI adds to the economy and the return the infrastructure earns. Both depend on the token price, which over time must at least cover the cost of producing a token. We model that cost for large language model inference. Our cross-layer analytical model expresses the architecture, system, and hardware layers in one set of step-time, throughput, and cost equations, and derives cost per token from annuitized capital, operating expense, and utilization. Built from DeepSeek's published data, it reproduces the throughput per GPU and cost per token of the DeepSeek-V3/R1 production deployment within about 7%. Against fourteen results from ten other papers, it closely reproduces the KV-quantization, MLA throughput, and CXL latency results and deviates more where a gain depends on the paper's own baseline. On this GPU baseline, we add an optical processing unit (OPU), a Compute Express Link (CXL) memory pool, and processing-near-memory (PNM), and sweep their design parameters and the cost inputs. Three findings emerge. First, cost per token is capital-intensive and falls mainly through fuller use of installed capacity: utilization, GPU price, and service life matter as much as most hardware levers, and the largest savings come from concurrency, prefix caching, and sizing prefill to demand. Second, each extension is cost-effective only where it relieves the binding term, which the workload's context length and concurrency determine: the OPU on prefill compute, the CXL memory pool on prefix-cache capacity, and PNM on decode bandwidth when decode reads selected KV pages from the pool. Third, each saving holds only up to a device threshold: the OPU's circuit efficiency, the pool's memory price, and the memory bandwidth available to the PNM processor.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis. It is related to urban planning, infrastructure, or built-environment analysis.

---

### 7. Fly Parcels to Remove Truck Stops: Designing Urban Drone Delivery

**Authors:** Qi Liu, Jue Zhou, Dingshan Sun, Yiming Bie, Wanjing Ma

**Published:** 2026-12-06

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 19

**Venue importance score included:** 0

**arXiv ID:** 2612.09382v1

**Paper link:** http://arxiv.org/abs/2612.09382v1

**PDF link:** https://arxiv.org/pdf/2612.09382v1

**Abstract:**

Drone delivery offers an additional option for urban logistics, but its economic value depends on which truck deliveries it replaces and how the hub network is designed. We develop a continuous-approximation model that jointly selects hub density and service radii to minimize total truck--drone delivery cost. The model yields the principle \emph{fly parcels to remove truck stops}: addresses whose parcels can all be delivered by drone receive at least as much coverage as those that still require trucks, and their service radius does not increase with the number of flights needed to eliminate the stop. An inverse parcel-count rule characterizes the optimal radii; a simpler two-radius rule retains the distinction between addresses whose truck visits can and cannot be eliminated. Under stated conditions, the optimal hub density brings the longest radius to the edge of each hub's modeled service area, while other address classes remain selectively served. We reveals a ``cherry-picking'' effect: an increasing share of drone-delivered parcels goes to clearable addresses with fewer parcels. This greater selectivity can reduce total delivery cost while supporting lower hub density and larger service areas. Tests combine synthetic routing, Amazon delivery-route replays, and simulations on six cities' street networks. On 3,052 Amazon routes, with truck labor at 45~USD/h, eight drones per operator, and hubs costing 50~USD/day, the inverse and two-radius rules save 2.35\% and 2.01\% of total truck-only cost, respectively, compared with 0.31\% for a common service radius. Serving all eligible parcels by drone increases cost by 5.47\%. Keeping service radii fixed at values planned from historical delivery data achieves nearly the same cost savings as re-optimizing them each day. The rules therefore support both hub-network planning and daily decisions about which parcels to deliver by drone.

**Why this may be relevant:**

It connects to urban tree detection, canopy mapping, or vegetation analysis.

---

### 8. GeoCRC: Regionally Risk-controlled Spatial Decision Making for Disaster Management

**Authors:** Xiayin Lou, Ying Jin, Peng Luo

**Published:** 2026-12-04

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 18

**Venue importance score included:** 0

**arXiv ID:** 2612.08360v1

**Paper link:** http://arxiv.org/abs/2612.08360v1

**PDF link:** https://arxiv.org/pdf/2612.08360v1

**Abstract:**

Disaster management relies on high-stakes decisions, such as when to warn, where to send crews and what to inspect first. GeoAI models increasingly inform these decisions, but their predictions remain uncertain, and this uncertainty varies across space. Decisions taken from them can fail, and accuracy alone does not show how often or where. We propose geospatial conformal risk control (GeoCRC), a model-agnostic framework that keeps the risk of such decisions, their expected loss, within a tolerance set by decision makers, in each region. From each region's past events, GeoCRC chooses the least cautious setting that meets the tolerance, reports its cost and defers to experts where they are too few. We illustrate GeoCRC with flood alerts, wildfire flags and post-earthquake intensity estimates in North America. One calibration for the whole territory met its tolerance on average but left whole regions exposed. In the worst regions, 69% of floods went unwarned, 36% of large fires unflagged and 32% of felt-report places underestimated. GeoCRC left no region significantly above its tolerance and, at equal protection of the worst region, needed fewer flood alert days (18 instead of 71 per basin-year). Imperfect GeoAI models can support trustworthy decisions, a step towards decision-centred GeoAI.

**Why this may be relevant:**

It matched the geospatial machine learning search criteria and may be worth screening.

---

### 9. Pinpointing Targets Beyond Line of Sight: Zero-Shot Wi-Fi Grounding for VLM Navigation

**Authors:** Lihao Wang, Jienan Chen, Yunze Xiao, Zihan Wang, Tianmin Shu, Renjie Zhao

**Published:** 2026-12-06

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 17

**Venue importance score included:** 0

**arXiv ID:** 2612.09771v1

**Paper link:** http://arxiv.org/abs/2612.09771v1

**PDF link:** https://arxiv.org/pdf/2612.09771v1

**Abstract:**

Robots that search for an object with a camera can explore where it is likely to be, but they find the target only once it comes into view and cannot tell it from other objects of its kind. Many target devices already emit wireless signals (such as Wi-Fi and BLE), which pass through walls and could tell the robot where to search and which object is the target. However, existing wireless navigation methods rely on policies trained in simulation, which face a sim-to-real gap, are tied to one kind of robot and its sensors, and stop near the signal's source without identifying the target. Zero-shot navigation with pre-trained vision-language models (VLMs) needs no such training and recognizes the objects in view, but a VLM is not trained to understand wireless signals. We propose WiLingo-Nav, which lets a VLM use them zero-shot by grounding Wi-Fi for the model in space, in language and in action. The robot's belief about the device's position, which can lie beyond the space it has explored, is registered in one frame with what its camera has observed. The model is told in words how far this belief can be trusted, and it acts through tools that a planner executes, including active Wi-Fi tools that measure or verify a position. On 1009 tasks in simulated homes, adding Wi-Fi raises the rate at which the same VLM reaches and identifies the target from 16.4% to 55.7%, and it reaches the target in 64.2% of the tasks, against 50.2% for a trained Wi-Fi policy. WiLingo-Nav also succeeds in four trials on a real TurtleBot 4.

**Why this may be relevant:**

It may be useful for multimodal geospatial understanding using image-text models.

---

### 10. MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving

**Authors:** Weiqi Xu, Weiwei Chen, Xunhao Lai, Linxuan Li, Jize Guo, Simin Xiong, Yusen Zhang, Jiaqi Zhuang

**Published:** 2026-12-06

**Venue:** arXiv

**Found via:** arXiv

**My Score:** 17

**Venue importance score included:** 0

**arXiv ID:** 2612.09588v1

**Paper link:** http://arxiv.org/abs/2612.09588v1

**PDF link:** https://arxiv.org/pdf/2612.09588v1

**Abstract:**

Sparse attention makes long-context LLM inference tractable, yet multi-turn agent workflows still accumulate massive KV histories across tool calls and reasoning turns. With relevant blocks shifting dynamically across steps, retaining the full KV state remains essential, quickly exhausting GPU HBM and costly host DRAM. Offloading cold KV to a disaggregated SSD pool offers scalable, low-cost capacity, but incurs long cross-node read latency. As existing sparse-attention offloading systems treat the model as a black box, they lose the opportunity to hide this latency behind inference computation. We present MFlashKV, a model-storage co-design for serving sparse attention from an HBM-SSD hierarchy, saving the cost of additional host DRAM. Its key insight is to make KV selection timing a model design choice. Specifically, a trained 2-layer lookahead produces the actual selections that attention consumes, eliminating prediction-induced corrections and creating separate windows for selection and fetching. Learned index compression and a shared, page-aligned KV representation reduce the work within these windows: the index stays in HBM, and each missing KV block requires one 4 KiB SSD read. To bound misses per window, a cache planner shares one exact-LRU HBM pool per GPU across layers and requests and warms it from prefill selections. A GPU-driven transport then batches asynchronous accesses for the remaining misses to local and remote SSDs without per-I/O CPU work at either endpoint. We apply MFlashKV to the 3T-parameter-class production model MiniMax-M4. MFlashKV preserves model accuracy and achieves HBM-level throughput while storing KV on SSDs. Compared with Janus, the state-of-the-art speculative prefetching system, MFlashKV delivers $1.5\text{--}1.8\times$ the output throughput and reduces latency per output token by 48-52%.

**Why this may be relevant:**

It connects to the use of LLMs for spatial reasoning, urban planning, or geospatial analysis. It is related to urban planning, infrastructure, or built-environment analysis.

---

