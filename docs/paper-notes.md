# Paper analyses

## MoCA: Mixture-of-Components Attention for Scalable Compositional 3D Generation

Primary metadata authors: Li, Zhiqi; Li, Wenhuan; Wang, Tengfei; Wang, Zhenwei; Wu, Junta; Wang, Haoyuan; Yang, Yunhan; Huang, Zehuan; Li, Yang; Guo, Chunchao; Liu, Peidong

Read-version authors: Zhiqi Li; Wenhuan Li; Tengfei Wang; Zhenwei Wang; Junta Wu; Haoyuan Wang; Yunhan Yang; Zehuan Huang; Yang Li; Chunchao Guo; Peidong Liu

arXiv2512.07628v1,2025-12-08,17pages;accepted at NeurIPS 2026,formal proceedings date unspecified. · NeurIPS 2026 (accepted)

[Paper](https://neurips.cc/virtual/2026/poster/153055) · [PDF](https://arxiv.org/pdf/2512.07628v1)

### Method

MoCA jointly generates component vecset latents with rectified flow and decodes them separately with a frozen decoder. In local blocks, shape tokens use self-attention, compressed tokens see shape/compressed tokens, and the anchor sees all tokens of its component. Global blocks route full tokens from 25% of relevant components per head and retain context compressed 8-fold from other components; sigmoid anchor scores multiply keys. Training samples components from normalized scores; testing uses deterministic top-k. Random ID embeddings distinguish components. Its flow defines Zt=(1−t)Z0+t noise and predicts noise−Z0;cross-implementation comparisons must convert both time orientation and velocity sign. Each component retains its own full vecset while routing other components separately per head.

### Experimental protocol

Use nearly 2M public/professional watertight meshes with part annotations and up to 32 components. Train on 32 H20 GPUs for 40K steps at 512 tokens, then 10K at 1024 tokens, the appendix describes32 parts per GPU and total batch1024;the object-minibatch unit is not separately specified. Adapt scenes for another 10K steps on 8 H20 GPUs, with 7-channel image/instance-mask conditioning and image-encoder LoRA alongside the DiT. Use CFG condition dropout 0.1 and AdamW/BFloat16. Evaluate 200 PartObjaverse-Tiny objects and 100 randomly selected ABO objects. PartCrafter receives front views; other object baselines receive random views. Scenes use MIDI-processed 3D-FRONT test data; over 16 instances are primarily qualitative. Time one forward on one H20 at 1024 tokens per part. The object-stage learning rates are1e-4/4e-5 and scene adaptation uses4e-5;the random-ID codebook size is50. Record tokens,parts and objects separately at every stage.

### Data and split units

The nearly 2M training units are part-annotated mesh assets; public/professional proportions and complete test-overlap controls are unspecified. Object tests use 200 PartObjaverse-Tiny objects and 100 ABO objects. Scenes use MIDI-processed 3D-FRONT, augmented in training with 4 isometric views per scene and randomly textured walls/floors, up to 32 instances. Ablations separately use Trellis-500K with up to 16 parts and 512 tokens per part. Mesh, part, scene and view counts are distinct units. The author project provides method/resource entry points; licenses and professional-asset access conditions follow their original sources.

### Metrics

Object CD and F@0.10/0.05 use fused surface points across parts, without generated-to-GT part correspondences. Self-IoU measures inter-part overlap, with lower values preferred. Scenes report scene/object CD/F@0.1 and Self-IoU separately. Runtime is in ms: local/routing/global attention and total model single-forward times for 4/8/16/32 parts are distinct from complete sampling, VAE decoding and peak memory.

### Results and ablations

PartObjaverse CD is 0.1010 versus PartPacker 0.1105, but Self-IoU is 0.0125 versus 0.0120. ABO CD is 0.1027 versus 0.1094, with Self-IoU 0.0116 versus 0.0119. Scene CD is 0.1201 versus MIDI 0.1548, and object CD is 0.1163 versus 0.1442. At 32 components, one forward takes 1894ms versus 2018; global attention takes 79ms versus 142 and routing takes 36ms. At 4 components, total time is 180ms versus 146. Trellis-500K ablation CD is 0.1969 without full-token routing, 0.1523 without compressed context, 0.1519 with value instead of key gating, and 0.1180 for the complete model. Single-forward timing and complete generation budgets remain separate.

### Conditions and limitations

Fused geometry and part overlap are separate endpoints; semantic correspondence, articulation and physical interactions require additional annotations/measurements. Extra scene instance masks, front/random object views and professional training sources affect comparability. Sigmoid key scaling changes signed logits: reducing a key with a negative dot product can increase its softmax probability, so measure allocation with actual scores/context. The frozen VAE can limit tiny-component detail; qualitative demonstrations beyond 16 instances remain separate from quantitative tests. Complete latency includes repeated forwards, routing, decoding and condition preparation.

## Seeing Both the Forest and the Trees: Reusing Holistic 3D Priors for Part-Decomposed Generation

Primary metadata authors: Zhao, Yiqun; Huang, Binbin; Duan, Haobin; Zhao, Zibo; Gao, Shenghua

Read-version authors: Yiqun Zhao; Binbin Huang; Haobin Duan; Zibo Zhao; Shenghua Gao

arXiv 2610.21850v1, 2026-10-15; accepted at NeurIPS 2026; formal proceedings publication date unspecified. · NeurIPS 2026 (accepted)

[Paper](https://neurips.cc/virtual/2026/poster/153133) · [PDF](https://arxiv.org/pdf/2610.21850v1) · [Code](https://github.com/zhao-yiqun/structparts-code)

### Method

StructParts obtains a coarse Hunyuan3D mesh and P3-SAM part labels, then assigns each part latent both normalized local 128³ coordinates and shared global 512³ coordinates. A 21-layer DiT interleaves intra-part and inter-part attention with DINOv2 image conditioning. Flow matching finetunes the holistic shape prior to retain local detail and global layout. Editing merges/splits scaffold labels and resamples selected part latents while holding unselected tokens fixed. Its flow defines Zt=tZ0+(1−t)noise and predicts Z0−noise. Even layers are part-local and odd layers shape-global;the last6 FFN blocks use8 experts/top-2,and the VAE also receives part-scale finetuning at512 tokens.

### Experimental protocol

PartVerse-XL has approximately 36K objects/240K parts, watertight cuBVH preprocessing and 24 conditioning views per object. Training uses 8 H200 GPUs for 4 days/40K steps, an allocation of 768 H200-hours. The 200 PartObjaverse-Tiny object UIDs are excluded from training. GT-layout evaluation normalizes each GT part bbox to [-1,1]; predicted-scaffold evaluation normalizes the whole shape to [-1,1]. The matched-budget X-Part uses the same Hunyuan initialization, data, 512 tokens per part and 768 H200-hours. Released X-Part separately uses approximately 2M training objects/128 GPUs. The DiT uses hidden dimension2048/16 heads and global RoPE base40000;AdamW uses learning rate1e-4,decay0.01,bf16 and gradient clip1.0. Under the same768 H200-hours,retain STRUCTPARTS40K versus X-Part28K steps and the separate20K checkpoint.

### Data and split units

Training units are approximately 36K PartVerse-XL objects and 240K parts, with 24 conditioning views per object. Evaluation uses 200 PartObjaverse-Tiny objects and a fixed additional 200-object ABO subset. GT part annotations define GT-layout evaluation; Hunyuan3D/P3-SAM supplies predicted conditions. UID exclusion addresses PartObjaverse-Tiny test objects. Object, view and part counts remain separate. The author project links data/preparation information; dataset licenses and access conditions follow the respective original sources. The paired bootstrap resamples objects10000 times,retaining all matched parts within each sampled object. Unaligned taxonomies leave semantic-category overlap separate from zero UID overlap.

### Metrics

Report part CD and F@0.05/0.10 in GT-layout part-normalized coordinates. Keep GT-layout assembled-shape metrics separate from predicted-scaffold whole-shape CD/F-score. Geometry stress uses normal noise at 5% of the bbox diagonal; label stress changes 20% of boundary voxels. GPU allocation is expressed in H200-hours; complete system costs also include coarse-mesh generation, segmentation and editing resampling. Part-level and object-level populations retain the original displayed CD scales.

### Results and ablations

The GT-layout table reports part CD 0.107 versus matched-budget X-Part 0.169 and released X-Part 0.114; F@0.05/0.10 is 0.67/0.77, 0.55/0.69 and 0.63/0.75 respectively. Predicted-scaffold whole-shape CD is 0.045 versus released X-Part 0.043, F@0.05 is 0.63 versus 0.65, and both F@0.10 values are 0.83. The GT-layout assembled ablation gives CD 0.008 versus local-only RoPE 0.054; interpret it separately from predicted-scaffold CD 0.045. Geometry noise of 5% reduces whole-shape F@0.05 from 0.63 to 0.51; boundary-label corruption of 20% reduces part F@0.05 from 0.67 to 0.58. The same-profiler forward/backward cost is92.7 versus137.4 TFLOPs/object;the20K checkpoint mean CD is0.129 versus X-Part28K at0.169. Interpret comparisons with object-bootstrap95% intervals:only F@0.05 excludes0;separate favorable point estimates from significance for other metrics.

### Conditions and limitations

Outputs depend on upstream mesh and segmentation quality. Local geometry noise and boundary-label changes cover specific error distributions; missing parts and natural topology failures require separate evaluation. Editing with fixed unselected latents should be assessed using displacement of unedited surfaces, seams and collisions to establish asset-level preservation. GT-layout parts, GT-layout assemblies and predicted-scaffold whole shapes have separate endpoints. Allocated training compute excludes upstream-prior pretraining; system latency includes coarse generation, segmentation, sampling and decoding.

## FlashMesh: Faster and Better Autoregressive Mesh Synthesis via Structured Speculation

Primary metadata authors: Shen, Tingrui; Zhang, Yiheng; Tang, Chen; Ping, Chuan; Zhao, Zixing; Wan, Le; Wang, Yuwang; Wang, Ronggang; He, Shengfeng

Read-version authors: Tingrui Shen; Yiheng Zhang; Chen Tang; Chuan Ping; Zixing Zhao; Le Wan; Yuwang Wang; Ronggang Wang; Shengfeng He

Formal CVPR 2026 paper,10 pages; exact release day unknown;first preprint and observed arXiv2511.15618v1 dated2025-11-19;formal read-version release day/exact publication day unspecified,CVPR record month2026-06. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.pdf)

### Method

SP-Blocks predict future tokens in parallel; HF-Blocks combine coarse drafts with lower-level KV caches. Point labels distinguish historical, new and within-batch shared vertices. Only drafts are corrected by copying shared neighbors and reordering z-y-x. A causal backbone pass verifies subsequent tokens and accepts the matching segment. Coordinate/label cross-entropies are jointly trained with label weight 0.3. Hierarchical correlations reduce sequential passes; joint training, geometric correction and verification still need separate distributional analysis. Face-level drafts pass through SP and two HF levels,point-level drafts through SP and one HF level,and coordinate-level drafts through SP alone. HF uses drafts as queries over the current layer historical KV cache. For an intra-batch-labeled point,correction first checks overlaps,then copies the nearest new point outside the current triangle if needed and reorders z-y-x;main tokens retain their values.

### Experimental protocol

Train on roughly 100K ShapeNetV2/Toys4K and licensed private meshes, filtering face counts>10000. Tests contain500 held-out ShapeNet and 500 gObjaverse meshes. Training uses16 H20 GPUs:0.5B/1B/Mesh-RFT/2B variants run3/5/5/10 days at lr8e-5. Measure TPS on H20 with default face/point drafts18/15. The reproduced Mesh-RFT baseline includes the hourglass backbone without M-DPO. Preserve parameters and denominators for main, ablation and model-size tables; separately record complete object latency, resolution and sampling policy. Fig5 illustrates acceptance of a contiguous matching segment at D=2;the verified new main token and subsequent drafts advance into the next pass. Map the prose latest-match description to first-mismatch,random sampling and fallback rules in one implementation. Fix reference point clouds,output coordinate quantization,temperature/seed and generated-token counts,then record drafting,correction,verification and cache-update costs per call.

### Data and split units

ShapeNetV2, Toys4K and commercially licensed private meshes form roughly 100K training assets. Tests use 500 ShapeNet and 500 gObjaverse meshes. Distinguish training assets, test objects and 5000 surface samples. Full family-level splits, validation and cross-source near-duplicate IDs are unspecified; the ShapeNet holdout does not establish global deduplication of private mixtures. Formal [paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) and PDF provide entry points; data follow their source terms. First arXiv:2025-11-19; formal CVPR2026 proceedings:2026-06. Exact release day of the read formal PDF is unknown. Record point-cloud conditions,test objects and surface-metric samples with their own IDs/units. Map licensing and near-duplicate control per source in the private training mixture;count100K training meshes separately from the two500-object test groups.

### Metrics

CD/HD use 5000 uniformly sampled surface points from each generated/GT mesh, while bboxIoU measures global boxes. TPS is total generated tokens divided by total seconds, and speed ratios use the corresponding backbone TPS. Preserve token budgets, actual vertex/face counts, model sizes and hardware with geometry errors. Accepted-token means, draft lengths and verification overhead have different denominators. Evaluate throughput, complete-object latency, topology validity and exact sampling-distribution preservation separately. Face draft lengths use multiples of9 and point draft lengths multiples of3. Table3 Face-Acc/Point-Acc are mean correctly verified tokens per draft prediction. Drafts overlap across levels,so local yield from the mean divided by draft length should accompany final new tokens per pass and wall-clock TPS.

### Results and ablations

Meshtron1B improves98.6→180.4 TPS, roughly 1.83-fold, with CD0.121→0.120 and parameters 1.1→1.6B. The 2B setting gives 67.3→136.6 TPS, roughly 2.03-fold, with parameters 2.3→3.4B. The small model regresses from CD0.137→0.140 and bboxIoU0.852→0.843. Table2 SP/HF/Correction throughput is 109.7/176.5/180.4, using its95.5 baseline. Table3 has 114.4 TPS for 27-27 versus 180.4 for 18-15;9-9 gives 139.9/98.6≈1.42 despite printed1.52. Use actual TPS for a shared-denominator ranking. Table3 reports9.80/18 and10.04/15 at18-15,versus8.24/27 and8.39/27 at27-27,with180.4 and114.4 TPS respectively;longer drafts reduce yield per proposed token. Keep the95.5 baseline in Table2 separate from the98.6 Meshtron1B baseline in Tables1/3. Dividing180.4 by those displayed values yields approximately1.89/1.83;retain the original table values. Table5 gamma0.1/0.3/0.5 gives180.3/180.4/180.1 TPS,small variation in this setting to assess with matched samples/seeds.

### Conditions and limitations

Useful for native mesh acceleration with compatible hourglass token hierarchies. Increased parameters and joint training interact with drafting; small-backbone quality regressions and long-draft slowdowns motivate capacity-specific tuning. Geometric correction and causal verification are useful mechanisms, while exact preservation of the original backbone distribution requires complete accept/reject and sampling rules. Box/CD/HD scores need separate connectivity, orientation and semantic-editability tests. Match output size before comparing complete costs. Choose draft lengths jointly with model capacity,coordinate quantization and complete mesh size. After local shared-vertex correction,measure duplicate faces,degenerate triangles,connectivity and orientation. Use separate endpoints for the jointly trained backbone,the sampling distribution of a fixed backbone and final geometry gains.

## MeshFlow: Efficient Artistic Mesh Generation via MeshVAE and Flow-based Diffusion Transformer

Li, Weiyu; Toisoul, Antoine; Monnier, Tom; Shapovalov, Roman; Ranjan, Rakesh; Tan, Ping; Vedaldi, Andrea

**Read version and byline:** CVPR 2026 CVF OA body (10 pages) · Weiyu Li; Antoine Toisoul; Tom Monnier; Roman Shapovalov; Rakesh Ranjan; Ping Tan; Andrea Vedaldi

Formal CVPR 2026 paper,10 pages; exact release day unknown · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/meshflow)

### Method

Continuous positions, normals and adjacency embeddings represent each triangular mesh vertex. TokenMerge/TokenSplit and cross-attention compress roughly 4-fold; masks remove padding. Thresholding space-time embedding scores recovers edges, three-edge loops recover faces and averaged vertex normals orient them. Conditional RF denoises all vertices/connectivity with point-cloud and vertex-count conditions. Late training uses logit-normal parameters 1.0/0.5 to emphasize detail. Validate native connectivity supervision, surface geometry and recovered topology separately.

### Experimental protocol

Use roughly 600K proprietary professional assets. The 233M VAE has 8-layer/1024-dimensional encoder and decoder; the 427M DiT has 18 layers/1024 dimensions. Test point-cloud-conditioned generation on Toys4K with 5000 GT surface samples; the text states compared models were not trained on this test set. Table2 scales CD/HD by 100 and follows FastMesh batch-average timing; most AR numbers are imported from FastMesh. Main-text hardware, complete GPU-hours and actual batch denominator are unspecified. The formal paper repairs boundary loops with k<5 by default. At the pinned commit, run calls decode_latent with fill_holes=False;20 is a potential max_cycle_size while repair is disabled. Group results by actual profile.

### Data and split units

Training uses roughly 600K proprietary artist meshes, without a complete public training download or asset-family split IDs. Toys4K supplies the standard test source; GT surface points provide shape conditions, which must remain explicit when comparing unconditional generation. Record train/validation/test deduplication and data terms separately. Official [author source](https://github.com/facebookresearch/meshflow) uses FAIR Noncommercial Research License v1, updated 2026-05-26. Preserve research-use, upstream-component and controlled-weight access conditions separately. First manuscript day is unknown; formal CVPR2026 proceedings:2026-06. Exact release day of the read formal PDF is unknown.

### Metrics

Separate generated CD/HD×100 and average output vertices from AE reconstruction CD, encoding compression and edge F1. Directly predicted normals produce abnormally high NC, which the authors omit; surface distances do not measure flipped faces, holes or connectivity errors. Table3 scales values by 100: edge F1 at 88.82 and 92.65 corresponds to 4-fold and 2-fold compression. Printed Eq2 uses d≤τ, whereas positive-edge Eq4 loss and pinned extract_mesh use d>τ. Fix score direction for exact connectivity reproduction while preserving both source statements.

### Results and ablations

Toys4K generation gives CD2.45/HD6.40/1.2 seconds versus FastMeshV4K4.05/10.22/6.60 seconds, with 710.8 versus 1040.6 average output vertices. The 5.5 ratio is own arithmetic under batch timing. AE reconstruction CD1.29 trails EdgeRunner1.21, with compression0.014 versus 0.47. Edge F1 is 88.82%=0.8882 at 4-fold compression and 92.65%=0.9265 at 2-fold; the text approximates this as 0.89. TokenMerge/FPS/Q-former edge F1 is 99.78/60.18/49.47; keep query initialization and compression settings separate.

### Conditions and limitations

Useful for point-cloud-conditioned artist-like triangular mesh generation and continuous autoencoding. Recovering faces from three-edge loops assumes the input excludes non-face triangle loops; hole filling and normal-based orientation alter outputs. Surface distances and compact latents require separate full-topology evaluation. Preserve the existing adjacency-direction discrepancy and compare explicit thresholds with raw/repair settings. Main-table timing, per-object Figure7 examples and abstract multipliers have distinct endpoints; they do not support a unified speed ranking. Model/configuration and private-data constraints limit independent reproduction.

## Native and Compact Structured Latents for 3D Generation

Primary metadata authors: Xiang, Jianfeng; Chen, Xiaoxue; Xu, Sicheng; Wang, Ruicheng; Lv, Zelong; Deng, Yu; Zhu, Hongyuan; Dong, Yue; Zhao, Hao; Yuan, Nicholas Jing; Yang, Jiaolong

Read-version authors: Jianfeng Xiang; Xiaoxue Chen; Sicheng Xu; Ruicheng Wang; Zelong Lv; Yu Deng; Hongyuan Zhu; Yue Dong; Hao Zhao; Nicholas Jing Yuan; Jiaolong Yang

Formal CVPR 2026 paper, 11 pages; exact release day unknown;natural first-page byline and CVF metadata stored separately;formal release day and precise publication day unspecified. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/microsoft/TRELLIS.2)

### Method

Flexible Dual Grid activates dual quad faces from mesh–grid-edge intersections and Hermite normals, positions vertices with plane/boundary/regularization QEF terms and triangulates with splitting weights. Each active voxel stores a vertex, 3 directional intersection flags and a split weight; 6 material channels contain RGB, metallic, roughness and alpha. Sparse space–channel residual shortcuts, ConvNeXt-style blocks and early pruning form SC-VAE with 16-fold spatial downsampling. Direct position/connectivity/material/occupancy supervision precedes mask/depth/normal/PBR rendering losses. Count separate shape/material VAEs and structure→geometry→material flows. Shape and material use distinct SC-VAEs;the material decoder shares the shape decoder subdivision structure. The space-to-channel shortcut stacks8 child features and averages channel groups,with zero features for missing children;the reverse shortcut duplicates and rearranges channels into local structure.

### Experimental protocol

Filter PBR assets from TRELLIS-500K for VAE training on 16 H100s/batch128. Extend generation training to roughly 800K assets with 16 rendered conditions each; each DiT has roughly 1.3B parameters and uses 32 H100s/batch256. Progress from 512³ to 1024³ outputs and 32³ to 64³ latents. Evaluate reconstruction on Toys4K and 90 held-out complex-PBR Sketchfab assets; generation uses 100 AI condition images and roughly 40 preference participants. The experimental-settings paragraph labels runtime measurements A100: Table1 is decoder-only, while Fig8 gives full 1024³ sampling at 20 seconds or 20+3 seconds with extra computation. The pinned README labels roughly 17 seconds at 1024³ on H100; keep hardware and endpoints separate. The formal introduction and current author project label full shape+material generation at512³/1024³/1536³ as3/17/60seconds on H100;retain the A100 labels in the experimental-settings paragraph and Table1. Match run records by paragraph,hardware,recursion and timing boundary;keep Fig8 at20 and20+3seconds separate.

### Data and split units

Training uses the PBR-filtered TRELLIS-500K subset of Objaverse-XL, ABO and HSSD, extended with TexVerse to roughly 800K generation assets. The 16 views per asset are rendered conditions, not independent objects. Toys4K and 90 Sketchfab assets evaluate reconstruction; 100 AI images are generation conditions without 100 new GT objects. The paper states unseen tests but does not list complete asset-family/near-duplicate split IDs or validation proportions. Separate novel condition images from semantic overlap with training assets. Official [author source](https://github.com/microsoft/TRELLIS.2) provides an entry point; MIT root-source, weight, data and upstream-asset terms differ. First submission: 2025-12-16; formal CVPR2026 proceedings: 2026-06. The read PDF has no precise release day. The author project limits its displayed materials to academic research use;check root-source MIT terms separately from project materials,models,data and upstream-asset terms.

### Metrics

All-surface MD is bidirectional point-to-mesh distance including internal structures; outer-surface CD uses visible-surface point clouds. Table1 scales both displayed distances by 10^6 and labels F1 thresholds literally 1e-8 and 1e-6; preserve conventions and calibrate distance implementations. Normal PSNR/LPIPS, CLIP/ULIP2/Uni3D, preferences and PBR renders have distinct endpoints. The 16-fold factor is spatial downsampling. A 9.6K-token/306K-dimensional latent and another 9.6K-token/77K-dimensional latent have different capacities. Time decoding, full sampling, preprocessing and recursion separately.

### Results and ablations

At 1024 on Toys4K, reconstruction MD is 0.0042/F1 0.971 with 0.301-second decoding. At 512 on Sketchfab, all-surface F1 0.613 trails SparseFlex1024 at 0.684, preserving resolution conditions. Generation CLIP is 0.894 versus TRELLIS 0.876, ULIP2 0.477 versus Hunyuan 0.474, with 66.5% preference. At 256³, the 16-fold/503-token ablation has MD1.032 versus 1.747 without residual shortcuts; 32-fold/118-token values are 1.405 versus 7.394. Material reconstruction PSNR/LPIPS is 38.89/0.033 and shaded rendering 38.69/0.026, without a matched external material baseline. The pinned 1536 cascade can reduce resolution in 128-unit increments under its 49152-token budget; record actual output. Reduction stops at the 1024 floor even if tokens still exceed the target; save actual token counts with outputs. The pinned cascade tests num_tokens < max_num_tokens;an equal token count still lowers the target resolution,while the1024 floor ends the loop. The49152-token target controls this branch;per-sample actual resolution/token counts identify different output budgets.

### Conditions and limitations

Useful for compact native mesh/PBR modeling and image-conditioned generation. Edge intersections and finite grid resolution bound representable detail; open/non-manifold support does not establish arbitrary subvoxel-layer fidelity. Early-pruning errors can discard later structure. Cut-through rendering supervises interiors during training, while inference still needs separate internal/external evaluation. Three generation models, recursive upsampling and budget-driven resolution reduction determine full costs. Synthetic conditions and aggregate preferences require separate asset-family isolation and physical tests of transparent materials. In the pinned shape-conditioned texturing path,alpha is written into baseColorTexture while postprocess_mesh exports PBRMaterial with alphaMode=OPAQUE. Test encoded transparency,output alpha fields and viewer transparency separately;this observation applies to that export path and fixed version.

## RnG: A Unified Transformer for Complete 3D Modeling from Partial Observations

Primary metadata authors: Xiang, Mochu; Shen, Zhelun; Li, Xuesong; Ren, Jiahui; Zhang, Jing; Zhao, Chen; Liu, Shanshan; Feng, Haocheng; Wang, Jingdong; Dai, Yuchao

Read-version authors: Xiang, Mochu; Shen, Zhelun; Li, Xuesong; Ren, Jiahui; Zhang, Jing; Zhao, Chen; Liu, Shanshan; Feng, Haocheng; Wang, Jingdong; Dai, Yuchao

Formal CVPR 2026 paper,11 pages; exact release day unknown · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.pdf) · [Code](https://github.com/XiangMochu/RnG)

### Method

VGGT-initialized24-layer frame/global attention processes DINO source-image and Plucker target-ray tokens. A camera head estimates source poses; two DPT heads predict target RGB and point maps. Source queries see only source keys; target queries see source and target keys. Cache source KV per layer and compute only target branches for later queries. This directionality keeps reconstruction state independent of target selection and supports hidden-surface completion. Printed Eq3 multiplies logits by a mask, whereas the pinned bool SDPA mask actually excludes entries; preserve the distinct literal operations. Source-KV reuse follows the layerwise source-only information path;target-ray tokens read cached source and current target tokens. The read implementation stores source K/V in BF16 and requires1029 input tokens during cache reading;record architecture,precision format and target resolution separately.

### Experimental protocol

Use 113.5K Objaverse training objects with 4 unposed source views and 1 target per sample. Test GSO1030 with 4 inputs/10 targets. Train at 256²/patch8 on 8 A800s for 40K steps/batch96. The 15K ablation uses only 44.5K objects, so main-model gains combine data and steps. Cameras look at the normalized object center; the first frame defines coordinates, and fused point clouds use GT-scale alignment. Separate the 85ms single-target result from source-cache construction, all10 target queries and fusion. The pinned1029-target-token setting matches the current resolution. At fixed source images,positional encodings and eval mode,compare source-cache construction,repeated target queries and final point fusion as three budgets;changing the source set requires rebuilding the state. Separate Eq3’s literal binary-logit multiplication from hard exclusion by bool SDPA,and interpret source-state independence through the actual mask interface.

### Data and split units

Training filters113.5K Objaverse objects using LVIS/LGM lists; testing uses1030 Google Scanned Objects. Distinguish objects, source views, target queries and pixel/point samples. Cross-source GSO testing has specific rendering conditions, while complete training-family near-duplicate and validation splits are unspecified. Official [project](https://npucvr.github.io/RnG/) and [author source](https://github.com/XiangMochu/RnG) provide entry points. MIT root terms and VGGT/data/weight terms differ. First arXiv:2026-03-01. The read source is the 11-page formal CVPR2026 paper, proceedings month2026-06, exact PDF release day unknown.

### Metrics

Group RA@5/RT@5/AUC@30 and source/target depth Rel/a1 separately. Novel-view PSNR/SSIM/LPIPS and fused CD measure recovery of the same observed object. Preserve GT versus estimated cameras, known versus unknown scales and source versus target views. Full/masked image scores do not replace tests of cache-state invariance. Single-target memory/FLOPs/latency differ from full mesh budgets; CD comparisons need occlusion, alignment and fusion protocols.

### Results and ablations

GSO PSNR/CD is 26.276/0.0067 versus VGGT+LVSM19.394/0.0260. LVSM with GT cameras achieves higher PSNR27.522 under a different condition. Caching changes single-target latency 213→85ms and memory 8.12→7.10GB, with FLOPs12.26→2.29T. The 15K full-attention PSNR24.861 slightly exceeds masked24.856: directionality and reuse are the main mask benefits. VGGT-initialized15K reaches 24.856 versus scratch20.784; analyze this separately from the main113.5K-object/40K-step scaling effect.

### Conditions and limitations

Useful for completion, novel-view RGBD and repeated state queries of static objects from unposed views. Main quantitative endpoints recover the same observed identity under GT alignment; hidden-surface inference and independently sampled new-asset distributions need different evaluations. Center-facing cameras and normalized scale constrain real-scene transfer, while accumulated point maps can retain noise or layering. The pinned implementation hard-codes1029 target tokens, so new resolutions require matching mask/position protocols. The 85ms result measures one target query, not complete mesh fusion.

## Learning Compact 3D Representations from Feed-Forward Novel View Synthesis

Primary metadata authors: An, Honggyu; Jung, Jaewoo; Kim, Mungyeom; Kim, Chaehyun; Jeon, Minkyeong; Han, Jisang; Fukuda, Kazumi; Narihira, Takuya; Ko, Hyunah; Kim, Junsu; Hong, Sunghwan; Mitsufuji, Yuki; Kim, Seungryong

Read-version authors: An, Honggyu; Jung, Jaewoo; Kim, Mungyeom; Kim, Chaehyun; Jeon, Minkyeong; Han, Jisang; Fukuda, Kazumi; Narihira, Takuya; Ko, Hyunah; Kim, Junsu; Hong, Sunghwan; Mitsufuji, Yuki; Kim, Seungryong

CVPR 2026 open-access proceedings PDF; 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.pdf) · [Code](https://github.com/cvlab-kaist/C3G)

### Method

Concatenate VGGT multi-view features with 2048 learnable Gaussian queries and apply 2 full self-attention layers; decode one Gaussian per query. Progressive low-pass filtering stabilizes early photometric supervision. A feature branch reuses geometry-branch attention and learns feature-value transformations and an output head to aggregate view-dependent 2D encoder features into renderable Gaussian features. The selected InstillAttention computes q/k from the same normalized geometry stream,then calls attention with geometry v and feature another_v separately. This applies the same layer’s spatial weights to two values. The feature stream has its own projection/residual path,allowing layerwise comparison of geometry correspondence and semantic content.

### Experimental protocol

Input images are unposed, while training and target rendering use known target cameras. Train at 224x224 with SH degree 0, 450K steps, batch 8 per GPU on 8 H100 GPUs. Decoder/encoder learning rates are 1e-4/1e-6. Low-pass scale decreases from 10 to 0.3 over the first 4K steps. Evaluate RealEstate10K with 12/24/36 views; ScanNet and Replica feature lifting uses two inputs. Per-scene optimization baselines use all scene images, a different information budget. Test-time Gaussian densification is separated from feed-forward output.

### Data and split units

RealEstate10K for multi-view novel-view synthesis; ScanNet/Replica for two-view semantic feature lifting; VGGT/DINOv2/DINOv3 features for correspondence. PCK is stratified by 0-15, 15-30, 30-60 and 60-180 degree viewpoint changes. Dataset release sizes are not substitutes for actual evaluation split counts.

### Metrics

PSNR/SSIM/LPIPS; Gaussian count; representation storage and rendering FPS; open-vocabulary segmentation mIoU/accuracy; PCK@10 pixels. Report feed-forward and test-time optimized results separately. For capacity comparisons,fix input-view count,encoder,query count and TTO budget. Report Gaussian count,representation MB,PSNR,mIoU,accuracy and LPIPS on the same target-view set. Separate feature-branch configurations from the geometry training schedule,and align freezing rules/checkpoint provenance before comparing complete training costs.

### Results and ablations

At 36 RealEstate10K views, feed-forward output gives 23.812 dB with 2K Gaussians; test-time optimization gives 30.250 dB with 26K. On ScanNet target views with LSeg features, mIoU is 0.513 versus LSM 0.503, while accuracy is 0.783 versus 0.793 and LPIPS 0.285 versus 0.250. Storage is 4.1 versus 61.5 MB; rendering is 785.35 FPS. The query-count ablation gives PSNR 20.625 at 2048 queries versus 19.012 at 4096 under its separate setting.

### Conditions and limitations

The primary task is input-conditioned reconstruction and semantic lifting, providing a neighboring comparison of scene representation budgets. Test-time densification changes the Gaussian budget from 2K to 26K in the 36-view setting. Rendering FPS excludes feature extraction and scene reconstruction. Representation storage differs from peak GPU working memory. More input views or per-scene optimization change the information and compute budget. Surface metrics, segmentation and correspondence measure distinct properties.

**Resources and license:** Gaussian-query encoding, geometry/feature heads, splatting decoder and training configurations; the archived root code license is MIT.

## TopoMesh: High-Fidelity Mesh Autoencoding via Topological Unification

Primary metadata authors: Luo, Guan; Li, Xiu; Chen, Rui; Yi, Xuanyu; Lin, Jing; Chen, Chia-Hao; Liu, Jiahang; Zhang, Song-Hai; Zhang, Jianfeng

Read-version authors: Guan Luo; Xiu Li; Rui Chen; Xuanyu Yi; Jing Lin; Chia-Hao Chen; Jiahang Liu; Song-Hai Zhang; Jianfeng Zhang

Formal CVPR 2026 paper,11 pages; exact release day unknown;natural first-page byline and CVF metadata stored separately;formal release day and precise publication day unspecified. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.pdf)

### Method

Topo-Remesh dilates using the maximum distance to planes incident to the nearest surface point, with GPU voxelization/flood-fill/ODC extraction into DMC. Shared-query local voxel–point cross-attention aggregates points inside each cell. A sparse VAE separates occupancy topology from geometry magnitudes/displacements, enabling aligned vertex/connectivity/normal supervision. Training uses GT-occupancy teacher forcing and GT narrow-band pruning; inference predicts topology. Image generation uses two-stage latent flows, replacing the first TRELLIS structure stage with a VecSet model. Eq9 defines its L∞ distance as the maximum Euclidean distance to planes of triangles incident to the nearest point,preserving local plane structure. Implement that formula and measure original mesh→DMC target→VAE output errors separately to locate conversion and generation losses.

### Experimental protocol

Train on 320K Sketchfab meshes with 64 A800s and lr0.0001. The VAE uses batch64 for 160K/160K/380K steps at 32³/64³/128³, totaling700K; DiT uses batch512 for 200K/300K/300K steps, totaling800K. Remeshing tests contain500 Objaverse and 500 Thingi10K objects; AE uses roughly 1400 Dora L3-L4 and 1000 TopoBench objects. Table2 outputs are1024³ except TRELLIS256³. Table3 first compares mesh/render losses by single-shape overfitting; its last rows compare Dora resolutions. Generation is separately tested on Toys4K. GT occupancy is supplied for teacher-forced geometry training;GT narrow-band pruning is also a training setting,while inference uses predicted structure. Each quad splits into4 training triangles and2 inference triangles;normal supervision duplicates the corresponding GT triangle over each predicted pair.

### Data and split units

Sketchfab supplies320K training meshes. The 1000-object remeshing set,1400 complex Dora shapes and 1000 sharp-edge-selected TopoBench objects are distinct protocol populations. TopoBench draws from Objaverse, Thingi10K and Toys4K, so pooled counts need asset-ID deduplication. Complete train/validation/test family splits, near-duplicate IDs and per-asset terms are unspecified in the main text. The official [author project](https://logan0601.github.io/projects/topomesh/index.html) and paper provide entry points; source assets follow their own terms. First arXiv:2026-03-25; metadata v2:2026-03-26. The actual read source is the 11-page formal CVPR2026 paper, proceedings month2026-06, exact release day unknown.

### Metrics

Separate CD displayed×10^5, F1, absolute normal consistency ANC and F1-Sharp. F1-Sharp samples near edges/corners with dihedral angles sharper than 30 degrees; sharp-feature selection changes the population. Preserve latent counts and dimensions per token in AE comparisons. Generation uses FID/KID, with Table4 KID displayed×10^3. Keep remeshing averages18.5 seconds/28.7MB, the Fig6 example14.6 seconds and local attention74GB→3.8MB separate. Local-map storage is not full-model peak memory.

### Results and ablations

TopoBench F1-Sharp is 0.932 versus SparseFlex0.873, while CD1.882 trails1.840 and F1 0.917 trails0.920. Dora F1-Sharp is 0.915 versus 0.844. Table2 uses56006×8 latents versus SparseFlex244691×8 under the stated resolutions. Toys4K generation FID/KID is 42.48/4.63 versus Direct3D-S2 at 45.33/5.47. Single-shape render-loss/mesh-loss CD is 1.731/0.150, a different population from overall AE gains. Separate mean remeshing18.5 seconds from the 14.6-second example. Table1 CD/F1/ANC is1.479/0.978/0.984 on Thingi10K and0.964/0.988/0.964 on Objaverse;ManifoldPlus CD is1.347/0.620 on these groups. Select a converter using sharp features,normals,overall distance and runtime together. Sparc3D is the authors reimplemented baseline;preserve CPU/GPU device labels.

### Conditions and limitations

Useful for native mesh-level supervision, sharp-feature preservation and latent3D generation. DMC correspondence is defined against remeshed targets, so measure original-asset conversion errors separately. Finite voxels can lose subvoxel thin structures. GT topology/pruning and quad splitting into4 training triangles versus 2 inference triangles differ from predicted-topology inference. Report sharp features, full surfaces, holes/connectivity and generation separately. High-resolution sparse voxel counts and two generation stages determine complete costs.

## Text-Image Conditioned 3D Generation

Primary metadata authors: Cen, Jiazhong; Fang, Jiemin; Li, Sikuang; Wu, Guanjun; Yang, Chen; Yi, Taoran; Zhou, Zanwei; Bao, Zhikuan; Xie, Lingxi; Shen, Wei; Tian, Qi

Read-version authors: Jiazhong Cen; Jiemin Fang; Sikuang Li; Guanjun Wu; Chen Yang; Taoran Yi; Zanwei Zhou; Zhikuan Bao; Lingxi Xie; Wei Shen; Qi Tian

Formal CVPR 2026 paper, 11 pages; exact release day unknown;observed arXiv 2603.21295v1 dated2026-03-22;formal read-version release day and exact publication day unspecified,CVPR record month2026-06. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/Jumpat/tigon)

### Method

Two DiTs share the UniLat3D 16³ latent, exchange features through zero-initialized linear bridges at every layer and average their velocities at each step. Images provide local appearance and text supplies semantics for unseen regions. Independent 0.5 condition dropout produces four training regimes at 25% each: unconditional, text, image and joint. Separate pretraining precedes joint fine-tuning of all parameters. Simple fusion also requires compatible latent and sampling-time conventions; control information and network capacity separately. Eq7 adds the opposite branch same-layer features through zero-initialized linear residual projections before the next block;Eq8 averages two velocities at the same time and latent. Independent condition dropout and shared noise/time conventions determine comparable dual-branch ablations.

### Experimental protocol

Train on TRELLIS-500K. Initialize the image branch from UniLat3D and train the CLIP-conditioned text branch for 1M steps/batch256/lr1e-4, then jointly fine-tune for 50K steps/lr1e-5 using 64 A800 GPUs, BF16 and ZeRO-2. Evaluate Toys4K and UniLat1K under front/top/bottom reference-view settings. The main text does not list per-view output denominators or aggregation weights; record single-image and multi-image interfaces separately. Stratify Table2 by mesh/3DGS and condition combination. Table3 compares bridges, joint fine-tuning and fusion rules with matched joint inputs. Full training duration, NFE and dual-branch inference latency are unspecified. The fixed joint pipeline uses CLIP text and configurable DINO image conditions;the README prepares DINOv3,while the pipeline also contains a DINOv2 branch,77-token CLIP truncation and a592-pixel image-encoding path. The sampler alternate state flips per call;positive/negative conditions share that call state inside the CFG interval. Preserve its initial state across runs and map checkpoint-selected flow,bridge and sampler configurations to the formal dual-branch comparisons.

### Data and split units

Training uses TRELLIS-500K. Toys4K contains roughly 4K objects/105 categories; UniLat1K combines 500 Sketchfab and 500 Toys4K objects, so pooled analyses need unique-asset deduplication. The author [project](https://jumpat.github.io/tigon-page) and [code](https://github.com/Jumpat/tigon) provide resource entry points. Data, weights and upstream assets have separate terms; complete train/validation/test asset-family splits and cross-source deduplication IDs are not listed in the main text. First arXiv submission: 2026-03-22; formal CVPR2026 proceedings: 2026-06. The read formal PDF gives no precise release day. The root-source license is Apache-2.0;CLIP/DINO,rendering dependencies,models and original assets follow their own access terms.

### Metrics

CLIP and FDDINOv2 use generated/GT renderings. ULIP and Uni3D measure image–point-cloud alignment and are reported only for mesh outputs. Separate cross-modal information gains in Table2 from matched-input architectural ablations in Table3, preserving rendering, views, output representation and pretraining. UniLat1K includes a Toys4K subset, so the two tables are correlated. Alignment scores and holes, normals, parts or task usability require their own endpoints.

### Results and ablations

On Toys4K, joint-input 3DGS FD is 61.59 versus 66.78 for bridge-free SimFusion; joint fine-tuning alone gives 66.04. Adaptive weighting yields 60.90 versus default averaging at 61.59 and attention fusion at 62.00, with extra parameters and variation kept separate. Image-only 3DGS FD is 84.62 versus UniLat3D at 85.30; joint mesh FD is 80.77 versus image-only UniLat3D at 109.68. On UniLat1K, joint 3DGS FD is 130.08 versus SimFusion at 136.97. The low-information-view diagnostic SimFusion value 82.40 in Table1 and three-view aggregate 66.78 in Table2 have distinct settings. Prose gives 145.06 where Table1 lists text-only 154.88; retain the table values. Table3 moves from SimFusion to joint-FT to bridges at fixed joint inputs with FD66.78→66.04→61.59;keep AW60.90 and AT62.00 separate. Fix conditions independently for low-information-view diagnostics,three-view aggregates,mesh/GS outputs and image-text conflict examples,and report per-view denominators and matched-seed error distributions.

### Conditions and limitations

Useful for native 3D generation from low-information reference images plus semantic descriptions. Matched joint-input ablations help separate bridges from added information; count both pretraining and inference branches. Examples with clear conflicting image/text conditions favor the image, a different endpoint from reliable forced text control. Publish view aggregation, asset-family separation, actual model versions and budgets with comparisons. Keep mesh and 3DGS evaluations representation-specific. The release contains multiple conditioning/trainer paths;the presence of a mixin does not identify the path used for paper runs. Use actual model configurations to check bridges,condition dropout,shared latents and sampler calls,and fix or explicitly reset alternate state across runs.

## Mesh BDF: Barycentric Dominance Field for 3D Native Mesh Generation

Primary metadata authors: Song, Gaochao; Weng, Haohan; Zhang, Luo; Zhao, Zibo; Gao, Shenghua

Read-version authors: Gaochao Song; Haohan Weng; Luo Zhang; Zibo Zhao; Shenghua Gao

arXiv 2606.31777v2, 2026-12-03; accepted at NeurIPS 2026; formal proceedings publication date unspecified. · NeurIPS 2026 (accepted)

[Paper](https://neurips.cc/virtual/2026/poster/154136) · [PDF](https://arxiv.org/pdf/2606.31777v2) · [Code](https://github.com/gaochao-s/MeshBDF)

### Method

Mesh BDF defines the maximum barycentric coordinate per triangular face in [1/3,1], continuous across shared edges. Continuity/Lipschitz properties on a finite nondegenerate surface are separate from discrete codec accuracy. A 3-channel BDF is sampled at dual-contouring edge intersections; NMS finds vertices, BDF-guided flood fronts recover edges, and 3/4-edge cycles form faces. A separate BDF VAE and image/shape-latent-conditioned flow are trained while existing shape/material VAEs and flows are frozen. New connectivity combines with inherited geometry/PBR materials to form an asset. Flood fill uses directed exp(alpha·BDF-difference) weights and super-source Dijkstra,with meeting owners recovering the wireframe. Soft BCE is evaluated only at valid intersections and normalized by total weight;normalized BDF>0.999 receives increased vertex weight.

### Experimental protocol

Filter approximately 180K TexVerse training assets. Use 8 H200 GPUs, batch 8, 16 hours for the BDF VAE and 24 hours for its flow, learning rate 1e-4, weight decay 0.01 and CFG condition dropout 0.1. Upstream-prior pretraining is separate. Toys4K groups contain 200 objects with 0–10K faces and 100 with 0–40K faces; sample 30K surface points per mesh. First generate a TRELLIS.2 dense mesh from the input image. AR baselines receive its surface points, while BDF also receives its shape latent; the generated dense mesh is the geometry reference. An additional 100 outputs with approximately 8K–12K faces are compared with QEM at matched output face counts. Same-version Table5 reports512/1024-cascade stages in seconds:sparse4/4.1,shape2.7/16.2,material1.9/8,BDF2.7/13.5,decode1.1/1.7 and flood1.7/8.7,totaling14.1/52.2 with peak7086/9841MB,excluding I/O. The table leaves the timing GPU unspecified;separate it from training H200 hardware.

### Data and split units

TexVerse supplies approximately 180K training assets with geometry, connectivity and material; BDF labels exist only on intersected grid edges. Toys4K evaluation uses 200-object and 100-object complexity groups whose intersection size is unspecified. Additional QEM evaluation uses 100 outputs. Object counts, output face counts and 30K sampled points remain separate units. The author project/repository provides method and codec entry points; data access/licenses follow original TexVerse/Toys4K releases. Main geometry tables use a generated dense reference; leakage and accuracy relative to original artist assets require independent measurement.

### Metrics

The main CD display is labeled ×10^-3; preserve its printed values. HD and absolute normal consistency measure surface retention relative to the generated dense reference. Vertex-reconstruction F1 uses tolerances of 0.5/1/2/3 voxel lengths, separate from 30K-point surface metrics. Same-face-budget QEM controls output complexity. BDF labels are normalized as (3x-1)/2, with BCE on valid intersections and extra weight near vertices. Measure closure, manifoldness, face orientation and original-object accuracy as separate output properties.

### Results and ablations

For the 0–40K-face group, displayed CD is 0.123 versus MeshRipple 15.584, HD 0.051 versus 0.299, and normal consistency 0.884 versus 0.818. At matched face counts, 1024-cascade CD is 0.075 versus Open3D 0.112; the 512 setting gives 0.082 and dense self-comparison 0.052. Vertex F1 at 0.5 voxel is 0.599 for decoupled BCE, 0.493 for decoupled MSE and 0.368 for joint VAE, with CD 0.006/0.008/0.032. These tables respectively evaluate generated-dense geometry retention, complexity matching and autoencoder vertex reconstruction, retaining their display multipliers and tolerances. Separately,GT-shape-conditioned Table6 gives displayed CD0.121,HD0.049 and NC0.903 for the0–40K group. Separate GT-low-poly shape-latent encoding from the main generated-dense condition and retain the CD multiplier.

### Conditions and limitations

The main geometry reference is the TRELLIS.2 generated dense surface, so the values quantify retention of that geometry; original-object accuracy needs an independent reference. Control the different information interfaces of AR surface points and the additional BDF shape latent separately. Small faces without grid-edge intersections can disappear, self-intersections can disrupt flood propagation, and finite resolution affects connectivity recovery. Total costs include frozen shape/material modules and the new BDF model. Public implementation entry points provide a codec; generative VAE/flow training and complete inference have separate resource requirements. Report the decoding manifold-check profile alongside output topology statistics.

## IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing

Primary metadata authors: Tao Hu; Jiaxin Ai; Licheng Wen; Xueheng Li; Shu Zou; Siqi Li; Nianchen Deng; Xinyu Cai; Hongbin Zhou; Pinlong Cai; Daocheng Fu; Yu Yang; Hairong Zhang; Botian Shi; Xuemeng Yang

Read-version authors: Tao Hu; Jiaxin Ai; Licheng Wen; Xueheng Li; Shu Zou; Siqi Li; Nianchen Deng; Xinyu Cai; Hongbin Zhou; Pinlong Cai; Daocheng Fu; Yu Yang; Hairong Zhang; Botian Shi; Xuemeng Yang

EMNLP 2026 proceedings PDF; 22 pages · EMNLP 2026

[Paper](https://aclanthology.org/2026.emnlp-main.1466/) · [PDF](https://aclanthology.org/2026.emnlp-main.1466.pdf) · [Code](https://github.com/KnowledgeXLab/IterCAD)

### Method

An OCCT sandbox returns orthographic views, dimensions and compiler feedback for CadQuery actions. Train a Qwen3.5-4B agent with20K expert SFT trajectories,8K on-policy teacher corrections and GSPO on2K hard tasks. Geometry-Viable Prefix Masking truncates policy-loss tokens after consecutive execution failures or geometric stalls, and clamps negative trajectory advantages to zero for the surviving prefix. Visual renders enter RL/inference as dialogue observations;reward combines geometry,format and progress. Progress requires at least2 executable turns,a valid first turn and monotonically decreasing CD below a threshold. For truncated trajectories,GVPM clamps negative advantages on retained prefixes to0.

### Experimental protocol

Use 20K expert and 8K on-policy SFT trajectories, then 2K hard drawing tasks for RL. Train on 8 A100 GPUs; SFT runs 3 epochs and RL uses trajectory groups of 8, at most 5 interaction turns, and a GVPM window of 2. Evaluate 1000 drawing tasks, 200 editing tasks, 8046 Text2CAD parts and 200 CADPrompt instructions. The same agentic prompt, sandbox, feedback and maximum turns apply across compared models. Unit-diagonal, centered geometry is used for CD. SFT/RL learning rates are1e-5/1e-6 and format/progress weights0.5/0.2;the geometric reward is piecewise linear between delta_min and delta_max. Appendix D describes all IterCAD-Draw results as pass@2;map repeated-candidate selection/aggregation to the evaluation implementation.

### Data and split units

IterCAD-Draw has1000 test drawing tasks,IterCAD-Edit200 Fusion360-history-derived editing tasks,Text2CAD8046 parts and CADPrompt200 instructions. Count28K training trajectories and2K RL tasks separately. Appendix C.1 reports exclusion of Draw/Edit test instances and a scripted cross-split exact/near-duplicate check with no overlap,printing minimum normalized CD1.10. Record its scale separately from main-table CD×1000;public split IDs and external-benchmark/pretraining overlap need independent checks.

### Metrics

Invalid ratio; mean/median CD on valid executions, displayed x10^3; full-population CD tolerance-recall and normalized AUC-TR. Sweep x=-log10(tau) over [1,5] using 401 uniformly spaced values; trapezoidal integration is divided by interval length 4. Failed, missing, non-finite and negative final_cd records remain in the denominator with zero recall. Average turns measures interaction length.

### Results and ablations

Draw agentic workflow: invalid ratio 0.30% and AUC-TR 0.61; the Qwen3.5-4B backbone gives 64.60% and 0.24. Adding GVPM changes AUC-TR from 0.58 to 0.61 and average turns from 2.51 to 2.97. Edit AUC-TR is 0.54 versus GPT-5 0.79. Text2CAD mean CD is 10.92 versus CAD-Coder 6.54, while invalid ratio is 0.64% versus 1.45%. These results use different task populations. On the Hard subset,CD>0.01 defines failure:86/500=17.2%,separate from execution-invalid IR. AUC-TR is0.57/0.60 when removing RL/inference visuals versus0.61 in full;visuals are observations,not an additional reward term.

### Conditions and limitations

Mean turns near 3 does not establish that most samples succeeded on the first turn. Prefix selection and one-sided advantage clamping are biased training heuristics, with no unbiased credit-assignment guarantee established here. Executable single-part geometry does not establish manufacturing intent, assembly functionality or maintainable feature trees. Appendix D states that all IterCAD-Draw results use pass@2;candidate selection and aggregation need explicit implementation mapping before comparing sampling budgets.

## Rethinking 3D Shape Generation: Diffusion over Superquadrics

Primary metadata authors: Zhiyang Liu; Wanze Li; Yuwei Wu; Chengran Yuan; Jiawei Sun; Rui Zheng; Marcelo H Ang Jr

Read-version authors: Zhiyang Liu; Wanze Li; Yuwei Wu; Chengran Yuan; Jiawei Sun; Rui Zheng; Marcelo H Ang Jr

ICML 2026 PMLR volume 306 proceedings PDF; 18 pages;first preprint 2026-06-08;observed arXiv 2606.08957v1 dated 2026-06-08. Exact release day of the read formal version unspecified;proceedings publication2026-09-29 and conference2026-07 are separate. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/liu26eo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26eo/liu26eo.pdf)

### Method

Represent each of 128 slots with translation, a 6D rotation, axis lengths, two shape exponents and existence: 15 float32 values per slot. Zero padding and existence scores preserve variable cardinality; volume sorting reduces permutation ambiguity. After denoising, analytically sample primitive surfaces, remove points internal to overlaps and use farthest-point sampling. Parameter clamping enables constrained sampling.

### Experimental protocol

Fit ShapeNet Chair/Airplane/Car assets with Marching-Primitives before model training. Train category-specific models for 4000 epochs, batch 64, on one RTX4090, approximately 2 hours and 2GB working memory per category. Sampling uses 100 denoising steps with batch 1. Evaluation decodes to 2048 surface points. The table cites mixed timing sources, largely RTX3090 baselines, while the reported training/setup uses RTX4090. Adam uses LR1e-4 and existence threshold0.5. The separate class-conditioned joint model trains on about8000 objects for6 hours on one RTX4090 and evaluates1000 generated objects per category;its category index passes through a3-layer MLP.

### Data and split units

ShapeNet Chair/Airplane/Car with pre-fitted primitive decompositions. Per-category train/test counts and asset-level decomposition-quality filters are unspecified in the selected main-text reading. Extracted Airplane/Chair/Car primitive counts have P90 values17/36/38 and maxima52/123/100,all below the128-slot cap. The joint-model approximately8000-object training collection is separate from per-category counts. Dataset licensing/access follows ShapeNet;primitive fitting and its label errors belong to preprocessing.

### Metrics

CD-based 1-nearest-neighbor accuracy, ideally near 50%, and coverage, higher is better; diffusion-state bytes; denoising time. Point-cloud sampling and overlap filtering affect distributional metrics.

### Results and ablations

128x15 float32 values occupy 7680 bytes, or 7.5 KiB; the paper labels the table entry to approximately 7 KB. Denoising takes 0.6 seconds in the stated setup. Chair 1-NNA/COV are 53.80/51.31 versus DiT-3D 49.11/52.45; Airplane gives 61.92/46.77. In the Chair ablation, existence scores change 1-NNA from 93.32 to 58.36; the final volume-ranked model gives 53.80. The joint-model Chair/Airplane/Car1-NNA/COV pairs are55.70/50.19,60.20/45.36 and61.11/47.78. Table2 final Chair COV is51.31;the nearby sorting prose prints51.13,so use the labeled table value with its source scope.

### Conditions and limitations

A bounded smooth primitive vocabulary loses thin structures, sharp edges and complex topology. Parameter non-identifiability and imperfect primitive fitting affect targets. The 0.6-second measurement excludes primitive fitting and arbitrary-resolution point sampling/FPS. Mixed hardware prevents interpreting table times as a controlled end-to-end speed ranking. Gram-Schmidt decoding needs nonzero, non-collinear input vectors. Overconstrained parameter clamping can create degenerate assemblies.

## HIVE-3D: Hierarchical Voxel Enhancement for High-Quality 3D Scene Generation

Primary metadata authors: Bin Zang; Wenting Zheng; Xiaoliang Luo; Zhiyuan Fang; Shi Li; Lvchun Wang; Wei Yu; Yi Zhao; Tian Xie; Yuchi Huo; Rengan Xie

Read-version authors: Bin Zang; Wenting Zheng; Xiaoliang Luo; Zhiyuan Fang; Shi Li; Lvchun Wang; Wei Yu; Yi Zhao; Tian Xie; Yuchi Huo; Rengan Xie

ICML 2026 PMLR volume 306 proceedings PDF; 19 pages;first preprint 2026-07-15;observed arXiv 2607.13468v2 dated 2026-08-10. Exact release day of the read formal version unspecified;proceedings publication2026-09-29 and conference2026-07 are separate. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/zang26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zang26c/zang26c.pdf) · [Code](https://github.com/xbdff/HIVE-3D-Code)

### Method

Start with TRELLIS scene generation. Florence2 and SAM2 produce hierarchical image regions; cross-attention scores map masks to sparse voxel components. Train projection/cross-attention adapters on a frozen structure-flow model, conditioned on coarse voxels and enhanced image crops. Amodal3R completes occluded components; scale estimation and RANSAC registration place refined components back into the coarse layout. Attention matching averages heads0/4/12. The coarse64³ voxel grid encodes to16x16x16x8 and reshapes to16 tokens of width2048. Scale is the ratio of mean surface-to-centroid distances before rigid registration,which uses FPFH correspondences and RANSAC without scale estimation.

### Experimental protocol

Train adapters on 10000 Objaverse-XL assets rendered from 24 viewpoints, using 4 RTX4090 GPUs. The image condition is 518x518; a sparse VAE encodes coarse voxels. Evaluate single-image scene generation on 3D-FRONT and real photographs. Recursion depth and voxel conditioning are separate ablations. Exact evaluation sample counts and training-step budget are unspecified in the main setup;the embedded appendix supplies the adapter training schedule. Appendix training uses100000 iterations,total batch24,about3 days on4 RTX4090s,AdamW LR1e-4/decay1e-2,CFG dropout10% and EMA0.9999. RANSAC uses voxel0.0156,normal radius0.0312,FPFH radius0.0780,200 neighbors,correspondence threshold0.0234,edge similarity0.9,3-point samples,100000 iterations and confidence0.999.

### Data and split units

Objaverse-XL: 10000 training assets, 24 rendered views per asset; 3D-FRONT and real scene photographs for evaluation. Assets, image-voxel pairs, scene components and complete scenes are separate units.

### Metrics

Scene CD, F-score, volumetric IoU and average scene-generation time; rendered SSIM/PSNR/LPIPS/CLIP for visual ablations. Registration appearance metrics are separate from explicit transform error and physical validity.

### Results and ablations

Relative to TRELLIS, CD changes from 0.0038 to 0.0035 and displayed F-score from 81.29 to 84.34; IoU falls from 0.8603 to 0.7449 and runtime rises from 6.3 to 36.5 seconds. Depth 1 to 3 improves PSNR from 10.13 to 11.89 while LPIPS worsens from 0.38 to 0.41. The separate voxel-SR ablation gives LPIPS 0.35 versus 0.38 without SR. Appendix runtime lists node/depth1/1→4/2 with segmentation+SR0.00→19.35s and generation59.3→98.1s,including loading/initialization in that stated measurement scope. Keep these columns separate from the main36.5s average until population,cache and timer boundaries are mapped;do not sum overlapping columns. Image-space SSIM/LPIPS is0.79/0.33 versus TRELLIS0.80/0.31 despite higher PSNR13.39 versus13.31.

### Conditions and limitations

Detection, segmentation, crop enhancement, completion and registration add error propagation and compute. Local detail gains do not guarantee improved occupied volume or physically valid placement. The initial coarse layout remains an anchor and can retain global mistakes. Scale and registration corrections are operational requirements, not automatic consequences of voxel conditioning. Recursion depth changes both detail and total budget. The author release documents flat-root component configurations in its public demo;the paper recursive hierarchy needs a separate release-to-experiment mapping. Main-table and initialization-inclusive appendix runtimes have different stated scopes.

## CG-MLLM: Captioning and Generating 3D content via Multi-modal Large Language Models

Primary metadata authors: Junming Huang; Chi Wang; Letian Li; Guangkai Xu; Donglin Huang; Hao Chen; Qiang Dai; Weiwei Xu

Read-version authors: Junming Huang; Chi Wang; Letian Li; Guangkai Xu; Donglin Huang; Hao Chen; Qiang Dai; Weiwei Xu

ICML 2026 PMLR volume 306 proceedings PDF; 16 pages;first preprint 2026-01-29;observed arXiv 2601.21798v2 dated 2026-05-15. Exact release day of the read formal version unspecified;proceedings publication2026-09-29 and conference2026-07 are separate. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/huang26be.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26be/huang26be.pdf) · [Code](https://github.com/dreaming-huang/CG-MLLM)

### Method

Initialize TokenAR and BlockAR from Qwen3-VL. A mixed causal/block-bidirectional attention mask supports sequential text and parallel 3D blocks; geometry tokens share positional indices within a block. Freeze the 64-dimensional Hunyuan3D-2.1 SpatialVAE with spatial downsampling factor 20. Generate geometry through the latent block and obtain materials from a separate Hunyuan material generator.

### Experimental protocol

Use LLaVA-OneVision for image-text tasks and Trellis500K plus selected high-aesthetic Objaverse++/MIX assets for geometry; hold out Toys4K. Train on 16 H20 GPUs with a progressive 512-to-4096 geometry-token budget, condition dropout 0.9 to 0.1 and learning rate 1e-4 to 5e-5. Sampling uses 50 steps and CFG 7.5. The user study contains 100 questionnaires and approximately 2400 evaluation points; these units do not establish 100 distinct participants. Main training maximum sequence budget grows36864→51200. The separate8-GPU cost table fixes20480 tokens per GPU:512→4096 geometry tokens changes total samples300→100 and3D samples118→32,so memory75→43GB is batch-conditioned.

### Data and split units

Trellis500K and Objaverse++/MIX geometry assets; LLaVA-OneVision image-text examples; Toys4K held-out evaluation. Asset, rendered image, short synthetic caption, questionnaire and rating counts are distinct. A complete asset-level leakage audit is unspecified in the selected setup. The selected Objaverse++ aesthetic score is3. Surface preprocessing initially presamples124928 uniform and124928 importance points,then uses uniform points only. Report source asset licenses and access separately from the model repository.

### Metrics

Rendered p-FID/p-KID, lower is better; CLIP-IQA+, MUSIQ, CLIP alignment and user ratings, higher is better. Captioning uses BLEU-1, ROUGE-L and METEOR, with image-input and 3D-latent-input methods grouped separately.

### Results and ablations

p-FID is 12.55 versus ShapeLLM-Omni 13.11 and TRELLIS 7.36; CLIP alignment is 84.47 versus Hunyuan3D-2.1 85.11. Image-input caption BLEU-1 is 13.51 versus Qwen3-VL-2B 3.13; the separate 3D-latent-input 3D-LLM row gives 16.91. Increasing the geometry-token budget from 512 to 4096 changes p-FID from 15.61 to 12.55 in the reported ablation. Its inference cost table reports512/4096/5120 geometry tokens at12/35/45 seconds and9/11/12GB. These sampling costs and the8-GPU training-step table have separate denominators.

### Conditions and limitations

Materials are supplied by an external generator. Image captioning and latent-geometry captioning use different input information. Most training captions are short and synthetic. Under a fixed per-GPU token budget, increasing geometry tokens reduces batch size, so memory trends require the matching batch condition. Negative AdaLN and importance-point-sampling results apply to the tested configurations.

## CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization

Primary metadata authors: Ghadi Nehme; Eamon Whalen; Faez Ahmed

Read-version authors: Ghadi Nehme; Eamon Whalen; Faez Ahmed

ICML2026 PMLR306 proceedings PDF,25pages;proceedings published2026-09-29,the readPDF independent release date unspecified. First date2026-05-02 retained from existing arXiv record. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/nehme26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/nehme26a/nehme26a.pdf) · [Code](https://github.com/ghadinehme/CADFit)

### Method

CADFit recovers an executable CadQuery program for a supplied mesh. Planar clusters/axis-aligned slices produce sketches fitted with lines/arcs/circles; DINO plus a 3-layer MLP estimates sketch compatibility. Bounded extrude/revolve parameter sweeps use one-sided CD to form candidates, followed by volumetric-IoU greedy addition and backward pruning. UNION fills underfit residuals, CUT removes overfit residuals, and fillet/chamfer operations refine features; the CAD kernel rejects execution failures. The learned prior filters candidates while geometry optimization recovers the target program. The outer loop fits under-/over-residuals separately and integrates their programs using UNION/CUT. Inside it,a bounded parameter sweep uses one-sided surface CD to retain compatible candidates,and IoU greedy selection/backward pruning controls the set. Both loop budgets,kernel validity and input-mesh quality determine recovery cost.

### Experimental protocol

Mesh-to-CAD uses 300 complex DeepCAD test shapes, 300 Fusion360 Gallery shapes and 300 ABC objects per group, with STEP-face windows 1–15/16–150/151–1500. Image-to-CAD uses 150 objects per ABC group and 1 isometric image per object, followed by Hunyuan3D, watertight processing, Taubin smoothing and decimation. Rigid/global-scale alignment precedes CD/IoU, with GT normalized to [-1,1]³. The no-prior ablation samples 100 loops randomly. The method independently samples profiles by compatibility probability, while Table4 discusses a ranked subset; specify these selection semantics separately. Account for kernel calls, candidate budgets and upstream image generation separately. For the same input mesh,distinguish the paper’s probability inclusion,Table4 ranked subset and the read commit’s optional threshold filter. The release defaults to filtering off and beam refinement on,with beam width12/depth8;record these profiles before comparing903.7/311.8s and candidate budgets.

### Data and split units

The official DeepCAD test split supplies 300 high-STEP-face-complexity shapes. Fusion360 Gallery supplies 300 shapes approximately uniform in face complexity. ABC supplies 300 Easy/Medium/Hard objects per group and separately 150 image-input objects per group. Object counts, analytic STEP faces and output triangle faces are distinct units. The upstream generated mesh and original CAD target are different geometry references. The prior labels sketches from their use in optimization-recovered programs; exact training/test overlap controls require original dataset documentation. The project links implementation; data access/licenses follow original DeepCAD/Fusion360/ABC releases.

### Metrics

Aligned symmetric CD, volumetric IoU and invalid-program ratio IR measure surface error, solid overlap and execution validity separately; report program length and runtime in seconds alongside them. Alignment removes absolute pose/scale error, while IoU matching cannot identify a unique design history. Table3 compares IoU and valid program length on 300 complex DeepCAD objects. Mesh-input and image-input settings have different sample counts; retain explicit candidate selection, search and upstream/downstream costs.

### Results and ablations

ABC Hard mesh-to-CAD IoU is 0.662 versus Cadrille 0.438, CD 0.032 versus 0.040, and IR 0.000 versus 0.013. Image-to-CAD Hard IoU is 0.380 versus CAD-Recode 0.237, with CD 0.041 versus 0.074. The prior changes Hard runtime from 903.7 to 311.8s and IoU by +0.2285; Easy runtime changes from 303.0 to 213.3s and IoU by -0.0033. In complex DeepCAD Table3, 69.8% win both IoU and length, 25.3% win only IoU, 3.9% win only length and 1.1% win neither; retain the table-rounded percentages.

### Conditions and limitations

Supplied target geometry determines the optimization objective/residuals, supporting editable program recovery and inverse modeling; the image task inherits its shape prior from an upstream generator. The bounded operation set, sketch extractability and watertight Boolean assumptions constrain recovery. Design intent, globally shortest programs and manufacturing constraints require separate tests. Record paper probabilistic selection, table-ranked wording and concrete release filtering/search profiles separately. Fix candidate count, prior switch and search strategy when timing; report aligned scores and upstream-generation latency separately.

## 3D MeanFlow: One-Step Point Cloud Completion and Generation via Average-Velocity Transport

Primary metadata authors: Haowen Zhong; Jiujun Cheng; Haowen Wang; Chao Wei; Lu Yang; Qichao Mao; Shangce Gao

Read-version authors: Haowen Zhong; Jiujun Cheng; Haowen Wang; Chao Wei; Lu Yang; Qichao Mao; Shangce Gao

ICML 2026 PMLR volume 306 proceedings PDF; 29 pages;first-preprint date unspecified. Exact release day of the read formal version unspecified;proceedings publication2026-09-29 and conference2026-07 are separate. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/zhong26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26b/zhong26b.pdf)

### Method

Use a permutation-equivariant network to learn interval-averaged velocity, with a JVP-constructed stop-gradient consistency target and a Chamfer shape regularizer. One-step sampling applies X0=X1-vbar; optional few-step composition refines the output. PointPlug predicts completion benefit from pre-completion proposal features, completes up to two selected car RoIs per frame and uses completed geometry to refit boxes and scores. Completion masks suppress observed-point updates. The appendix defines a256-dimensional invariant prior and a pointwise decoder with widths3→128→256→512→256→128→3. Its JVP uses state/time-pair/prior tangents(v_miss,0,1,0),holding the shape prior fixed.

### Experimental protocol

Train independent ShapeNet Airplane, Chair and Car models. Render 20 partial views per test shape, sample 200 visible points per view and output 2048 points, then average over partials. Report own batch-1 per-shape forward time on an A800; main-table baseline times are inherited from their papers. Evaluate car-only completion inside nuScenes and KITTI detector pipelines with end-to-end per-frame latency. Adam uses LR1e-4,beta1=0.5,decay0,LR factor0.998,clip1,batch64 and2500 epochs;decoder EMA0.9995. The appendix matched A800/batch1/2048-point rerun gives PointFlow/PVD/DPF-Net/PSF times0.184/20.37/0.227/0.061s versus3DMF0.005/0.013s. PointPlug trains a detector-specific ACG;its appendix lists a pre-completion BEV-IoU feature at inference alongside a separate predicted-IoU feature. The runtime reference/estimator for the former and train/test feature mapping need specification before treating this as a deployable no-oracle gate.

### Data and split units

ShapeNet category-specific training/test shapes, each test shape evaluated through 20 partial inputs of 200 points, with 2048 output points. nuScenes validation and KITTI test data support detection evaluation. Shape, partial, frame and proposal/RoI are different counting units. The footprint table reports2458 training shapes/352 test shapes and8.5 training hours for its stated configuration;it does not identify these as every category combined. CID normalization uses training-split statistics,while each detector gets its own CID/ACG;explicit frame/scene separation and runtime feature availability remain comparison conditions.

### Metrics

Completion CD displayed x1000 and EMD x100, lower is better; unconditional-generation 1-NNA should approach 50%. Detection uses AP/NDS and end-to-end latency per frame; point-sampling forward time per shape is a separate measure.

### Results and ablations

One step takes 0.005 seconds, with Airplane completion CD 0.639 versus PointFlow 0.403; five steps take 0.013 seconds and give CD 0.369. FSHNet pipeline time changes from 123 to 129 ms and mAP from 68.1 to 68.5. Increasing the completion cap to K=3 reduces mAP to 67.9. Raising shape-loss weight lambda from 0 to 2 changes one-step Car CD from 1.529 to 1.224; lambda=5 regresses to 1.431. On the ordering stress test,1NFE CD is1.224 matched and1.225+/-0.002 under10 random input permutations;the order-sensitive baseline changes1.276→1.640+/-0.429. On the Car step ablation,5/10/100 steps give CD0.975/0.982/1.235 at13/27/189ms,so increasing NFE is not uniformly beneficial.

### Conditions and limitations

One-step quality varies by class and metric. A learned average-velocity update is an approximation; the training identity does not guarantee an exact solved trajectory. Point sets carry no mesh connectivity or textures. Cross-paper baseline times use different hardware. PointPlug cannot recover objects without detector proposals and does not replace the scene point cloud. Improvements beyond 50 m are outside the official nuScenes 0-50 m aggregate. The completion prose masks velocity supervision to missing points,while the pseudocode writes an unmasked v target through an abstract metric;the exact loss-mask implementation is needed. Main and appendix time-pair sampling descriptions also require a common explicit sampler. The pre-completion BEV-IoU entry retained in the stated inference feature vector needs an observable runtime estimator or reference;the printed detection gains do not establish that access condition.

## SphericalDreamer: Generating Navigable Immersive 3D Worlds with Panorama Fusion

Primary metadata authors: Antoine Schnepf; Karim Kassab; Flavian Vasile; Andrew I. Comport

Read-version authors: Antoine Schnepf; Karim Kassab; Flavian Vasile; Andrew Comport

ICML 2026 PMLR volume 306 proceedings PDF; 30 pages · ICML 2026

[Paper](https://proceedings.mlr.press/v306/schnepf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/schnepf26a/schnepf26a.pdf) · [Code](https://github.com/AntoineSchnepf/SphericalDreamer)

### Method

Generate RGB panoramas and monocular depths, select foreground masks using SAM/depth boundaries, and inpaint a background layer with row-wise maximum depth. Open and deform neighboring spherical point clouds into capsule connection regions. Inpaint intermediate RGB with FluxFill, then solve a k-NN graph Dirichlet-displacement problem to align new depth to existing boundaries. Lift only newly generated regions and assemble the scene. Build an inverse-distance-weighted k-NN graph over synthesized and narrow-boundary back-projected points,minimize squared displacement differences and fix boundary displacements. This solves a smooth displacement field. Valid Dr regions retain their original depth;only filled regions lift new points.

### Experimental protocol

Use N=3 panoramas in the main outdoor/natural-scene comparison. Scale-align worlds, then sample 20 rotation-only, 20 translation-only and 20 combined camera poses per scene; use perspective renders for quantitative metrics. Table10 reports 39m19s total on one A100, including 2m36s video rendering; harmonic blending takes 14m41s. Read the component timing separately from the headline total.

### Data and split units

Main comparisons use shared text prompts;image-conditioned baselines receive a Flux image from the same prompt. Appendix Table4 lists6 named prompts,but repeated seeds and realized-world counts per table are unspecified. The20 rotation/20 translation/20 combined cameras per scene total60 repeated views;N=3–7 counts construction panoramas. A separate Replica2K table evaluates the depth-estimation module;its dataset name is not an observed sample count. Complete generated worlds lack paired3D truth. Audit data,models,input images and code access/licenses separately.

### Metrics

Non-reference BRISQUE image quality, lower is better; coverage is the fraction of pixels receiving a projected world point, higher is better. These assess rendered appearance and image occupancy under sampled camera trajectories. Appendix ablations add CLIP-Score, C-CLIP, CLIP-IQA and Q-Align. Depth completion separately measures cross-boundary absolute Depth Transition Score and GT MAE in a narrow missing-region band;Replica2K reports AbsRel/RMSE/SI-RMSE and delta thresholds. Evaluate local boundary smoothness,module depth accuracy and complete-world geometry/traversability separately.

### Results and ablations

Combined-trajectory coverage is 0.999 versus WonderJourney 0.404 and LayerPano3D 0.594; BRISQUE is 41.73 versus 61.68 and 76.74. In the separate component-ablation table, interpolation instead of harmonic blending gives coverage 0.9835 and BRISQUE 45.4247, versus full LDP+HB 0.9993 and 43.4709. Completion Table8 gives HB transition/band MAE0.00328/0.00079 versus interpolation0.00389/0.03067;Replica2K module Table9 gives AbsRel/RMSE/SI-RMSE0.1605/0.6008/0.2039. Interpret these independent protocols separately from the main-world BRISQUE table.

### Conditions and limitations

Non-background coverage does not establish correct geometry, walkable ground or collision-free motion. Row-wise background depth and panoramic depth errors can curve planar urban/interior surfaces. Smooth displacement and boundary agreement do not guarantee rigid or injective geometry. The reported Table10 total timing includes rendering; larger N also changes scene extent and processing cost.

## PhysForge: Generating Physics-Grounded 3D Assets for Interactive Virtual World

Primary metadata authors: Yunhan Yang; Chunshi Wang; Junliang Ye; Yang Li; Zanxin Chen; Zehuan Huang; Yao Mu; Zhuo Chen; Chunchao Guo; Xihui Liu

Read-version authors: Yunhan Yang; Chunshi Wang; Junliang Ye; Yang Li; Zanxin Chen; Zehuan Huang; Yao Mu; Zhuo Chen; Chunchao Guo; Xihui Liu

ICML 2026 PMLR volume 306 proceedings PDF; 10 pages · ICML 2026

[Paper](https://proceedings.mlr.press/v306/yang26cf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26cf/yang26cf.pdf)

### Method

A Qwen2.5-VL planner takes an image, TRELLIS initial voxels encoded with PartField and optional part masks. It predicts boxes, hierarchy, joint types and physical attributes, with 64 quantized coordinate tokens and two box delimiters. Independent two-layer kinematic MLPs encode an8-value origin/axis/limit vector as a KineVoxel. Inject it into the geometry transformer with a joint-type embedding and use joint conditional flow matching with kinematic-loss weight10. A position-aware3D convolution after PartField produces512-dimensional embeddings. KineVoxels concatenate with geometry latents along the sequence after downsampling,before the middle transformer. The66 new vocabulary entries comprise64 coordinate tokens and2 box delimiters;each bbox uses6 coordinate tokens.

### Experimental protocol

Annotate 150K selected Objaverse objects using a multimodal model followed by human screening/correction. These annotations cover physical attributes and joint types; continuous axis supervision comes separately from PartNet-Mobility and Infinite-Mobility. Evaluate 200 PartObjaverse-Tiny objects, 1000 PhysXNet objects, 1000 category-sampled PhysDB cases and 340 articulated objects. Separate optional masks, PartField ground-truth part counts, common-five-category joint tests and all-category joint tests.

### Data and split units

PhysDB: 150000 part-structured Objaverse objects across seven broad categories, with human-screened model annotations. PartNet-Mobility/Infinite-Mobility supply numerical joint supervision. Evaluation populations contain 200,1000,1000 and340 objects/cases for different tasks. Training/evaluation asset overlap controls, complete split identities and licensing/access details are unspecified in the selected paper setup.

### Metrics

Geometry CD/F1 after normalization to [-0.5,0.5]; bounding-box and voxel IoU; paper-labeled property MAE and textual CLIP similarity; joint-axis/pivot errors on common-five and all-category populations. Absolute-scale MAE uses cm on PhysXNet and m on PhysDB. Interpret categorical-property MAE with its encoding.

### Results and ablations

PhysXNet table-displayed CD is 9.21 versus PhysXGen 9.81; absolute-scale MAE is 11.04 versus25.83 cm. PhysDB scale MAE is 0.37 versus1.08 m. On the 340-object articulated population, all-category axis/pivot errors are 0.164/0.096 versus ArticulateAnything 0.694/0.197. Bounding-box IoU is 36.32% without a mask and42.95% with a mask. Full all-category joint-axis/pivot errors0.164/0.096 compare with0.292/0.141 without joint-type embeddings and0.204/0.120 without the independent kinematic encoder;retain separate common-5-category full values0.101/0.071.

### Conditions and limitations

150K annotated objects do not mean150K precisely measured joint axes. Inferred material/mass and functional-text similarity do not measure real dynamics. Input masks, oracle part counts and pre-generated voxels alter available information. Simulation-import examples are qualitative; the selected experiments provide no systematic manipulation-success or collision-rate benchmark. Main-text compute/step budgets and complete split leakage controls are unspecified.

## CRAG: Can 3D Generative Models Help 3D Assembly?

Primary metadata authors: Zeyu Jiang; Sihang Li; Siqi Tan; Chenyang Xu; Juexiao Zhang; Julia Galway-Witham; Xue Wang; Scott A. Williams; Radu Iovita; Chen Feng; Jing Zhang

Read-version authors: Zeyu Jiang; Sihang Li; Siqi Tan; Chenyang Xu; Juexiao Zhang; Julia Galway-Witham; Xue Wang; Scott A. Williams; Radu Iovita; Chen Feng; Jing Zhang

ICML 2026 PMLR volume 306 proceedings PDF; 15 pages · ICML 2026

[Paper](https://proceedings.mlr.press/v306/jiang26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ab/jiang26ab.pdf) · [Code](https://github.com/ai4ce/CRAG)

### Method

Reuse TripoSG VAE decoded latents to encode variable-length fragments sampled in proportion to area. Couple a per-fragment SE(3) flow branch with a whole-shape latent-flow branch through zero-initialized bidirectional cross-attention adapters at each layer. Use optional frozen DINOv2 image features. Warm up assembly, then activate joint generation and fine-tune both branches. All three modules have21 layers,with assembly/generation/adapter widths768/2048/512 and heads12/16/8. Each part has a dedicated learnable pose token,separate from decoded VAE geometry tokens. Joint-adapter output weights/biases start at zero before bidirectional cross-attention coupling.

### Experimental protocol

Train separately for semantic part assembly and fracture reassembly. Paper setup uses100K assembly warm-up steps and150K joint steps on32 H200 GPUs for approximately3 days; global batches256 then128. PartNeXt assembly uses15563 training/3903 evaluation shapes with2–20 parts; generation uses a distinct4626-shape evaluation population. Compare complete/missing parts and with/without reference images. Completion baselines receive ground-truth pre-aligned fragments and an image, while CRAG solves alignment jointly. CFG image dropout rises from0.1 to0.5,and warm-up samples t uniformly. The pinned selected stage2 YAML sets max_steps100000,batch4,and inherits a stage1 configuration outside the selection. Keep the paper150000-step joint stage separate from this snapshot;map complete overrides,global batches and checkpoints independently.

### Data and split units

PartNeXt semantic parts:15563 training and3903 assembly-evaluation shapes from23519 assets; the separate generation evaluation uses4626 shapes. Breaking Bad everyday and virtually fractured MorphoSource support fracture tasks; the prose describes3347 samples across10 categories,while Table6 lists8 anatomical groups totaling3347. FRACTURA provides qualitative real-scan examples. Shape, fragment and fracture augmentation are distinct units; complete asset-level overlap accounting is unspecified. Table6 group counts1130/1015/489/198/173/129/125/88 sum to3347. The taxonomy mapping between10 categories and8 groups is unspecified;retain both scopes.

### Metrics

Assembly uses Euler-angle rotation RMSE, translation RMSE, part accuracy defined by per-part CD<10^-2 and full-shape CD. Generation uses displayed CD-L1 x10^-2, CD-L2/EMD x10^-3 and F-scores at1%/5%. Count empty/degenerate marching-cubes outputs as decoding failures and report their population separately from geometric means.

### Results and ablations

Without images, complete PartNeXt PA is61.67 versus GARF58.19, while CD is3.31 versus3.10. Missing-part Breaking Bad PA is92.03 versus85.55 and CD0.52 versus3.43. Under a fixed image condition, assembly-only PA/CD are62.29/2.69 and coupled assembly+generation gives65.89/2.40. In the distinct4626-shape generation population, TripoSG has1157 decoding failures (25.0%) and CRAG0%; the exact geometric-mean denominator requires separate specification.

### Conditions and limitations

Observed fragments and reference images provide different information from image-only generation. Symmetric/interchangeable parts can defeat semantic interpretation of PA/CD. Thin shells, truncated-distance encodings and open surfaces produce pose ambiguity, lost details or unwanted closing. Plausible completion does not recover uniquely true missing geometry or prove collision-free contact. The fixed source configuration and paper training budget are version-specific; preserve their differences. Keep3903 assembly-evaluation shapes separate from4626 generation-evaluation shapes.

## XSpecMesh: Quality-Preserving Auto-Regressive Mesh Generation Acceleration via Multi-Head Speculative Decoding

Primary metadata authors: Dian Chen; Yansong Qu; Xinyang Li; Ming Li; Shengchuan Zhang

Read-version authors: Dian Chen; Yansong Qu; Xinyang Li; Ming Li; Shengchuan Zhang

ICML2026 PMLR306 proceedings PDF; 18 pages; first preprint 2025-07-31; observed arXiv 2507.23777v2 revised 2025-08-06; exact release day of the read formal version unspecified. Proceedings publication2026-09-29 is separate from conference2026-07. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/chen26dn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26dn/chen26dn.pdf)

### Method

Attach D cross-attention heads to BPT hidden states. Distill backbone-generated sequences into the heads, then jointly train heads and rank16/alpha32 LoRA with backbone cross-entropy weighted50 and head losses weighted0.8^d. Accept candidate tokens whose backbone probability exceeds delta, stopping at the first rejection and resampling from that position. The LoRA update is merged for inference.

### Experimental protocol

Train on approximately10K Objaverse shapes using two A800 GPUs for about8 hours:30 head-only epochs followed by10 joint epochs. Use D=4 and delta=0.5. Generate200 test reference meshes using image examples from Hunyuan3D2.0/TRELLIS repositories and their upstream models. Sample1024 surface points per reference/output for CD/HD. Measure complete mesh-sequence time on an RTX3090. The study has70 participants,20 cases per questionnaire and1400 responses. AdamW betas0.9/0.99 and gradient-norm clip1.0 accompany cosine learning rates5e-4→5e-5 for the head stage and1e-4→1e-5 for joint training. Keep upstream-prior pretraining separate from this adaptation budget.

### Data and split units

Approximately10K Objaverse training shapes and200 upstream-generated test reference meshes. Difficulty groups occupy approximately20%/40%/40%. The reference meshes are synthetic assets generated from repository image examples. Participant, questionnaire case, response and mesh are distinct units; asset-level overlap provenance is not fully specified.

### Metrics

CD/HD, lower is better; accepted tokens per decoding step (SCR); per-step latency and full mesh-sequence latency. Watertight/two-manifold ratios are higher-is-better, boundary/nonmanifold edge ratios lower-is-better. Human preference compares shuffled anonymous meshes and wireframes.

### Results and ablations

Complete sequence time changes from257.6 to151.4 seconds, a direct ratio of about1.70; SCR and step timing give about1.71. CD changes from0.1165 to0.1168 and HD from0.2223 to0.2261. SCR is2.021, while step latency rises from40.51 to47.83 ms. Watertight and two-manifold ratios both remain0.04. The MLP+LoRA ablation has CD0.1267. Boundary-edge ratio changes0.0362→0.0320 and nonmanifold-edge ratio0.0076→0.0052. Probability-tree sampling at Ks4 increases SCR to2.036 but step latency49.08ms reduces speedup to1.68,versus independent sampling2.021/47.83ms/1.71. More accepted tokens per step can coexist with slower complete decoding.

### Conditions and limitations

Threshold acceptance and backbone adaptation alter sampling behavior; empirical quality similarity does not establish equality to the original distribution. Low surface error does not establish closed manifold topology. Synthetic-reference fidelity differs from real-asset accuracy. More heads increase verification cost. Sequence latency excludes upstream image-to-mesh creation, point sampling and texturing.

## SAMT: Generating Structured Avatar Meshes and Textures from a Single Image

Primary metadata authors: Muyu Wang; Jianzhe Gao; Xingping Dong; Yujia Wang; Wenguan Wang

Read-version authors: Muyu Wang; Jianzhe Gao; Xingping Dong; Yujia Wang; Wenguan Wang

ICML2026 PMLR306 proceedings PDF; 12 pages;exact release day of the read formal PDF unspecified;proceedings publication2026-09-29 and conference2026-07 are separate. First-preprint date and canonical arXiv ID unspecified. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/wang26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26bf/wang26bf.pdf)

### Method

Encode uniform/sharp-edge surface samples with DoraVAE into2048 tokens of dimension64. Pretrain image-conditioned DiT on general assets, then jointly adapt the backbone and rank32 LoRA on face meshes. Generate six face views at azimuths0,+/-45,+/-90 and180 degrees. Optimize global mesh scale/translation with Powell silhouette-IoU alignment, pair each face view with matching normal/canonical-coordinate renders, then super-resolve and bake textures to UV. DINOv2 conditioning uses518x518 images. Uniform and sharp-edge point sets each contain16384 samples,with separate FPS anchors/cross-attention before fusion. Alignment optimizes positive scale and translation under the canonical frontal orientation;each normal/canonical-coordinate render is paired with its corresponding face prior.

### Experimental protocol

Curate35K watertight heads from Ava-256, FaceScape and NPHM, covering1300+ identities and20+ expressions per identity. Joint adaptation uses backbone learning rate5e-6 and LoRA2e-4. Evaluate reference-free point/image/text similarity on50 cases, and geometric CD/F1 at threshold0.01 on RenderMe-360 samples. Texture comparisons hold the untextured mesh and input image fixed. Report frozen-backbone LoRA separately from joint optimization. AdamW uses a cosine schedule. The stated35K face meshes belong to domain adaptation,with general Objaverse-XL pretraining accounted separately;epochs,batch size,hardware and end-to-end latency are unspecified in the read setup.

### Data and split units

Ava-256, FaceScape and NPHM supply35K cleaned/cropped/watertight head meshes with multi-view images; identities and expression meshes are distinct units. Fifty portrait cases support similarity metrics; RenderMe-360 supports geometry evaluation with an unspecified selected-test sample count. Full identity-level leakage control, expression split and license/access records are unspecified in the selected setup. Head meshes undergo cleaning,torso cropping and completion for watertightness,then scale/coordinate normalization. Portrait-similarity text is generated by GPT-5.2;source rights and identity overlap require dataset-specific inspection.

### Metrics

Geometry CD and F1 at0.01; ULIP/Uni3D point-cloud to image/text similarity. Fixed-mesh texture uses CLIP score, FID-CLIP, CMMD and ArcFace distance, with lower ArcFace indicating greater identity similarity. Ground-truth geometry and reference-free semantic populations differ.

### Results and ablations

Geometry CD is0.105 versus TRELLIS2 0.116 and F1 is0.216 versus0.183, while Uni3D-I is0.323 versus0.327. Frozen-DiT LoRA gives CD0.116; joint rank32 adaptation gives0.105. Fixed-mesh ArcFace distance is0.316 versus Hunyuan3D2.1 0.329; alignment-only gives0.324 and multi-view-prior-only0.319. Table3 CD for no adaptation,DiT-only,frozen-rank32,joint-rank16,joint-rank64 and joint-rank32 is0.120/0.110/0.116/0.115/0.108/0.105. Table4 foundation→full CLIP/FID-CLIP/CMMD is0.823/33.410/2.985→0.839/32.211/2.805.

### Conditions and limitations

The selected training jointly updates the backbone and LoRA. The single-image interface includes a multi-view generator, alignment, texture diffusion, super-resolution and UV baking. Structured geometry does not establish a fixed animation rig or correspondence topology. Directional illumination can be baked into texture; occlusion and extreme profiles make unseen surfaces ambiguous. Relightable PBR properties and complete identity-disjoint evaluation are separate requirements. The Powell silhouette objective tests projection alignment. Retain identity distance and untextured geometry separately to locate gains from pose/scale registration,domain adaptation or texture.

## TextMesh4D: Zero-shot Text-to-4D Mesh Generation

Primary metadata authors: Sisi Dai; Xinxin Su; Kai Xu

Read-version authors: Sisi Dai; Xinxin Su; Kai Xu

ICML2026 PMLR306 proceedings PDF; 17 pages; first preprint 2025-06-30; observed arXiv 2506.24121v3 revised 2026-06-16; exact release day of the read formal version unspecified. Proceedings publication2026-09-29 is separate from conference2026-07. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/dai26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/dai26h/dai26h.pdf)

### Method

Initialize geometry with NeuS and image/multi-view diffusion priors. Optimize canonical Jacobian offsets through a differentiable area-weighted Poisson least-squares solve, with texture refinement. Freeze face connectivity and UV appearance for dynamics, then optimize dynamic Jacobian offsets and rigid transforms using video-score guidance. Global regularization penalizes Frobenius deviations from canonical Jacobians with e^r*r; local ARAP promotes neighborhood rigidity. Here r is the per-face Frobenius norm of the dynamic-minus-canonical Jacobian;the global term sums exp(r)*r over faces/frames. Local ARAP uses cotangent edge weights and SVD-estimated rotations,while global rigid motion is optimized separately.

### Experimental protocol

Optimize static and dynamic stages per prompt for approximately1.5 hours on one RTX A5000 with about24GB memory, using Adam learning rate0.01. Sample multiple camera views and times for CLIP. The human study contains31 participants and48 prompts, with1–5 ratings on five dimensions. Separate official reruns, author reimplementations and project-demonstration results, and group zero-shot versus data-driven and text/image/video/3D-input baselines. Static3D/2D prior weights change0.7/0.3→0.5/0.5. Dynamic global/local/smoothness/dof weights are0.1/0.0001/0.1/0.1. The appendix includes camera-conditioned LoRA VSD and adjacent-frame L1 Jacobian/translation/rotation smoothing;single-prompt optimization includes this adaptation.

### Data and split units

A union of baseline-paper prompt sets, with48 prompts in the reported human study. Participant, prompt, rendered view, video frame and rating are distinct units. No real4D ground-truth trajectories or measured dynamics anchor the main comparison. Baseline sources and input modalities vary; no new4D generator is trained for each prompt.

### Metrics

Multi-view/time CLIP alignment; GPT-4V selection percentages over the relevant comparison set; human1–5 ratings for appearance, structure, motion, text alignment and overall quality. Report per-prompt optimization time/memory separately from dataset training budgets.

### Results and ablations

CLIP is32.32 versus4D-fy31.03. Human overall rating is4.5 versus2.4 on the1–5 scale; GPT-4V overall selection is43.19%. In the separate ablation comparison set, full-model overall selection is77.3%, versus7.4% without global and10.3% without local regularization. Selection percentages from different sets are separate outcomes. A separate CT4D comparison uses paper images and GPT-4V,reporting overall preference80.7%;it has neither a matched official rerun nor the main-table comparison population. The main-table human dimensions are appearance4.8,structure4.2,motion4.6,text4.3 and overall4.5.

### Conditions and limitations

Fixed face connectivity and UV texture restrict genuine topology changes. Poisson integration recovers a least-squares integrable vertex configuration; arbitrary target Jacobians need not match exactly and collision-free deformation is not guaranteed. CLIP and visual preference do not measure physical motion correctness. The GPU-requirement column mixes training and per-instance regimes, so it cannot support a direct128-GPU-to-one-GPU acceleration ratio. Appendix ARAP uses a squared L2 norm;its cotangent weights and fitted local rotations retain their geometric assumptions. Separate source variants and rater/comparison populations before ranking motion methods.

## TIMI: Training-Free Image-to-3D Multi-Instance Generation with Spatial Fidelity

Primary metadata authors: Xiao Cai; Pengpeng Zeng; Ji Zhang; Heng Tao Shen; Jingkuan Song; Lianli Gao

Read-version authors: Xiao Cai; Pengpeng Zeng; Ji Zhang; Heng Tao Shen; Jingkuan Song; Lianli Gao

ICML2026 PMLR306 proceedings PDF; 12 pages; first preprint 2026-03-02; observed arXiv 2603.01371v2 revised 2026-06-15; exact release day of the read formal version unspecified. Proceedings publication2026-09-29 is separate from conference2026-07. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/cai26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26n/cai26n.pdf)

### Method

Project 3D-to-image cross-attention onto instance masks to form instance probabilities. Apply a spatially weighted negative-log separation objective in early layers/steps. Smooth guidance gradients with a 3D Gaussian kernel, scale their peak by alpha times latent standard deviation and use momentum0.9. The generator weights remain fixed; inference still differentiates the attention objective. The weight for each mask is normalized across latent tokens,whereas its instance probability is the attention mass projected onto that mask. Peak scaling bounds the instantaneous pre-momentum update globally;it does not measure an independent per-instance geometry sensitivity.

### Experimental protocol

Use Hunyuan3D2.0 defaults and Grounded-SAM instance masks. Guide early attention layers l<=4 and denoising steps t<=15 with alpha0.1, Gaussian sigma1.5 and epsilon1e-6. Main sets contain30 3D-FRONT scenes with at least two adjacent instances,20 real images and20 FLUX.1-Kontext stylized images. A separate500-case test gives marginal95% CIs, and a TRELLIS transfer test examines backbone dependence.

### Data and split units

30 synthetic3D-FRONT scenes,20 Real-Data images and20 generated stylized images; a separate500-sample extended evaluation and TRELLIS transfer experiment. Scene, image, instance and sample are distinct units. Exact extended-set composition, split overlap and the subjective-study participant count are unspecified in the selected description.

### Metrics

Scene/object CD and F-score; LCD is bidirectional nearest-neighbor Euclidean distance between centroid sets. SSR=min(Npred,Ngt)/max(Npred,Ngt) measures count agreement. Report shape/position/correspondence separately. Marginal95% CIs do not specify paired-difference uncertainty. Include total reported generation time.

### Results and ablations

On30 scenes, SSR is0.809 versus Hunyuan0.697 and scene F-score0.458 versus0.450. Time is59.2 versus54.2 seconds. Scene CD0.0424 is worse than MIDI0.0409. On500 cases, SSR is0.705+/-0.020 versus0.695+/-0.019 (95% CIs); no paired-difference interval is supplied. TRELLIS scene F-score changes from0.221 to0.273. In the component ablation,baseline→ISG-only→full SSR is0.697→0.674→0.809;ISG-only improves object F-score0.339→0.351 while scene F-score falls0.450→0.448. Alpha0.2 improves LCD0.598→0.523 over alpha0.1 but worsens object CD0.0855→0.1001. The default therefore reflects a multi-metric trade-off,not the optimum of every endpoint.

### Conditions and limitations

Training-free inference still uses instance masks, attention backpropagation and additional computation. SSR alone leaves instance identity, geometry and placement untested. A latent-index-to-3D-grid mapping for the smoothing operation is unspecified in the selected setup and requires a backbone-specific implementation check. Retain both geometric regressions and uncertainty conditions.

## GIFT: Bootstrapping Image-to-CAD Program Synthesis via Geometric Feedback

Primary metadata authors: Giorgio Giannone; Anna C. Doris; Amin Heyrani Nobari; Kai Xu; Akash Srivastava; Faez Ahmed

Read-version authors: Giorgio Giannone; Anna Clare Doris; Amin Heyrani Nobari; Kai Xu; Akash Srivastava; Faez Ahmed

ICML2026 PMLR306 proceedings PDF; 35 pages;exact release day of the read formal PDF unspecified;proceedings publication2026-09-29 and conference2026-07 are separate. First preprint and observed arXiv2603.27448v1 dated2026-03-28;formal byline Anna Clare Doris and metadata Anna C. Doris are retained in separate fields. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/giannone26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/giannone26a/giannone26a.pdf)

### Method

Sample CadQuery programs from CAD-Coder at budgets8/16/32/64/128 and verify them against training STEP geometry. Retain0.9<=IoU<0.99 alternatives as extra targets for the original image. Render0.5<=IoU<0.9 near misses as new inputs paired with the original ground-truth program. Optimize the combined original/alternative/denoising likelihood objective; this is offline supervised bootstrapping.

### Experimental protocol

Use163K GenCAD-Code training image/program pairs and8K test pairs derived from DeepCAD, plus400 realistic OOD images. Expand the training set to approximately370K examples. Train up to10 epochs with early stopping after two non-improving epochs, typically converging in3–4. Execute programs, center and scale solids using inertia-tensor trace, align principal axes, then take maximum IoU over axis permutations. Separate single-sample generation from ground-truth-oracle best-of-k evaluation. Table12 specifies AdamW LR2e-5,cosine scheduling,batch4 per GPU,BF16 and8 A100 80GB GPUs. It lists7355 IN test examples,while the main text summarizes8K;retain both source layers. Appendix F starts from80000 training images and29 temperature/top-p configurations,generates about1000000 raw programs,and constructs FULL/FAIL/SRS splits with balancing.

### Data and split units

GenCAD-Code/DeepCAD:163K training and8K test image/code pairs; approximately370K augmented training examples;400 OOD image cases. Generated programs and rendered near-miss images expand examples without increasing the number of independent source designs by the same factor. Full design-family leakage/access/license records are unspecified in the selected setup. Table11 gives input counts10000/10000/40000/10000/10000 and selected-program counts10000/20000/120000/60000/120000 across the five budgets,summing to330000 programs. Keep these stage counts separate from the final370K augmented total. Appendix F retains a single best SRS candidate,whereas the main formulation/Algorithm1 admits every candidate in the interval and differs in inclusion of the0.9 boundary. Actual selection,balancing,design IDs and the7355 test subset require a stage-by-stage mapping.

### Metrics

IoU-best after inertia normalization and principal-axis permutations; mean geometry quality over sample budgets and oracle best-of-k. BLEU/METEOR/ROUGE describe program-string similarity and remain separate from executable geometry. Preserve which table and sampling population produced each value. The stated approximately80% reduction concerns the inference candidate budget at the displayed quality level;account for offline sampling,CAD-kernel CPU verification and training separately. Apply IoU thresholds with the same geometry normalization.

### Results and ablations

Table2 single-sample IoU changes from0.698 to0.779 and ten-sample IoU from0.807 to0.819. Table3 instead reports GIFT0.777 at one sample and0.820 at ten samples. Table4 single-sample cross-method rows give SFT0.691 and GIFT0.782. These table-specific values are retained; their numerical differences are not assigned an unverified cause. On the same page,Table5 lists SFT0.698,naive AUG0.710,GIFT-REJECT0.742,GIFT-REJECT+AUG0.745,GIFT-FAIL0.761 and GIFT0.782;retain table-specific labels for differences such as0.732/0.742.

### Conditions and limitations

Candidate generation and CPU geometric kernels add offline cost. Near-miss render-to-original-program pairs form a denoising target whose input shape need not exactly match the output geometry. Normalized IoU removes absolute pose/scale differences and does not establish engineering intent or feature-tree maintainability. Oracle selection requires ground truth and differs from deployment selection. Reported compute reductions need their candidate-budget and verifier conditions. Training STEP geometry supplies an explicit supervision source. Preserve the near-miss-shape/original-GT-design pairing IDs for input augmentation. Compare the same base model,training-token budget and kernel-call budget before comparing single-shot outputs with oracle curves.

## Let Language Constrain Geometry: Vision–Language Models as Semantic and Spatial Critics for 3D Generation

Primary metadata authors: Bai, Weimin; Li, Yubo; Luo, Weijian; Lai, Zeqiang; Wang, Yequan; Chen, Wenzheng; Sun, He

Read-version authors: Weimin Bai; Yubo Li; Weijian Luo; Zeqiang Lai; Yequan Wang; Wenzheng Chen; He Sun

ICML2026 PMLR306 proceedings PDF; 21 pages · ICML 2026

[Paper](https://proceedings.mlr.press/v306/bai26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bai26d/bai26d.pdf) · [Code](https://github.com/AI4ImagingLab/VLM3D)

### Method

Freeze Qwen2.5-VL7B and query rendered views jointly with content and geometric-quality criteria in one binary prompt. Reward is the Yes-minus-No logit difference, equal to binary log odds. Optimize SDS minus weighted reward with an annealed weight, or add a reward gradient to native sampling. Preserve the tensor resize/normalize/patch path for image gradients; model weights can be frozen while image gradients remain active. A single binary prompt jointly checks content and geometry;one Yes−No logit difference supplies a joint critic scalar. Use query ablations to compare individual objectives. Minimizing the source No−Yes loss has the sign corresponding to reward maximization.

### Experimental protocol

The MVDream-based optimization experiment uses110 GPTEval3D prompts, GPT-4o-mini pairwise comparisons/Elo and one A100 for2.2 hours per asset. The native experiment uses50 sampling steps at about60 seconds per asset and24 prompts from displayed examples. Its implementation description names Hunyuan3D2.0 while comparison text/figures name2.1, so version and selection conditions remain explicit. The same-version native-TTG appendix first generates a reference image with MVDream,then decodes/renders512×512 and backpropagates each step;guidance decays linearly10→0 over50 steps. Separate this native path from the read MVDream selected configuration of10000 steps,4 views and64→256 resolution.

### Data and split units

GPTEval3D110 prompts for optimization-based evaluation;24 displayed-example prompts for native sampling. Prompt, rendered view, asset and pairwise judgment are different units. The native cases do not establish an unbiased complete-benchmark sample. Judge/model versions and query/view selection affect interpretation.

### Metrics

Six GPT-Elo dimensions: text alignment,3D plausibility, texture/geometry detail, texture-geometry coherence and overall. Native CLIP-D/FID/CLIP-FID/Geometry are lower-is-better as defined in the source. Logit reward and learned-judge preference are separate from measured geometric correctness.

### Results and ablations

Optimization overall Elo is1268.6 versus DreamDPO1203.1. On the separate24 native cases, FID is274.9 versus the Hunyuan row338.6 and CLIP-D0.19 versus0.23. These outcomes retain the native-backbone version ambiguity and selected-case population.

### Conditions and limitations

Rendered-view semantic gradients inherit critic biases and can omit details in long prompts. Visual consistency is separate from metric geometry, hidden surfaces and physical validity. The native2.0/2.1 bridge and selected24-case protocol limit attribution to a fixed-backbone intervention. The MVDream optimization implementation has its own scope and budget. Gradient-path checks also require matched token selection, input scaling/normalization and loaded processor versions. Static source paths and numerical gradient tests are separate observations.



**Source and reuse conditions:** Fixed selected source includes differentiable tensor image preprocessing, MVDream guidance/system/configuration and generation orchestration. The default reward-loss branch uses No-minus-Yes logits. Apache-2.0. The selected tensor path applies resize/normalize and process_precomputed_tensors,then supplies differentiable pixel_values to the final forward. This is a static path check,without a gradient execution or native-sampling reproduction. In the selected fixed version, qwen_prob_loss defaults to False and uses a logit-gap critic loss; a binary-probability-difference branch is also present. Record their distinct gradient magnitudes for the same logit gap and align critic activation, final loss weights and the actual launch configuration.

## Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation

Primary metadata authors: Bo Yuan; Zelin Zhao; Petr Molodyk; Bin Hu; Yongxin Chen

Read-version authors: Bo Yuan; Zelin Zhao; Petr Molodyk; Bin Hu; Yongxin Chen

ICML2026 PMLR306 proceedings PDF; 28 pages · ICML 2026

[Paper](https://proceedings.mlr.press/v306/yuan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yuan26p/yuan26p.pdf) · [Code](https://github.com/BoYuanVisionary/Pro-CAD)

### Method

Use separate Qwen2.5-7B clarification and coding agents. Construct descriptions from CadQuery and four rendered views, filter code leakage and test reconstruction completeness with retries/expert review. Supervise JSON ASK/ACCEPT/corrected-specification trajectories with likelihood training. The reward/MDP formulation motivates the framework; the reported agent training uses SFT.

### Experimental protocol

Curate10K descriptions; train the coder on1600 examples and test on1000, using two H200 GPUs for two epochs. Clarifier data contains6063 training/2469 test cases, roughly half clear and half ambiguous. GPT-5-mini simulates users, with a Haiku transfer test. The human setup samples100 cases and supplies annotators with precise original specifications and reference images; the effective invalid-rate denominator or repeated-run averaging is unspecified. The paper coder uses batch16,LR1e-5 and200 steps;the clarifier separately reports367 steps with the same hyperparameters. The pinned clarifier YAML sets1.0 epoch,device batch2 and accumulation4;GPU count/overrides and the paper-run mapping remain unreviewed,so checkpoint equivalence is not assumed.

### Data and split units

DeepCAD-derived CadQuery/text pairs with deduplication, leakage filtering and geometric completeness checks. Keep perturbed cases only when they harm the fixed coder by at least a10x CD ratio beyond the quality threshold. The human setup samples100 objects/cases; this is not a participant count. Exact effective denominators and design-family leakage controls remain partly unspecified.

### Metrics

Displayed CD x1000; selected source computes half the sum of directional mean squared nearest-neighbor distances. Report invalid ratio separately from geometry on successful outputs. Efficiency scores question coverage/redundancy and Resolution scores ambiguity removal; neither is a measured token/time saving. The pinned source returns half the sum of directional mean squared nearest-neighbor distances. The pipeline calls normalize_mesh separately on GT and generated meshes, then samples 8192 points. The normalization and sampling implementations determine units and randomness; match these conditions across comparisons.

### Results and ablations

With a fixed coder, synthetic-test mean CD changes from2.69 to0.63 and IR from2.3% to0.9%. In the human table, mean CD changes from9.72 to1.28 while both IR values are12.2%. The100-case setup alone does not specify the effective denominator behind that fractional failure percentage. On1000 unambiguous tasks with matched underlying shapes/splits and coder settings,the author pipeline has mean CD0.108 and IR0.9%,versus Text-CAD3.054/14.5%. Keep synthetic ambiguity,unambiguous coding and human interaction populations separate.

### Conditions and limitations

The default interaction assumes users answer clear questions correctly and batches questions into at most one request. Ambiguities are selected for substantial harm to a fixed coder, and human annotators receive the exact specification. These conditions limit transfer to unconstrained users. Retain the unspecified IR denominator/aggregation and the distinction between interaction-quality scores and actual communication cost. The harmful-case criterion is at least10x CD degradation;the12.2% human IR has an unspecified effective denominator,and100 sampled cases do not identify participants or failure counts. The pipeline aggregates CD separately for successful original, misleading and clarified branches, each with its own successful set. Match UID, k and configuration and report total, skipped and execution-success counts alongside paired geometric comparisons, separating conditional error from coverage.



**Source and reuse conditions:** Selected source contains the clarification pipeline, AskAgent, question/geometry evaluation, user simulation and SFT configuration. Its CD function uses a directional half-sum. The selected snapshot contains no LICENSE member;README dependency and Apptainer-environment claims need fixed-commit coverage checks. Record the training YAML at its actual1.0 epoch. Selected pinned source contains the pipeline, AskAgent, CD/question scoring, user interface, clarification templates and SFT configuration. Distinguish the CD docstring sum from the implemented division by 2. README declares Apache-2.0; a standalone LICENSE and the complete execution/mesh-helper dependency inventory remain separate records.

## Towards High-Fidelity CAD Generation via LLM-Driven Program Generation and Text-Based B-Rep Primitive Grounding

Primary metadata authors: Jiahao Li; Qingwang Zhang; Qiuyu Chen; Guozhan Qiu; Yunzhong Lou; Xiangdong Zhou

Read-version authors: Jiahao Li; Qingwang Zhang; Qiuyu Chen; Guozhan Qiu; Yunzhong Lou; Xiangdong Zhou

ICML2026 PMLR306 proceedings PDF; 16 pages; first preprint 2026-03-12; observed arXiv 2603.11831v2 revised 2026-04-26; exact release day of the read formal version unspecified. Proceedings publication2026-09-29 is separate from conference2026-07. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/li26jd.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jd/li26jd.pdf) · [Code](https://github.com/JohanStackk/FutureCAD)

### Method

Generate CadQuery with textual primitive queries using Qwen2.5. Encode queries with BERT and UV-grid face/edge geometry with UV-Net/GNN; fuse via self/cross-attention and classify operand primitives in the transient B-Rep. Train the program model with SFT then GSPO. The paper defines successful-execution reward1-min(CD,0.2)/0.2, with zero for invalid output.

### Experimental protocol

Use approximately140K CAD entries with90/5/5 train/validation/test split and about28K advanced-operation entries. Provide detailed textual descriptions at evaluation. Use 3 SFT epochs, eight RL rollouts per prompt and40 grounder epochs. Restrict Fusion360 OOD testing to standard operations. Sample2048 surface points, center them and normalize by maximum radius. Main advanced validity allows partially failed primitive operations. The Qwen2.5-7B-Instruct SFT/RL learning rates are1e-5/1e-6. BRepGround uses dimension1024,8 fusion layers/8 heads/FFN4096,AdamW1e-4 with decay5e-5. The selected YAML agrees on40 epochs and these fusion/optimizer settings;its device count1 and batch32 are snapshot defaults,not an identified full paper launch.

### Data and split units

FutureCAD parses ABC/Onshape human-designed CAD with image-similarity deduplication; standard plus chamfer/fillet/shell subsets. Detailed descriptions and primitive queries are generated from code/renderings. DeepCAD overlaps the source collection and is not an independent OOD benchmark. Appendix test/subset denominators require reconciliation with headline split counts; do not derive exact counts from approximate140K/28K totals. Appendix C calls7168 cases the advanced test samples,while the headline gives approximately140K total/28K advanced and90/5/5 splitting. Preserve the reported7168 population without deriving its relation to the headline split. The same appendix reports2 extra invalid cases under strict evaluation and a rounded1.01% IR;exact strict/lenient invalid numerators and population mapping are needed to reconcile those statements.

### Metrics

Generation/refinement command F1; grounding retrieval/mAP/F1; sum of directional mean squared CD, displayed x1000; kernel invalid ratio. The selected evaluator averages CD over valid cases and averages each command-F1 group over valid records with that group score>0, so eligibility counts matter. Compare lenient partial-operation validity with full-operation success separately. The evaluator exposes f1_included separately for each command group,uses a lower median,and requires prediction IDs to equal the selected split. Retain those counts when comparing command coverage,geometric fidelity and invalidity.

### Results and ablations

Advanced IR is1.01% versus SFT42.67%, with mean CD71.39 versus85.15. Refinement F1 is85.35 versus SFT91.44. Grounding F1 is50.23%. Standard median CD is14.68 versus CAD-LLaMA37.47. Interpret the advanced IR under the stated lenient main protocol.

### Conditions and limitations

Low invalidity does not establish complete execution of every requested primitive, exact intent or manufacturing validity. Source-specific valid/positive-F1 aggregation uses different populations. Advanced baselines are extended/retrained while other methods use only the standard intersection. Program and grounding errors can cascade, and generated detailed descriptions differ from unrestricted user requests.

## Rethinking Human Intent-to-CAD: Parametric CAD Model Generation via Cooperative Multi-Task Alignment and Spatial-Aware Reinforcement Learning

Primary metadata authors: Qingwang Zhang; Jiahao Li; Xiangdong Zhou

Read-version authors: Qingwang Zhang; Jiahao Li; Xiangdong Zhou

ICML2026 PMLR306 proceedings PDF; 15 pages;exact release day of the read formal PDF unspecified;proceedings publication2026-09-29 and conference2026-07 are separate. First-preprint date and canonical arXiv ID unspecified. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/zhang26de.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26de/zhang26de.pdf) · [Code](https://github.com/zqwlearning/HiCAD-Code)

### Method

Create complete descriptions from CadQuery, renderings and geometric attributes, then remove random sentences for partial descriptions. Interleave sketch-only, complete-text, sketch+partial-text and sketch+complete-text SFT. Apply GSPO with ten program rollouts per query. Valid reward is0.2/(1+face-graph GED)+0.8*IoU; invalid execution receives-0.1. Qwen3-VL-32B creates CTD from code,renderings and geometric attributes with a300-token limit. PTD draws k uniformly from1 through M-1 sentences,removes k randomly selected sentences and preserves the remaining order. GSPO uses a length-normalized sequence ratio and within-group reward normalization.

### Experimental protocol

Start from Qwen3-VL-4B, run two SFT epochs on four A100-80GB GPUs and lower learning rate from1e-5 to1e-6 for RL. Deduplicate sketches by DINOv3 similarity>0.99 and retain DeepCAD splits of82075/4536/4015. Evaluate100 human-drawn sketches made from selected test-object renderings. Retrain specialist baselines on the same data; general VLMs use two-shot prompts. SFT uses batch8 per device,warmup10%,BF16 and DeepSpeed ZeRO3;the visual encoder is frozen while the projector and LLM are updated. SARL selects20000 examples per task and keeps other GSPO settings at defaults. General VLMs evaluate only500 randomly selected test examples;their2-shot examples are retrieved with DINOv3 or CodeBERT from a separate500-example training knowledge base. CAD-Coder is trained from scratch;Cadrille adaptation starts from already RL-trained weights,so retain baseline initialization separately.

### Data and split units

HiCAD extends DeepCAD/CAD-Recode with synthetic sketches, complete descriptions and sentence-deleted partial descriptions. Counts82075/4536/4015 denote train/validation/test entries, not independent modalities. Human drawings cover100 known test objects. Sketch-embedding deduplication is an explicit control; complete design-family leakage equivalence is not established. Sketch canvases are512x512;HLR visible edges are drawn and hidden edges participate in framing. Paper Algorithm1 subdivides/jitters every polyline;the pinned author tool makes jitter opt-in with defaultFalse. Map preprocessing launches,seeds and actual input files to the experiments. The selected data loader reads published PTD directly instead of dynamically deleting test sentences.

### Metrics

IoU and invalid ratio in percent; mean/median CD displayed x1000 under the cited evaluation protocol. Face-adjacency graph GED is a reward component, distinct from task-level mechanical functionality. Preserve input-information and table-specific evaluation populations.

### Results and ablations

Sketch+partial-text IoU/IR are76.03/0.42%, versus CMTA72.39/1.07%. Human sketch-only IoU/IR are43.27/3.00%; adding complete descriptions gives73.37/0.00%. In the same ablation table, complete-text-only median CD changes from0.29 to0.30, so gains vary by metric. Keep main-table sketch-only IoU/IR69.49/0.37 separate from ablation-full69.09/0.22,and main-table CTD-only74.27/0.17 separate from ablation73.79/0.30.

### Conditions and limitations

Sentence deletion simulates incompleteness but does not establish the distribution of real design intent. Complete descriptions use ground-truth code and geometry. Graph adjacency and volumetric overlap do not determine mechanical function or equivalent feature history. Main/ablation single-modality values differ and remain source-specific. Human sketches are drawings of known rendered targets. General-VLM test subsets,specialist data coverage and initialization affect cross-model rankings;compare matched test IDs. Human sketches redraw known targets;open-ended design intent needs separate user tasks and constraint-acceptability evaluation.

## SceneSmith: Agentic Generation of Simulation-Ready Indoor Scenes

Primary metadata authors: Nicholas Pfaff; Thomas Cohn; Sergey Zakharov; Rick Cory; Russ Tedrake

Read-version authors: Nicholas Pfaff; Thomas Cohn; Sergey Zakharov; Rick Cory; Russ Tedrake

ICML2026 PMLR306 proceedings PDF; 69 pages;first preprint 2026-02-09;observed arXiv 2602.09153v2 dated 2026-05-30;exact release day of the read formal PDF unspecified. Proceedings publication2026-09-29 and conference2026-07 are separate. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/pfaff26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pfaff26a/pfaff26a.pdf) · [Code](https://github.com/nepfaff/scenesmith)

### Method

Build architecture, room furniture/wall/ceiling fixtures and support-surface manipulands in stages. Designer tools modify state, a critic observes/verifies, and an orchestrator accepts or rolls back checkpoints. Static objects use GPT Image1.5 text-image generation, SAM3 segmentation and SAM3D reconstruction; articulated objects are retrieved from ArtVIP. Project positions out of collisions and settle them in Drake. Summarize older turns and reset memory between stages. Agents and auxiliary VLM calls use GPT-5.2,with high reasoning for designers/critics,low for planners and medium for auxiliary tasks. Rollback restores scene state while retaining agent context;canonical frames support local SE(2) placement.

### Experimental protocol

Evaluate210 prompts as179 room and31 house scenes. Collect3051 valid pairwise responses from205 complete participants. For physics, use object-level penetration>1mm and a5-second/1ms-step stability test with displacement<1cm and rotation<0.1rad. Weld wall/ceiling fixtures and exclude carpets. Augment baselines with V-HACD collision geometry and estimated uniform-density properties. The separate robot test uses100 scenes and300 state judgments. Property estimation uses6 views and19 material types;per-link masses sum to total mass and inertia assumes uniform density. V-HACD hull caps are128 for furniture,64 for wall objects/manipulands and16 for ceiling objects;baseline density is1000kg/m3. SNOPT optimizes translations only with separation tolerance1e-5m. Fallen objects are removed after gravity settling,so retain object counts.

### Data and split units

SceneEval-derived prompts plus room-type, density, theme and multi-room additions; ArtVIP articulated assets, generated static meshes and HSSD retrieval ablation. Prompt, room, scene, object, participant and pairwise response are distinct units. On-demand synthesis does not by itself establish complete generator/policy training-data disjointness. The210 prompts comprise94 SceneEval rooms,50 type prompts,25 density prompts,10 themes and31 houses. House comparisons include methods supporting multi-room generation.

### Metrics

Pairwise realism/faithfulness, with faithfulness ties excluded from win-rate denominators; SceneEval requirement scores and object-fraction OOB; Drake object-fraction collision/stability metrics under explicit thresholds. NAV/ACC are scene usability proxies; robot success and judge-label agreement are separate measurements. Report study cost and concurrent-throughput timing. Human comparisons use two-sided binomial tests,BH FDR over28 tests and95% Wilson intervals. Agreement is299 of300 judge states,or99.7%,separate from task success. The selected agent collision-check interface has floor tolerance0.05m and current-manipuland/support tolerance0.02m;these construction-feedback settings require an independent evaluation call for benchmark1mm COL.

### Results and ablations

Rooms average71.1 objects, with COL1.2% and STB95.6%; house STB is79.8%. NoCritic preference differences do not reach significance; study cost changes from13.98 to4.24 dollars and objects from71.1 to54.0. In the25-concurrent-scene/8-L40S setting, mean per-scene time is3h26m versus1h40m. Robot success is16% versus a degraded policy12%; room NAV is97.6%. Against NoCritic,realism preference is51.8% (CI45.2–58.4) and faithfulness47.5% (40.4–54.8);retain power conditions for nonsignificant comparisons. Designers account for75.9% of cost. The study mean13.98 dollars/3h26m has tail maxima101.93 dollars/15h45m.

### Conditions and limitations

Physics projection and settling are part of the pipeline. Articulation is retrieved, and physical properties are estimates rather than measured truth. Uniform-density baseline properties, support classification and welded fixtures affect physics outcomes. Nonsignificant preference differences do not establish equivalence. Reported costs/times describe the study setup and are not current API pricing or optimized single-scene latency. Preserve separate call scopes for agent-feedback filtering,the postprocessing solver and final benchmark evaluation. Fallen-object removal can change requested coverage. Generated assets retain shared teacher priors;training-overlap checks require asset/policy provenance.

## SPADA: A Verifiable Test-Driven Agent for Controllable Parametric CAD Assembly Generation

Primary metadata authors: Keyou Zheng; Xuyang Su; Jiewu Leng

Read-version authors: Keyou Zheng; Xuyang Su; Jiewu Leng

ICML2026 PMLR306 proceedings PDF; 26 pages;exact release day of the read formal PDF unspecified;proceedings publication2026-09-29 and conference2026-07 are separate. First-preprint date and canonical arXiv ID unspecified. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/zheng26q.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26q/zheng26q.pdf)

### Method

Extract parameters, interface contracts and assembly constraints into a specification. Inspect compilation, metadata and optional renderings; generate deterministic self-tests and patch workspace code from localized measured failures. Benchmark evaluation uses fixed reference-derived verifier templates. Distinguish the agent self-testing loop from the benchmark tests used to define final task success.

### Experimental protocol

Use10000 part and1700 assembly tasks across OpenSCAD, CadQuery and Build123d, with Gemini-3-flash-preview as the default backbone. Keep500-assembly feedback ablations and100-part/100-assembly self-refinement subsets separate from full tests. Audit verifier tests on200 sampled tasks. Uniformly sample2000 surface points and apply ICP rigid alignment before CD/HDD. API settings use temperature0,max output8192 tokens,a300-second task wall-clock budget and4.1 iterations on average;the default60-second compilation timeout is separate. Keep the main default backbone separate from the embedded200-task Qwen3-VL-30B-A3B/16-bit LoRA SFT/RFT/DPO adaptation experiment.

### Data and split units

SPADA-Bench-Verified derives from human CAD programs in public collections/repositories, using token-shingle LSH deduplication, executable filtering, description/interface rewriting and difficulty filtering. CADPrompt is a separate benchmark. Task, part, assembly, assertion and reviewed test are different units. Rewriting descriptions does not prove that source code is absent from model pretraining. A200K executable-program candidate pool is filtered into11700 tasks. Part counts for OpenSCAD/CadQuery/Build123d are6824/2107/1069;assembly counts are1183/347/170. The paper states that redistribution-compatible license metadata is stored per task;check actual asset rights/access against the release. The expert study uses100 assemblies,5 experts and796 pairwise judgments. The200-task adaptation split is separate from the200-task verifier audit.

### Metrics

Invalid rate, volumetric IoU and ICP-aligned geometry. CD is the half-sum of directional mean unsquared Euclidean nearest-neighbor distances; HDD is the maximum nearest-neighbor distance, with table scale10^-3. PR averages tests within a task; APR requires executable output and all benchmark tests passed. Verifier-audit accuracy measures tests, not full-task pass.

### Results and ablations

Full-assembly APR changes from20.4% to41.9% and IR from5.4% to2.4%; part APR is52.3%. The500-assembly ablation changes APR from11.2% to39.7%. CADPrompt IoU95.4% belongs to another protocol. The200-task verifier audit reports98.5% test accuracy; this is not an APR over200 tasks. Table9 partitions620/710/370 tasks into1–3/4–6/7+ constraints,with APR52.4/40.1/27.6. On the embedded200-task adaptation split,one-pass SFT→RFT→DPO APR is6.5→9.5→11.0;the corresponding SPADA-loop APR is20.5→22.0→23.0.

### Conditions and limitations

Passing an agent-created test suite does not establish passing the fixed benchmark suite or full manufacturing certification. Test templates cover specified interfaces, dimensions and relations; hidden functional requirements remain outside their coverage. ICP-aligned surface error and absolute placement/assembly relationships are separate. Tool/API/iteration budgets and source-code overlap controls matter. The spec chooses feasible defaults for unspecified parameters;separate user constraints from model-supplied defaults. Minimal fallback tests after test-generation failure still need evaluation under the fixed benchmark suite. Preserve backend versions and wall-clock budgets with temperature0 API settings;these settings alone do not establish byte-identical behavior across services.

## Orchestrating Spatial Semantics via a Zone-Graph Paradigm for Intricate Indoor Scene Generation

Primary metadata authors: Meisheng Zhang; Shizhao Sun; Yang Zhao; Ziyuan Liu; Zhijun Gao; Jiang Bian

Read-version authors: Meisheng Zhang; Shizhao Sun; Yang Zhao; Ziyuan Liu; Zhijun Gao; Jiang Bian

ICML2026 PMLR306 proceedings PDF; 49 pages;first preprint 2026-05-04;observed arXiv 2605.02537v1 dated 2026-05-04;exact release day of the read formal PDF unspecified. Proceedings publication2026-09-29 and conference2026-07 are separate. · ICML 2026

[Paper](https://proceedings.mlr.press/v306/zhang26fl.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fl/zhang26fl.pdf)

### Method

Represent scenes as zone inventory, intra-zone graphs, inter-zone topology and architecture. Synthesize reasoning monologues by reverse-engineering ground-truth layouts, then alternate supervised internalization with Zone-aware GRPO. Reward boundary containment, zone convex-hull separation and occupied-voxel collision reduction, and feed filtered RL layouts into the next SFT cycle. Assets are retrieved and rendered after layout generation.

### Experimental protocol

Use8500/500/1000 Zone-Scene-10K train/validation/test examples from disjoint InternScenes sources. Train Qwen3-8B on eight A100 GPUs for 2 cycles, each with 2 SFT epochs and40 GRPO steps. Sample5120 RL examples,2560 per cycle. Filter22050 generated image/instruction pairs into824 SCALE cases; both evaluations provide text only. Separate10-person preference ranking from30-evaluator/20-case instruction-following judgments. Embedded Table11 lists SFT global batch8/gradient accumulation8,GRPO batch32/group8,AdamW SFT1e-5/GRPO5e-6,KL0.04 and boundary/zone/collision weights1.0/0.5/2.0. It lists two alternating cycles and3 self-distillation rounds separately;map their schedule before deriving total budgets.

### Data and split units

Zone-Scene-10K derives from InternScenes with synthesized zones, instructions and monologues. SCALE spans nine irregular-boundary categories and824 curated instructions. Scene, generated image, instruction, zone, asset and human judgment are distinct units. Source-disjoint train/test selection is reported; synthetic-image/VLM curation is separate from measured physical feasibility. The SCALE appendix uses greedy text-embedding-3-large deduplication at threshold0.8,while the main text names CLIP;cache augmentation and balanced sampling also occur. Final824 comprises563 geometry-constrained examples and261 controls;focus counts235/149/129/104/82/75/50 sum to824. Intermediate Table10 deduplicated counts sum to1324 and original rows to22043;keep these stages/source layers separate from raw22050 and final824.

### Metrics

Reported OOB/collision volume values and asset counts; exact common volume units are unspecified in the selected main table. GPT-4o-mini scores six dimensions on1–10; human rank is lower-is-better. Compute NAV/WFR/ACC/MCW/REACH/E-NAV from0.05m occupancy grids. Report generation success and LLM calls separately from full system runtime.

### Results and ablations

On SCALE, OOB/collision are0.09/0.04 with23.35 assets,98.7% generation success and one LLM call. ACC is0.43 versus ReSpace0.56; NAV is0.97 versus some baselines1.00. The separate30-evaluator/20-case study gives88.3% average instruction correctness and Fleiss kappa0.63, distinct from10-person preference ranking. Table4 zone-SFT→full changes asset count30.96→23.35,OOB0.21→0.09,collision0.13→0.04 and Structure6.23→5.19. Table5 removing collision reward changes Col0.04→0.11. Table6 same-data ReSpace retraining changes average5.81→6.09;Table7 is a separate50-case stress test with full average6.57.

### Conditions and limitations

The architectural envelope is derived from the zone layout, which differs from a task with a fixed measured building shell. One language-model call excludes training, asset retrieval and rendering costs. Reverse-engineered monologues are supervised narratives rather than observed causal reasoning traces. Occupancy/volume metrics do not establish robot manipulation success or continuous-geometry collision freedom. Architecture derivation differs from conditioning on a fixed building shell;reverse-engineered narratives supervise ground-truth layouts. Keep CLIP/text-embedding stages,raw/intermediate/final IDs and distillation schedules as explicit configuration conditions to avoid shared denominators across different populations.

## MeshWeaver: Sparse-Voxel-Guided Surface Weaving for Autoregressive Mesh Generation

Primary metadata authors: Xu, Jiale; Zhao, Wang; Shan, Ying

Read-version authors: Jiale Xu; Wang Zhao; Ying Shan

CVPR 2026 proceedings version, 11 pages;the formal PDF has no exact version day;arXiv revision dates are recorded separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.pdf)

### Method

Traverse BPT-style patches and represent each vertex by coarse-to-fine voxel indices, using a two-level 16-by 8 partition. A PointNet and shifted-window sparse encoder supply shape-dependent vertex embeddings, local cross-attention keys/values and an occupied-voxel sampling scaffold. Prune subvolumes during training and cache cross-attention projections during inference. The scaffold constrains vertex locations; face connectivity still comes from the autoregressive traversal.

### Experimental protocol

Train a 600M-parameter,24-layer LLaMA3-style model on 800K meshes with 1000–16000 faces,7-bit quantization and a two-level 16×8 partition. Use 8 GPUs,batch 4 per GPU,200K steps over approximately 2 weeks,and AdamW with cosine learning rate 1×10^-4→1×10^-5. GPU model is unspecified. Toys4K comparisons share the seed and temperature 0.5;cache throughput uses 200 meshes on the same GPU.

### Data and split units

Training merges Objaverse++,ShapeNet,3D-FUTURE,HSSD and ABO. Toys4K inventory is 4000 meshes/105 categories,separate from eligible evaluated outputs. Sampled points/normals and surface-occupancy voxels are distinct conditioning inputs. Cross-source duplicate IDs and train/test membership require separate accounting.

### Metrics

CD, HD, signed NC and absolute NC; preserve the original CD column label ×10^-1 and its displayed values. Compression is sequence length L divided by 9N for N triangle faces. Cache throughput is generated tokens per second on a 200-mesh subset, separate from whole-asset latency, encoding cost and quality. Sparse occupancy does not measure self-intersection, manifoldness or watertightness.

### Results and ablations

The displayed CD/HD values are 0.116/0.087 versus Mesh-Silksong 0.140/0.106. Signed NC is 0.732 versus 0.734, while absolute NC is 0.914 versus 0.900. Compression is 0.18. Removing the inference scaffold changes HD to 0.090; removing both voxel features and cross-attention changes it to 0.138. Cross-attention caching changes 26.8 to 30.7 tokens/s, about 14.5% in the reported setting.

### Conditions and limitations

Match supplied surface occupancy, point/normal information, face limits and training budgets before attributing gains to sequence compression. Occupied-voxel masking anchors vertices near the input surface and leaves edge crossings and global topology as separate tests. Compression and cache throughput have different denominators. Retain signed and absolute normal scores separately. Finite 7-bit quantization limits detail.

## FACE: A Face-based Autoregressive Representation for High-Fidelity and Efficient Mesh Generation

Primary metadata authors: Wang, Hanxiao; Guo, Yuan-Chen; Liu, Ying-Tian; Zou, Zi-Xin; Zhang, Biao; Quan, Weize; Liang, Ding; Cao, Yan-Pei; Yan, Dong-Ming

Read-version authors: Hanxiao Wang; Yuan-Chen Guo; Ying-Tian Liu; Zi-Xin Zou; Biao Zhang; Weize Quan; Ding Liang; Yan-Pei Cao; Dong-Ming Yan

CVPR 2026 proceedings version, 11 pages;the formal PDF has no exact version day;arXiv revision dates are recorded separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.pdf)

### Method

Encode point clouds through FPS queries and a VecSet encoder. Embed each ordered triangle's 9 coordinates as one main-Transformer token, cross-attend to the shape VecSet, then decode its 9 coordinates autoregressively with CausalMLP. Optimize coordinate cross-entropy jointly through the encoder/decoder. A separate 350M image-conditioned flow-matching DiT generates VecSets using 100 Euler steps before face decoding.

### Experimental protocol

Base ARAE uses 500M parameters,130K Objaverse meshes with <4000 faces,8192 normal-bearing points,a 2048×64 VecSet and 128 bins. Train on 8 A100-80GB GPUs for 100K steps with Muon,learning rate 6×10^-4 and weight decay 0.1;decode deterministically with top-1 predictions. The image DiT has 350M parameters,50K meshes×10 views,32 A100 GPUs/400K steps,Muon learning rate 1×10^-4 without weight decay and 100 Euler steps. Test populations are 500 Objaverse/900 Toys4K/100 Famous. Smaller decoders serve ablations;large 1.2B jointly changes the data to 380K internal meshes,65536 points and 1024 bins.

### Data and split units

Keep the 130K reconstruction training set,50K image-latent training subset,500/900/100 evaluation populations and 380K internal scaling set separate. The paper reports evaluation data excluded from training; canonical duplicate identifiers and family-level cross-source overlap checks are additional controls for reuse. Dense surface distance tests assess reconstruction; image-conditioned comparisons use displayed EdgeRunner examples.

### Metrics

HD and CD on sampled surface points; the selected main evaluation does not specify an exact distance sample count or squared/unsquared convention. Main-Transformer sequence length is N instead of 9N, giving compression 0.11. The 81-fold self-attention computation reduction is the theoretical squared sequence-length ratio; full pipeline time includes the encoder, face-internal coordinate steps and image DiT. Topological quality requires connectivity and intersection metrics in addition to distances.

### Results and ablations

Toys4K HD/CD are 0.067/0.033 versus BPT 0.091/0.037; compression is 0.11 versus TreeMeshGPT 0.22. In the separate smaller-decoder ablation, parallel coordinate decoding gives HD 0.426 versus CausalMLP 0.103. ZYX-component improves CD from 0.047 to 0.045 while worsening HD from 0.103 to 0.110. These are reconstruction/ablation results; image-to-mesh is illustrated qualitatively.

### Conditions and limitations

One token per face describes the main Transformer; nine causal coordinate predictions remain inside each face. The 81-fold attention calculation does not establish an 81-fold measured end-to-end speedup. The large variant changes data, sampling, quantization and model size together. Sparse sampling can miss thin structures. Treat image-generation figures and reconstruction tables as different evidence populations.

## MeshRipple: Structured Autoregressive Generation of Artist-Meshes

Primary metadata authors: Lin, Junkai; Long, Hang; Guo, Huipeng; Zhang, Jielei; Yang, Jiayi; Guo, Tianle; Yang, Yang; Li, Jianwen; ZHANG, Wenxiao; Nießner, Matthias; Yang, Wei

Read-version authors: Junkai Lin; Hang Long; Huipeng Guo; Jielei Zhang; Jiayi Yang; Tianle Guo; Yang Yang; Jianwen Li; Wenxiao Zhang; Matthias Nießner; Wei Yang

CVPR 2026 proceedings version, 13 pages;first2512.07514v1 dated2025-12-08,observedv2 dated2025-12-09 is a version record;the exact release day of the read formal CVF body is unspecified. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.pdf) · [Code](https://github.com/MayMhappy/MeshRipple)

### Method

Serialize half-edge neighbors using a FIFO frontier, with a control token between connected components and multiple twin neighbors for non-manifold edges. Use hourglass face-level frontier attention, local self-attention, point-cloud cross-attention and NSCA history access. NSCA combines compressed blocks, selected detailed blocks and a causal local window. Predict the next face and a next-root offset; restrict face sampling to attachment at the current root, except at the component token. Coordinate generation uses9 scalar tokens per triangle. Under a regular root state,the first two vertices select a reversed directed edge of the root face;the third excludes exact equality with either endpoint. A component token can start a new connected component. Check local edge attachment,nonzero area,boundary closure and global intersections separately to distinguish levels of structural constraint.

### Experimental protocol

Train on roughly 300K meshes after 500–20000-face, component-count and intersection filters, using 256 coordinate bins, a 100-class root head and a[4,4,9] hourglass. Sample 40960 surface points and randomly condition on 16384 through Michelangelo. Use 1000-face input windows, a 20000-face generation maximum and 16 A800 GPUs for 16 days. Artist evaluation holds out 300 G-Objaverse plus 50 Toys4K and 50 ShapeNet meshes; dense evaluation uses 500 TRELLIS-generated meshes. Evaluate geometry with 1024 sampled points; ablate on 128 meshes with 5000 faces. Table 4 resource tests average 128 iterations, with window sizes changing across face budgets. In pinned code,the root head first masks offsets exceeding the available range and samples with temperature1/top-k1/top-p1;the supplied face-coordinate configuration uses temperature0.7/top-k50/top-p0.95. The wr_fix function default is true while that full-attention configuration specifies false. When enabled,a recent invalid-argmax fraction>0.01 triggers root-motion intervention;retain the1000-token error window and actual call arguments with the checkpoint.

### Data and split units

Training combines Objaverse-XL, G-Objaverse, ShapeNet, Toys4K and 3D-FUTURE. The 400-artist and 500-synthetic-dense test populations are distinct. Source-specific holdouts and cross-source mesh duplicates need separate records. Image-conditioned output first uses TRELLIS to create a mesh and then conditions on its points. The 3D-FRONT demonstration generates a shell and furniture boxes before independently inserting furniture meshes. For400 artist meshes and500 TRELLIS-generated dense meshes,record original mesh IDs,point-sampling seeds,quantization versions and exclusions separately. Deduplicate multisource training objects by canonical asset ID and near-duplicate geometry;record upstream sources separately for image-path TRELLIS assets,room shells and independently generated furniture.

### Metrics

CD is displayed at ×10^3; HD and signed NC use 1024 surface samples. Root ablation reports MMD,1-NNA and coverage. Table 4 reports time and memory for fixed context/window configurations; it is separate from per-asset generation latency. Component tokens and root attachment constrain local growth, while global intersections, watertightness and frontier size remain separate properties. Table4 uses1K/1K/2K/5K/5K face windows for5K/10K/20K/50K/100K contexts;means over128 iterations belong to those resource configurations. Compare kernel time and memory at matched context/window settings,then report full-asset prefill,per-token generation,point encoding and upstream TRELLIS time separately,alongside generated face counts and frontier-span distributions.

### Results and ablations

Dense CD 48.73 improves on DeepMesh 50.27 while HD 0.1057 is worse than 0.0893; artist CD/HD are 46.68/0.0938. Removing root constraints changes CD 52.67 to 65.08. Dense historical attention gives 52.43/0.1025 versus NSCA 52.67/0.1058 in the 128-mesh ablation. At 5000 faces NSCA uses 0.253s/24.65GB versus dense 0.180s/27.68GB; at 20000 faces it uses 0.398s/30.16GB versus 0.419s/38.15GB. Dense attention runs out of memory at 50000 faces;100000 faces belongs to resource tests, while main generation training is capped at 20000. Table3 changes absolute coordinates to index offsets:MMD19.26→15.26,1-NNA71.71→50.73 and COV47.56→58.29. Table4 memory at20K falls from38.15 to30.16GB,a calculated20.94% reduction;at5K memory falls10.95% while time increases40.56% from0.180 to0.253s. These derived percentages describe their respective configurations and do not supply per-asset speed.

### Conditions and limitations

A FIFO frontier can grow beyond a fixed local window; sparse full-history attention supplies additional context without a universal topological guarantee. At small contexts the sparse kernel saves memory while taking more time. The 100000-face resource test is not evidence of 100000-face trained generation. Image conditioning includes upstream TRELLIS costs; the scene demonstration uses separate shell/furniture stages. Point distances with 1024 samples can miss local defects. The main training/generation cap is20000 faces. 16 A800×16 days gives256 GPU-days. Comparisons with DeepMesh128 A100×4 days=512 pretraining GPU-days plus separate DPO retain hardware,utilization and training-stage differences. The author provides full-context10K and NSA20K profiles and describes speed conditions for the NSA inference cache path. Fix model width,quantization,root intervention and cache implementation before relating the resource table to actual inference latency.

## UniPart: Part-Level 3D Generation with Unified 3D Geom-Seg Latents

Primary metadata authors: He, Xufan; Wu, Yushuang; Guo, Xiaoyang; Ye, Chongjie; Zhou, Jiaqing; Hu, Tianlei; Han, Xiaoguang; Du, Dong

Read-version authors: Xufan He; Yushuang Wu; Xiaoyang Guo; Chongjie Ye; Jiaqing Zhou; Tianlei Hu; Xiaoguang Han; Dong Du

CVPR 2026 proceedings version, 10 pages;the formal PDF has no exact version day;arXiv revision dates are recorded separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.pdf)

### Method

Fine-tune a VecSet VAE to encode geometry and segmentation in the original L-by-d latent size. A promptable decoder, anchor-position decoder, FPS and NMS recover latent part masks. Generate a whole-object geometry-segmentation latent from an image, then condition a second flow model on the image, whole latent and padded part latent. This model jointly predicts global-coordinate and normalized-canonical part latents, with space embeddings and local/global attention. Decode both and use the global-space part's scale/position to assemble its canonical-space mesh. The dual-space part representation has L-by-2d size, separate from the unchanged whole-object VAE size.

### Experimental protocol

Curate 300K objects from ABO, Objaverse and Objaverse-XL using mesh connectivity labels, exploded-view filtering, winding-number remeshing and nearest-original-face label transfer. Build the VAE and whole-level flow on Hunyuan3D-2.1, initialize the part model from it, and train on 8 A800-80GB GPUs with batch size 32,AdamW weight decay 0.01 and CFG dropout 0.1. Merge all generated parts before geometry evaluation; normalize meshes to [-1,1] and take the best result across four quarter-turn orientations. Mesh-input baselines receive an upstream Hunyuan3D-2.1 object. The main setup does not enumerate the held-out object list, evaluation count, sampling budget or complete segmentation comparison.

### Data and split units

300K segmented objects, with connectivity-derived annotations filtered using exploded views; remeshing fills holes/gaps and transfers labels from original faces. Separate raw object, repaired object, part and latent-mask units. ABO/Objaverse/Objaverse-XL are upstream source collections, with dataset-specific asset rights and access conditions. Canonical member IDs, source-overlap deduplication and train/test membership are needed when reconstructing the curated set.

### Metrics

Merged-object CD ×10^2, F1 at threshold 0.1 ×10^2 and IoU ×10^2; VAE comparison uses CD ×10^4 and F1 at 0.01 ×10^2. Preserve the differing scales and thresholds. Best-of-four orientation removes a component of pose error. Merged surface/volume measurements and per-part boundary, semantic or motion correctness are different endpoints.

### Results and ablations

Merged-object CD is 0.72 versus XPart 0.82, and F1 is 92.21 versus 88.90. IoU is 21.99 versus XPart 31.95 and OmniPart 27.94. VAE CD is 1.30 versus Hunyuan3D-2.1 1.29, while F1 is 80.89 versus 80.85. Dual-space/local-attention/space-embedding ablations are illustrated qualitatively; complex structures can fail in both geometry and semantic consistency.

### Conditions and limitations

Merged geometry metrics leave part correspondence and boundary quality to separate evaluation. Report fixed-pose scores alongside best-rotation scores for pose-sensitive applications. Connectivity labels and watertight remeshing can change the meaning of openings, thin surfaces and parts. Whole-latent size preservation does not bound total two-stage/per-part L×2d work. Part training conditions on the target whole latent, while inference uses a generated whole latent.

## PartDiffuser: Part-wise 3D Mesh Generation via Discrete Diffusion

Primary metadata authors: Yang, Yichen; Li, Hong; Zhu, Haodong; Yang, Linin; Lei, Guojun; Xu, Sheng; Zhang, Baochang

Read-version authors: Yichen Yang; Hong Li; Haodong Zhu; Linin Yang; Guojun Lei; Sheng Xu; Baochang Zhang

CVPR 2026 proceedings version, 10 pages;the formal PDF has no exact version day;arXiv revision dates are recorded separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.pdf)

### Method

Use PartField segmentation, BFS part ordering and BPT tokenization with part blocks padded to 1024 tokens. Michelangelo encodes a global condition and individual part conditions. Self-attention is bidirectional inside the active block and causal across blocks; cross-attention supplies the global feature and the corresponding part feature. Complete a masked-discrete-diffusion schedule for one part before advancing to the next, with earlier parts providing context.

### Experimental protocol

Train a 0.3B model with 4096-token context and 1024-token part blocks. Filter Objaverse/3DFront samples if any part exceeds 1024 tokens, leaving approximately 81K samples. Pretrain on 8 H100-80GB GPUs for three days and fine-tune on 4 H100 GPUs for two weeks. Randomly select 300 test samples from each of Objaverse, HSSD and 3DFront. Condition ablations start from the full model and train for an additional 30% of the original steps after removing an input condition. The main setup does not supply a canonical object-level split/deduplication list.

### Data and split units

Objaverse and 3DFront supply the filtered training corpus; the three 300-object evaluation populations are distinct. PartField cluster counts are sampled within a prescribed range and determine the part blocks and conditioning point labels. Keep the mesh, part, token block and sampled point units separate. Training and test source names overlap for two collections; source membership alone does not establish object-level holdout.

### Metrics

CD averages squared nearest-neighbor distances and is displayed at ×10^3; HD measures maximum surface deviation, with EMD and F1 as additional endpoints. The exact F1 threshold and distance sample count are not specified in the main metric paragraph. Table3 gives mean inference seconds per mesh and diffusion steps per part block. Within-block parallel prediction coexists with sequential parts and repeated denoising.

### Results and ablations

Objaverse CD is 17.813 versus MeshAnythingV2 24.402. HSSD CD is 5.364 versus TreeMeshGPT 4.522, and 3DFront F1 is 0.453 versus 0.462. Removing local conditioning changes Objaverse CD to 29.125; removing global conditioning changes it to 54.728. The default 1024-step block schedule gives 63.8 seconds and CD17.813; 512 steps gives 33.7 seconds and CD27.657, while 256 steps gives 17.1 seconds and CD44.720.

### Conditions and limitations

Record upstream segmentation, point feature extraction and eligible-part filtering alongside mesh generation. The 1024-token cap restricts part complexity. Conditioning ablations measure adaptation from the full model with extra training, distinct from equal-budget independent training. Reducing diffusion steps trades geometric quality for speed. Surface distances do not determine semantic editability, intersections or mesh topology.

## Particulate: Feed-Forward 3D Object Articulation

Primary metadata authors: Li, Ruining; Yao, Yuxin; Zheng, Chuanxia; Rupprecht, Christian; Lasenby, Joan; Wu, Shangzhe; Vedaldi, Andrea

Read-version authors: Li, Ruining; Yao, Yuxin; Zheng, Chuanxia; Rupprecht, Christian; Lasenby, Joan; Wu, Shangzhe; Vedaldi, Andrea

CVPR2026 proceedings PDF,11pages,conference/proceedings month2026-06;independent PDF release day unspecified.First2025-12-12 retained from existing arXiv record. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.pdf) · [Code](https://github.com/RuiningLi/particulate)

### Method

Particulate infers part segmentation, a kinematic tree and joint types/axes/ranges from a supplied static mesh. Coordinates, normals and PartField features form point tokens. PAT alternates part-query self-attention with query-to-point cross-attention, avoiding dense point-to-point self-attention. Supervised heads jointly predict structure with Hungarian training assignment; coordinate-wise medians of point votes locate revolute axes. Point labels map back to original mesh faces, with a maximum arborescence and optional connected-component refinement producing an articulated asset. Image-to-geometry synthesis comes from a separate upstream generator. The training Hungarian cost sums point-level log probabilities for each GT part;inference tree edges enter a maximum spanning arborescence with log-sigmoid weights. Training assignment,tree decoding and subsequent active-part export are three interfaces that can be checked separately for segmentation,hierarchy and the exported asset.

### Experimental protocol

Train on3800 PartNet-Mobility/GRScenes objects across50 categories, excluding objects with more than16 articulated parts. Of2048 training points, half are uniform and half come from sharp edges above30 degrees; inference uses102400 points. A150M-parameter, 8-block model trains for100K steps with global batch128 on8 H100 GPUs. Test PM seven categories and243 Lightwheel objects/14 categories. Paper metrics use1000000 surface points; the DATA.md cache recipe separately uses100000. Compare raw/refined outputs and retain privileged GT part counts for PartField, GT point prompts for P3SAM, best-of-10 SINGAPO and GT motion ranges for AnyMesh.

### Data and split units

PartNet-Mobility follows an existing train/test split; all articulated GRScenes training assets are used. The combined3800 training objects/50 categories are distinct from full source-library sizes. Lightwheel provides an independent243-object/14-category articulation benchmark under CC-BY-NC as stated in the paper, with no version specified. Full-mesh surface sampling can access internal geometry hidden from external images. Hunyuan-generated mesh examples illustrate upstream synthesis plus articulation inference; full quantitative text/image-to-interactive-asset populations remain separate. The official project links data; data and software have separate usage terms.

### Metrics

Use Hungarian set matching on part-centroid distances and average over predicted and GT sets separately. Penalize unmatched parts with gIoU=-1, mIoU=0 and PC equal to half the input bbox diagonal. Keep rest-state segmentation separate from maximum-extent articulated geometry. OC is whole-object bidirectional CD and PC is part-level CD. Maximum extent is a motion proxy; full-path collision, reachability and manipulation success require independent measurements. Identify connectivity refinement, point density, tree-export reconnection and privileged inputs with each result. Also fix point-sampling seeds,active-part masks,motion-range provenance and connected-component refinement,and retain separate correspondence tables for rest state and maximum extent. Preserve the paper’s1000000-point evaluation and DATA.md’s100000-point cache recipe as separate configurations;state which one a comparison uses.

### Results and ablations

Connectivity-refined Lightwheel rest-state mIoU/gIoU is0.576/0.332 versus Articulate AnyMesh0.452/0.172, but PartField PC0.106 is lower than Particulate0.168. Maximum-extent OC is0.009 with refinement and0.008 without. On the Lightwheel ablation subset, full rest-state mIoU is0.551, versus0.411 without axis over-parameterization and0.491 without PartField; articulated gIoU is0.259, 0.236 and0.174 respectively. Subset ablations, full benchmarks and generated-mesh illustrations have different populations.

### Conditions and limitations

The main task recovers articulation on existing complete geometry; new native shapes are supplied upstream. The training limit of16 parts and the motion-tree distribution constrain generalization, while geometry/axis errors can retain inter-part penetration. Distinguish the paper tree-restriction wording from author evaluation export that skips unavailable queries and reconnects surviving ancestors/descendants. Include dense-point and PartField costs in complete inference. URDF output and maximum-extent geometry should be paired with actual simulation, full-path physics and manipulation evaluations.

**Resources and license:** Pinned PAT,matching,articulation/tree inference,training/data and evaluation components.Export reconnects surviving nodes through removed queries.Configure full model dependencies,PartField and environment separately;software and data follow their respective author terms.

## Bridging Tokens and Geometry: Token-wise 3D Supervision for CAD Generation

Primary metadata authors: Yijia Guan; Jianhua Sun

Read-version authors: Yijia Guan; Jianhua Sun

ICML 2026 proceedings version, 20 pages · ICML 2026

[Paper](https://proceedings.mlr.press/v306/guan26g.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26g/guan26g.pdf)

### Method

Argument-induced 3D Point Loss lifts sketch points through extrusion, scale, rotation and translation. Equation2 defines a continuous argument as the ground-truth target token's numerical value multiplied by its predicted probability. Sketch supervision uses the target extrusion context; extrusion supervision replaces one target argument at a time while retaining the other target arguments. Extrusion Sequence Augmentation samples alternative valid contexts for the supervision. GCO masks structural-token loss during training and fills those tokens deterministically during autoregressive inference. Numeric cross-entropy and point losses remain separate objective terms.

### Experimental protocol

Evaluate five DeepCAD-derived settings: DeepCAD sequence modeling, Text2CAD and CADFusion text conditioning, Drawing2CAD SVG conditioning, and DeepCAD-LFA point-cloud conditioning. Use eight RTX3090 GPUs and each baseline's original implementation settings. Both geometric-loss weights are10. ESAug probability is0.7 for Text2CAD/Drawing2CAD,0.5 for DeepCAD-LFA, and0.1 for CADFusion/DeepCAD. Preserve the paired task/input/representation when comparing results; the main setup does not enumerate a unified object-level split, sample count or distance-eligibility rule. Appendix D in the same proceedings PDF specifies task budgets: DeepCAD uses Adam/0.001,2000 warmup steps,1000 epochs/batch512;Text2CAD uses AdamW/0.001,160 epochs/batch512 and a512-token maximum,with expert-level prompts for both paired variants. Drawing2CAD uses Adam/0.001,200 epochs/batch512 and2000 warmup steps. CADFusion uses LLaMA-3-8B,1024 tokens and LoRA rank/alpha32;AdamW/1e-4,40 initial epochs then5 cycles of5 visual-feedback epochs plus1 sequence-learning epoch,batch8. DeepCAD-LFA uses8192 points,KNN16,decimation4,four LFA layers of32/128/256/512 channels and an8-layer decoder;AdamW/0.001,150 epochs/batch128,the first15 epochs sorted by curve count,and ExponentialLR0.999.

### Data and split units

Five task-specific derivatives share DeepCAD provenance; they are five evaluation settings, not five independent source corpora. Conditional modalities and CAD token representations differ. Record canonical object IDs, preprocessing, train/test membership, text/view derivation and source rights for each derivative when reconstructing experiments. Unknown exact split counts and invalid-output eligibility for CD remain explicit protocol fields. Appendix G groups test sequences by curve count:1–10 easy,11–20 medium,and over20 hard,with approximately5.8k/1.5k/0.7k test samples. These are complexity groups of a test population;they do not specify every task training count or deduplication across derivatives.

### Metrics

Primitive/extrusion F1, mean/median CD displayed at ×10^3, and invalidity ratio. F1 depends on the CAD representation; the baseline DeepCAD and Drawing2CAD F1 cells are absent because their representations differ. Grammar compliance, executable-solid validity and design fidelity are different endpoints. Record distance sampling, norm and invalid-output handling before constructing a cross-study geometry ranking. Missing F1 cells remain distinct from a score of0.

### Results and ablations

Text2CAD mean CD changes30.50→22.78 and IR3.57→1.96; Drawing2CAD changes108.80→21.59 and20.31→1.52. Component effects vary: the rounded Table3 DeepCAD mean CD is7.1 at baseline,8.9 with A3PL alone,9.6 with GCO alone and6.8 with the full combination. CADFusion GCO-only CD is21.4 versus baseline20.8. Improved grammar validity can coexist with worse geometric error in an individual ablation.

### Conditions and limitations

Equation2 uses the target token's probability/value product; a full-vocabulary numerical expectation would define another surrogate. Geometric supervision uses paired target CAD data during training, without supplying target geometry at inference. Deterministic structural filling leaves numeric arguments, solid execution and design intent to further checks. The geometric point surrogate covers selected sketch/extrusion arguments, and component benefits depend on the task and loss combination.

## LabBuilder: Protocol-Grounded 3D Layout Generation for Interactable and Safe Laboratory

Primary metadata authors: Jianbao Cao; Zhangrui Zhao; Bohan Feng; Zixuan Hu; Rui Li; Haiyuan Wan; Chenxi Li; Jingyuan Li; Wenzhe Cai; Lei Bai; Wanli Ouyang; Lingyu Duan; Di Huang; Minting Pan; Sha Zhang; Xinzhu Ma; Shixiang Tang; Dongzhan Zhou

Read-version authors: Jianbao Cao; Zhangrui Zhao; Bohan Feng; Zixuan Hu; Rui Li; Haiyuan Wan; Chenxi Li; Jingyuan Li; Wenzhe Cai; Lei Bai; Wanli Ouyang; Lingyu Duan; Di Huang; Minting Pan; Sha Zhang; Xinzhu Ma; Shixiang Tang; Dongzhan Zhou

ICML 2026 proceedings version, 29 pages · ICML 2026

[Paper](https://proceedings.mlr.press/v306/cao26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cao26ad/cao26ad.pdf) · [Code](https://github.com/che-0212/LabBuilder)

### Method

LabForge combines asset geometry/semantics/hazard annotations and retrieved experiment descriptions into structured protocols. LabGen initializes room-level zones and desktop placements, then combines deterministic geometric repair with language-model pose adjustments. Accept proposals first by lower hard-violation count, then by higher score when that count is unchanged. Project the layout to an agent-dilated occupancy grid, diagnose blocked/out-of-bound/disconnected navigation endpoints with A*, and apply synchronized workspace adjustments. LabTouchstone separates layout metrics from policy navigation.

### Experimental protocol

Compare the same30 curated experiments using a common annotated asset pool. Holodeck+ receives the same structured protocol information; other navigation cells are not applicable under the reported baseline interfaces. The asset knowledge base annotates176 laboratory entities, distinct from the30 workflow tasks. The planning model uses a0.3m robot collision radius; policy success uses a0.5m goal threshold. Report step-transition and all-transitions-per-protocol reachability separately. Repair stopping can use feasibility, plateau or iteration limits; budgets belong to the run configuration.

### Data and split units

LabForge's176 annotated entities include reagents, instruments and room infrastructure; this is an entity count rather than a count of independent scene meshes. The experiment library covers seven reaction types, with30 curated workflows used in the benchmark. Keep knowledge-base entries, required assets, generated layouts, navigation transitions and policy episodes as different units. Exact repeated-generation counts, independent holdouts and complete asset-license inventory are not supplied by the main comparison table. Reuse upstream asset rights and annotate source/version and permitted access per asset.

### Metrics

OB/CN are violation counts, while asset availability is the mean of scenario-level all-required-assets indicators. Step navigation aggregates feasible ordered transitions; protocol navigation requires every transition to pass. Chemical scores are averaged across scenarios after gating by asset availability. Appendix constraints also use geometric eligibility, worst-three satisfaction for critical pairwise hazards, and ordinary averaging for storage/glass placement. Keep these nested units distinct. Semantic scores range from0 to10; policy navigation reports SR/SPL with a0.5m goal threshold.

### Results and ablations

OB/CN are0.07/0.17, asset availability0.833, step navigation0.966 and protocol navigation0.867. Removing navigation refinement gives step/protocol0.870/0.533 with OB/CN still0.07/0.17. NavDP SR/SPL change0.439/0.367→0.517/0.446. Glass-placement satisfaction is0.364. Navigation refinement changes flammable/glass scores from0.736/0.367 to0.725/0.364, showing a reachability improvement without uniform improvement of every constraint score.

### Conditions and limitations

Scores describe modeled layout geometry, annotated hazard relations and specified navigation conditions. Equipment specification ranges, manipulation feasibility, regulatory completeness and real-world execution require their own validation. A* reachability and a learned policy's success measure different outcomes. Separately reported asset and navigation averages do not determine their joint success rate without shared scenario-level outcomes. Baseline not-applicable navigation cells are not zero scores. If asset and protocol-navigation rates use the same scenario population,the Frechet bounds on joint success are max(0,a+b−1) to min(a,b). Rates0.833 and0.867 imply approximately0.700–0.833,subject to table rounding. Multiplication requires an additional independence assumption;the step-weighted0.966 cannot replace a scenario-level protocol rate.

## MatLat: Material Latent Space for PBR Texture Generation

Primary metadata authors: Yeo, Kyeongmin; Min, Yunhong; Kim, Jaihoon; Sung, Minhyuk

Read-version authors: Kyeongmin Yeo; Yunhong Min; Jaihoon Kim; Minhyuk Sung

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/KAIST-Visual-AI-Group/MatLat)

### Method

Keep the pretrained albedo encoder frozen and learn a residual material encoder and five-channel decoder. The posterior adds a mean residual and multiplies the base variance by a positive variance factor; regularize it toward both the standard normal and the albedo posterior. Replace full-image reconstruction with aligned random-crop latent/image reconstruction to preserve spatial locality. Fine-tune SD3.5-Medium flow generation and restrict cross-view feature exchange to visible geometric correspondences. Generate six orthographic material views and project them onto the supplied mesh.

### Experimental protocol

Train on40723 Objaverse-XL PBR assets, using Bootstrap3D/Cap3D captions and26 fixed training views per mesh. Hold out128 meshes and evaluate20 views per mesh under the same sampled HDR lighting for generated and target materials. VAE/flow training uses200K/20K steps; the Frozen-VAE comparator receives45K flow steps to match the reported overall training compute. External baselines use official checkpoints/default configurations with shared rendering/evaluation, while their training data and priors differ. The20 evaluation views comprise8 azimuth-spaced views at0 degrees elevation,6 at30 degrees,4 at45 degrees,and2 poles at±90 degrees. Keep this evaluation camera set separate from the six canonical generation views.

### Data and split units

40723 training assets,128 held-out evaluation meshes and20 rendered views per mesh are different units. Captions, assets, material channels, viewpoints and HDR maps retain their own versions and access rights. The128-mesh split is reported as absent from training; cross-source near-duplicate and pretrained-generator exposure controls require additional member-level records. Dataset, code and checkpoint permissions are separate.

### Metrics

FID in CLIP embedding space, Inception-based KID, text-image CLIP similarity, roughness/metallic RMSE, correspondence PSNR and seconds per PBR texture. The main text defines c-PSNR through corresponding visible pixels; detailed aggregation and eligibility are specified outside the main text. Preserve the within-study variant comparison without inventing an unprovided formula. Mesh-level uncertainty should respect correlation across20 views of the same object.

### Results and ablations

Shaded FID is3.083 versus MaterialMVP6.309, while metallic RMSE0.134 is slightly higher than0.133 and roughness RMSE0.158 exceeds MeshGen0.143. The shared latent takes34 seconds versus111 seconds for the Frozen-VAE comparator. Correspondence PSNR is21.934 versus18.687 without CAA and19.437 without locality regularization. Shaded KID1.327 is higher than the Frozen-VAE value1.052.

### Conditions and limitations

The input mesh supplies geometry and correspondences. Material-channel accuracy, image realism, text alignment and correspondence consistency have different endpoints. CLIP FID and Inception KID can favor different variants. The pinned author encoder uses scaled raw mean offsets and additive log-variance offsets, so record that parameterization and clipping when matching a paper equation to source. A regularizer encourages prior compatibility; distribution identity after training remains a separate claim. The pinned model.py defaults to scaled mode:mean=mu_base+30000×sigma_base×delta_mu,with logvar_base+delta_logvar clipped to[-30,20]. The paper parameterization is recovered by mu_res=30000×sigma_base×delta_mu and sigma_res²=exp(delta_logvar). Zero raw residual recovers the base posterior when its log-variance lies within that range. Record this mapping and clipping per configuration;KL regularization does not establish distribution identity after training.

## TEXTRIX: Latent Attribute Grid for Native Texture Generation and Beyond

Primary metadata authors: Zeng, Yifei; Bao, Yajie; Qian, Jiachen; Wu, Shuang; Lin, Youtian; Zhu, Hao; Li, Buyu; Zhang, Feihu; Cao, Xun; Yao, Yao

Read-version authors: Yifei Zeng; Yajie Bao; Jiachen Qian; Shuang Wu; Youtian Lin; Hao Zhu; Buyu Li; Feihu Zhang; Xun Cao; Yao Yao

CVPR 2026 proceedings version, 10 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.pdf)

### Method

Represent near-surface color/label attributes in a sparse voxel grid. Compress1024-cubed spatial resolution to a128-cubed sparse latent grid with16-channel features using sparse convolutions and Transformers. Canonicalize a reference image with a geometry-conditioned front-view generator, project it to a sparse attribute volume, and encode that volume with the attribute VAE alongside DINOv3 semantic conditioning. Decode an attribute grid and query it through surface positions/UV lookup. Segmentation uses a label-attribute training task, upstream2D masks, feature-based merging and clustering.

### Experimental protocol

Derive2048-by2048 texture/label targets and conditioning images from Objaverse/Objaverse-XL assets. Train on32 A100 GPUs with batch16 per GPU for about30K iterations. Use1000 flow-training timesteps,15 inference steps and guidance3.0. Compare input-front reconstruction and novel-view quality separately. Part segmentation uses two100-mesh Objaverse groups: random and complex, the latter having over10000 sharp edges identified with DORA. Exact texture-test counts, object-level split membership and group overlap are unspecified in the main setup. AdamW uses learning rate1e-4,betas=(0.9,0.999) and conditional drop probability0.1. The reported16 per GPU across32 GPUs gives a nominal global batch of512;gradient accumulation is unspecified in that setup paragraph.

### Data and split units

Keep training assets, sparse occupied voxels, grid resolution, latent channels, rendered images and meshes as different units. The two100-mesh segmentation groups are separate evaluation sets and are not asserted to contain200 unique objects. Labels use random RGB part codes; preprocessing and the upstream mask/merge pipeline affect the resulting part ontology. Attribute training depends on a supplied target geometry and its position/UV maps.

### Metrics

Front-view PSNR/SSIM/LPIPS, novel-view CLIP score and CLIP-FID; segmentation mIoU on each group. A spatial resolution such as1024 cubed does not specify the number of occupied sparse voxels or actual memory. Main quantitative tables cover color/label attributes; PBR-channel accuracy has a separate evaluation requirement. Field queries should be checked for coordinate conventions, corner weights, constant-field preservation and surface seams.

### Results and ablations

Front PSNR is30.0985 versus TRELLIS25.5405 and24.3984 without sparse latent conditioning. Complex-group segmentation mIoU is60.82 versus PartField51.79, while random-group mIoU72.26 is below74.63. Adding the model to MVAdapter changes CLIP-FID21.9120→21.7571. Front reconstruction, novel-view scores and part segmentation describe distinct outcomes.

### Conditions and limitations

Native attribute generation includes front canonicalization, projection and final surface/UV queries. Labels use dedicated training and conditioning procedures; record the shared architecture and checkpoint scope separately. Compare large simple and high-frequency complex surfaces by group, and evaluate PBR channels individually. At query time, fix the mapping between three local coordinates and 8 corners, then check constant fields, corner recovery and continuity across cells. Conditional example: setting every alpha_i in printed Eq4 to0.25 and all 8 corner attributes to1 gives a literal w8 sum of3.375; standard trilinear w8s sum to1. This example tests the specified index interpretation. Keep the surrounding description of trilinear interpolation, corner-w8 conventions and actual query implementation separately attributable.

## MatSpray: Fusing 2D Material World Knowledge on 3D Geometry

Primary metadata authors: Langsteiner, Philipp; Dihlmann, Jan-Niklas; Lensch, Hendrik

Read-version authors: Langsteiner, Philipp; Dihlmann, Jan-Niklas; Lensch, Hendrik

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.pdf)

### Method

Predict base color, roughness and metallic per view with DiffusionRenderer and reconstruct Gaussian geometry/normals using R3DGS. Ray-trace observed material values onto Gaussians, aggregate footprint pixels by a median, and learn separate softmax view weights for each material channel. The resulting material lies within the convex hull of its lifted per-view predictions. A material-map L1 loss trains the merger; deferred PBR RGB L1/SSIM supervises merger/environment illumination under the described refinement. The median first compresses pixel estimates within each view’s Gaussian footprint;independently normalized softmax weights then fuse views for each material channel. This retains channel-specific confidence allocation,while camera coverage and shared bias across views constrain recoverable materials.

### Experimental protocol

Optimize geometry for30K iterations and materials for10K on an RTX4090. Quantitative ARIA evaluation uses17 objects with100 training and200 evaluation views per object. Real NAVI cases use the available images, averaging27 views per object. Relighting Table2 combines additional ARIA/Stanford-Orb/NeRF-Synthetic subsets; component ablations use another subset whose exact size is not stated in the table. Extend R3DGS to support metallic; IRGS metallic cells are not applicable.

### Data and split units

ARIA objects, per-object observed/test views, NAVI real objects and relighting/ablation subsets retain separate counts. The main task uses multiple observed images and per-object optimization to reconstruct materials; this provides a useful inverse-rendering comparison for mesh-conditioned generative texturing. Camera/normal quality, object masks, material predictors and lighting conditions form the observation interface.

### Metrics

PSNR/SSIM/LPIPS for material channels and novel-light renderings. Perfect zero-error metallic maps can have infinite PSNR; the finite metallic mean excludes those objects, so preserve its eligible population separately. Not-applicable metallic output is distinct from a measured failure. Per-stage optimization and full pipeline time should be reported separately. When reusing finite metallic PSNR,retain its eligible object list and count. Aggregate complete-pipeline and separate geometry/material optimization budgets by object,and compare material channels and renderings on the same relighting subset.

### Results and ablations

ARIA relighting PSNR is27.282 versus extended R3DGS25.483; base-color PSNR21.341 versus18.360. Roughness PSNR15.331 is below IRGS16.182, while SSIM0.820 exceeds0.744. Finite metallic PSNR is27.202 after excluding infinite cases. The separate component-ablation subset gives full PSNR29.164, projected average25.555 and supervised-only24.809.

### Conditions and limitations

Observed multi-view reconstruction and conditional material synthesis provide different information and optimization budgets. Softmax mixing constrains drift while shared bias across all input views remains outside the available convex hull. Very small/flat Gaussians may be missed by ray tracing. Relit appearance and correct individual material channels require separate tests. The finite-metallic subset size and exact ablation population should accompany quantitative reuse.

## CustomTex: High-fidelity Indoor Scene Texturing via Multi-Reference Customization

Primary metadata authors: Chen, Weilin; Rao, Jiahao; Wang, Wenhao; Li, Xinyang; Cheng, Xuan; Cao, Liujuan

Read-version authors: Weilin Chen; Jiahao Rao; Wenhao Wang; Xinyang Li; Xuan Cheng; Liujuan Cao

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.pdf)

### Method

Render RGB, depth and instance masks from a UV-unwrapped scene. Use IP-Adapter reference features with instance masks inside cross-attention. Alternate between updating a UV hash-grid/texture decoder with the LoRA model frozen and updating the LoRA score model with the texture fixed. Combine the variational-score-distillation gradient with a frozen super-resolution diffusion gradient. The representation outputs RGB diffuse/albedo appearance. Equation1 multiplies each reference-attention output by its instance mask,then sums and divides by the reference count N. Compare this output masking with noise-level fusion;instance assignment and pixel-level correspondence have separate evaluation requirements.

### Experimental protocol

Use the10-scene3D-FRONT evaluation set inherited from SceneTex, with supplied geometry, UVs and instance assignments. Presample5000 camera viewpoints and optimize30000 iterations, reporting approximately48 hours on one A800 GPU for4096-by4096 textures. Disable the SR term for5000 iterations, then set its weight to1.2. External single-image baselines receive stitched references; the method receives separate instance references. The text comparison constructs reference-image prompts using the paper's GPT-4v route, an additional conditioning stage. Texture-field and LoRA learning rates are0.001/0.0001. The first5000 iterations sample t uniformly from[0.02,0.98],then progressively move to[0.02,0.5]. Preserve the paper description of the GPT-4v route as reference image prompts;the additional image-generation backend and prompt-construction cost belong with the experiment settings.

### Data and split units

10 scenes are distinct from object instances, reference images, sampled cameras, rendered evaluation images and optimization iterations. Retain scene IDs, instance-to-reference assignments, UV preprocessing and source asset permissions. A multi-reference interface supplies explicit assignment information that a stitched image alone does not encode. The main setup does not give an independent large held-out scene benchmark or a full material-channel ground-truth evaluation.

### Metrics

Image-reference CLIP-I/CLIP-FID, text CLIP-T and Inception Score, plus Q-Align image quality and aesthetics. Q-Align scores are learned assessments rather than human-rater counts. Diffuse RGB appearance and physically measured roughness/normal/metallic accuracy need separate endpoints. Compare repeated views at scene/object level when reporting uncertainty.

### Results and ablations

Image-reference CLIP-I/CLIP-FID are0.797/106.229 versus SceneTex-IPA0.741/121.118. Removing SR gives0.736/118.247. Replacing feature-level masks with noise-level masks gives0.743/111.205; replacing separate references with a composite image gives0.757/109.243. The latter two variants still use masks or reference information, respectively.

### Conditions and limitations

The reported48-hour per-scene optimization budget and supplied instance/UV structure belong to the method. Interface differences should accompany comparisons with stitched-image baselines. The text route includes reference-prompt construction and its additional prior/cost. RGB/albedo generation leaves full PBR-channel accuracy and relighting behavior to separate tests; 10 scenes and learned appearance metrics have a limited evaluation population.

## MV2UV: Generating High-quality UV Texture Maps with Multiview Prompts

Primary metadata authors: Zhang, Zheng; Zhang, Qinchuan; Ye, Yuteng; Chen, Zhi; Ji, Penglei; Li, Mengfei; Zhang, Wenxiao; Liu, Yuan

Read-version authors: Zheng Zhang; Qinchuan Zhang; Yuteng Ye; Zhi Chen; Penglei Ji; Mengfei Li; Wenxiao Zhang; Yuan Liu

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.pdf)

### Method

Generate six views with MV-Adapter. Encode their clean latents through a frozen SDXL reference U-Net at timestep0, then inject per-block features into UV diffusion through reference attention. Add shared Fourier coordinate/normal position features to attention queries and keys, and use a parallel UV self-attention branch across disconnected islands. The geometric features are learned attention biases; their effect depends on the model's learned projections and does not define a hard nearest-neighbor correspondence rule.

### Experimental protocol

Train on approximately80K MaterialAnything/Objaverse samples; merge object components and re-unwrap with xatlas. Use six768-square views and1024-square UV maps. Apply lighting and MV-Adapter redraw augmentation at the reported20% sampling probabilities. End-to-end testing uses200 GSO and200 DTC objects with generated multiview conditions. Reconstruction/conflict ablations instead use six rendered views and26 surrounding evaluation views, including a back-view replacement with MV-Adapter strength0.5. Occluded-region evaluation uses10 samples. Full hardware/step/runtime budgets are not enumerated in the main setup. MV-Adapter redraw strengths are[0.1,0.25,0.5]. Lighting augmentation and redraw each have a20% sampling probability;their joint sampling rule requires the concrete training configuration. Mark generated versus ground-truth-rendered conditions for each experiment,and retain the displayed KID unit×10^-4.

### Data and split units

Separate training objects, UV islands, generated multiview conditions, rendered target views, the two200-object test sets and10 occlusion cases. Keep re-unwrapping, object IDs, split/deduplication and source rights in the data record. Generated-view and target-rendered-view experiments have different information quality. Images rendered from one object are correlated evaluation samples.

### Metrics

FID/KID for end-to-end renderings; preserve the paper's displayed ×10^-4 KID convention. Reconstruction/conflict tests report PSNR/SSIM and FID/KID on their own view populations. Occlusion scores use selected masked/zoomed regions. Exact image/region sampling, aggregation and object-level uncertainty accompany comparisons, especially for the10-case occlusion test.

### Results and ablations

End-to-end GSO FID is24.4 versus MV-Adapter24.7; DTC is26.4 versus28.4. On10 occlusion cases, FID is67.5 versus123.6. In the rendered-condition GSO test, replacing the back view changes PSNR25.7→25.5 and FID3.32→4.03. Removing geometric position encoding gives PSNR13.6, reference attention18.9 and UV attention21.5 versus full25.7 in that reconstruction setup. In the rendered-condition DTC test,back-view conflict changes PSNR28.8→28.6,SSIM0.886→0.885 and FID5.44→5.90;GSO SSIM changes0.855→0.852. Keep these separate from FID in the single-image end-to-end200+200-object tests.

### Conditions and limitations

Rendered-condition reconstruction and generation from a single reference image belong to separate tests. The10-case FID comparison has a small object population and no reported uncertainty. Coordinate-aware attention encourages geometric relationships without guaranteeing exact alignment. The SDXL VAE can blur textual details. Include upstream view generation and UV preparation in end-to-end cost; RGB texture results do not establish full PBR recovery.

## CaliTex: Geometry-Calibrated Attention for View-Coherent 3D Texture Generation

Primary metadata authors: Liu, Chenyu; Chen, Hongze; Bao, Jingzhi; Zhu, Lingting; Zhang, Runze; Chen, Weikai; Hu, Zeyu; Yin, Yingda; Luo, Keyang; Wang, Xin

Read-version authors: Chenyu Liu; Hongze Chen; Jingzhi Bao; Lingting Zhu; Runze Zhang; Weikai Chen; Zeyu Hu; Yingda Yin; Keyang Luo; Xin Wang

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.pdf)

### Method

A single-view DiT first mixes noise, geometry-condition and reference tokens with full attention. A multi-view DiT then applies Condition-Routed Attention through condition-reference and noise-condition groups. Part-Aligned Attention uses PartField clustering into20 groups, restricting cross-view interactions to shared parts while retaining full intra-view attention. Boundary patches can belong to multiple groups. Decode six views, back-project them and inpaint through Lumitex components. Routing and part constraints are defined for the multiview stage. The single-view input contains6×3L tokens;the multiview stage combines six noise sets,six condition sets and an averaged reference into13L. CRA spans38 attention blocks. The paper describes overlapping condition pairs through a union that evaluates each token pair once;normalization and merge conventions belong to the implementation parameters.

### Experimental protocol

Train on80K Objaverse-XL/Texverse objects with six768-square views and a random reference view. Initialize FLUX.1-Kontext and use rank16 LoRA, 8 GPUs and about600 GPU-hours. Evaluate32 albedo views per mesh; game characters use a randomly posed reference and a canonical A-pose target mesh. Collect1–5 ratings from25 participants. The main text does not enumerate the total test-object count, complete generation sampling budget or a numeric correspondence threshold for MV-MSE.

### Data and split units

80K training objects, six training views,32 evaluation views, test meshes and25 human raters are different units. Keep object IDs, source access rights, game-asset licenses, pose sampling and held-out membership with the benchmark version. PartField clusters are model-derived groups, distinct from verified part labels.

### Metrics

FID, CLIP-FID, CMMD, CLIP-I and LPIPS on albedo renderings; human texture quality, geometry alignment and multiview consistency ratings. MV-MSE averages appearance differences for valid projected same-location pixels across the six views. Its threshold, visibility/empty-pair handling and aggregation are part of the metric protocol. Pairwise consistency and reference fidelity remain separate measurements. Equation9 averages squared error over valid projected correspondences within each view pair before aggregation. Specify ordered versus unordered pair indexing together with its2/[N(N−1)] factor,and preserve empty-valid-set handling. Count25 raters and1–5 ratings separately from test meshes and32 views per mesh.

### Results and ablations

FID is157.8 versus Hunyuan3D-2.1's167.4 and LPIPS0.2508 versus0.3215. MV-MSE is0.0384, versus0.0415 without Part-Aligned Attention and0.0403 without Condition-Routed Attention. Human quality is4.53 versus UniTEX3.10. These values describe the supplied albedo/reference and study conditions.

### Conditions and limitations

The20 model-derived parts can over/under-segment objects and overlap at token boundaries. Part groups provide a coarser relation than exact point correspondence. Full single-view attention precedes the restricted multiview stage, so stage-specific routing does not imply global reference-noise isolation. Albedo rendering and human appearance ratings leave complete PBR-channel accuracy and relighting behavior to separate evaluation.

## Fast3Dcache: Training-free 3D Geometry Synthesis Acceleration

Primary metadata authors: Yang, Mengyu; Yang, Yanming; Xu, Chenyi; Song, Chenxi; Zuo, Yufan; Zhao, Tong; Li, Ruibo; Zhang, Chi

Read-version authors: Mengyu Yang; Yanming Yang; Chenyi Xu; Chenxi Song; Yufan Zuo; Tong Zhao; Ruibo Li; Chi Zhang

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.pdf) · [Code](https://github.com/Westlake-AGI-Lab/Fast3Dcache)

### Method

Run full computation initially in the TRELLIS/DSO sparse-structure stage. Decode two adjacent occupancy grids at an anchor and predict subsequent XOR voxel changes with a fixed log-linear slope. PCSC converts these changes into a cache quota; SSC combines normalized velocity magnitude and adjacent-velocity differences to select stable low-score tokens, with periodic refreshes and aggressive late CFG-off caching. The fixed selected implementation uses num_to_skip and largest=False, supporting the cache interpretation, and protects normalization with epsilon1e-6.

### Experimental protocol

Use one RTX4090 with FlashAttention. Filter71 Toys4K objects and render12 fixed views per object, producing852 separately fed image conditions. Views from one object remain correlated. Normalize shapes to a unit cube, align with ICP and evaluate F-score at0.05. Timing covers the initial sparse-structure stage; SLAT, textures and the complete asset pipeline have separate costs. Preserve the table unit iter/s.

### Data and split units

Count71 objects,12 views per object and852 image-conditioned samples separately. Retain filtering, background removal, object IDs and view memberships; aggregate uncertainty by object. No additional model training is required, while inference scheduling still has model-specific parameters. Toys4K asset rights and upstream model licenses remain separate.

### Metrics

Reported structure-stage iter/s, TFLOPs, aligned normalized Chamfer Distance and F-score@0.05. Keep measured throughput, arithmetic cost and geometry quality as separate endpoints. Record the measured stage time fraction f before using1/((1-f)+f/S_stage) as an idealized whole-pipeline speedup estimate, then measure end-to-end time.

### Results and ablations

For TRELLIS at refresh interval5, iter/s changes0.5055→0.6344 and TFLOPs244.2→121.3, with CD0.0686→0.0712 and F-score54.8244→53.5003. Interval8 gives0.6426 iter/s. DSO intervals5/8 give0.4114/0.4071 iter/s and126.0/115.4 TFLOPs. TeaCache alone and combined give1.45/1.74 iter/s, or2.84×/3.41× stage speedups, with CD0.0705/0.0701 and F-score53.5567/53.9420; the baseline is0.0686/54.8244. Velocity-only F-score is44.963, adjacent-difference-only53.5394 and their combination54.0900. Disabling correction gives CD/F-score0.0724/51.8157;slope values-0.7/-0.07/-0.007 give F-scores53.4978/54.0900/53.7803 under the structure-stage ablation. The project website adds EasyCache combinations beyond the TeaCache table in this formal PDF;retain those as a separate result version.

### Conditions and limitations

Approximate caching changes quality, and slope, refresh interval and late cache ratio require calibration. The formula and selected implementation use c_t for skipped/cached tokens. Lower FLOPs for DSO interval8 accompany slightly lower throughput than interval5. Stage acceleration and whole-asset acceleration require separate measurements. The pinned selector uses a per-token consecutive-cache counter with threshold3 and acceleration weight0.7. Phase3 has a separate default full-correction cycle every3 steps. Record the paper Phase2 global refresh everyτ=3/5/8 steps separately from per-token maximum stale age;map source parameters to each table configuration explicitly.

## LATTICE: Democratize High-Fidelity 3D Generation at Scale

Primary metadata authors: Lai, Zeqiang; Zhao, Yunfei; Zhao, Zibo; Liu, Haolin; Lin, Qingxiang; Huang, Jingwei; Guo, Chunchao; Yue, Xiangyu

Read-version authors: Zeqiang Lai; Yunfei Zhao; Zibo Zhao; Haolin Liu; Qingxiang Lin; Jingwei Huang; Chunchao Guo; Xiangyu Yue

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.pdf)

### Method

Encode XYZ, normals and sharpness-marked points into64-channel VoxSet latents. Jitter training queries to support voxel-center queries at inference. An external Hunyuan/TRELLIS generator supplies coarse geometry and voxelized query support; a3D-RoPE rectified-flow DiT generates fine latents, followed by SDF decoding and Marching Cubes. Train progressively from1024 to6144 tokens and increase query counts at inference.

### Experimental protocol

The model family spans0.6–4.5B parameters; the main generation comparison uses1.9B. DINOv2-G encodes1022-square images, while common baselines use518-square inputs. Query ablations train each DiT for200K steps:100K with1024 tokens and100K with3072. Reconstruction normalizes to[-1,1], uses point-to-surface distance and F1 threshold0.001. Table3 holds4096 tokens fixed while varying query resolution. Query jitter uses per-axis offsets in[-1/(2R),1/(2R)],where R is the minimum supported resolution. Generation uses aspect-preserving cropped DINOv2-G features without the class token. Test-time expansion from6144 training tokens to12288/24576 increases inference work.

### Data and split units

The approximately2B generation-model training claim uses64 GPUs for less than24 hours. VAE training, upstream coarse generation and full-pipeline cost require separate accounting. LATTICE-Bench(R) contains detailed reconstruction assets, with exact object counts and full splits unenumerated in the main text. Generation similarity and commercial-model preference tests use separate populations; the human-study participant count is unspecified.

### Metrics

Point-to-surface reconstruction CD×10^4 and F1×10^2 at threshold0.001; ULIP/Uni3D text/image similarity for generation. Compare latent token counts together with channel counts, query support, image conditioning and decoder cost. The preference plot labels its axis win-rate difference while its caption says win rate; numeric human-preference claims are withheld pending the exact definition.

### Results and ablations

At8192×64 latents, reconstruction CD/F1 are2.909/98.53 versus Hunyuan9.157/91.57;20480 tokens give1.893/99.59. Generation with1.9B ULIP-T is0.078 versus0.077, ULIP-I ties at0.130, Uni-T is0.254 versus0.251 and Uni-I ties at0.315. At fixed4096 tokens, query-jitter resolution128→256 changes CD5.32→5.36 and F1 remains95.3.

### Conditions and limitations

Coarse geometry and voxel centers are actual conditioning inputs. Attach VAE, upstream generation and image-conditioning costs to the generation-model training claim. Geometry VoxSet leaves complete materials to separate systems. More inference queries increase the working budget even with fixed model parameters. Interpret reconstruction, generation similarity and human preference separately; the commercial comparison supplies examples/preferences with incomplete study counts. Query count and channel count jointly determine latent scalar capacity:8192×64 gives524288 scalars,before structure conditioning,decoding and surface extraction. Match query support when comparing detail and CD/F1,and match the additional image resolution.

## LoG3D: Ultra-High-Resolution 3D Shape Modeling via Local-to-Global Partitioning

Primary metadata authors: Yang, Xinran; Lai, Shuichang; Lyu, Jiangjing; Li, Hongjie; Pan, Bowen; Li, Yuanqi; Guo, Jie; Zhou, Zhengkang; Guo, Yanwen

Read-version authors: Xinran Yang; Shuichang Lai; Jiangjing Lyu; Hongjie Li; Bowen Pan; Yuanqi Li; Jie Guo; Zhengkang Zhou; Yanwen Guo

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.pdf)

### Method

Retain near-surface UDF values u<4/N, clip other values to5/N and normalize. Default8-cubed UBlocks with padding2 yield12-cubed inputs; local3D convolutions and shifted-window sparse Transformers form a16-channel VAE. Average overlapping decoded outputs. Equation6 displays squared L2, while the experiment text explicitly substitutes Huber loss and adds KL. Extract the positive1/N isosurface with Marching Cubes. For image-to-3D generation, Structure Flow predicts128-cubed support before Structured Latent Flow generates latents.

### Experimental protocol

Train on approximately500K filtered ABO/HSSD/Objaverse-XL meshes using 8 H20 GPUs for5 days and batch size1, first at1024 cubed then fine-tuning at2048 cubed. Evaluate a detailed Toys4K subset and private category-OOD iHome data; exact test counts/membership are unspecified in the main text. Quantitative tables primarily evaluate VAE reconstruction; section4.4/Figure5 show qualitative image-to-3D generation. Baselines include256-cubed and1024-cubed resolutions. AdamW starts at learning rate5e-5. Record the8 H20/5-day model training budget separately from2048-cubed extraction time. Padding2 expands8-cubed blocks to12 cubed;overlap UDF values are averaged,and the latent token count varies with active blocks.

### Data and split units

Separate approximately500K training meshes, active UDF voxels, UBlocks, latent tokens, test meshes and rendered normal maps. Preserve source asset rights, filtering, splits and overlap controls. iHome access and precise membership remain unspecified.2048 cubed is field resolution, distinct from sample count or output vertex count.

### Metrics

Table1 reports CD×10^5 and F1@0.001/0.01×100, with rendered-normal NMSE and sharp-region SNE. Preserve each distance definition, normalization and display scale when comparing with LATTICE point-to-surface CD×10^4. Quantitative reconstruction and qualitative image-to-3D generation are separate endpoints; rendered views are grouped by object.

### Results and ablations

On Toys4K at1024 cubed, NMSE/SNE/CD/F1@0.001/F1@0.01 are0.34/1.13/0.06/42.85/99.94; at2048 cubed they are0.29/0.85/0.06/42.98/99.96. iHome CD0.06 ties TripoSF0.06. Removing padding gives NMSE0.58/SNE1.90; padding1/2/3 gives0.40/1.24,0.34/1.13 and0.33/1.13, with diminishing gains and increasing memory. Removing global Transformers gives NMSE/SNE/CD/F1@0.001 of0.96/2.92/0.07/42.48;removing local UBlocks gives2.13/3.74/0.09/41.77,versus full0.34/1.13/0.06/42.85. These are1024-cubed reconstruction ablations,not a quantitative single-image generation table.

### Conditions and limitations

A positive-isovalue UDF surface introduces finite offset/thickness; exact original open/nonmanifold topology requires its own evaluation.2048-cubed Marching Cubes is costly and complete image-to-3D runtime is unreported. Keep the reconstruction tables separate from qualitative generation. Private test access, population and splits limit auditability; list baseline resolution/budget differences. Geometry results leave textures to separate evaluation.

## Split-and-scale Latent 3D Representations

Primary metadata authors: Chan, Dorian; Kocabas, Muhammed; Zhao, Xiaoming; Tuzel, Oncel; Chang, Jen-Hao Rick

Read-version authors: Dorian Chan; Muhammed Kocabas; Xiaoming Zhao; Oncel Tuzel; Jen-Hao Rick Chang

arXiv 2611.16126v1,2026-11-12,20 pages · NeurIPS 2026 (accepted)

[Paper](https://neurips.cc/virtual/2026/poster/153852) · [PDF](https://arxiv.org/pdf/2611.16126)

### Method

Reuse a LiTo surface-light-field Perceiver by shifting and scaling each nonempty subregion into[-1,1] cubed, independently encoding/decoding it and applying the inverse transform before assembly. A full-scene rendering loss still requires forward passes through all active blocks; retain activations for only a subset during backpropagation. Generation predicts4-cubed occupancy, then samples 8 blocks at a time in raster order using conditional flow over previous latents, occupancy and the input image, averaging four rounds. Image and prior-voxel context use separate key/value and output projections,whose cross-attention outputs are summed;coarse occupancy enters self-attention. Preserve separate mesh,Gaussian and flow-point decoder interfaces.

### Experimental protocol

Split the Objaverse-XL/TRELLIS subset80/10/10. Reconstruction randomly selects200 objects from the1000 highest-aesthetic test objects, uses1036-square renders,150 back-projected input views with16M sampled points and100 supervision views. Generation evaluates the2000 highest-aesthetic test objects with separate input, horizon and random cameras; train450K iterations at batch256 and evaluate CFG3. The authors explicitly state that these test objects belong to the TRELLIS and TRELLIS2 training sets. Train the occupancy model for100K steps and threshold active voxels at0.5;the generation DiT has hidden dimension1152 and16 heads. The LiTo generation baseline uses240K steps versus AR450K,with different complete-object exposure per step;retain both compute and target scope.

### Data and split units

Separate train/validation/test objects,200 reconstruction objects,2000 generation objects,150 input views,100 supervision views and16M points. A held-out LiTo split does not imply a held-out comparison for other models; preserve aesthetic selection and baseline training exposure. Gaussian appearance, mesh decoding and flow-sampled point clouds are distinct outputs, with source asset/rendering rights recorded separately.

### Metrics

LPIPS/PSNR/SSIM and separate mesh/flow point-cloud Chamfer distances. Generation reports FID and the table KID10^-3 convention for input, horizon and random cameras. Table1 memory and one forward-plus-backward runtime describe a training step, distinct from per-object generation time; estimated FLOPs assume backward costs twice forward.

### Results and ablations

At32768 inference tokens, reconstruction LPIPS is0.091 versus0.106 for LiTo8192 expanded to32768; LiTo trained directly with32768 gives0.084. Peak training memory/runtime are73.51GB/1.32 seconds per step, versus68.22/1.18 for the8192 model and145.58/3.54 for the large model. Generation input FID is17.98 versus16.78, horizon FID6.26 versus6.33 and random-camera KID1.83 versus1.77; the tradeoff depends on camera and metric. In the44K-step reconstruction ablation at n=4,full-recipe LPIPS is0.107 versus0.161 without scaling;separate that setting from the main-table0.091 result.

### Conditions and limitations

Fitting80GB describes a per-device memory threshold; total distributed training cost is separate and all active blocks still require forward computation. Surface-dominated O(n²) active-block scaling depends on the data assumption. Subdivision increases Gaussian output and rendering costs; independent blocks can have highlight seams. Later blocks cannot revise earlier ones, leading to repeated/asymmetric structures. Evaluate representation scaling and globally coherent generation separately.

## SILSA: Sliding-Window Slice Latents for Topology-Preserving High-Resolution 3D Generation

Primary metadata authors: Tianjiao Yu; Xinzhuo Li; Yifan Shen; Ying Shen; Kiet A. Nguyen; Adheesh Sunil Juvekar; Ismini Lourentzou

Read-version authors: Tianjiao Yu; Xinzhuo Li; Yifan Shen; Ying Shen; Kiet A. Nguyen; Adheesh Sunil Juvekar; Ismini Lourentzou

arXiv 2610.02201v2,2026-11-25,26 pages · NeurIPS 2026 (accepted)

[Paper](https://neurips.cc/virtual/2026/poster/149726) · [PDF](https://arxiv.org/pdf/2610.02201)

### Method

Use128 windows per axis with width8. PointNet-style max pooling aggregates normals and depth-relative surface samples into384 slice latents, with a learned embedding for empty windows. Scatter/fuse into a16-cubed grid, sparsely upsample to256 cubed and extract with Dual Marching Cubes. Train the VAE with rendering/KL, asymmetric predicted-to-target-or-diagonal persistence matching and neighboring Betti transitions, using a straight-through estimator for discrete counts. DINOv2 conditions the flow; VAL starts at zero for every velocity evaluation and accumulates reads/writes across Transformer blocks.

### Experimental protocol

Train on Trellis500K and evaluate200 randomly sampled Toys4K assets and50 in-the-wild images. The authors state no training overlap; main-text membership lists/checking details are unspecified. VAE training memory uses batch4 on one A100; Table3 labels inference as end-to-end seconds per shape, with exact timing boundaries/sampler settings requiring the corresponding implementation protocol. Read revisionv2 dated2026-11-25; the NeurIPS poster is dated2026-12-12 and the proceedings date is unknown. Appendix B of the same archived v2 specifies200K oriented points per mesh and latent C=512. The VAE uses AdamW1e-4,batch16,8 A100s and5 epochs,with loss weights depth1.0/normal0.5/mask1.0/KL1e-4/topology0.1. Topology uses128 cross-sections per axis and occupancy temperature0.02. The flow has24 layers,hidden1024,16 heads and a16-cubed VAL;AdamW2e-4/cosine,batch256,8 A100s and300K steps. Inference uses50 Euler steps followed by frozen VAE decoding. Table3 memory batch4 is a measurement setting,distinct from training batch16.

### Data and split units

Separate training meshes, per-axis windows/384 tokens,16-cubed anchors,256-cubed decoder grids,200 test objects and50 real images. Retain source IDs, asset licenses, normalization, overlap controls and image provenance. Real images without ground-truth geometry cannot automatically enter topology statistics that require target meshes. The main text does not map every metric sample to the two evaluation groups. Training sources are Objaverse-XL/ABO/3D-FUTURE/HSSD. The384×512 representation has196608 latent scalars;count tokens,scalars,200K points per mesh and128 sampled cross-sections separately.

### Metrics

Reconstruction CD, F-score@0.01/0.005, IoU and average Betti error; generation CLIP/FD/KD/PSNR/LPIPS/COV/MMD. Express PSNR changes in dB and retain tied KD results. Memory, fixed sequence length and reported seconds/shape measure separate costs; volumetric decoding/extraction remains. Average topology error and exact per-object topology accuracy are distinct endpoints.

### Results and ablations

VAE CD/Betti error are0.59/1.582 versus SparseFlex0.61/1.743, with384 tokens,17.4GB and0.34 seconds/shape. Generation PSNR is32.74 versus26.31, a6.43dB difference; FD10.16 versus10.31 and KD ties at0.08. VAL CD0.72 improves over direct-attention0.74, while IoU89.11 compares with89.13. Per-axis window counts256/1024 give Betti error1.53/1.77. Removing topology loss gives4.43 versus full1.58.

### Conditions and limitations

The paper explicitly states that unmatched target features have no direct persistence-diagram penalty; rendering and topology-changing Betti transitions provide additional constraints. Slice transitions do not uniquely determine full3D topology, and the straight-through gradient is approximate. VAL memory spans blocks within one velocity evaluation, distinct from persistent memory across the ODE trajectory. Fixed compact tokens still require volumetric decoding; more slices/finer anchors trade off different metrics.

## BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation

Primary metadata authors: Weikai Huang; An Yan; Luyu Yang; Jieyu Zhang; Ziqi Ma; Sijun Li; Jared Darlington; Hongqiao Chen; Bohao Chen; Chenhao Zheng; Letian Zhang; Silvio Savarese; Georgia Gkioxari; Zhongzheng Ren; Ranjay Krishna; Zeyuan Chen; Ran Xu

Read-version authors: Weikai Huang; An Yan; Luyu Yang; Jieyu Zhang; Ziqi Ma; Sijun Li; Jared Darlington; Hongqiao Chen; Bohao Chen; Chenhao Zheng; Letian Zhang; Silvio Savarese; Georgia Gkioxari; Zhongzheng Ren; Ranjay Krishna; Zeyuan Chen; Ran Xu

arXiv 2612.04855v1,2026-12-03,34 pages · arXiv

[Paper](https://arxiv.org/abs/2612.04855v1) · [PDF](https://arxiv.org/pdf/2612.04855v1) · [Code](https://github.com/SalesforceAIResearch/BLIP-3D)

### Method

Freeze Qwen3-VL-2B and DINOv3-ViT-L/16, train connectors and share a view code between token types from the same image. Frozen TRELLIS2 O-Voxel/VAEs decode a structure→geometry→material DiT cascade; a joint variant supports the analysis. During image training, drop DINO/Qwen with30%/10% probabilities. Audit source-specific captions/render–material consistency and use synthetic assets only with text conditions.

### Experimental protocol

Table2 totals1915823 assets:1433828 real plus481995 synthetic, with1516829 PBR assets. New BLIP3D-Real contributes646328; reprocessed TexVerse494287 and TRELLIS293213 are separate sources. Train each cascade stream300K steps at batch256; sample real/synthetic captions60%/10%, one image15% and multiple images15%. Test200 comprises169 artists and is disjoint from validation200; exclude hash/exact-geometry matches and structure-latent cosine similarity>=0.95 from training. Evaluate at512 resolution/seed0: geometry n200, reference-geometry material n199 and human preference 5 annotators/50 cases.

### Data and split units

Separate asset totals/PBR subsets,200 objects/169 artists,199 material cases,40 swapped-color pairs/80 prompts and 5 raters/50 cases. Removing test/validation assets from every pool is the authors’ protocol; private baseline training exposure cannot be exhaustively checked here. Preserve asset-specific, derived-synthetic, encoder and VAE licenses.

### Metrics

Geometry CD/F-score@0.01/0.05/NC/HD95; material LPIPS/PSNR/SSIM/FID/CLIP-FID/CMMD on fixed reference geometry. Separate text H-CLIP/KD/FD from prompt similarity; rare concepts have no target asset. Four views include the opposite side; three-view tests exclude it. A blind VLM judge scores swapped color pairs, with a second-judge agreement check. The80 prompts in40 color-swapped pairs have separate both-colors and pair metrics;Table4’s90%/88% use different success events. Rare concepts have at most5 real training assets;100 such concepts use prompt alignment,while common concepts use val200 reference fidelity. Preserve these two evaluation units.

### Results and ablations

Image CD is0.0248 versus TRELLIS2’s0.0284 and material LPIPS0.165 versus0.191; NC0.746 is below Hunyuan0.752. On40 color pairs/80 prompts, both-color accuracy is90% versus58%. Joint geometry F-score0.663 compares with cascade0.654, while material LPIPS is0.170 versus0.165. Opposite-side similarity is0.858 with four views versus0.804 with one; three views excluding that side give0.842. Main-text human preference is60.0% for images and66.8% for text, with 5 raters/50 cases. Inference encoder ablations use the same model on val200:single-view F@.01 is0.658/0.481 for both encoders/Qwen-only,and LPIPS is0.171/0.182 for both/DINO-only. Data-mixture ablations train the joint variant for12K steps;interpret that experiment separately from the main cascade’s300K steps per stream.

### Conditions and limitations

A common input interface and three-stage generation describe separate architectural choices. Material scores on target geometry isolate shape error and leave generated-mesh end-to-end PBR quality to another test. Four-view opposite-side evidence and unseen-opposite-side inference have different inputs. Blind VLM color judgments and human preference populations differ. The selected joint implementation/configuration requires its own checkpoint/parameter mapping to the main cascade; paper training totals and one configuration are not interchangeable.

## SwiftTailor: Efficient 3D Garment Generation with Geometry Image Representation

Primary metadata authors: Pham, Phuc; Tran, Uy Dieu; Hua, Binh-Son; Nguyen, Phong

Read-version authors: Phuc Pham; Uy Dieu Tran; Binh-Son Hua; Phong Nguyen

CVPR 2026 proceedings version, 10 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.pdf) · [Code](https://github.com/Qualcomm-AI-research/garment-gen)

### Method

PatternMaker combines InternVL3-2B with AIpparel discrete tokens and continuous regression heads. Repack panels into aligned semantic, geometry and stitching maps. A ViT-L/DPT predicts3D coordinate images from semantic maps, trained with edge-band L1, paired-boundary Chamfer and normal regularization. Remeshing and explicit stitching recover connectivity. The semantic ablation compares panel-type colors with a binary panel mask.

### Experimental protocol

Use the official GCD-MM train/validation/test split. Train each model on four A100 GPUs for about 3 days, with regression/stitch/normal weights1/1000/0.01, edge width10 and edge weight100. Evaluate GarmentSewer outputs directly without resimulation. Keep Table2 full-pipeline tests separate from Table4 pattern-conditioned construction ablations. Main-text test counts/timing hardware are unspecified; the fixed repository README separately describes a500-sample benchmark and H100 results.

### Data and split units

Separate garment objects, pattern panels/edges/stitch pairs, image/text conditions and reconstruction attempts. Preserve inherited GCD-MM splits, GarmentCodeData provenance, body configurations, pattern-family overlap controls and source licenses. The README500-sample statement describes a repository configuration; its membership list is outside the selected archive. Exact paper evaluation counts remain unspecified.

### Metrics

Pattern vertex/rotation/translation L2 and panel/edge/stitch accuracy; mesh MMD-CD/COV-CD, mean attempts until first success and stage-specific seconds. Table4 pattern-conditioned CD/EMD/MMD/COV and full-pipeline scores are different tests. Connectivity, body collision, deformation and cloth response require distinct endpoints.

### Results and ablations

Full-pipeline MMD/COV are5.31/0.68 versus the same PatternMaker plus GarmentCode6.82/0.54; both require2.98 attempts to first success. Time is9.93 seconds for patterns plus0.02 construction plus4.83 postprocessing, totaling14.78 versus49.56 seconds for the matched-pattern pipeline. Generation stitch accuracy is85.1 versus73.0 and editing97.8 versus86.3. In Table4, adding the stitching term changes MMD7.38→3.36 and COV0.58→0.88.

### Conditions and limitations

The0.02-second network stage has separate pattern-generation/postprocessing costs. The matched-PatternMaker total-time ratio is approximately3.35, calculated as49.56/14.78. Both construction comparisons retain2.98 attempts, so this row does not credit the construction module with fewer pattern attempts. Connected seams and a simulation-ready interface leave collision and physical cloth response to direct tests. The fixed implementation can return an unstitched mesh after stitching exceptions; record output connectivity and failure populations. In the pinned remeshing.py,a sewing exception logs a warning and continues with an unstitched mesh;the geometry-only boundary-direction fallback is a separate branch. A returned output path does not by itself establish successful seams,closure or dynamical stability. Record branch outcomes,unmatched boundaries and body collisions per case before aggregating success and time.

## BiMotion: B-spline Motion for Text-guided Dynamic 3D Character Generation

Primary metadata authors: Wang, Miaowei; Yan, Qingxuan; Cao, Zhi; Li, Yayuan; Mac Aodha, Oisin; Corso, Jason J; Vaxman, Amir

Read-version authors: Miaowei Wang; Qingxuan Yan; Zhi Cao; Yayuan Li; Oisin Mac Aodha; Jason J Corso; Amir Vaxman

CVPR 2026 proceedings version, 13 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/wangmiaowei/BiMotion)

### Method

Fit each vertex displacement from its initial position with a cubic clamped B-spline using16 controls and second-difference Laplacian regularization. Normal fusion and hierarchical control residuals compress motion to512 tokens. A conditional flow generates motion latents; decode controls and sample them on a requested time grid, retaining the initial face connectivity. Training combines control/reprojection Charbonnier losses, KL and changes in neighboring relative-displacement distances. Charbonnier smoothing is1e-3;correspondence/relative-displacement-distance/KL weights are0.3/0.1/2e-5,and CFG is3.0. The spline solver second-difference regularizer and the VAE temporal term act on control fitting and reconstructed trajectories,respectively.

### Experimental protocol

BIMO contains38944 sequences/3682790 frames, with raw lengths5–200 and400 design-validation sequences. Sample4096 points per step into512 tokens, with k=Tprime=16. The paper describes VAE/velocity training on eight L40 GPUs for seven days; do not infer fourteen total days from this statement. Main generation uses20 static meshes without target motion and16-frame fixed-view VBench renderings. Two video baselines additionally use Kling videos. Twenty raters each review 10 cases on a1–5 scale; efficiency uses one A100. The VAE uses Adam1e-4 with weight decay0.01;velocity training uses Adam1e-5 with linear warm-up from0 over1000 iterations. FP16 and FlashAttention are used;CLIP ViT-L/14 supports77 tokens and condition dropout0.1. Separate the8 cross-attention/8 self-attention layers from the12 DiT blocks.

### Data and split units

BIMO combines DeformingThings4D Animals and ObjaverseV1/XL, with human descriptions from OmniMotionGPT and GPT-5-generated/inspected captions, three descriptions per sequence. Separate sequences, frames,400 validation sequences,20 static objects,16 rendered frames and20 raters/10 cases each. Retain object/motion-family overlap controls, asset provenance and licenses. The generation set has no ground-truth motion.

### Metrics

Rendered-video VBench OC/SC/TF/AQ/DD; human text agreement/motion plausibility/expressiveness. Validation on400 sequences reports trajectory/instance-averaged L1 with Table2 display scale×10^-2. Record seconds/animation and peak GB separately. Equation11 defines r using neighboring predicted displacement-field distances; their temporal variation and actual-position edge length/strain are different measurements.

### Results and ablations

A100 generation takes4.383 seconds/1.246GB versus AnimateAnyMesh16.847/3.102. Subject consistency is0.948 versus0.951, while dynamic degree is0.800 versus0.100. Full VAE reconstruction error is1.078 versus2.674 for the row retaining normals/auxiliary losses without B-splines. Removing normal fusion gives1.328, control encoding1.648, correspondence loss1.303 and relative-displacement-distance regularization1.349, all in×10^-2 units.

### Conditions and limitations

Arbitrary T resamples a fixed control trajectory; new semantic actions and long-horizon planning require separate evidence. Fixed topology excludes splitting/new parts, and high-frequency motion needs more controls. VBench dynamics and preference ratings do not measure contact or forces. The printed displacement-distance regularizer is distinct from preserving actual mesh edge lengths. Include extra video-model costs separately from core animation timing.

## ActionMesh: Animated 3D Mesh Generation with Temporal 3D Diffusion

Primary metadata authors: Sabathier, Remy; Novotny, David; Mitra, Niloy J.; Monnier, Tom

Read-version authors: Remy Sabathier; David Novotny; Niloy J. Mitra; Tom Monnier

CVPR 2026 proceedings version, 10 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/actionmesh)

### Method

Extend TripoSG VecSet/flow by flattening N frames with T tokens into NT-token self-attention and adding temporal RoPE. Known mesh latents remain clean at flow time0, receive no diffusion loss and are copied back at each step; masked frames generate independent shapes. A temporal decoder with the frozen per-shape encoder reads the sequence, source/target times and query points/normals to predict reference-vertex displacements with fixed connectivity. The temporal decoder Fourier-embeds source/target frame times into an extra token. Training queries sample the source surface;inference queries are reference-mesh vertices. Normals help distinguish spatially close but topologically separated parts.

### Experimental protocol

Evaluate128 Objaverse animated scenes in ActionBench and32 scenes for ablation. Consistent4D/DAVIS comparisons are qualitative, with foreground segmentation for DAVIS. Main-table timing uses one H100; approximately 2 minutes covers the video-to-animation core, while text inputs add image/video generators. Main-text total training examples, GPUs and steps are unspecified. Evaluate independent per-frame ICP, fixed first-frame global ICP and first-frame correspondence tracking separately.

### Data and split units

Separate128 animated scenes, the32-scene ablation subset, per-scene frames/meshes/points and real videos/foreground masks. Retain animation asset IDs, source licenses, train/test/source-family overlap controls and the chosen reference frame. Full training membership is not enumerated in the main text. Visible reference parts and externally generated videos are conditioning inputs. The author ActionBench entry describes paired-video/animated-point-cloud evaluation. Fix the reference frame with the asset ID to compare occluded or missing parts.

### Metrics

CD-3D aligns every frame independently with ICP. CD-4D estimates global ICP on the first mesh and reuses it throughout the sequence. CD-M establishes first-frame nearest-neighbor correspondences after global alignment, then evaluates bidirectional tracked distances. Fixed connectivity, correspondence accuracy, self-intersection and physical behavior are separate endpoints. Full attention retains quadratic arithmetic in NT; FlashAttention improves its implementation/memory.

### Results and ablations

On128 scenes, CD-3D/CD-4D/CD-M are0.053/0.081/0.148 versus SG4D0.056/0.170/0.348, with about 2 minutes versus15 on one H100. On32 ablation scenes, full scores are0.050/0.069/0.137; removing stageII retains CD-3D/CD-4D0.050/0.069 with CD-M unreported. Removing both stages gives0.050/0.187.

### Conditions and limitations

StageII supplies fixed topology and a motion-correspondence interface; unchanged surface distances do not measure those benefits. Fixed connectivity excludes topology changes, while missing reference parts and occlusion remain failure cases. Separate upstream image/video priors and complete runtime. Long-video chunks pass the previous final mesh as a condition; assess continuity, drift and new semantic content independently.

## Repurposing 3D Generative Model for Autoregressive Layout Generation

Primary metadata authors: Feng, Haoran; Niu, Yifan; Huang, Zehuan; Sun, Yang-Tian; Guo, Chunchao; Peng, Yuxin; Sheng, Lu

Read-version authors: Haoran Feng; Yifan Niu; Zehuan Huang; Yang-Tian Sun; Chunchao Guo; Yuxin Peng; Lu Sheng

CVPR 2026 proceedings version, 13 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/fenghora/LaviGen)

### Method

Reuse the TRELLIS structure VAE; the paper trains a3B DiT from scratch with frozen Qwen2.5-VL-7B. Jointly process current-scene, object and noise latents. A4D RoPE identity flag is 0 for scene/noise and1 for object tokens. The student rolls out its own cumulative scenes; the paper combines final-scene holistic and per-object step-wise teachers. Occupancy differences locate new regions, then ICP fits supplied furniture rotation, scale and translation. Paper Equations7/8 apply distribution matching to the final cumulative scene and each object context;Equation9 adds equal-weight terms. Equation10 prints a teacher-minus-learned-critic score difference chained through the student output.

### Experimental protocol

Train the base for20 epochs on approximately500K Objaverse-XL/ABO/3D-FUTURE/HSSD assets, then teachers for20K steps and distillation for5K on approximately15K3D-FRONT/InternScenes layouts. Ordering can follow semantic encoding or user specification. Evaluate the LayoutVLM benchmark with8–10 objects/layout; CF/IB/Pos/Rot/PSA range0–100. 43 participants answer ten questions each, totaling430 responses. The main text does not enumerate the full test-scene count, timing hardware or ICP timing boundary.

### Data and split units

Separate training assets, approximately15K scenes, test layouts,8–10 objects/layout and43 raters/430 responses. Preserve asset licenses, scene-family/train-test overlap controls, supplied furniture, initial scenes and placement order. Occupancy supports layout and registration; the furniture geometry comes from condition assets.

### Metrics

Collision-Free, In-Boundary, text position/rotation coherence and composite Physically-Grounded Semantic Alignment. For cases without target layouts, GPT-4o scores top/side views; human preference is separate. Retain per-layout/object denominators and collision tolerances. State which generation and registration stages enter the runtime.

### Results and ablations

Full CF/IB/PSA are97.3/98.6/78.8 at24.3 seconds versus LayoutVLM81.8/94.9/58.8 at75.5. Position76.9 is below LayoutGPT80.8 and rotation77.1 below78.0. Identity-aware-only CF/runtime are89.1/144.1; adding holistic guidance gives79.5/24.5 and then step-wise guidance97.3/24.3. Human physical/semantic/overall preference is52.1/33.5/55.6%, from43 raters/430 responses.

### Conditions and limitations

Evaluate cumulative occupancy and supplied-mesh registration separately from new textured-asset generation. Include extra teacher/critic training, sampling and ICP in the budget. Equation10 is an approximate score update; training version, enabled branches and checkpoint lineage determine the implemented configuration. Assess accumulated errors and physical feasibility through measured endpoints. For dual-teacher ablations,specify enabled scene/object losses,score parameterization,student-output gradient paths and the corresponding checkpoint. Final-layout metrics and training-gradient checks answer separate questions.

**Versioned protocols:** [Source and components](#lavigen-pinned-source-license-and-component-entries) · [Training and export](#lavigen-training-groups-and-export-versions)

## Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion

Primary metadata authors: Miao, Shuhan; Cao, Biru; Zhuang, Junling

Read-version authors: Shuhan Miao; Biru Cao; Junling Zhuang

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.pdf) · [Code](https://github.com/shuhanmomo/Nestwork)

### Method

A HetGAT VAE encodes house/room/furniture nodes and five relation types, with local boxes, orientation, categories and furniture DeepSDF codes. Given topology, the decoder reconstructs edge embeddings using 6 shared slots,32-dimensional projections and an MLP relational field; target geometric edges enter only the encoder. Freeze the autoencoder and train one DDPM with50% category masking. Neighborhood semantic cross-attention, a house box and optional BERT summary of the serialized graph provide conditions. Retrieve furniture by nearest shape code, scale and place it. LRF slot softmax temperature is0.7. During the first half of training,decoder-loss gradients through edge embeddings to the encoder are detached;an auxiliary L1 loss supervises geometric edges,with KL/LRF weights1e-4/0.1.

### Experimental protocol

Filter6813 houses from3D-FRONT into3111 HG-FRONT graphs with a70/15/15 split. Train the autoencoder400 epochs and DDPM2000 epochs/200 denoising steps on one A10040GB. Retrain HouseDiffusion250K steps followed by DiffuScene for a RoomGraph-conditioned comparison; report mean±standard deviation over three seeds. Render8 class-colored256-square views per layout. Boundary repair/door-window insertion affects visualization only, leaving reported metrics unchanged. AdamW starts at learning rate1e-4 with weight decay1e-4;ReduceLROnPlateau uses factor0.5,patience100 and minimum LR1e-6. Frozen BERT supplies768-dimensional text conditions,combined with house geometry through separate MLPs and learned coefficients.

### Data and split units

Separate3111 house graphs,6813 source houses, room/furniture nodes, 8 views/layout,10 sampled layouts/input and three training seeds. Node counts, types and topology are supplied; masking reduces category information. Record3D-FRONT/3D-FUTURE rights and furniture shape-code coverage separately. Text is parsed into a graph; parser errors are not independently quantified in the main text.

### Metrics

Class-colored FID/KID, preserving the table KID×100 convention. Collision is the proportion of furniture pairs with nonzero3D IoU. Graph satisfaction measures adjacent/far edges. Walkability aggregates largest connected free area/total free area after shrinking rooms by0.3m and expanding furniture footprints by0.3m. Category KL and 10-sample box-size/location-meters/yaw-radians diversity are separate endpoints.

### Results and ablations

RoomGraph FID/graph satisfaction/walkability are7.26±0.43/91.91±1.01%/88.69±0.31%, versus two-stage41.90±0.40/78.60±0.56/86.26±0.44. Collision10.91±0.21% exceeds9.84±0.08%, with target-data baseline9.80%. FullGraph collision is11.21%. Removing cross-attention gives collision69.28% with walkability91.13%, versus full11.21/88.58. Removing LRF gives collision21.54/walkability81.29%.

### Conditions and limitations

Graph nodes/connectivity are inputs; generating attributes under topology and planning new nodes are separate tasks. Measure actual box containment alongside local coordinates. Functional usability, collisions and connected free area have different endpoints; high walkability can accompany furniture collapse. Preserve the64-dimensional SLN-Box versus128-dimensional TripletGCN/HetGAT capacity difference. Separate display repair from raw evaluated geometry and validate text parsing independently.

## Points-to-3D: Structure-Aware 3D Generation with Point Cloud Priors

Primary metadata authors: Xia, Jiatong; Duan, Zicheng; van den Hengel, Anton; Liu, Lingqiao

Read-version authors: Jiatong Xia; Zicheng Duan; Anton van den Hengel; Lingqiao Liu

CVPR 2026 proceedings version, 12 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.pdf)

### Method

Voxelize a partial cloud into64-cubed occupancy and encode it with the TRELLIS structure VAE into16-cubed sparse-structure latents. Downsample observed occupancy into a mask, combine observed latents with unknown-region noise and concatenate the mask as channels. Replace the input projection and fine-tune the structure flow. Use25 inpainting steps followed by25 all-1-mask refinement steps, retaining downstream SLAT/asset decoders. The mask represents occupied support, distinct from a sensor constraint over all observed free space.

### Experimental protocol

Train on3D-FUTURE/HSSD/ABO, with24 views and50000 sampled surface points per object; select visible points using rendered depth/tolerance. Use four A100 GPUs,20K iterations and batch8. Structure sampling uses50 steps. Toys4K objects and3D-FRONT scenes each compare accurate partial clouds with VGGT clouds inferred from one image. Pix3D real-image examples are qualitative. Main-text exact train/test object counts, geometric F-score threshold and whole-pipeline time are unspecified. The same partial-cloud voxels define the VoxHammer Unedited Region. Compare structural inpainting/global refinement allocations within a fixed50-step budget. The4 A100/20K-iteration/batch8 budget concerns structure-network fine-tuning;SLAT generation and asset decoders have separate costs.

### Data and split units

Separate objects/scenes,24 conditioning views,50000 points/visible subsets, target-derived partial priors, VGGT estimates and rendered test views. Preserve asset IDs, splits, training/test overlap controls and licenses. Target-depth visible points provide additional observations beyond an image-only interface. Sensor noise, density and calibration require their own conditions.

### Metrics

RGB PSNR/SSIM/LPIPS, the table DINO(%) downward convention, CD/F-score and normal PSNR/LPIPS. Evaluate full geometry separately from observed-support regions. Retain distance scale, F threshold and correspondence rules; leave main-text unknowns explicit. Prior error, unseen completion error and boundary error are separate endpoints.

### Results and ablations

Toys4K accurate partial-cloud CD/F-score are0.013/0.964 versus VGGT0.024/0.881 and TRELLIS0.034/0.832. Visible-region scores are0.007/0.998. Scene CD is0.025 with accurate points and0.040 with estimates. All50 steps inpainting gives normal PSNR25.88/F0.960;25+25 refinement gives27.10/0.963. Preserve main-comparison F0.964 and ablation F0.963 under their respective tables. The30+20-step allocation gives normal PSNR/F of26.89/0.963,versus27.10/0.963 for25+25. F is equal in these rows while normal quality changes. Table1 reports F0.964;the prose separately prints0.963. Preserve the table-specific values.

### Conditions and limitations

Compare accurate partial, estimated partial and image-only interfaces separately; point count alone does not specify information quality. High visible-region F-score is a threshold statistic. VAE compression, mask downsampling and global refinement can move observed geometry, so strict point fidelity needs direct error tests. Evaluate sensor outliers/noise and free-space constraints explicitly. Separate50 structure steps from downstream SLAT/decoding cost.

## Order Matters: 3D Shape Generation from Sequential VR Sketches

Chen, Yizi; Wu, Sidi; Xiao, Tianyi; Wiedemann, Nina; Landrieu, Loic

**Read version and byline:** CVPR 2026 CVF OA body (11 pages) · Yizi Chen; Sidi Wu; Tianyi Xiao; Nina Wiedemann; Loic Landrieu

CVPR 2026 proceedings version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.pdf) · [Code](https://github.com/chenyizi086/VRSketch2Shape)

### Method

Sample salient curvature/sharp edges, fit Bezier strokes and generate orders through randomized DFS of an endpoint graph. Encode3D Fourier coordinates, explicit stroke/point indices and SEP/EoS tokens with a BERT-style encoder to condition SDFusion. Freeze the64-cubed VQ-VAE while jointly training the sketch encoder/U-Net. The ordering ablation removes the explicit index embeddings while retaining spatial point tokens.

### Experimental protocol

Use20838 synthetic training pairs and900 reference-surface-snapped sketches collected from15 people, split into500 fine-tuning and400 test pairs;3DVRChair803/202 is separate. Pretrain200 epochs/batch16, fine-tune300 epochs/batch12 and sample100 DDIM steps. Evaluate4096 points per mesh with target-bounding-box translation/scale alignment and paper F threshold0.02. The additional40-sketch study has20 free-hand/20 reference sketches;38 raters each score50 pairs, totaling1900 ratings.

### Data and split units

The900 real sketches comprise300 chairs and200 each tables/cabinets/airplanes. Separate20838 synthetic pairs, real500/400 and3DVRChair1005. Distinguish15 collectors/about225 person-hours,40 human-study sketches/100 sketch-shape pairs and38 raters/1900 ratings. Retain ShapeNet asset/object/collector split controls, snapping settings and source rights. The20 free-hand sketches have no target geometry.

### Metrics

Paper CD×1000 and F-score@0.02 with4096 sampled surface points and target-box scale alignment. Zero-shot chair ablations and four-category fine-tuned testing are different settings. Likert1–5 rates sketch-shape correspondence; rater counts and sketch counts differ. RTX4090 complete time includes encoding, denoising and SDF/Marching Cubes; training and synthetic-sketch preprocessing are separate costs.

### Results and ablations

Four-category real-test F-score/CD are69.8/4.8 versus Luo48.8/13.0. Zero-shot chair full scores are56.8/5.1; removing explicit indices gives48.9/7.1 and removing pretraining12.0/99.9. Free-hand ratings are3.60±1.01 versus2.02±0.89; reference-conditioned ratings3.92±0.74 versus2.76±0.84. Complete runtime is6.61±1.18 seconds, comprising about0.026 encoding,6.55 denoising and0.031 decoding/Marching Cubes.

### Conditions and limitations

Reference-surface snapping and target-box evaluation alignment provide geometric information;20-case free-hand preference is a separate setting. The fixed64-cubed VQ-VAE limits detail. Synthetic pretraining/real adaptation and joint encoder/U-Net optimization describe different stages. For implementation comparisons, retain coordinate normalization range, distance units, thresholds and index-frequency configuration before mapping checkpoints/evaluation entry points.

**Evaluation protocol:** [Normalization and F thresholds](#vrsketch2shape-normalization-coordinates-and-f-thresholds)

## From None to All: Self-Supervised 3D Reconstruction via Novel View Synthesis

Primary metadata authors: Huang, Ranran; Luo, Weixun; Mao, Ye; Mikolajczyk, Krystian

Read-version authors: Huang, Ranran; Luo, Weixun; Mao, Ye; Mikolajczyk, Krystian

CVPR 2026 proceedings version, 12 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.pdf) · [Code](https://github.com/ranrhuang/NAS3R)

### Method

A shared ViT encodes context/target views. A masked decoder lets context attend only to context, while target tokens access all views to estimate target cameras. Camera tokens predict intrinsics/extrinsics; positive depth lifts Gaussian centers along predicted rays, supervised by RGB and LPIPS. At inference, context images reconstruct the scene. Random initialization and MASt3R/VGGT-weight initialization are separate configurations; the task is reconstruction/novel-view synthesis of an observed scene.

### Experimental protocol

Train on RE10K/DL3DV and test zero-shot on ACID/DTU/ScanNet++, with BlendedMVS downstream depth/pose tests. Use one A100, VGGT-style224-square or MASt3R-style256-square architecture and two context views by default. Assume a centered principal point, identical horizontal/vertical FOV and shared intrinsics within a scene; initialize cameras to identity and focal length to image size. Default NVS renders with predicted target poses. Known-intrinsics-I and supervised depth fine-tuning are separate. Main-text exact scene counts/total training steps are unspecified. Count the paper’s default unknown-intrinsics setting separately from known-intrinsics-I. In the read selected YAML,estimating_focal=false makes the encoder lift with context intrinsics. Matching the main unknown-intrinsics table requires the corresponding experiment override and data interface,together with estimating_pose,equal_fxfy and equal_view_intrinsics settings.

### Data and split units

RE10K/DL3DV provide training video/image sequences. Separate scenes/videos, context/target views, pixels and depth points. Preserve source splits, video/trajectory deduplication, frame-interval curriculum and licenses across training and cross-domain sets. Target images help predict target poses during training, while masked context Gaussians remain independent of target tokens. Predicted-camera rendering and target-camera rendering have different information.

### Metrics

NVS PSNR/SSIM/LPIPS; pose AUC@5/10/20 degrees, with overall error the maximum of rotation/translation angular errors; depth absolute-relative error and inlier ratio at1.25. Evaluate cameras, geometry and rendering together, retaining scale alignment, intrinsics, initialization and context-view count. The masked context-to-context path constrains input dependence of each sample’s Gaussian state;target images still train target poses and the photometric loss. At matched context count,initialization and intrinsics,read pose AUC,depth rel and NVS separately to assess camera-depth compensation alongside rendering quality.

### Results and ablations

Randomly initialized two-view RE10K PSNR is23.130 versus SelfSplat19.152. BlendedMVS depth rel/inlier scores are0.206/71.4 versus SPFSplat0.255/60.3. VGGT-weight initialization gives RE10K25.888 and ACID LPIPS0.166 versus V2-L0.169. Two→ten context views change PSNR23.130→27.093. Replacing RE10K training with DL3DV changes ScanNet++ poseAUC10 from19.2 to19.1; combined training gives24.5.

### Conditions and limitations

Architecture reuse and3D-weight initialization are separate inputs; the random3D initialization route still uses LPIPS perceptual supervision. Shared-intrinsics/FOV assumptions, scale ambiguity and Gaussian surface precision constrain transfer across cameras. Known intrinsics/depth fine-tuning add supervision, while more context adds observations. Interpret gains within the corresponding protocol.

**Versioned protocols:** [Camera and score protocols](#nas3r-camera-optimization-and-score-identities)

## BrepGaussian: CAD reconstruction from Multi-View Images with Gaussian Splatting

Primary metadata authors: Yu, Jiaxing; Ren, Dongyang; Xu, Hangyu; Yang, Zhouyuxiao; Li, Yuanqi; Guo, Jie; Zhou, Zhengkang; Guo, Yanwen

Read-version authors: Yu, Jiaxing; Ren, Dongyang; Xu, Hangyu; Yang, Zhouyuxiao; Li, Yuanqi; Guo, Jie; Zhou, Zhengkang; Guo, Yanwen

CVPR 2026 proceedings version, 10 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.pdf) · [Code](https://github.com/yjx2851/BrepGaussian)

### Method

Use edge detection to prompt SAM patches. First optimize2DGS geometry/edge values, then freeze geometry and learn16-dimensional patch features with hard-negative cosine triplets within/across masks. Sample densified labeled points. The paper fits planes, cylinders and spheres, then intersects/trims/assembles primitives with Boolean and topology operations. This is inverse recovery of an observed CAD object from views and primitive fitting. Stage1 supervises edge values through the same alpha-compositing path as RGB. Stage2 fixes existing geometry and organizes patch identities with normalized cosine distances of16D features and the hardest triplet within a sampled negative set. Point sampling and primitive fitting continue to use the geometry support established upstream.

### Experimental protocol

Use50 ABC-NEF views/object, manually refining SAM masks through a script for about 3 minutes/object; sample20000 target points from ABC. Segmentation baselines receive the same reconstructed densified points or target points separately. Point2CAD receives method-derived or PCER-Net labels in separate rows. Patch matching uses directional mean nearest distance at threshold0.08 and allows many-to-one matches. Main-text total test-object count, full runtime/hardware and topology-validity rate are unspecified.

### Data and split units

Separate CAD objects,50 observed views, per-view masks/manual corrections,20000 target points/densified reconstructed points, patches and edges. Retain ABC-NEF IDs, mask versions, split/training overlaps, primitive distribution and licenses. ABO/smartphone examples are qualitative, separate from the main synthetic benchmark. Keep20/30/40/50-view ablations with their observation budgets.

### Metrics

Patch/edge precision/recall/F1 use directional thresholded nearest matching, distinct from one-to-one assignment; fragmentation and merging can change precision/recall. Surface/curve CD uses table×10^-2 and HD×10^-1. Closure/manifold/topology and manufacturing constraints need separate endpoints. Manual masks and automatic SAM are different conditions. Directional mean-nearest matching averages distances over each predicted or GT patch before applying the0.08 threshold for precision/recall;small-patch fragmentation and large-patch merging change the two directional denominators. Match densified points/labels,manual-mask versions and the50-view budget,and additionally report one-to-one correspondence and closure/manifold/topology outcomes.

### Results and ablations

Main patchF1 is0.9040 and edge F1 0.9301. SurfaceCD4.90 compares with same-label Point2CAD3.38, while curveCD5.01 improves over5.42. Removing edge supervision gives better surfaceCD4.63 than full4.90 but worse curve5.83 than5.01. Mask-ablation F1 is0.8941 manual,0.8621 fine-tuned SAM and0.8259 vanilla, with CD5.04/5.33/5.66; keep these separate from main patch F1 0.9040.

### Conditions and limitations

The main condition includes about 3 minutes of manual work/object and50 views; automatic-SAM results are separate. Analytic primitive families restrict complex free-form surfaces. Selected fitting entry points cover planes/cylinders; map sphere and complete topology operations to their corresponding version. Surface/curve, segmentation/topology and real qualitative/synthetic quantitative endpoints are distinct.

## ArtLLM: Generating Articulated Assets via 3D LLM

Primary metadata authors: Penghao Wang; Siyuan Xie; Hongyu Yan; Xianghui Yang; Jingwei Huang; Chunchao Guo; Jiayuan Gu

Read-version authors: Penghao Wang; Siyuan Xie; Hongyu Yan; Xianghui Yang; Jingwei Huang; Chunchao Guo; Jiayuan Gu

CVPR 2026 Open Access version, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.pdf) · [Code](https://github.com/AuthorityWang/ArtLLM)

### Method

Sample 32768 surface points with normals from a complete mesh. Point Transformer v3, a two-layer MLP and Qwen3-0.6B generate all AABBs before joint definitions. Boxes/origins use 128 quantization levels, rotation 48, translation 64, and axes a 128-entry codebook. Part-layout training precedes joint training on layout-only, GT-layout-conditioned kinematics and end-to-end tasks. Expand boxes to cover previously uncovered input points, condition XPart on the layout, then sample joint positions and hierarchically search collision-volume changes to refine contact limits. The P3SAM-pretrained point encoder first learns part layouts;its encoder/projector initialize joint SFT. Geometry/kinematics are jointly normalized to[-0.9,0.9],while box quantization uses[-1,1]. Rotation limits use[-2pi,2pi] and translation[-2,2]. The axis codebook samples XY/YZ/XZ unit circles before FPS on a Fibonacci sphere.

### Experimental protocol

The main SINGAPO split holds out 77 PartNet-Mobility objects in 7 categories. Hunyuan3D 3.0 first generates a mesh from the input image. Predictions and targets undergo scale/offset and axis-convention alignment, then Hungarian matching by part centers. Compute category scores and macro-average; URDFormer covers only 5 categories. Merge fixed joints and remove GT parts from the ArtAny retrieval library. Table 3 separately trains on PartNet-Mobility for 30 epochs and reports 144 test objects; keep this population separate from the main 77.

### Data and split units

The filtered 20673 articulated objects comprise 2168 PartNet-Mobility, 7672 PhysX3D and 10833 Infinite-Mobility objects across 43 merged categories. Distinguish the approximately 12K raw procedural assets from the retained 10833. Filter objects exceeding 20 joints and small parts, merge fixed joints and jointly normalize geometry/kinematics. Main test: 77 objects/7 categories; ablation: 144 objects separately. Full validation membership, cross-source duplicate controls and per-asset licenses are unspecified.

### Metrics

Part mIoU/CD; joint type accuracy, angular axis error, minimum axis distance/pivot error, range IoU and kinematic-graph accuracy. Category macro-averages do not share an integer denominator of 77 objects. Hardware and upstream-mesh/XPart/refinement timing components behind 19 seconds are unspecified. 3 real-trajectory replay tasks in simulation are application demonstrations.

### Results and ablations

Main scores: mIoU 0.6884, CD 0.028, type 0.9084, axis error 0.1271, pivot 0.0801, range IoU 0.7398 and graph accuracy 0.7741. Retrained Singapo gives 0.4705/0.048/0.9065 for the first three; ArtAny has higher range IoU 0.8653. In the separate ablation, full part IoU 0.473 falls to 0.352 with continuous prediction. Removing multitask training worsens axis error from 0.141 to 0.289 while pivot error slightly improves from 0.135 to 0.131. Range refinement and the three-task replay are principally qualitative.

### Conditions and limitations

The upstream complete mesh, coverage expansion and conditional part generator jointly determine output quality. Discrete search articulates one joint against other static parts; coupled joint motion, mass/friction and contact dynamics require separate evaluation. Physical properties are not jointly predicted. Keep main 77 and ablation 144 populations, GT-layout-assisted training and end-to-end inference separate. The 19-second entry does not establish a complete image-to-simulation speedup.

## Lafite: A Generative Latent Field for 3D Native Texturing

Primary metadata authors: Chia-Hao Chen; Yuan-Chen Guo; Zi-Xin Zou; Ze Yuan; Guan Luo; Xiaojuan Qi; Ding Liang; Yan-Pei Cao; Song-Hai Zhang

Read-version authors: Chia-Hao Chen; Yuan-Chen Guo; Zi-Xin Zou; Ze Yuan; Guan Luo; Xiaojuan Qi; Ding Liang; Yan-Pei Cao; Song-Hai Zhang

CVPR 2026 Open Access version, 12 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.pdf)

### Method

Within-voxel point self-attention and point-to-voxel cross-attention aggregate positions, normals and raw colors before a sparse VAE. A local-grid decoder queries 3D positions for RGB, trained with point-color L1 and KL. Gaussian color perturbations enter both inputs and targets in Eq. 5. Reuse the encoder on white point clouds for geometry conditioning and concatenate this latent with the flow state. Generate geometry-conditioned albedo, then albedo-conditioned roughness/metallic with a zero-padded third channel. Query the 3D field at UV locations and supersample when baking. Pure geometry fixes point colors to(1,1,1) and reuses the encoder to align the condition with the texture latent space. Local editing maps selected surface regions to latent voxels for resampling;UV baking averages random samples within each pixel footprint.

### Experimental protocol

Approximately 1M textured assets come from Objaverse, Objaverse-XL and TexVerse. Train the VAE for 600K steps on 16 A100 GPUs, batch 16, and albedo flow for 500K steps on 32 A100 GPUs, progressing from 64³ to 128³; then fine-tune for PBR. AdamW uses 1e-4. Training describes approximately 2M surface points for the VAE and 5M for latent caching; Table 3 separately ablates 20480–4096000 points. Generation uses approximately 800 commercial-model meshes derived from 200 prompt images, rendered from 3 canonical views. Match roughness,metallic,lighting and views for PBR/default-material comparisons,and report RGB/albedo and RM metrics separately. Group approximately800 geometries by their200 reference images and record commercial-geometry-generator/appearance-reference relationships.

### Data and split units

The training unit is approximately 1M 3D assets. Source-specific counts, full train/validation/test membership and cross-source deduplication rules are unspecified. Approximately800 meshes and 200 reference images represent different units; group shapes generated from the same reference. Emissive materials are composited into canonical colors and outline shells removed, changing the target appearance definition. The user study has 20 users, 30 cases per user and 600 choices; the number of distinct cases is unspecified.

### Metrics

VAE: multiview-rendered PSNR/SSIM/LPIPS for known-texture reconstruction. Generation: unshaded/shaded FID and CLIP/DINO-feature FD/KD. The generation values below use the unshaded setting. PBR-versus-default-material comparisons require fixed roughness and lighting. User-study shares are three-way preferences. Table 4 is a separate VAE-design ablation.

### Results and ablations

Table 2 VAE 128 reaches PSNR 34.62, SSIM 0.967, LPIPS 0.039 versus TRELLIS-RF128* 23.07/0.880/0.127; * denotes a 64-resolution model evaluated at 128 without fine-tuning. Table 3 at 128 improves PSNR 26.07→34.45 with 20480→4096000 input points; keep this separate from Table 2 value 34.62. Unshaded generation FID 107.46 improves on MaterialMVP 113.20 but trails UniTEX 106.45; FD-DINO 67.16 improves on 67.67/69.74. Table 4 full PSNR 32.69 compares with 30.83 without point attention and 31.62 without color perturbation. User preferences are 58.5%/24.7%/16.8% for Lafite/MaterialMVP/UniTEX.

### Conditions and limitations

The improvement exceeding 10 dB concerns VAE reconstruction of known textures; novel texture generation has separate distribution metrics and user preferences. Include million-point sampling, latent caching and UV baking in system costs. Commercial-model training provenance and reference-image neighbor relationships are unspecified; new mesh geometry alone does not establish appearance-condition separation. Continuous queries and local editing coexist with limited generation of specific text patterns. Evaluate RGB/albedo and PBR channels separately.

## Diff4Splat: Repurposing Video Diffusion Models for Dynamic Scene Generation

Primary metadata authors: Panwang Pan; Chenguo Lin; Chenxin Li; Jingjing Zhao; Yuchen Lin; Haopeng Li; Yunlong Lin; Kairun Wen; Yixuan Yuan; Yadong MU

Read-version authors: Panwang Pan; Chenguo Lin; Chenxin Li; Jingjing Zhao; Yuchen Lin; Haopeng Li; Yunlong Lin; Kairun Wen; Yixuan Yuan; Yadong MU

arXiv 2511.00503v2 · 2026-04-07, 16 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.00503v2)

### Method

Feed CogVideoX latents and Plucker camera tokens to a 16-layer LDRM that predicts Gaussian attributes and 10-dimensional deformations. Compose rotations by quaternion multiplication and prune opacity below 0.005. Flow matching trains the video model; rendered appearance, Pearson depth correlation/TV and motion displacement supervise LDRM/heads. Motion supervision adds a predicted-displacement L1 penalty to its L2 fitting term. Static geometry, high-resolution reconstruction and joint dynamic adaptation are trained progressively.

### Experimental protocol

Train 40K iterations on 256² static scenes, 40K on 512² static scenes and 20K on dynamics: 100K total, approximately 7 days on 32 A100 GPUs. Inference uses 30 denoising steps followed by feed-forward LDRM reconstruction, without per-scene optimization. Evaluation combines 32 distinct text-captioned scenes with 5 camera paths each, giving 160 conditions. Paths remain grouped by scene. Report 30 seconds versus 45 minutes for AC3D+Mosca with their respective system boundaries; exact hardware/frame duration is unspecified. The read body uses AdamW initial LR1e-5,weight decay1e-4,cosine scheduling and BF16. Total photo/geo/motion weights are1.0/0.5/2.0;LPIPS inside photo has weight0.5 and motion fitting weight2. The first two stages freeze the8-layer DPT deformation head;dynamic fine-tuning unfreezes joint training.

### Data and split units

Approximately 130000 curated training scenes/videos combine 7 synthetic sources—TartanAir, MatrixCity, PointOdyssey, DynamicReplica, Spring, VKITTI2 and MultiCamVideo—with 2 real sources, RealEstate10K/Stereo4D. Source-pool scene/frame counts are separate from filtered totals. Real-data metric scale uses SfM with sparse anchors manually scaled by known camera height/object size, then depth scale/shift fitting. Relative depth alone does not establish absolute scale. Complete retained memberships, splits, cross-source deduplication and asset-specific permissions are unspecified.

### Metrics

FVD/KVD, CLIP semantics/aesthetics and QA; MASt3R match counts and subject/background consistency are visual proxies. Camera RPE is separate from target 3D geometry or real-motion error. Explicit-field rendering enforces the requested camera path; evaluate control fidelity separately from hidden-shape correctness. Main-table percentage consistency and embedded Table C values on a 0–1 scale remain separate.

### Results and ablations

Main FVD 210.153 improves on AC3D+Mosca 235.961, while KVD 2.316 trails 2.012 and QA 2.813 trails 2.842. Matches 5114.22 versus 4500.68 and subject consistency 88.32 versus 86.23 improve, whereas background 89.89 trails 90.43. Translation/rotation RPE 0.012/0.008 compares with AC3D 3.001/0.810. Removing motion loss yields FVD 351.382 and 4821.56 matches. Embedded Table C separately reports two-stage 4DGT FVD 245.3 versus joint 210.2 with its own rounding.

### Conditions and limitations

Feed-forward means no per-scene gradient optimization; the pipeline still includes 30 video denoising steps. Metric scale depends on known-scale anchors whose coverage requires member-level verification. Match counts, cyclic PSNR and rendered camera consistency do not directly certify real hidden geometry, physical materials or long-horizon dynamics. Group 160 conditions by 32 scenes and keep 45-minute versus half-hour timing contexts separate. Equation6 uses N=30 and gamma_max parameter7.5 with an explicit offset1. Substituting the printed continuous endpoints t=0 and t=30 gives8.5 and1. Preserve the actual discrete t grid when comparing CFG;formula-endpoint arithmetic and implemented sampling trajectories remain separate.

## WorldGen: From Text to Traversable and Interactive 3D Worlds

Primary metadata authors: Dilin Wang; Hyunyoung Jung; Tom Monnier; Kihyuk Sohn; Chuhang Zou; Xiaoyu Xiang; Yu-Ying Yeh; Di Liu; Zixuan Huang; Thu Nguyen-Phuoc; Yuchen Fan; Sergiu Oprea; Ziyan Wang; Roman Shapovalov; Nikolaos Sarafianos; Thibault Groueix; Antoine Toisoul; Prithviraj Dhar; Xiao Chu; Minghao Chen; Geon Yeong Park; Rakesh Ranjan; Andrea Vedaldi

Read-version authors: Dilin Wang; Hyunyoung Jung; Tom Monnier; Kihyuk Sohn; Chuhang Zou; Xiaoyu Xiang; Yu-Ying Yeh; Di Liu; Zixuan Huang; Thu Nguyen-Phuoc; Yuchen Fan; Sergiu Oprea; Ziyan Wang; Roman Shapovalov; Nikolaos Sarafianos; Thibault Groueix; Antoine Toisoul; Prithviraj Dhar; Xiao Chu; Minghao Chen; Geon Yeong Park; Mahima Gupta; Yassir Azziz; Rakesh Ranjan; Andrea Vedaldi

arXiv 2511.16825v1 · 2025-11-20, 57 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.16825v1)

### Method

A procedural layout provides a navmesh and a 45-degree depth-conditioned reference image. Add navmesh point-token cross-attention to AssetGen2 VecSet denoising and adapt the full generator. Generate 4 high-connectivity pivot parts and 1 remainder; connected components split the latter. A target-highlighted top-down view, global reference and coarse rendering guide image enhancement with foreground-IoU acceptance/feedback. Concatenated coarse-shape and noise latents condition per-object regeneration. The navmesh encoder cross-attends sparse point queries to dense points,with no normals or extra Transformer layers,and adds sparse positional embeddings to its output. For object enhancement,coarse latents receive positions and a zero-initialized projection,then concatenate with noise along the sequence dimension;coarse condition tokens are discarded after denoising.

### Experimental protocol

Navmesh evaluation uses 50 procedural scenes, each with 10–30 objects and moderate vertical variation. Normalize geometry to [-1,1]³, re-extract navmeshes and ICP-align before CD. Decomposition separately creates synthetic scenes with jointly watertight objects/terrain and GT parts. Each GT part chooses its nearest predicted part, without one-to-one assignment. Image-verification IoU thresholds, retry counts and full hardware/training budgets are incompletely specified. Approximately 1 minute concerns decomposition only. Training scales the navmesh with the corresponding target scene mesh and translates them jointly;inference uses the procedural blockout scale. Retain blockout,reference image,generated mesh and re-extracted navmesh when comparing interventions,so normalization,image conditions and geometric control can be assessed.

### Data and split units

AssetGen2 and scene training use an internal artist-asset repository with unspecified size, splits, licenses and access. Scene-part data use VLM selection, vertex welding/connected components, preserved ground, small-part merging and quality filtering. Mesh enhancement simulates limited-capacity reconstruction on 2×2/3×3 object grids and extracts degraded parts at known locations, with floater/missing-surface augmentation. Keep 50 navmesh-test scenes separate from the decomposition benchmark, whose exact scene/part counts are unspecified.

### Metrics

Normalized, ICP-aligned navmesh CD measures shape alignment separately from absolute placement, full-path traversability or game-task success. Decomposition uses GT→nearest-predicted part CD/F-score at 0.01/0.02/0.03/0.05; extra-prediction penalties and unique correspondence are undefined. Per-object enhancement and scene style are primarily qualitative.

### Results and ablations

Navmesh CD 0.022 improves on AssetGen2 baseline 0.042, scene-adapted Baseline* 0.038 and anonymous Model A 0.038. Decomposition CD 0.061, F@0.01=0.322 and F@0.05=0.853 compare with AutoPartGen 0.144/0.281/0.683; decomposition takes 1 minute versus 10 minutes. Enhancement verification rejects changed orientation or omitted/added geometry and iterates; acceptance rates and total latency are unquantified.

### Conditions and limitations

The navmesh is an explicit structural condition and ICP removes some pose discrepancy. Re-evaluate connectivity and collisions after final object enhancement. Nearest-part scoring permits many-to-one matches and does not establish full instance precision. The 1-minute decomposition omits layout/image/full-scene generation and per-object enhancement/texturing. Include final 10-view generation/projection and UV inpainting. These results use the 2025-11 arXiv v1 technical-report settings; conference identity and version-specific authors are recorded separately.

## NaTex: Seamless Texture Generation as Latent Color Diffusion

Primary metadata authors: Lai, Zeqiang; Zhao, Yunfei; Zhao, Zibo; Yang, Xin; Huang, Xin; Huang, Jingwei; Yue, Xiangyu; Guo, Chunchao

Read-version authors: Zeqiang Lai; Yunfei Zhao; Zibo Zhao; Xin Yang; Xin Huang; Jingwei Huang; Xiangyu Yue; Chunchao Guo

CVPR2026 Open Access main paper, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.pdf)

### Method

A geometry branch encodes positions/normals while a color branch encodes positions/normals/RGB; geometry latents query the color encoder. Joint training uses surface and normal-offset near-surface color supervision, normalized truncated UDF and KL. The DiT combines query-position RoPE with token-aligned geometry latents by channel concatenation. DINOv2-Giant uses 1022-resolution input with masked object cropping. Optional initial-color latents concatenate along channels without increasing sequence length. Equation3 adds flow-noise fitting to consistency between predictions under2 illuminations of the same shape. Record the illumination-consistency weight separately from the near-surface query-offset threshold. Material generation reuses the color VAE and trains a separate albedo-latent-conditioned generator.

### Experimental protocol

NaTex-2B trains with at most 6144 tokens of 64 dimensions; reconstruction compares 6144/12288/24576 tokens. Quantitative generation follows the MaterialMVP test set and albedo protocol. Commercial-model illustrations use their own geometry, without a common mesh. PBR requires a separate material generator of the same architecture. Five-step refinement and 1/5/10-step generation have qualitative examples. Training-source scale, exact test object count, hardware and full sampling latency are incompletely specified. The6144/12288/24576×64 settings measure VAE reconstruction capacity;6 orthogonal views of the same object provide starred metrics. Channel-concatenating geometry/initial-color conditions retains sequence length while increasing input channels and projection work;include decoder queries and UV baking in the budget.

### Data and split units

Supplied mesh/reference image; the MaterialMVP test set is reused, with exact members and independent-object count unspecified. Training scale, splits, cross-source duplicates and asset licenses are unspecified. Point-color PSNR is separate from PSNR*/SSIM*/LPIPS* over six orthogonal rendered views; views remain grouped by asset. Part-color transfer from an input 2D segmentation is distinct from an independently supervised part-label benchmark.

### Metrics

Generated albedo: cFID/CMMD/CLIP-I/LPIPS. VAE: point-color PSNR and six-view rendered PSNR*/SSIM*/LPIPS*. UDF geometry supervision and color reconstruction have different targets. Geometry-control, one-step and PBR illustrations do not supply independent systematic quantitative evaluations.

### Results and ablations

Albedo cFID 21.96/CMMD 2.055/LPIPS 0.102 compares with MaterialMVP 24.78/2.191/0.121; CLIP-I 0.908 trails 0.921. Increasing 6144→24576 tokens raises point PSNR 28.74→30.86 and rendered PSNR*31.70→34.30, with LPIPS*0.0492→0.0411. Tight geometry embedding/RoPE, one-step generation and refinement are primarily qualitative comparisons.

### Conditions and limitations

Queryable color fields and aligned shape conditions support texture alignment; hidden regions still rely on generative priors. A multichannel-capable VAE is separate from a generator trained for every task. Materials use a separate model, while segmentation/one-step results depend on the illustrated settings. Measure reconstruction-token expansion separately from generation quality/latency. Commercial models with their own geometry mix shape and texture differences.

## NI-Tex: Non-isometric Image-based Garment Texture Generation

Primary metadata authors: Shan, Hui; Li, Ming; Yang, Haitao; Zheng, Kai; Zheng, Sizhe; Fu, Yanwei; Huang, Xiangru

Read-version authors: Hui Shan; Ming Li; Haitao Yang; Kai Zheng; Sizhe Zheng; Yanwei Fu; Xiangru Huang

CVPR2026 Open Access main paper, 10 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/SII-Hui/NI-Tex)

### Method

A reference-image guidance branch injects attention into albedo, and adds that response to the MR latent. Combine shared-albedo BEDLAM frame pairs, NanoBanana topology edits and switchable albedo/MR supervision. Figure 6 supplies target-frame normal/position and PBR supervision with a reference from another frame. Front/back GT-constrained latent optimization creates error examples; a ResNet predicts SSIM-derived pixel IQA/UQ to select additional views and weight baking. Albedo-only Equation6 uses alpha=2 when alternating with dual-channel Equation5;MR supervision is disabled for Nano Banana edits with inconsistent reflections. IQA error simulation fits latents to front/back textures;10 rendered views paired with targets provide SSIM error maps for learning pixel-error scores.

### Experimental protocol

Training uses over 100K Objaverse, 90K TexVerse, over 150K BEDLAM frame meshes and approximately 50K edited images;8 H200 GPUs for approximately 10 days at 512². The distribution of the reported batch 2 across devices is unspecified. BEDLAM uses synthetic roughness U[0,1] and metallic 0, with shared albedo across frames. Iterative high-error view addition/regeneration/baking stops at a view limit or score threshold. Main evaluation has 10 objects/10 image prompts, multiple views and 42 seed settings; views/seeds are not independent physical objects.

### Data and split units

Objaverse/TexVerse PBR and BEDLAM garment sequences train the model. DeepFashion2 wild-image prompts use SAM2 masks; industrial and Hunyuan3D-generated target meshes are separate, with qualitative same-person cross-pose 4D-Dress evaluation. Count edits, frame meshes, frame pairs, objects and sequences separately; combinatorial pairs do not increase distinct objects. Exact train/validation/test members, source overlap and asset-specific permissions are unspecified.

### Metrics

KID/FID compare rendered-image distributions; real metallic/roughness parameter error is not quantified. SSIM-derived UQ is a learned IQA score. Eq. 7 iUQ/icvg are argmax selected-view indices, not quality percentages. Preserve the implementation’s candidate weighting when reconciling mean-pixel prose with the equation’s pixel sum.

### Results and ablations

KID 0.0364/FID 237.59 compares with Meshy6Preview 0.0383/246.39, Hunyuan3D 0.0528/272.34 and Paint3D 0.0695/293.45. Main quantitative evaluation has only 10 objects/10 prompts. Cross-pose/topology transfer and UQ baking are principally supported by qualitative figures; these do not establish large-population confidence intervals.

### Conditions and limitations

Evaluate PBR outputs separately from the physical validity of synthetic BEDLAM MR labels; image appearance transfer does not establish real material inversion. UQ estimates visual errors; probability calibration, view thresholds and full inference budgets need separate measurement. Figure 6 separates target geometry from reference-frame appearance. Frame/edit-pair dependence calls for object-level splits. The pinned selected configuration sets num_view10,view_size512,noise_in_channels12 and inference batch1. Record these entry settings separately from paper iterative-view thresholds and complete budgets. Selected inference calls an external view_processor for selection/baking;verify exact IQA aggregation and stopping conditions in the corresponding version configuration.

## Tracking-Guided 4D Generation: Foundation-Tracker Motion Priors for 3D Model Animation

Primary metadata authors: Sun, Su; Zhao, Cheng; Mittal, Himangi; Mittal, Gaurav; Kukkala, Rohith; Chen, Yingjie Victor; Chen, Mei

Read-version authors: Su Sun; Cheng Zhao; Himangi Mittal; Gaurav Mittal; Rohith Kukkala; Yingjie Victor Chen; Mei Chen

arXiv2512.06158v1 ·2025-12-05,15 pages;the fixed arXiv version above is the read body. Formal conference identity is checked separately;page-by-page equivalence with the proceedings body has not been established. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2512.06158v1)

### Method

Condition on static-mesh multiview renders and an action prompt. Sample 8 foreground points per view from a 15×15 grid. CoTracker3 supervises adjacent-frame cosine consistency and soft-argmax/Huber point positions in the second U-Net upsample block. Fuse visible projected diffusion features with Hex-planes to predict Gaussian position/rotation/scale offsets. Parameterize SH coefficients with temporal cosine bases and optimize reconstruction, 4D-SDS and ARAP losses. Each view starts with a15×15 grid,filters foreground candidates and randomly selects8 query points;4 views give32 view-grouped tracks. The first frame receives additional noise annealed with t,while later frames use standard forward noising. Freeze multi-view3D attention and train only the MV2V Adapter and spatiotemporal attention. Stage2 aggregates diffusion features through camera projection and ray-casting visibility filtering;temporal cosine SH and position/rotation/scale heads model color and deformation separately.

### Experimental protocol

Stage 1 uses 16 frames/4 views per animation, 20 epochs on 16 H100 GPUs for approximately 12–14 hours, and 25 sampling steps. The reported batch 1024 is 16 animation groups×4 views×16 frames, not 1024 independent objects. Stage 2 has 750 reconstruction iterations followed by 250 SDS/ARAP iterations, taking approximately 40 minutes per object on one A100. Video evaluation filters training overlap to 305 Diffusion4D objects. Keep 28 Sketchfab28 and 20 Animate3D 4D assets separate. Pair fixed asset/prompt/camera/time/seed conditions,ablate tracking losses,diffusion features and4D SH separately,and record surviving visible projections. Stage1’s16 H100 GPUs×12–14 hours correspond to192–224 GPU-hours;approximately40 A100 minutes per asset belong to Stage2. Time training,tracker-trajectory preprocessing,static-asset lighting baking,25-step video sampling and per-asset optimization separately.

### Data and split units

MV-Video training comes from Animate3D; complete scale and membership are not repeated here. Filter Diffusion4D overlaps with Animate3D training to retain 305 objects; Animate3D video testing is separate. Sketchfab28 bakes four-point direct/indirect illumination into vertex colors before Gaussian conversion, separately from unlit albedo; another 20 Animate3D assets evaluate 4D generation. Per-asset rights, release versions, near-duplicate controls and rater assignments are unspecified. For305 objects,28 assets and20 assets,retain source asset IDs,training-overlap removal criteria,action prompts and view/frame indices separately. Four-light direct/indirect baking changes Sketchfab28 input vertex colors;fix the same baked asset and cameras in comparisons. Aggregate views,frames and repeated judgments by original asset,and report valid samples and failures for each population.

### Metrics

Video: DINO I2V, motion smoothness/temporal fidelity, flow-derived motion intensity and LAION aesthetics. 4D: CLIP object/frame image/text similarities and composite CLIP-C, whose full aggregation weights are unspecified. 20 participants use 1–5 ratings; Figure 11 actually shows separate reference-image, text, visual and motion rows. Case counts/per-rater assignment are unspecified. Keep semantic/visual scores separate from geometric correspondence and physical dynamics.

### Results and ablations

Diffusion4D I2V 0.933 compares with Animate3D 0.919, with dynamics 1.356 versus 1.348. On Animate3D, I2V 0.945 improves on 0.927 while dynamics 0.778 trails 0.787. Sketchfab28 CLIP-C 0.9819 improves on 0.9801; CLIP-F(img) 0.9447 ties on the separate 20 assets. Without correspondence loss, I2V 0.844 and dynamics 1.505 compare with full 0.933/1.356: stronger consistency accompanies lower motion intensity. Human text/3D/motion/appearance means 3.57/3.87/3.73/3.44 compare with Animate3D 3.50/3.78/3.63/3.41. Table4 left gives I2V/dynamic score.921/1.435 without position loss and.933/1.356 for full. The right table gives.932/1.292 without diffusion features,.937/1.290 without4D SH and.940/1.286 for full. The right table uses video metrics on reconstruction renders;retain each table’s input population separately. Check action amplitude and success alongside improvements in consistency and appearance.

### Conditions and limitations

Tracking supervises temporal points within each view, without direct cross-view 3D correspondence truth. Supplied static assets and per-object 4D optimization define conditioning and cost. Temporal SH can change appearance independently of geometry; image consistency does not replace geometric/physical evaluation. Preserve motion-intensity/appearance/semantic tradeoffs and separately test occlusion filtering and asset fidelity. Lighting-baked data are distinct from relightable materials. Visibility comes from projection/occlusion tests,and the tracker provides within-view temporal trajectories. Evaluate dynamic assets with held-out cameras,occlusion reappearance,static-asset preservation and3D trajectory/contact checks. Time-varying color can absorb appearance changes;report geometry trajectories and renders with temporal color disabled to distinguish color adaptation from deformation contributions.

## DirectUV: Image-Conditioned UV Texture Generation with Surface-Aware Positional Encoding

Primary metadata authors: Lin, Jiantao; Xu, Yingjie; Sheng, Mingzhi; Wei, Yangkai; Chen, Hao; Chen, Ying-Cong

Read-version authors: Jiantao Lin; Yingjie Xu; Mingzhi Sheng; Yangkai Wei; Hao Chen; Ying-Cong Chen

arXiv 2609.34651v4 · 24 Nov 2026, 18 pages · NeurIPS 2026 (accepted)

[Paper](https://neurips.cc/virtual/2026/poster/153147) · [PDF](https://arxiv.org/pdf/2609.34651v4)

### Method

A frozen FLUX.1-dev VAE supplies UV latents for rectified-flow generation. CLIP pooled features modulate AdaLN, DINOv2 patches enter joint attention, and coarse UV latents are concatenated with noisy target latents along channels. A canonical coordinate map (CCM) maps UV texels to mesh xyz; SAPE reads it through query/key rotary positions. The 24 heads have 120 dimensions, split 40/40/40 over xyz, with three coordinate granularities allocated 4:4:16. Each head uses one granularity, and the output projection mixes them. The 6 MMDiT and 12 single-stream blocks introduce geometric correspondence into denoising through relative phases.

### Experimental protocol

Merge and filter TexVerse, PartNext and Objaverse to approximately 100K textured meshes with 1024×1024 textures/CCMs, excluding excessive face counts and poor or severely fragmented UVs. Four canonical views use azimuths 0/90/180/270 degrees and elevation 5 degrees; each training step samples 0/1/2/4 projected views with mixed shaded/albedo illumination. Train on 8 A800 GPUs, batch 16/GPU, for 170K steps. Evaluate 200 GSO objects declared disjoint from training, using identical meshes/front-reference images and full-direction albedo renders including top/bottom. An additional 418 held-out TexVerse objects test high island counts. Inference uses Kiss3dGen views, coarse projection and 28 Euler steps. On one A100-80GB at batch 1, denoising alone takes 36.40 seconds/18.04 GiB at 1024² and 13.38 seconds/15.20 GiB at 512². The8-bit AdamW uses LR1e-5,weight decay1e-4,betas(0.9,0.999) and gradient clip1.0,with bf16 and gradient checkpointing. The frozen FLUX VAE downsamples spatially by8 with64 latent channels;noisy/coarse UV concatenate into128 input channels and64 output channels. DINOv2 ViT-L/14 includes registers;CLIP is ViT-B/32.

### Data and split units

Training units are approximately 100K textured meshes from TexVerse, PartNext and Objaverse. The 200 GSO test objects fall into island-count groups of 77/48/23/46/6. Held-out TexVerse groups contain 220/134/64 objects, totaling 418, at 10K–20K/20K–50K/>50K islands. Multiple renders remain correlated within an object; the six-object highest GSO group contributes 48 renders. The paper states training exclusion but does not list all object IDs or validation-set size. Source-asset and model access/licensing follow their respective official terms.

### Metrics

Global albedo PSNR/SSIM/FID/KID; preserve the printed Table 1 KID values, while Table 8 explicitly labels KID×10^4, so harmonize scaling before cross-table comparison. The seam protocol matches strips one texel inside the two UV charts of a shared surface edge. GT-referenced discrepancy is the absolute difference between predicted and GT cross-seam RGB-jump magnitudes, with RGB in [0,1]. Union projection masks define visible/unseen regions for masked PSNR/SSIM/LPIPS improvements. Island-count trends use per-image metrics while retaining object counts.

### Results and ablations

GSO PSNR 25.13/SSIM 0.9527/FID 39.17/KID 30.03 compares with Hunyuan3D-2.1 at 24.74/0.9450/39.872/33.34. No SAPE, CCM-channel concatenation, single-level and multi-level variants give PSNR 23.82/23.97/24.36/25.13; seam PSNR is 11.30/12.11/16.70/21.35 and GT discrepancy 0.18/0.14/0.10/0.09. With 0/1/2/4 projected views, PSNR is 23.07/25.08/25.11/25.13 and FID 70.92/50.43/42.17/39.17: the first view supplies most pixel-level improvement while extra views improve distributional scores. Multi-level unseen/visible PSNR gains over 2D RoPE are 1.39/1.14; covered-pixel gain over the coarse UV is 1.11 dB. At 1024², multi-level/2D RoPE denoising takes 36.40/35.99 seconds with identical 18.04 GiB peak memory.

### Conditions and limitations

Relative xyz phases supply an ambient-coordinate prior; surface-geodesic connectivity, nearby thin layers and part boundaries require separate checks, and content-dependent queries/keys still shape attention. High island counts and ill-conditioned sliver charts/packing are separate degradation axes: the latter can blur or leak color. Island groups differ in composition and small-N distributional estimates. The 36.40-second measurement covers 28-step denoising; upstream view generation, projection and mesh processing have separate costs. Outputs are RGB/albedo textures with editable coarse conditioning; evaluate complete PBR channels, geometric recovery and whole-pipeline budgets separately.

## UniTEX: Universal High Fidelity Generative Texturing for 3D Shapes

Primary metadata authors: Liang, Yixun; Luo, Kunming; Chen, Xiao; Chen, Rui; Yan, Hongyu; Li, Weiyu; Liu, Jiarui; Tian, Fei-Peng; Tan, Ping

Read-version authors: Yixun Liang; Kunming Luo; Xiao Chen; Rui Chen; Hongyu Yan; Weiyu Li; Jiarui Liu; Fei-Peng Tian; Ping Tan

CVPR 2026 open-access conference version, 11 pages; pp. 19917–19927 · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.pdf) · [Code](https://github.com/HKUST-SAIL/UniTEX)

### Method

Two FLUX LoRAs generate six shaded orthographic views at 512² and then delighted diffuse colors; optional super-resolution precedes projection to a partially textured mesh. LTM starts with learnable 3×32×32 triplane and 8×8×8 cube tokens. It fuses six-view images/CCMs/alpha and cross-attends to partially colored points, processes tokens with a transformer, upsamples in 2D/3D, and queries RGB using an MLP over grid-sampled features. Predicted colors are blended with the partial texture. Texture Functions extend nearest-surface colors into a truncated 0.025 shell, with background color outside and TV weight 0.0005. Drop training removes 50% of tokens and restores full tokens for inference. The6-view images,CCMs and alpha maps first encode into a triplane and add to initial tokens;triplane-cube tokens then query the partially colored cloud. Outputs reshape before separate2D/3D deconvolution upsampling,and grid-sampled features feed a lightweight RGB-query MLP.

### Experimental protocol

Artist-created meshes follow the Meta 3D TextureGen evaluation setting; generated meshes come from Craftsman and Hunyuan3D 2.0, with separate visual/semantic and preference evaluations. Refinement holds stage-1 images fixed and compares Paint3D-UVpaint, TexGEN and LTM, separating valid-UV from invisible-UV regions. The TF ablation directly queries the whole object without partial-texture blending, a distinct protocol from refinement Table 2; some ablations use fewer training iterations. Drop-training cost uses A800, batch 4 and equal iteration counts: 38.76→21.50 seconds/step and 69.2→53.6 GB. Main-text totals for training objects, exact train/validation/test splits, whole-system inference time and rater/question counts are unspecified. Drop-training Table3 matches iteration counts;training-step cost and complete inference time remain separate. TF Table4 queries the full object with partial-texture blending disabled;Table2 preserves projected texture and evaluates unseen UVs. Match masks and blending within each table.

### Data and split units

Input is a textureless mesh and one reference image; output is complete RGB/diffuse texture. Stage 1 uses six orthographic 512² views; stage 2 consumes partially colored points and a 3D color field. Keep artist-created meshes separate from Craftsman/Hunyuan-generated meshes. Query points, UV texels, rendered views, mesh objects and preference choices are distinct units. Main text supplies no total training N, complete split or object-level leakage inventory; citing the Meta TextureGen evaluation setting does not identify this study's full object list. The author repository provides FLUX texturing/delighting implementations; underlying model, asset and data permissions remain separate.

### Metrics

Artist-created meshes use CMMD/FIDCLIP/CLIPscore/LPIPS; generated meshes use CLIPscore and preference share. Refinement Table 2 uses PSNRuv over all valid UVs and PSNRuv* only over invisible regions, separately from rendered PSNR/SSIM/LPIPS. TF Table 4 removes partial blending and reports UV and rendered PSNR. Drop-training seconds/iteration and GB measure training cost. Match inputs, rendering, masks and units within each table; retain the original population boundaries of preference percentages.

### Results and ablations

Artist-created CMMD 0.826/FIDCLIP 16.03/CLIP 0.844/LPIPS 0.090 compares with Hunyuan3D-Paint at 0.909/20.38/0.824/0.091; generated-mesh CLIP 0.807/preference 65.91% compares with 0.800/21.36%. Refinement full-UV PSNR 23.01, invisible 19.89 and rendered 30.45 compare with TexGEN 20.47/17.07/25.19; SSIM 0.989/LPIPS 0.023 compares with 0.977/0.040. The separate TF ablation changes UV PSNR 20.31→20.99 and rendered PSNR 25.81→27.01. Drop training reduces 38.76→21.50 seconds/step and 69.2→53.6 GB, while LPIPS rises slightly from 0.087 to 0.090 and CMMD improves 0.912→0.826. Preserve the quality tradeoff alongside training savings.

### Conditions and limitations

The color field uses fixed geometry, 2D priors, delighting, projection and final blending; evaluate geometric detail and lighting separation individually. The 0.025 threshold belongs to normalized coordinates, so changed scale and nearby surfaces require rechecking nearest-point color support. Equation 2 writes an expectation over surface Ω while the prose adds off-surface shell supervision; exact sampling distribution belongs to the implementation protocol. Training seconds/step do not establish end-to-end inference speed. With unspecified rater/question counts, 65.91% remains a descriptive preference result. RGB/diffuse output and complete PBR parameters have separate targets; TF-only ablation and the projection-preserving full system have different evaluation contracts.

## Image-Guided Geometric Stylization of 3D Meshes

Primary metadata authors: Choi, Changwoon; Lee, Hyunsoo; Jambon, Clément; Vinker, Yael; Kim, Young Min

Read-version authors: Changwoon Choi; Hyunsoo Lee; Clément Jambon; Yael Vinker; Young Min Kim

CVPR 2026 open-access conference version, 10 pages; pp. 19972–19981 · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.pdf) · [Code](https://github.com/changwoonchoi/GeoStyle)

### Method

Adapt SDXL using rank-16 DreamBooth LoRA on 4–12 style images. Fit a 4×4 affine color mapping from 500 render–latent pairs to replace the native VAE-encoder gradient path. Area-weighted Poisson least squares recovers vertices from per-face 3×3 Jacobians. PartField segmentation supplies OBBs; spherical auxiliary geometry and per-part scale/rotation/translation adjust coarse structure, followed by matching the auxiliary and target 8-corner cage coefficients. Weight λ6(1−0.99t/N1) ends at 1% of its initial value, and the fine stage removes the cage term. Optional PCA reflection pairs constrain coplanar midpoints and pair directions along the plane normal. Cage-coefficient differences normalize by vertices within each part before averaging across parts. Equation10 minimizes1 minus the absolute normal/normalized-pair-direction inner product,aligning pair direction with the reflection-plane normal;it acts together with midpoint coplanarity.

### Experimental protocol

Source meshes typically contain 2K–20K vertices. Train rank-16 LoRA with 4–12 references, fit the approximate encoder on 500 render–latent pairs, and optimize each asset through coarse/fine stages. The 5 baselines yield 6 compared methods: Paparazzi, Neural 3D Renderer, MeshUp, Text2Mesh and TextDeformer. The last two replace text embeddings with CLIP features from the same references; MeshUp uses Textual Inversion and DeepFloyd-IF. Each of 32 participants ranks 8 tasks on 3 criteria, then ranks are converted to descending scores. Tasks are shape/style cases; raters and views remain separate units. Main text omits complete GPU, LoRA/coarse/fine iteration budgets, total runtime and source/style access/split inventories.

### Data and split units

Input is a fixed triangle mesh plus 4–12 style images; output is a stylized mesh with preserved face connectivity. Counts of 2K–20K describe vertices per mesh, 500 describes encoder-fitting image/latent pairs, 8 describes user-study tasks and 32 describes participants. Reference styles, source shapes and PartField semantic parts belong to different stages. Main text does not provide a complete train/validation/test or cross-style leakage inventory; check source-material rights individually. The paper supplies the GeoStyle project entry; quantitative interpretation follows the conference body.

### Metrics

User study assesses geometry alignment, content preservation and aesthetic style transfer. Ranks become descending scores, summarized graphically for 6 methods in Figure 6. Encoder, cage and symmetry ablations, joint text/image conditioning and localized editing are qualitative. Add outside-region vertex displacement, face flips/self-intersection rates and source-topology preservation when comparing editing: fixed connectivity, valid embedded surfaces and perceived style are separate endpoints. Main text gives no exact score table, confidence intervals or error bars.

### Results and ablations

Across 32 raters/8 tasks, Figure 6 ranks the method highest for geometric style alignment and aesthetic transfer. Some baselines preserve content better, exposing a tradeoff between source retention and large stylization. Figures 4/8 show weaker structural change with the native SDXL encoder; the affine approximation plus Jacobians enables larger deformation. Removing auxiliary cages distorts shown geometry, and optional symmetry helps the illustrated symmetric targets. Cage weight ends the coarse stage at 1% and is removed for fine refinement. Figure 9 combines image/text conditions; Figure 10 propagates gradients through selected parts. Exact means are not inferred from chart pixels.

### Conditions and limitations

Fixed triangle connectivity supports substantial geometric editing; self-intersections, face flips and strict outside-region invariance require independent geometry endpoints. Selected Jacobian gradients pass through a global Poisson solve, so gradient masking and hard spatial boundary constraints have different meanings. Main text leaves image/latent alignment for the 4×4 color fit, approximation errors, the exact 8-corner coordinate solver and PCA thresholds incompletely specified. Equation 10 aligns pair directions with the normal for targets retaining reflection symmetry. Backbone differences and baseline adaptations affect preference gaps. Count style-LoRA adaptation and per-asset optimization in total cost.

## HandDreamer: Zero-Shot Text to 3D Hand Model Generation using Corrective Hand Shape Guidance

Primary metadata authors: Rosh, Green; Kukreja, Prateek; SR, Vishakha; H, Pawan Prasad B

Read-version authors: Green Rosh; Prateek Kukreja; Vishakha SR; Pawan Prasad B H

CVPR 2026 open-access conference version, 11 pages; pp. 8846–8856 · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.pdf) · [Code](https://github.com/SamsungLabs/HandDreamer)

### Method

Initialize a NeRF under a specified MANO pose using multiview silhouette/opacity losses, then apply SDS with SD1.5/ControlNet1.1 conditioned on text and the same-view projected skeleton, using square-root timestep annealing. CHS compares NeRF opacity with MANO silhouettes during generation. The paper uses λmax/min 15000/1000 and tmax/min 600/300, plus image/z-variance weights 0.01/100. Pinned source adds CHS once as cur_mano_wt×MSE with 15000−14000sqrt(global_step/max_steps); its depth-masked RGB warmup is a distinct protocol from the paper's silhouette initialization. Geometry priors and teacher conditions jointly constrain feasible hands. In the pinned source,loss_l2_mano is opacity/MANO-mask MSE,weighted1 time by cur_mano_wt. Compare CHS through the expanded MSE coefficient,pixel/view reductions and actual step grid. Record initialization losses separately from generation-time correction.

### Experimental protocol

The paper uses A6000 48 GB: 2000 initialization steps take approximately 15 minutes; 8000 SDS steps take approximately 45 minutes/30 GB. Same-pose initialization can be reused across prompts; changing poses requires rechecking. Objective evaluation has 45 prompts/45 models, rendered at 5400 equidistant views, or 120 per model. FID references come from a pretrained diffusion model. User study has 50 volunteers aged 21–35, 30 prompts and 8 methods, with blinded randomized videos scored from 1 worst to 8 best. Pinned source defaults to 24000 total steps and 2000 warmup; its README separately describes 10000 steps at approximately 45 minutes. Preserve these boundaries alongside the paper's 2000+8000 protocol. Exported meshes have approximately 300K vertices before separate rigging.

### Data and split units

Text plus a specified MANO pose/shape produces a NeRF and exportable mesh. The 45 text conditions/3D models, 5400 rendered views, 30 user-study prompts and 50 participants are distinct units. Main text does not identify full per-case lists or overlap between objective and human-evaluation prompts. The method uses pretrained SD1.5/ControlNet1.1 and MANO priors, with no newly trained diffusion foundation model's paired 3D training set in this experiment. Account for correlated renders and upstream-prior data coverage. MANO models, diffusion weights and threestudio dependencies have separate official access/licensing conditions.

### Metrics

CLIP-L14 measures text/render alignment; FID compares renders with diffusion-generated reference images; HPSv2 is a learned preference proxy. Human ratings separately assess geometry, texture and text consistency on a 1–8 higher-is-better scale. Three-component ablations report CLIP-L14 and illustrate side-view geometry. Physical hand shape, joint/bone correctness and view consistency require geometric endpoints; distributional image scores and subjective rankings have their own scope. Group multiview observations by the 45 models.

### Results and ablations

Main CLIP 28.63/FID 254.62/HPSv2 0.241 compares with CFD 26.62/262.83/0.223. Ablations give 26.40 with no components, 26.67 with skeleton only, 28.48 with skeleton+initialization and 28.63 for the full model; removing skeleton gives 27.07 and removing initialization 28.02. Along this nested path, initialization adds 1.81 CLIP points and CHS adds 0.15. Side-view improvements are illustrated in Figure 9; these increments are not independent component effects. Figure 8 leads all three human criteria across 50 people/30 prompts/8 methods, without tabulated exact means/error bars. The objective 5400 views come from 45 models. Approximately 300K-vertex meshes support examples animated after rigging.

### Conditions and limitations

MANO and skeleton conditions supply strong constraints: initial pose and anatomical priors bound the generated family. The multimodal-score motivation explains initialization choices without providing sufficient conditions for general SDS global convergence or universally Janus-free views. FID measures proximity to diffusion-generated references; scanned geometry, occluded finger bones and usable articulated joints need separate tests. Pinned 24000-step/RGB-warmup source and the paper's 10000-step/silhouette protocol are distinct versions. Source confirms single-weight CHS MSE, while resulting image quality also depends on the full dependencies and training setup. Mesh export and rigging lie outside NeRF optimization. Equation5 includes lambda inside the L_chs definition and Equation7 multiplies lambda again. Mapping the printed objective to an experimental configuration requires the weighted-loss convention,the L2-norm/MSE relation and reduction to be explicit.

## TeHOR: Text-Guided 3D Human and Object Reconstruction with Textures

Primary metadata authors: Nam, Hyeongjin; Jung, Daniel Sungho; Lee, Kyoung Mu

Read-version authors: Nam, Hyeongjin; Jung, Daniel Sungho; Lee, Kyoung Mu

CVPR 2026 open-access conference version, 11 pages; pp. 7100–7110 · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.pdf) · [Code](https://github.com/hygenie1228/TeHOR_RELEASE)

### Method

GPT-4 extracts holistic interaction and contacting-body-part descriptions. SmartEraser removes occlusion; LHM initializes human Gaussians, Multi-HMR supplies SMPL-X pose/shape, InstantMesh objects are converted to Gaussians, and ZoeDepth aligns object pose/scale. The erased image supplies a fixed 2D background. Joint optimization uses 200 steps of front-view RGB/silhouette reconstruction, random-view SDS, contact and penetration terms. Equation 3 attracts contacting points only within 10 cm, dividing by all candidate human contact points. The conference mesh endpoint adjusts vertices corresponding to Gaussian contact regions within 5 cm. Texture, human pose and object placement serve reconstruction of the supplied image.

### Experimental protocol

Open3DHOI is evaluation-only, with over 2.5K images/133 object categories. BEHAVE uses its official approximately 4.5K-image test set; the full dataset has 8 subjects/20 objects, separate from test-image counts. All comparisons share Multi-HMR human, InstantMesh object and ZoeDepth pose initializations, and align the human root to GT before CD evaluation. Main results use contact-adjusted meshes; dagger results use Gaussian centers without SMPL-X contact F1. The non-contact subset is selected using GT absence of contact, with exact N unspecified. Pinned source configures 200 steps, init_train_step 50 and 512² training/800² testing, enabling SDS/contact/collision after the gate. Main text does not fully specify total runtime, hardware or upstream costs. The paper’s main tables use adjusted meshes and measure contact F1 only on SMPL-X topology;the Gaussian-center dagger branch retains its defined CD/Collision endpoints. The read main postprocessing call uses default top10/0.2,while the model translates all human/object vertices separately;preserve the version bridge to the paper’s contact-region vertex adjustment.

### Data and split units

One observed image and its extracted descriptions produce a reconstruction of the same human/object scene. Open3DHOI over 2.5K images/133 categories and BEHAVE approximately 4.5K test images/8 total subjects/20 total objects are distinct units; classes and frames are not independent scene counts. The paper provides no complete object-overlap list, non-contact-subset N or leakage audit of every upstream prior. VLM descriptions, human/object initial geometry and background come from different models. Dataset, SMPL-X, diffusion and reconstructor access terms apply separately.

### Metrics

CDhuman/CDobject compare predicted and GT surfaces in centimeters after human-root alignment. Contact is F1 over SMPL-X vertices within 5 cm of the object, requiring GT-compatible topology. Collision measures human vertices inside the object mesh; retain printed 0.xxx table values and label any conversion to percentages. Dagger Gaussian-center and mesh geometric errors have different endpoints; dagger has no contact F1. Input-view reconstruction, semantic plausibility, non-contact cases and executable physical tasks need their respective evaluations. For a nonempty active-contact set,Eq3 factors into the active fraction times its mean nearest distance;an empty active set gives loss0.record both to separate the local attraction range from alignment quality. Preserve the10cm optimization gate,5cm mesh/contact-evaluation threshold and the release’s default0.2 coordinate threshold separately,and bridge them after matching coordinate scale.

### Results and ablations

Open3DHOI object CD 16.701 cm/Contact 0.412 compares with HOI-Gaussian 19.363/0.348; Collision 0.047 exceeds PHOSA 0.044 and pre-optimization 0.040. BEHAVE object 17.339/Contact 0.412/Collision 0.016 compares with HOI-Gaussian 21.774/0.371/0.019; PHOSA Collision is 0.010. Removing text gives object CD 20.348, removing appearance 22.094, replacing it with CLIP 18.504, and removing background 18.196, versus full 16.701; preserve each table's controls. Non-contact object CD is 17.546/Collision 0.005. Dagger human CD 4.403 differs from mesh 4.941 and cannot be combined directly with mesh contact F1.

### Conditions and limitations

Outputs reconstruct observed human/object instances, with GT reconstruction/contact as the evaluation target; distinguish the role of a 2D generative prior from sampling a new asset distribution. The local contact term supplies no attraction beyond 10 cm; contact labels and initialization affect convergence. Semantic plausibility and collision-free physics have separate endpoints. A fixed 2D background supplies context while requiring cross-view geometry checks. Pinned postprocessing selects nearby points with default threshold 0.2 and separately translates the entire human/object meshes; the paper describes local contact-region adjustment at 5 cm. Match coordinate scale and postprocessing outcomes across versions.

## ELITE: Efficient Gaussian Head Avatar from a Monocular Video via Learned Initialization and Test-time Generative Adaptation

Primary metadata authors: Kim Youwang; Lee Hyoseok; Park Subin; Gerard Pons-Moll; Tae-Hyun Oh

Read-version authors: Kim Youwang; Lee Hyoseok; Park Subin; Gerard Pons-Moll; Tae-Hyun Oh

CVPR 2026 open-access conference version, 11 pages; pp. 40152–40162 · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.pdf)

### Method

Offline FLAME tracking produces 6-channel canonical UV color/geometry maps. A Mesh2Gaussian U-Net receives FiLM expression, jaw/eyes/neck/head pose and translation signals, outputting 13-channel UV-aligned 2DGS: position 3/color 3/rotation 4/scale 2/opacity 1. Multiview training uses L1, LPIPS, depth distortion and normal consistency. Stage 1 fine-tunes on 3 real frames at 0.05 times the pretraining learning rate. SD-Turbo enhances degraded avatar renders using a clean identity reference in one step, synthesizing additional views/expressions. Stage 2 fine-tunes with Nreal+Ngen images, producing an identity-specific FLAME-driven model. The post-Stage1 avatar rendering and a clean reference from the same identity jointly condition the single-step enhancer. Enhanced images retain their sampled camera/driving signals before entering the Stage2 reconstruction loss. Additional viewpoint/expression supervision comes from a conditional generative prior,and is counted separately from real video observations.

### Experimental protocol

MGPM trains on synchronized multiview NerSemble-V2 videos; the largest ablation uses 334 identities, while approximately 400 denotes dataset scale. INSTA uses 3 supervision frames per identity, excluding the final 600 frames. Self re-enactment is quantitative over those 600 driving frames; cross re-enactment uses other sequences and is mainly visual. Stage 2 adds generated images; main text omits Ngen, complete adaptation steps and hardware. Avatar creation takes approximately 20 minutes per identity versus CAP4D 400 minutes, a 20-fold ratio. Image enhancement takes 0.3 versus 18 seconds, a separate 60-fold ratio. Track offline tracking, prior/enhancer training and per-identity costs separately.

### Data and split units

Input is a monocular person video and FLAME tracks; output is a controllable Gaussian avatar of that identity. NerSemble-V2 supplies multiview/expression prior data, with 334 as the largest training-ID ablation. INSTA supplies talking-video tests; 3 real supervision frames, 600 held-out frames and generated images are separate units. Main text does not list total INSTA identity N, per-identity frame indices, Ngen or a full upstream train/test identity-similarity audit. Group results by identity instead of treating 600 consecutive frames as independent people. FLAME, video and SD-Turbo access/licensing remain separate.

### Metrics

Self re-enactment uses PSNR/SSIM/LPIPS and identity CSIM; final-avatar CSIM and enhancer-image CSIM are separate evaluations. Cross re-enactment and unseen-view/expression behavior are mainly visual, without a full independent quantitative population in main text. Keep seconds/image, minutes/identity and offline training/tracking budgets separate. Training-ID/frame-count ablations show quality/time tradeoffs; preserve graph trends without inventing exact untabulated means. Fix FLAME tracking,real-frame indices,clean-reference selection and generated-view/expression distributions. Compare enhancer-image CSIM,final-avatar CSIM and extreme-view geometry separately. Aggregate self/cross re-enactment by identity,and report real frames,generated frames and offline prior/enhancer training as distinct information and budget sources.

### Results and ablations

Self re-enactment PSNR 25.220/SSIM 0.8771/LPIPS 0.0732/CSIM 0.7396 compares with SplattingAvatar 24.838/0.8831/0.0893/0.6406: SSIM is lower while the other three metrics improve. Full avatars take 20 versus CAP4D 400 minutes, a 20-fold ratio; image enhancement takes 0.3 versus 18 seconds, a 60-fold ratio. Enhanced-image CSIM 0.9725 versus CAP4D 0.5037 is separate from final-avatar 0.7396. The largest 334-training-identity ablation performs better, and additional real supervision frames improve quality while increasing time. The 3-real-frame setup also uses generated supervision.

### Conditions and limitations

The target is reconstruction and personalization of an observed video identity; prior learning, image enhancement and sampling a new identity distribution are different tasks. Three real frames are supplemented by generated supervision and offline FLAME tracking, so preserve supplied information and full cost. INSTA has limited head-pose variation; qualitative cross-identity driving does not replace hidden-geometry error under extreme viewpoints. Unusual lighting, glasses and material variation remain challenges noted in the body. Image identity similarity, measured geometry and usable articulation require independent checks.

**Versioned protocols:** [Adaptation configuration](#elite-author-implementation-and-adaptation-configuration) · [Frame splits and budgets](#elite-pinned-frame-splits-and-update-budgets) · [Initialization and metrics](#elite-initialization-provenance-adaptation-scope-and-metric-handling)

## Realiz3D: 3D Generation Made Photorealistic via Domain-Aware Learning

Primary metadata authors: Sobol, Ido; Sohn, Kihyuk; Blum, Yoav; Zakharov, Egor; Bluvstein, Max; Vedaldi, Andrea; Litany, Or

Read-version authors: Ido Sobol; Kihyuk Sohn; Yoav Blum; Egor Zakharov; Max Bluvstein; Andrea Vedaldi; Or Litany

arXiv 2605.13852v1 · 25 Mar 2026, 21 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2605.13852v1)

### Method

A Domain Shifter adds Wleft·Wright·e_domain to X, broadcasting a rank-8 domain bias to every token; its value depends on the domain label, not token content. Stage 1 freezes the DiT and learns shifts on both domains without controls. Stage 2 freezes shifters and fine-tunes the backbone: synthetic normal/position-conditioned images teach geometry, while uncontrolled photorealistic samples stochastically freeze early blocks and reassign early domains with probability 0.1. The freezing range is 40% of blocks. Inference uses synthetic mode for the first 30% of layers OR all layers at t≥950; remaining locations use real mode. A 2×2 grid of four views supports mesh texturing and LGM lifting of text-generated multiview images to 3D. Real-domain training samples its freezing cutoff within the early0–40% block range;domain reassignment draws another early cutoff. Preserve the relation between these indices in each configuration;the frozen prefix is not fixed at40% for every real sample.

### Experimental protocol

Use 120K internal synthetic 3D assets with 4 orthographic 512² views and normal/position maps per asset. The photorealistic pool is generated by the same base T2I model using identical prompts and 4 images/prompt; training restricts attention within each image and removes view-direction text. Evaluate 40 Sketchfab objects; another 20 held-out objects tune domain switches once. ImageNet references use LLM-selected 42 categories and CLIP-selected 4 validation images/category, segmented into 168 reference images; retain class/object grouping. Train on 64 H100 GPUs, batch 8, lr 5e-5 for 10 epochs, with separately trained adapters using 3 epochs. Global/per-GPU batch convention is unspecified. Sampling uses 50 DDIM steps; under 1 hour describes once-only tuning, not per-example or end-to-end inference latency. Appendices C/B of the same read PDF select layer cutoffs over0–40% in10% increments,then time cutoffs over800–1000 in50-step increments,using20 held-out objects once. SDEdit injects shared grid noise at500 and denoises images independently;separate that baseline from50-step multiview DDIM generation.

### Data and split units

The 120K count denotes training assets; 4 views/asset and 2×2 grids are correlated renders. Photorealistic training images are base-model generations, separately from captured photographs. The 40 evaluation objects, 20 held-out tuning objects and 42×4=168 curated ImageNet references are distinct populations. The read version does not provide full internal-asset/base-model access rights or complete training splits; upstream exposure to reference objects/categories has no independent leakage audit. Normal/position maps and text generate RGB views projected onto a supplied mesh; LGM supplies 3D lifting for the text-multiview branch. View/reference counts are not independent asset counts.

### Metrics

For texturing, project generated images onto the mesh and re-render the same views; PSNR/SSIM/LPIPS measure self-reprojection consistency. Text-multiview evaluation first lifts with LGM. FIDB/KIDB use same-prompt base-generated photorealistic references; FIDI/KIDI use curated ImageNet references, measuring prior preservation and distributional distance to a limited photographic pool. CLIP measures text alignment. These are separate from measured geometry GT or PBR-parameter errors. No confidence intervals are reported for 40 objects/168 curated references; preserve both population units.

### Results and ablations

Texturing Table 1 gives PSNR 24.78/SSIM 0.9153/LPIPS 0.0865 versus SynOnly 25.76/0.9269/0.0831, with FIDB 141.90 versus 168.21 and FIDI 200.24 versus 218.29. Text-multiview Table 3 gives PSNR 19.02 versus 19.66, FIDB 122.01 versus 168.60 and FIDI 196.01 versus 215.57. Table 2 two-stage DS alone gives PSNR 23.97/FIDI 198.44; full gives 24.78/200.24, improving consistency while worsening this photographic-reference metric. Actual settings are rank 8, a 40% freezing range, reassignment probability 0.1, and inference switches in the first 30% of layers OR at t≥950. Preserve the realism/geometric-proxy tradeoff across metrics.

### Conditions and limitations

The system generates RGB multiview textures and views liftable to 3D; four orthographic views cover only part of a mesh, so occlusion completion and UV-baking costs have separate boundaries. Photorealistic training data comes from the base model, and ImageNet references are class/CLIP-selected: test photographic generalization, selection bias and unseen assets separately. Lighting priors can produce view-dependent brightness; geometry control, albedo and complete PBR disentanglement require their own endpoints. Comparisons depend on internal base/asset settings. Training on 64 H100 GPUs and 50-step sampling do not specify whole-system latency; 3D output also depends on supplied meshes or LGM.

## REVIVE 3D: Refinement via Encoded Voluminous Inflated prior for Volume Enhancement

Primary metadata authors: Lee, Hankyeol; Baek, Wooyeol; Kim, Seongdo; Kim, Jongyoo

Read-version authors: Hankyeol Lee; Wooyeol Baek; Seongdo Kim; Jongyoo Kim

arXiv 2604.27504v1 · 30 Apr 2026, 20 pages;the fixed arXiv version above is the read body. Formal conference identity is checked separately;page-by-page equivalence with the proceedings body has not been established. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2604.27504v1)

### Method

Triangulate the silhouette and solve a cotangent Poisson equation with zero contour boundary, followed by a signed square-root height mapping, to form Base 3D. SAM2 part masks are filtered by margin, overlap, area and thinness, inflated and added to front-side heights. Encode this Inflated Prior with Hunyuan3D-2.1 or Direct3D, initialize z(t0)=a(t0)z0+b(t0)ε, denoise under the input image, then decode/extract a mesh with MC. Increasing t0 releases the convex-only prior to recover concavities/back-facing details while reducing retained volume; compare shape and semantic alignment around 0.7–0.8. Internal holes are excluded from the global inflation domain;local masks are prioritized from large to small and superimposed without overlaps. Mask filtering uses a6-pixel outer-boundary margin,3-pixel erosion and16-pixel internal-hole margin;the paper reports size thresholds16 and10000 in pixels. A1:5 thinness ratio,95% versus60–95% erosion-area loss and5-pixel dilation also control the local prior. Preserve input resolution,mask area and implementation threshold units in comparisons.

### Experimental protocol

A training-free plug-in with global/local inflation c=1.5, t0=0.8, guidance 7.0 and 50 steps by default. Authors report about 3 minutes/image on an RTX6000 Ada: roughly 2 minutes for Stage 1 and 1 minute for Stage 2; retain segmentation, backbone and upstream pretraining costs separately. A newly collected 2,232-image challenging flat-image set is evaluated, with roughly 100 Art3D images used for additional analyses. The user study has 51 participants rating Quality/Volume/Details on 5-point scales for rotating renders from 6 methods on 10 randomly selected challenging images. The appendix reports 918 individual ratings; participant-to-image allocation is incompletely specified, so retain that reported count. Full parameter-selection splits, repeated seeds and confidence intervals are unspecified. Save global/local c,initial noise,backbone,masks and seed as a joint profile. For the same input and masks,compare the prior,refined mesh and mesh after measurement repair,recording Stage1/Stage2 time and mesh states separately. Preserve the distinct units of51 participants,10 images,6 methods,3 questions and918 reported ratings;check the participant×image×method×question allocation table separately.

### Data and split units

The 2,232 count denotes test input images spanning humans, animals and characters, selected for little shading/occlusions and related flattening failures; paired 3D ground truth is unavailable. ModelNet40 supports category-level metric sanity checks. Roughly 100 Art3D images and qualitative Edit3DBench editing examples are separate populations. The read version does not give per-image provenance/licenses, duplicate-family splits or complete access terms for the new set; upstream backbone exposure to characters/images has no independent audit. Outputs are explicit meshes. Rendered views, participants, images and ratings remain different units.

### Metrics

Compactness C=36πV²/S³ and NA=1−H(p)/log128 use volume/area and an area-weighted 128-bin spherical face-normal histogram. High C indicates compact volume; low NA indicates dispersed normals. Merge meshes, center at the centroid and scale the longest oriented-bounding-box side to 1. Valid watertight meshes use analytic V/S; other meshes use pitch 0.02 voxels, hole filling/closing and the largest 6-connected component before measuring V/S and clipping C to [0,1]. Processing can erase fine holes/fragments, and spherical inflation can improve volume proxies. Pair them with Uni3D/ULIP image–point-cloud cosine and input semantics. Check rotation sensitivity of fixed directional bins; these scores do not measure GT Chamfer accuracy. Report valid and failed counts separately for analytic V/S and the voxel fallback. Fallback filling/closing,largest-component selection and boundary-face area after marching-cubes failure change the measured object. ModelNet40 statistics exclude meshes with loading or metric failures;retain original and excluded counts by category. NA uses128 fixed directional bins;also apply rigid rotations to the same mesh and report the score range to check directional-discretization sensitivity.

### Results and ablations

Main-table Hunyuan branch: Uni3D 0.3043/ULIP 0.1265/C 0.2179/NA 0.0767 versus backbone 0.2759/0.1193/0.1408/0.1347. The Direct3D branch gives 0.3097/0.1375/0.2178/0.0908 versus 0.2796/0.1315/0.2012/0.1019. On Art3D with c=1.5, t0=0.6 gives C 0.4296/NA 0.0511/Uni3D 0.3043/ULIP 0.0979; t0=0.8 gives 0.2691/0.0610/0.3382/0.1153, trading volume proxies for semantic alignment. Qualitative ablations support local parts and image-specific priors over silhouette-only or spherical priors; complete significance intervals for a shared population are absent. In the Art3D table at c=1.5,changing t0 from.6 to.8 decreases C by.1605,increases NA by.0099,increases Uni3D by.0339 and increases ULIP by.0174;these are absolute score differences. Volume,normal distribution and semantic alignment move in different directions;retain multiple endpoints for the intended use and aggregate paired results by input.

### Conditions and limitations

Silhouettes, part masks and backbone priors jointly determine output; hidden/concave geometry is plausibly generated. The 2,232 images lack paired 3D GT and are deliberately challenging, limiting population extrapolation. Voxel repair/largest-component selection changes the measured object: report holes, components and thin-structure survival before and after repair. Low NA does not establish correct local structure. Pretraining can pull cartoons toward photorealistic styles. Three minutes and 50 steps describe the specified workflow/hardware; backbone, masks and data rights need separate checks. Qualitative editing examples have a separate evidence boundary from quantitative 100-sample editing benchmarks. Geometric construction excludes internal holes,while measurement fallback performs hole filling;retain holes,components and thin structures separately for the prior,raw output and repaired measurement geometry. Stratify by backbone and input-character family,and fix mask filtering,rendering and point-sampling protocols when evaluating prior control and complete-mesh usability.

## AnchorFlow: Training-Free 3D Editing via Latent Anchor-Aligned Flows

Primary metadata authors: Zhou, Zhenglin; Ma, Fan; Gui, Chengzhuo; Xia, Xiaobo; Fan, Hehe; Yang, Yi; Chua, Tat-Seng

Read-version authors: Zhenglin Zhou; Fan Ma; Chengzhuo Gui; Xiaobo Xia; Hehe Fan; Yi Yang; Tat-Seng Chua

arXiv 2511.22357v1 · 27 Nov 2025, 20 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.22357v1) · [Code](https://github.com/ZhenglinZhou/AnchorFlow)

### Method

Encode the source mesh with Hunyuan3D-2.1 ShapeVAE. Gemini-2.5-Flash selects one of 8 source views, and an image editor generates the instructed target condition. Source/target share a noising reference. Ft(X)=X+(1−t)vθ approximates a noise-end anchor; Algorithm 1 updates the editing latent with (2−t)(Ftarget−Fsource). The exact reduced global-anchor objective contains per-time pairwise differences plus temporal midpoint variance. The implemented relaxed loss keeps only the first, a lower bound, so separately measure temporal midpoint drift. A shared conditional 3D flow and latent decoder enable action, addition/removal, replacement and style edits without new training or explicit 3D masks. For a conditional two-timestep example,let source and target anchors both be−1 then1. Every per-time pair difference is0 and the relaxed loss is0;the midpoint mean is0 and the temporal term of the exact reduced objective is4. This formula example distinguishes pair alignment from a shared anchor across time.

### Experimental protocol

Defaults: T 50, source guidance 3.5, target 7.5, nmin 1/nmax 41. Also compare (nmax,target)=(35,5.0)/(37,6.0)/(41,7.5). Eval3DEdit has 100 samples, 20 for each of 5 categories. Objaverse-XL source shapes pass aesthetics ≥7.0; Gemini2.5Pro generates categories/instructions, an 8-view selector picks a source, and Nano Banana generates targets. Final curation prioritizes frontal source conditions. Authors report 26.71 seconds per 3D edit on H100(96GB); condition-building text/vision API work, sampling variation and resource rights require separate accounting. No new model training is needed; complete independent parameter-selection splits, family-leakage audits and multi-seed intervals are unspecified. The v1 Eq10 gradient contains(2−t);literal substitution into Eq11’s additional(2−t) produces a squared factor,while Algorithm1 uses it once. At t=.5 with the same specified δ,the coefficients are2.25/1.5;an unspecified step-size convention cannot establish equivalence. With the anchor term enabled,the author-release branch additionally sums a velocity difference and an anchor regularizer;compare steps after fixing signed dt,scheduler sigma,model-t normalization and the anchor switch.

### Data and split units

The 100 count denotes editing samples/tasks with instruction, source 3D, source image and target image: 20 each for action change, addition, removal, replacement and style change. Source geometry is from Objaverse-XL. Frontal-view/editability selection introduces conditioning bias; 100 tasks need not be 100 independent design families. Targets are image-editor generations, with no vertex-aligned edited 3D GT. Upstream image-model exposure and source-family overlap have no independent audit. Exact sample versions and weight/API/asset usage rights require separate access terms; the method description does not grant dataset rights.

### Metrics

EVA02-E-14-plus CLIP: render 6 views/edited mesh at 512×512, 15° elevation and radius 2.4. Average CLIPimg against the generated target image and CLIPtxt against a target caption constructed from the source caption plus instruction. The paper treats CLIPimg as an identity proxy; its measured endpoint is target-image alignment. Add source-mesh correspondence on unchanged regions, back-side correctness and edit success. The 100 tasks×6 views are correlated observations: group by task and the 5 categories, separating view similarities from face/vertex correspondence errors.

### Results and ablations

Table 1 overall CLIPimg 0.7173/CLIPtxt 0.4866 versus FlowEdit-style inversion-free 0.7106/0.4705, gains 0.0067/0.0161; editing-by-inversion gives 0.7119/0.4737. For removal, AnchorFlow gives 0.7167/0.4735 versus inversion-free 0.7293/0.4884, a category-specific regression. Table 2 reports 26.71 seconds versus inversion-free 25.77, inversion 34.86 and direct 21.01; condition construction is a separate whole-system cost. Larger nmax/target guidance generally strengthens edits; removal/style favor smaller settings and action favors stronger ones. Averaging noisy directions improves stability at additional model-call cost. Relative to inversion-free editing,removal CLIPimg falls by.0126 and CLIPtxt by.0149,while overall scores still improve by.0067/.0161. The26.71-versus25.77-second cost increases by.94 seconds,approximately3.65% of25.77 seconds,for the stated3D-editing-stage settings.

### Conditions and limitations

One-step noise-anchor estimation and scalar Jacobian approximation define the practical mechanism. The per-time alignment lower bound leaves temporal midpoint variance unconstrained; measure anchor drift with semantics and geometric preservation. VAE reconstruction already loses high-frequency facial/clothing features: use reconstructed-source controls to separate encoding and editing loss. Frontal views, edited targets and CLIP share semantic biases; 6-view scores do not verify unchanged-region correspondence or new physical geometry. Fix the exact sampling convention when comparing the time factor in the displayed update and Algorithm 1. Preserve parameter sensitivity, removal regressions and the 26.71/25.77-second cost difference across categories.

## Are We Ready for RL in Text-to-3D Generation? A Progressive Investigation

Primary metadata authors: Tang, Yiwen; Guo, Zoey; Zhu, Kaixin; Zhang, Ray; Chen, Qizhi; Jiang, Dongzhi; Liu, Junli; Zeng, Bohan; Song, Haoming; Qu, Delin; Bai, Tianyi; Xu, Dan; Zhang, Wentao; Zhao, Bin

Read-version authors: Yiwen Tang; Zoey Guo; Kaixin Zhu; Ray Zhang; Qizhi Chen; Dongzhi Jiang; Junli Liu; Bohan Zeng; Haoming Song; Delin Qu; Tianyi Bai; Dan Xu; Wentao Zhang; Bin Zhao

CVPR 2026 conference body, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.pdf) · [Code](https://github.com/Ivan-Tang-3D/3DGen-R1)

### Method

ShapeLLM-Omni uses textual semantic plans to guide 3D tokens. Hi-GRPO first generates high-level reasoning/coarse shapes, then uses the original prompt and high-level plan for low-level visual reasoning/refined objects. Each stage normalizes its own group advantages and loss; Rhigh←Rhigh+λRlow feeds final quality back to planning, with L=Lhigh+Llow. HPS/UnifiedReward take maxima over 6 views. Qwen2.5-VL judges object category in stage one and color/material/texture consistency in stage two. ShapeLLM judges part existence/completeness on mesh-sampled point clouds. The explicit inter-stage condition is the text plan; geometric preservation needs its own check.

### Experimental protocol

Train on 8,400 short-caption prompts, sampling G=8 descriptions/prompt and one 3D object/description; basic comparisons use 1 policy update/iteration. Rewards, dynamic sampling, token aggregation, KL/clipping and Hi-GRPO are compared incrementally: attribute gains to the actual sequence of changes. Evaluate 800 randomly selected Toys4K objects and 249 challenging MME-3DR objects from Toys4K. Authors state the difficult objects are excluded from existing generation-model/RL training; complete family overlap and pretraining exposure have no independent audit. Reward evaluation uses 6 views/object. Full GPU-hours, iteration counts/λ and every algorithm hyperparameter are not specified in the read conference body. Fix within-group prompt/description/asset order,valid samples and reward-failure masks before comparing max/mean view aggregation. The single-stage release concatenates semantic and mesh tokens and averages loss over all valid tokens. For response lengths1 and9,their weights are.1/.9,versus.5/.5 under per-response averaging;this is a given-length example. The two-stage method additionally needs separate high/low groups and λ feedback,with complete call/GPU budgets recorded independently.

### Data and split units

The 8,400 count denotes training text prompts; 800 and 249 denote random/challenging evaluation objects. MME-3DR comes from 105-category Toys4K and groups cases into 5 types: spatial structure, mechanical affordances, biological/organic shapes, rare world knowledge and stylization. These evaluations share a source, so retain that dependence. Objects and their 6 renders are separate units. Captions come from several 3D sources; complete prompt/instance deduplication, family splits and upstream exposure are unspecified. Toys4K, backbone, reward weights and code have separate access/license terms; no new data or weights are acquired. Both the800-object and249-object evaluations derive from Toys4K. Six views specify4800 and1494 render positions,respectively;aggregate by object/source family and avoid summing them as independent assets without ID intersections. Track8400 training prompts,8 descriptions/group,objects per description and valid views separately,and distinguish backbone-pretraining exposure from RL-prompt deduplication.

### Metrics

CLIP measures text/render semantics; KDincep/KDdinov2 and FDincep measure rendered-feature distributions. Tables multiply KD by 100; preserve this scaling and its separation from geometric error. Max aggregation over six-view HPS/Unified rewards favors the best view; Qwen multiview consistency and point-cloud part judges address additional endpoints. Retain worst/mean-view behavior, unseen prompts and judge disagreement. Rendered CLIP on mechanical-affordance categories does not verify joint motion, physical feasibility or causal reasoning. Match backbone, rendering/material settings, prompts and training budget across reward/algorithm comparisons. The release’s exp(ℓ−stopgrad(ℓ)) has forward value1 and derivative1 with respect to ℓ,so it retains a policy-gradient signal. This differs from retaining old-policy log-probabilities for repeated clipped updates. Compare the local gradient of one on-policy update at ratio=1 separately from repeated updates and clipping-region behavior. A reward-function exception assigns that component a constant.5 across the batch in the selected branch;group centering can cancel a constant component,so separately report failures and missing scores.

### Results and ablations

Table 1 CLIP: base 22.7→HPS 24.0→HPS+Unified 24.6→plus LMM3D 25.2, with KDincep 0.249/0.241/0.235/0.228. Table 2 dynamic sampling gives 25.8; adding token aggregation gives 26.3; removing KL lowers it to 25.9; constrained decoupled clipping gives 26.5. Table 4 AR3D-R1 MME-3DR CLIP 28.5/FD 25.9 versus ShapeLLM 19.8/34.1 and Trellis 23.4/27.5. Toys4K gives 29.3/20.4 versus ShapeLLM 22.7/27.7 and Trellis 26.8/23.1. Tripling iterations degrades performance; separate increased data coverage from longer training.

### Conditions and limitations

Best-view rewards can hide poor sides; learned judges may share biases, calling for independent geometry/part tasks and unseen-source tests. MME-3DR is a challenging same-source set; CLIP gains establish rendered-semantic/feature-distribution behavior. High/low-level textual planning does not guarantee local vertex preservation. Match reward aggregation, token-loss and KL conventions in the single-stage policy-gradient implementation to the paper GRPO/DAPO/two-stage configuration before comparisons, fixing implementation and resource budgets. Account separately for weights/backbone/helper-module rights and whole-system rendering, judge and training costs.

**Versioned protocols:** [Group order and rendering budgets](#ar3d-r1-group-order-and-rendering-budgets)

## Circular-DPO: Aligning Multi-Stage 3D Generative Models via Preference Feedback Loop

Primary metadata authors: Li, Zejian; Ma, Jiarui; Xu, Han; Zheng, Weiting; Zhu, Yangrui; Meng, Chenye; Chen, Pei; Yang, Ling; Yang, Zhiyuan; Yang, Changyuan; Yang, Guang; Koh, Immanuel; Sun, Lingyun

Read-version authors: Zejian Li; Jirui Ma; Han Xu; Weiting Zheng; Yangrui Zhu; Chenye Meng; Pei Chen; Ling Yang; Zhiyuan Yang; Changyuan Yang; Guang Yang; Immanuel Koh; Lingyun Sun

CVPR 2026 conference body, 10 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.pdf)

### Method

TRELLIS generates sparse voxel indices before SLATs; discretization prevents the final-stage DPO gradient from updating structure flow directly. Circular-DPO trains GL on human-ranked assets, pairs optimized/original GL generations under shared prompts, then decodes and voxelizes/encodes them into sparse-domain pairs for GS DPO. External-reward all-pairs win counts yield P=2C/[N(N−1)] and G=2^P−1; retain quality gaps w1>0. Reliability w2=sigmoid(rw−rl)/dataset mean scales the margin inside the DPO logsigmoid. Reconstructed asset-preference data crosses the interface; the circular diagram does not establish differentiation through discretization. Retain Eq8 as printed,P=2C/[N(N−1)]. If C counts one asset’s wins against the other N−1 candidates,P is bounded by2/N and G=2^P−1 scales with candidate-group size. At τ=0,the sign of w1 follows the ranking;record candidate counts,tie handling and the win-count definition before interpreting the probability label and gap magnitude.

### Experimental protocol

Start with DreamReward: 1,000 prompts×9 ranked assets/prompt, sampling higher/lower-ranked same-prompt pairs. A fixed offline dataset supports one GL→asset resampling→GS optimization round; indefinite self-improvement is unevaluated. Test 100 prompts: 30 from 3DRewardDB and 70 expanded by Gemini2.5Pro using the full collection; deduplicate semantic source/family groups. 20 experienced 3D modelers each assess 6 random assets on 5 criteria using 5-point scales plus overall preference. The 120 participant–asset evaluations need not denote 120 unique assets. The read body lacks full hardware/runtime, exact pair counts/retention rates and uncertainty intervals. w2=σ(reward gap)/E_D[σ(reward gap)] enters the logsigmoid inside its βT multiplier. Retain the normalization population D,pre/post-filter samples,βT and margin distributions. Unit mean weight over the same D is a separate condition from its mean in a current batch or retained subset. Match stage updates,decode/voxelize/encode calls and retained-pair counts when comparing feedback circulation.

### Data and split units

The 1,000 count denotes initial preference prompts, with 9 ranked assets each; the actual fixed training-pair count is unspecified. The 100 test prompts comprise 30 original-library and 70 generated expansions. Complete DreamReward/3DRewardDB instance/text overlap, train/validation/test splits and upstream exposure are incompletely specified in the read body; group semantic families for leakage control. 20 denotes participants, 6 assets/person and 5 both rating dimensions and scale levels. Conference metadata uses Jiarui Ma; the read conference PDF cover prints Jirui Ma. Preserve both versioned bylines. Dataset and backbone rights require separate checks. 1000×9 gives9000 prompt–asset ranking records;record unique assets,sampled pairs and pairs retained after w1 filtering separately. Preserve original asset,SLAT and re-encoded sparse IDs for each pair to trace structural supervision through conversion. Group the100 test prompts by original source and semantic family.

### Metrics

ImageReward, HPSv2, Reward3D and CLIP assess rendered/multimodal preference and text alignment. Human criteria include text-asset alignment, 3D plausibility, texture/geometry details and text-geometry alignment. Match prompts, renderer, views and backbone for GL/GS/data-loop comparisons; complete view/seed conventions are unspecified. Pair-filtering/weighting rewards may correlate with test judges: retain independent human evaluation and geometric validity. Reward values do not measure GT topology or physical utility directly. Interpret negative rewards with raw scores/differences, avoiding unsupported relative percentages.

### Results and ablations

Table 1 TRELLIS: IR −0.4596/HPS 0.1991/R3D −0.7137/CLIP 0.3183; full method: −0.3146/0.2024/−0.5607/0.3290. Table 2 without bridge gives IR −0.3663, GS-only DPO −0.3748 and GL-only DPO −0.5512; the latter is below baseline −0.4596. Removing w1 gives −0.3246 and removing w2 −0.4908, separating quality filtering from reliability weighting. The MVDream branch R3D −0.1047 improves baseline −0.4292 while remaining below DreamReward 0.2733. Figure 7 reports 69% preference for ours/31% baseline; trial denominator and participant clustering are unspecified, so do not convert the percentage into exact participant counts. The TRELLIS main-table absolute changes in IR,HPSv2,R3D and CLIP are+.1450,+.0033,+.1530 and+.0107. Retain raw negative rewards and differences,and report paired per-prompt improvements/regressions and geometry validity. GL-only DPO has IR−.5512 below baseline−.4596,so inspect stage-specific outcomes separately.

### Conditions and limitations

Optimized-model assets still require external-reward filtering; model identity does not establish the preferred pair ordering. The w1 retention rate, w2 normalization population, rendering/views and training budgets affect comparisons. One fixed offline round does not establish indefinite-loop gains. Full-library prompt expansion calls for semantic-overlap and judge-bias checks; preserve the missing trial denominator/dependence of 69% human preference. GL-only DPO can reduce IR, and the MVDream branch does not lead every metric. Report raw table values where prose relative gains on negative rewards lack a numerical bridge.

## Multimodal Semantic Bias Mitigation for Diverse Text-To-3D Generation

Primary metadata authors: Min, Yukuan; Yang, Muli; Zhang, Jinhao; Wang, Yuxuan; Zhu, Yihang; Yan, Jiexi; Deng, Cheng

Read-version authors: Yukuan Min; Muli Yang; Jinhao Zhang; Yuxuan Wang; Yihang Zhu; Jiexi Yan; Cheng Deng

CVPR 2026 conference body, 10 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.pdf)

### Method

Generate multiple meshes per prompt and compute local/global mean quality scores with a 3D evaluator. Sum absolute score gradients over evaluator token-embedding dimensions, then aggregate subword tokens into word importance. Preserve high-importance wh and low-importance wl while GPT-4 expands contexts; manually remove duplicates/inappropriate prompts. CFD generates textured meshes and HPSv2 filters preferred assets, forming many-to-many text/asset training pairs for TRELLIS-text fine-tuning. Gradients occur in the evaluator text branch and measure score sensitivity. Ideal quality ϕ has no independent GT; use this proxy to study word coverage and output quality. Word importance comes from evaluator-score gradients with respect to text embeddings. Record the tokenizer,subword-to-word mapping,embedding scale and aggregation order across meshes. Averaging per-sample absolute gradients and taking the absolute value after averaging signed gradients have different meanings. Map the body’s average-gradient efficiency description to its actual operator before comparing importance distributions.

### Experimental protocol

Evaluate 160 MATE-3D prompts in 8 overall-quality groups and 300 T3Bench prompts in 3 groups: single objects, single objects with surroundings and multiple objects. T3 uses 512×512 renders at 5 focal lengths: 3.0/4.0/5.0/6.0/7.5. Use TRELLIS training strategies on A6000-48GB. Table 4 reports about 25h for 100% samples/4 expansions, 13h for 100%/1 expansion and 10.5h for score- or gradient-selected hard 50%/1 expansion. These reported synthesis/fine-tuning settings are separate from per-asset latency. Exact pair/step counts, seeds, manual curation effort and evaluation-prompt isolation are incompletely specified. Use minimal text substitutions for the same mesh to measure evaluator sensitivity. Separately change prompts under fixed seeds and generation budgets to inspect actual local-part and relation changes. Log wh/wl preservation,GPT-4 expansion,manual filtering,CFD teaching,HPS selection and student fine-tuning by stage;keep a test prompt and its expansions within one source-family split.

### Data and split units

The 160 and 300 counts denote evaluation prompts; 8 and 3 denote protocol groups. Expansion counts 0/1/4 and training fractions 50%/100% are distinct from independent asset counts. MATE single-object groups are Basic/Refined/Complex/Fantastic; multi-object groups are Grouped/Action/Spatial/Imaginative. CFD supplies synthetic asset teachers, while GPT-4 and human filtering jointly define the prompt pool. Full new-pair counts, source families, train/validation/test deduplication and upstream overlap are unspecified. Evaluator, CFD, TRELLIS, HPSv2 and generated image/mesh access rights require separate checks; no datasets or weights are acquired.

### Metrics

MATE-3D group-mean overall quality and T3Bench quality/alignment have different scales. T3 maps original quality [−2.5,2.5] and alignment [1,5] to [0,100]. Word importance measures evaluator-score sensitivity to token embeddings; its magnitude does not establish causal generator bias or error against ideal ϕ. Match evaluator, renderer and focal lengths, adding independent judges, human part checks and unseen semantic families. Keep quality/alignment scores, gradient distributions and GPU-hours separate from measured surface topology or GT geometry error. Retain valid counts for each of MATE’s8 protocol groups over160 prompts;list T3’s3 groups over300 prompts separately. Fix5 focal lengths and512×512 renders before comparing external judges and human part checks. Aggregate gradients by word length,tokenization and prompt type,and interpret sensitivity alongside actual generation changes.

### Results and ablations

MATE Table 1 TRELLIS-text Basic 7.39→8.19, Fantastic 6.24→6.95 and Imaginative 5.57→6.25. T3 multiple-object Quality 39.2→46.7/Alignment 17.8→28.3/Avg 28.5→37.5. Table 3 Basic gives 4.15 without gradient guidance, 7.68 with wh only and 8.19 full; isolate expansion from core-word preservation. Table 4 full 25h Basic/Refined/Spatial/Imaginative scores are 8.19/7.83/6.92/6.25 versus CFD teacher 20h scores 8.34/7.92/7.08/6.67. The 13h single-expansion scores are 8.07/7.81/6.63/6.22. At 10.5h, gradient-hard 50% gives 7.92/7.67/6.57/6.19 versus score-hard 50% 7.87/7.63/6.44/6.15. The table’s25h-to10.5h change is14.5h,a58% reduction relative to25h;this comparison also changes4→1 expansions and100%→50% samples. With1 expansion,13h-to10.5h saves2.5h or19.23%. At the matched10.5h/50% hard-selection profiles,gradient versus score selection gains.05 in Basic and.13 in Spatial. Map complete call,encoding and manual costs to these profiles.

### Conditions and limitations

Gradient proxies depend on the evaluator and current generated samples. With unknown ϕ, mean quality/word gradients alone cannot estimate absolute statistical bias. Expansion, manual filtering, CFD teaching, HPS selection and fine-tuning jointly change training distributions: match sample counts/budgets for component comparisons. Enhanced/evaluation prompt isolation and semantic-family overlap lack independent split audits; evaluator and optimization signals are related. The 25h student remains below the 20h direct teacher on the 4 tabulated groups, motivating preference transfer/deployment amortization comparisons with complete call, asset-encoding and human costs.

## Think-Then-Generate: Structural Chain-of-Thought Reasoning for Consistent 3D Generation

Primary metadata authors: Liu, Xinyue; Liu, Jin; Wang, Hongbo; He, Ran; Huang, Huaibo

Read-version authors: Xinyue Liu; Jin Liu; Hongbo Wang; Ran He; Huaibo Huang

CVPR 2026 conference body, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.pdf)

### Method

3DBlueprint-CoT parses objects, measurable attributes and abstract concepts, then plans usually 3 increasingly complex subprompts with smooth transition windows. In 3DRefine-CoT, an MLLM describes/scores renders, contrasts below-threshold target views with high-score references and generates repeated negative-prompt proposals. Noising/DDIM produces corrected candidates; multiple MLLMs each vote for their highest-scoring candidate, and the vote winner supplies MSE image supervision. U-Net image-query/text-key associations select Top-K image features per text token for cross-view feature proximity, combined with SDS and correction losses. The interface calls external reasoning, image teachers and rendering during generation. The Consensus Selector first takes each judge’s highest-scoring candidate,then selects the vote-count argmax,a plurality rule. In a conditional example with5 judges and4 candidates,votes2/1/1/1 suffice for a2-vote winner;this example does not specify the paper’s actual judge configuration.

### Experimental protocol

Text evaluation uses 100 ChatGPT-generated prompts with 16 uniformly sampled 360° azimuth views/object and mean CLIP. Image-to-3D uses 50 objects jointly selected from GSO/Objaverse-XL, with one 256×256 input each. Compare 5 text-to-3D and 2 image-to-3D baselines using official/threestudio defaults with shared parameters/seeds. Extra MLLM calls, DDIM candidates, rounds/thresholds, transition windows, λ and Top-K require separate budget accounting. 30 participants assess alignment/quality/multiview consistency from 120-frame turntables/object. Full scale anchors, trial allocation, uncertainty and end-to-end time are not specified in the read body. With n candidates and m judges,one selection contains m×n candidate ratings and m votes;batching and caching can change request counts. Fix candidate/reflection counts,teacher versions,tie rules and call costs before comparing planning,correction and feature constraints.

### Data and split units

The 100 count denotes text prompts, 16 CLIP evaluation views/object and 50 total objects across two 3D sources, not 50 per source; 256×256 is the image-input resolution. 30 denotes participants, 120 frames/object and 3 human-rating dimensions; these do not multiply into independent assets. 2 high-resolution Google Images examples support qualitative displays, separately from the 50 geometry-GT objects. Input/sample IDs, complete random splits and upstream exposure are unspecified. ChatGPT, MLLM/image-teacher versions and dataset/asset/API terms require separate checks.

### Metrics

Text uses CLIP ViT-B/32, B/16 and L/14 averaged over 16 rendered views. Higher means can reflect global semantic/appearance improvement: separately measure worst views, duplicate parts and cross-view correspondence. The image-conditioned branch uses CD/VolumeIoU for geometry and PSNR/SSIM/LPIPS for image quality. Match normalization, sampling, cameras and materials; full conventions are unspecified. Cross-view U-Net feature proximity is a semantic proxy, separate from GT geometric correspondence or hidden-surface guarantees. Human alignment/quality/consistency and geometric endpoints remain separately reported. If the selected scalar-feature lists for the same word are[0,1] and[1,0],direct rank alignment gives Euclidean distance√2,while optimal pairing gives0. This is a conditional set-permutation example. An implementation comparison must specify view/token axes,Top-K order,visibility and correspondence.

### Results and ablations

GaussianDreamer CLIP B32/B16/L14 rises from 21.45/26.71/27.33 to 24.65/29.15/30.39. Removing Blueprint, Refine or feature alignment gives L14 27.56/29.11/29.42 versus full 30.39. Wonder3D image-to-3D CD 0.1335→0.1297, VolumeIoU 0.4025→0.4343, PSNR 16.050→16.353 and LPIPS 0.2047→0.1965. Zero123 CD 0.1521→0.1398 and IoU 0.3203→0.3714. Human scores are separate subjective endpoints with insufficient trial/interval details for participant/object significance inference. Matching seeds does not match the added teacher computation. In the GaussianDreamer ablation,the full L14 score exceeds the no-Blueprint,no-Refine and no-feature settings by2.83/1.28/.97,respectively. These are module-removal differences in the stated experiment;the full-versus-baseline gain is3.06,and interactions need not make the removal differences additive.

### Conditions and limitations

External models perform planning, reflection and voting; the reported gains apply to this inference/optimization workflow. Internal structural reasoning in the generator, CLIP semantics and geometric preservation have separate endpoints. Fix prompt-embedding and time interpolation: Eq2 defines S_o/S_a/S_h and Eq6 uses S_c, requiring an explicit mapping from S_c to the defined symbols. For cross-view features, label the B views, N image features, M text features and Top-K axis separately. The body gives Q as B×N×D, text K as B×M×D and selected queries as B×K×M×D, while Eq13 writes N as the pair-summation upper bound; specify actual view indices, word/feature order, correspondence and visibility for a numerical operator. Judges may share bias or tie; tie-breaking, thresholds and candidate budgets affect outputs. Interpret the50-object image-geometry and100-prompt text branches separately, with hidden-surface correctness measured independently. Include all MLLM, image-correction, rendering and optimization costs.

## Photo3D: Advancing Photorealistic 3D Generation through Structure-Aligned Detail Enhancement

Primary metadata authors: Liang, Xinyue; Ma, Zhiyuan; Sun, Lingchen; Guo, Yanjun; Zhang, Lei

Read-version authors: Xinyue Liang; Zhiyuan Ma; Lingchen Sun; Yanjun Guo; Lei Zhang

CVPR 2026 conference body, 11 pages;first2512.08535v1 dated2025-12-09,observedv3 dated2026-03-06 is a version record;the exact release day of the read formal CVF body is unspecified. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.pdf) · [Code](https://github.com/Liangsanzhu/Photo3D)

### Method

LLaMA-3-8B turns DiffusionDB prompts into object descriptions. Flux.1-Dev generates background-removed images; TRELLIS supplies meshes/SLATs/3DGS. Four orthographic 3DGS renders form a composite edited by GPT-4o-Image into Photo3D-MV supervision. Ladapt uses CLIP cosine differences on shared-location random crops. Lmatch averages each predicted DINOv3 patch’s maximum cosine over all target patches. TRELLIS predicts a clean latent, decodes/renders it and updates θ plus the 3D decoder. TexGaussian generates 3DGS from supplied mesh/text. Step1X-3D texturing predicts four-view latents under geometry renders, supervised through a frozen 2D decoder. Keep geometry, texture and upstream asset conditions distinct across interfaces. Formal Eq3 independently takes each predicted patch’s maximum target cosine before averaging,allowing many-to-one matches. The release TexGaussian grid-training path calls greedy one-to-one matching,removing the selected row/column after each maximum pair. These profiles differ in objective,valid patch sets and normalization units and need separate experiment labels.

### Experimental protocol

Use 8 H20 GPUs and AdamW. Train TRELLIS 1.1B for 100K steps, batch 1/lr 1e-4; the Objaverse-pretrained text-conditioned TexGaussian for 10K steps, batch 5/lr 4e-4; Step1X texturing for 10K steps, batch 1/lr 1e-4. Inputs/outputs are 512×512; DINO matching upsamples to 1024. Select 400 scanned GSO/OmniObject3D/DTC assets by aesthetics and another 1,000 ImageNet images by aesthetics, with Gemini-2.5-Flash foreground completion and BLIP-2 captions. Twenty people rate realism on a 1–5 scale; the table specifies 20 objects/method. Full trial allocation, global/per-GPU batch convention, GPU-hours and image-API costs are unspecified. Fix the same Step1X-3D-generated geometry when comparing TexGaussian with its enhanced variant,then vary texture training. TRELLIS updates both its flow and3D decoder,whereas Step1X texturing freezes the2D decoder. Release examples also distinguish decoder checkpoints and optional DINO injection;record how those input conditions map to the formal training profile.

### Data and split units

Photo3D-MV contains 10K objects across 373 of LVIS’s 1.2K categories. Four orthographic images/object and generated geometry/latents are correlated supervision, separate from independent asset counts. GPT-4o supplies enhanced images and TRELLIS supplies base geometry; these are separate from observed hidden surfaces or complete-surface texture GT. The 400 scanned assets and 1,000 curated ImageNet images form separate test pools, modified by aesthetic selection/foreground completion. Training/test instance/category overlap and upstream exposure lack complete audits. Check source data, API outputs, models/decoders and weight rights separately. The author resource notes possible size/orientation mismatches between some grids and meshes. Link original grids,cameras,mesh IDs and any re-edited versions. Manage the external400/1000 test populations separately from the release grid-training95/5 ID split,and check asset/prompt families;an ID-tail split alone does not test independent geometric generalization.

### Metrics

CLIP/KID assess render/input-image fidelity and feature distributions; MANIQA/MUSIQ estimate rendered quality, and NIMA/Aesthetic estimate aesthetics. Gemini-2.5 supplies model-pair preferences; human realism uses 1–5 ratings. Aesthetic selection and test aesthetics are related: retain selected/original-input groups. One-way maximum patch matching allows several predicted patches to reuse one target patch, without explicit positional or one-to-one constraints. Add surface correspondence, silhouettes, occlusion and relighting/material tests for structural/PBR preservation. Keep geometry/appearance endpoints, 20 objects/20 participants and compared preference pairs as separate units. Ladapt uses shared crop locations to retain local spatial correspondence,while Lmatch relaxes patch position. Add target-patch coverage,reused-match rates and silhouette/depth/normal comparisons on fixed geometry. Retain masked and empty-foreground-skipped view counts to distinguish per-view from per-patch averaging.

### Results and ablations

ImageNet TRELLIS CLIP 0.672→0.679/KID 0.045→0.044/MANIQA 0.438→0.470/MUSIQ 69.108→72.385. On scanned assets, CLIP 0.853→0.864 while KID stays 0.002→0.002. Table 2 removes Ladapt: MANIQA 0.308, below baseline 0.438; removing Lmatch gives 0.409 versus full 0.470. L2 supervision gives CLIP 0.598/KID 0.195 versus full 0.679/0.044. Scanned-asset Step1X KID 0.004→0.004 and TexGaussian 0.039→0.039 also tie at displayed precision. Human TRELLIS ratings rise 3.4→4.4 on ImageNet and 3.9→4.8 on scans, under the stated selection/rating protocol.

### Conditions and limitations

Four-view synthetic enhancement provides limited visible supervision; hidden surfaces, complete textures and true PBR parameters need independent endpoints. DINO max matching can tolerate structural drift/many-to-one correspondences; CLIP crops inherit teacher semantics. Match geometry, source inputs and visible masks. ImageNet aesthetic selection, Gemini foreground completion and enhancement preferences affect generalization; separate original photographs/unseen categories. Preserve training paradigms, batch conventions and decoder-update scope. KID ties at displayed precision remain ties. Account separately for training, image-API and texture-baking costs. Interpret the formal one-way patch objective and release greedy pairing separately. The release can filter patches by a near-white foreground rule;training-ID splits,loss weights and matching checkpoints determine the optimized population. Test appearance-realism gains separately on input/novel views,unseen geometry and relighting;complete-surface/PBR correctness requires corresponding ground truth or controlled measurements.

## ViLearn: Accelerating Training Convergence of Image-to-3D Generation via Visibility Learning

Primary metadata authors: Chen, Rui; Zhang, Jianfeng; Lin, Jing; Yi, Xuanyu; Liang, Yixun; Luo, Guan; Li, Xiu; Li, Zeming; Tan, Ping

Read-version authors: Rui Chen; Jianfeng Zhang; Jing Lin; Xuanyu Yi; Yixun Liang; Guan Luo; Xiu Li; Zeming Li; Ping Tan

CVPR 2026 conference body, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.pdf)

### Method

Render GT-visible surface points at the conditioning camera. Query pretrained VecSet decoder attention with points against shape-token keys, taking each point’s argmax and deduplicating indices into VST; remaining tokens are IST. VAPE changes MM-DiT Q/K encoding: VA-RoPE uses categorical m=0 for image tokens/VST and n=50 for IST; VA-LPE adds shared learned ev/ei. Values receive no visibility encoding. Without GT visibility at inference, use the training-statistical first 1/3 as visible and last 2/3 as invisible; for 2048 tokens, indices 1–683/684–2048. This is a grouping prior, separate from explicit inference-time visibility detection. Shared within-category rotation preserves dot products; measure cross-category effects on actual Q/K. Orthogonality preserves dot products when Q/K share a rotation;cross-group products are q Rm Rnᵀ kᵀ and can increase or decrease for given vectors. The reported approximate halving concerns attention behavior under m=0/n=50 and the model distribution. Record logits and softmax mass jointly by head,layer and visibility pair.

### Experimental protocol

Use AdamW lr 0.0001, 32 A800 GPUs and BF16. The 0.39B ablation uses 270K samples for about 8 days; 1.1B scaling uses 1.1M samples for about 17 days, matching the same-size baseline’s training conditions. Ablation token progression is 256 at 0–20K steps→1024 at 20K–40K→2048 at 40K–110K; scaling adds 4096 at 80K–110K. Evaluate 1,100 inputs=510 Hi3DEval+590 AI images. Visibility grouping is precomputed during data preparation; separate preprocessing and upstream model costs. Global batch, full data splits/seeds and active GPU-hours are unspecified. Compare training steps to a specified metric threshold. At25K the model is in the1024-token stage,while at110K it uses2048 tokens;late scaling further uses4096. The110/25=4.4 ratio compares steps to a matched metric threshold across progressive stages. Report each stage’s actual batch,mean step time,VG preprocessing and consumed samples/tokens before calculating wall-clock or training-FLOP cost ratios.

### Data and split units

The 270K/1.1M counts denote training samples, 0.39B/1.1B model parameters and 256/1024/2048/4096 shape-latent tokens. Visible-point queries and shape-token counts are distinct. The 1,100 evaluation images include 510 Hi3DEval multi-object compositions and 590 AI-generated characters/animals; these need not be equally many independent assets or unseen training families. GT-visible surfaces/cameras support training preprocessing; the inference 1/3 ratio comes from training statistics. Complete asset versions, instance/family/category splits, upstream exposure and source access/license terms need separate checks.

### Metrics

Floaters counts disconnected 3D mesh components; table aggregates are separate from success percentages. Fix small-component thresholds/cleanup. IS-AS compares MoGe-2 estimated input normals with DINOv2 cosine features of mesh-normal renders over 512 canonical viewpoints, reporting the maximum. This permits best-rotation alignment; additionally report fixed input-camera behavior. GP/GD judges are trained on human/GPT-4o scores and rate geometry plausibility/details from 360° renders, separately from hidden-surface GT. Convergence speed denotes training steps to a matched metric threshold; per-step cost, inference latency and full preprocessing have separate budgets. IS-AS takes the maximum similarity over512 canonical views. Report fixed-input-camera and best-view scores separately,and measure the winning view’s angular displacement from the actual camera. Fix cleanup/small-component thresholds for Floaters and relate the score to raw component counts,hidden-region geometry and GP/GD evaluation.

### Results and ablations

The 0.39B VA-RoPE model reaches baseline 110K-step Floater/IS-AS behavior at about 25K steps, a 4.4× step ratio. VA-LPE starts slower but ends comparably; vanilla RoPE without visibility priors underperforms. The 1.1B Table 1 gives IS-AS 0.702/Floater 31.5/GP 5.988/GD 2.688 versus baseline 0.656/74.8/5.826/2.623 and Hunyuan3D2.0 0.699/32.7/5.949/2.668. Large-model convergence is 4.4× for Floaters and 2.4× for IS-AS, retaining separate thresholds. Training uses 32 GPUs and 8/17 days by scale. These comparisons do not specify inference speed or a uniform whole-system cost ratio. Calculated from displayed Table1 values,Floaters74.8→31.5 is a relative57.89% reduction;IS-AS.656→.702 is an absolute+.046 and relative+7.01%. Separate these final-step differences from the4.4×/2.4× step-to-threshold ratios;the paper summarizes the gains as57.8% and7%.

### Conditions and limitations

Training visibility uses GT geometry/cameras; the fixed inference fraction does not guarantee actual visibility for each token. Stratify heavy occlusion, truncation, multi-object inputs and viewpoints. Within-category RoPE dot products are preserved; cross-category Q/K products can increase or decrease, so empirical attention reduction is separate from an elementwise theorem. Best-of-512 IS-AS can hide input-pose error; MoGe normals and learned GP/GD judges have their own priors. Add fixed-camera/real hidden-geometry tests. Match preprocessing, token progression, batches and per-step time before efficiency comparisons, retaining step-based advantages separately from equal wall-clock training budgets. The fixed first-third grouping is a visibility prior for generation. Sample conditions across occlusion ratios,front/back views and token counts,and check visible/hidden reconstruction errors and partition-ratio shifts. Its applicability depends jointly on training cameras and shape distributions and cannot be determined from aggregate maximum-view IS-AS alone.

## MeshMosaic: Scaling Artist Mesh Generation via Local-to-Global Assembly

Xu, Rui; Xue, Tianyang; Dong, Qiujie; Wan, Le; Zhu, Zhe; Li, Peng; Dou, Zhiyang; Lin, Cheng; Xin, Shiqing; Liu, Yuan; Wang, Wenping; Komura, Taku

**Read version and byline:** CVPR 2026 CVF OA body (11 pages) · Rui Xu; Tianyang Xue; Qiujie Dong; Le Wan; Zhe Zhu; Peng Li; Zhiyang Dou; Cheng Lin; Shiqing Xin; Yuan Liu; Wenping Wang; Taku Komura

CVPR 2026 conference body, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.pdf) · [Code](https://github.com/Xrvitd/MeshMosaic)

### Method

Generate artist meshes from a 3D reference. Inference uses PartField segmentation and bottom-up BFS; training uses random FPS/Voronoi or connected-component partitions. Normalize each patch to [0,1], quantize at 512³ and sample 16,384 points. A frozen Michelangelo encoder provides local/global features; 512 nearest prior boundary triangles supply a token prefix and GRU conditioning to an hourglass AR model. The paper compensates quantization displacement by translating the whole new patch. The author inference gluing branch instead snaps matching boundary vertices to nearest original boundary vertices; compare seam/nonboundary effects under the specific version.

### Experimental protocol

Initialize DeepMesh 0.5B. Train on 310K meshes, about 90K with component annotations, for 7 days on 32 H20 96GB GPUs; cosine lr 1e-4→1e-5, 9K-token windows with 50% overlap, temperature 0.5 and KV caching. Random partition count uses Nfaces/2000 times λ∈[0.5,2.5]; inference uses PartField defaults. Evaluate 100 objects each from ShapeNet, Thingi10K and Objaverse. 27 professionals judge 10 models across 5 methods and 4 criteria, assigning top-3 ranks 3/2/1 and 0 otherwise. Full splits/repeated seeds, aggregate patch costs and generation times are incompletely specified in the conference body.

### Data and split units

The 310K count denotes training meshes; 90K is a component-annotated subset. Surface patches/components are separate from articulated semantic parts. Each of 3 test pools has 100 objects. The 16,384 points are per patch, whereas baselines use one set per whole object: match this conditioning budget. 27 denotes participants, 10 models, 5 methods and 4 criteria; rank scores are separate from asset counts. Audit training/test families, asset versions/rights and PartField/Michelangelo exposure separately. The code root LICENSE is AGPL-3.0; model/data rights have separate terms.

### Metrics

Table 1 HD, CDL1 and ECD retain their raw units; only the CDL2 column is displayed ×10³. NC/F1/EF1 have their respective consistency/F-score conventions. Sharp-edge ECD/EF1 assess detail preservation, requiring matched thresholds, sampling and normalization. Full boundary/manifold/collision settings are unspecified. Human Neatness/Artistry/Similarity-to-GT/Detail-Recovery are mean top-3 rank points with a maximum of 3, separate from a 5-point satisfaction scale. Report points, faces/tokens, seam holes, distant symmetry and edit preservation alongside geometry fidelity, artist topology and semantic-part capability.

### Results and ablations

Thingi10K gives HD 0.051/CDL2(×10³) 0.052/EF1 0.271; Objaverse gives 0.072/0.387/0.348. ShapeNet F1 0.929 exceeds BPT 0.875, while HD 0.037 is worse than 0.017, ECD 0.052 worse than 0.040 and CDL2 0.019 higher than BPT 0.012. Preserve these tradeoffs. Among 27 user-study participants, Detail-Recovery is 2.912 versus BPT 1.084; Similarity-to-GT is also 2.912. Over-100K-face demonstrations are separate from mean sample size or uniform measured runtime. Boundary conditions, image/text inputs and running-time comparisons use their own experimental settings; main-table geometry gains do not establish improvement under every condition.

### Conditions and limitations

Local quantization and per-patch samples jointly increase effective resolution and conditioning information; match point/face/budget inputs. Boundary conditions are local and distant symmetry can fail. BFS, copied/snapped boundaries do not establish global manifoldness, closure or articulated parts. Fix whole-patch translation versus boundary-vertex snapping before seam/region-preservation comparisons. Inference, training/preprocessing dependencies and asset/weight rights require separate checks. Results conditioned on a complete reference shape have a different evidence boundary from end-to-end text/image creation.

**Versioned protocols:** [Source and components](#meshmosaic-root-license-and-component-entries) · [Assembly and repair](#meshmosaic-assembly-variants-and-repair-status)

## PixARMesh: Autoregressive Mesh-Native Single-View Scene Reconstruction

Primary metadata authors: Zhang, Xiang; Yoo, Sohyun; Wu, Hongrui; Li, Chuan; Xie, Jianwen; Tu, Zhuowen

Read-version authors: Xiang Zhang; Sohyun Yoo; Hongrui Wu; Chuan Li; Jianwen Xie; Zhuowen Tu

CVPR 2026 conference body, 11 pages;observed arXiv 2603.05888v1 dated2026-03-06;formal read-version release day and exact publication day unspecified,CVPR record month2026-06. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/mlpc-ucsd/PixARMesh)

### Method

Grounded-SAM/DepthPro/DINOv2-register provide instance masks, depth and image features. Project object points to corresponding pixels for fusion, then let instance latents cross-attend a global scene latent. A shared CE objective autoregressively predicts pose corners, separator and mesh tokens per instance. 8 gravity-aligned box corners reuse vertex vocabularies, requiring 24/16 pose tokens for EdgeRunner/BPT. Transform canonical object meshes for foreground-only scene assembly. Author recover_box_transform fits LS in XZ, then decomposes yaw, positive per-axis scales and translation: preserve this 7-DoF convention separately from unrestricted 3×4 affine fitting.

### Experimental protocol

Train on 22,673 3D-FRONT scene images with 3D-FUTURE assets after planar decimation; evaluate object metrics on 100 scenes and scene metrics on 156. Use 8 H100 GPUs, AdamW lr 1e-4, 500 warm-up iterations and cosine decay: about 18h for BPT and 2 days for EdgeRunner. Sample 4096/8192 object points for BPT/EdgeRunner and 16,384 scene points. Augment vertical-axis rotation [−45°,45°], scale [0.75,1], shift [0,0.2] and depth jitter 0.02. Real Pix3D/Matterport3D/ScanNet inputs use PerspectiveFields camera estimates and qualitative results. Account separately for perception, per-instance AR and alignment time, and audit training families. The fixed README trains layout-only first,then the full AR sequence from that checkpoint;map the formal18h/2days training durations to both stages and their budgets. The README object-evaluation example uses GT layout+GT mask+predicted depth,while the scene example uses predicted layout+predicted mask+predicted depth;distinguish those entry points and individual table rows.

### Data and split units

The 22,673 count denotes scene images, separate from independent rooms/objects. 3D-FRONT contains over 16K 3D-FUTURE meshes; assets can recur across images/rooms, calling for instance/asset-family leakage controls. The 100/156 scene counts support different object/scene protocols. The 4096/8192 object points, 16,384 global points and 10K evaluation points/mesh have distinct roles. Masks determine foreground instance existence; walls/floors are excluded. Keep image, asset and room units separate. Source datasets, Grounded-SAM/DepthPro/DINOv2, base models and weights have separate terms; the code root LICENSE is CC BY-SA 4.0. The README flattened training uses instance sampling so objects in crowded scenes retain sampling weight;22,673 remains a scene-image count. Record instance counts,reused assets and room IDs separately. Evaluation entries provide undecimated GT and aligned DepthPro inputs;map planar-decimated training targets and inference-depth preprocessing by version.

### Metrics

Sample 10K points/mesh with F1 threshold 0.002. CD/CD-S are displayed ×10⁻³ and F1 in percent. Object metrics normalize each mesh to a unit cube; scene metrics align assembled output using global scale+translation. These endpoints do not verify unaligned absolute metric scale/position. CD-S is directional coverage; fix its direction and missing-instance convention. The main scene row uses estimated inputs;the main object row requires its own mask/layout-input mapping. Table 3 uses predicted depth+GT masks,and GT depth/layout combinations are separate upper bounds. Compare joint/separate pose-shape prediction with distinct object geometry, scene completeness, collision and upstream-detection endpoints. The fixed evaluation helper obtains Euclidean distances from cKDTree and computes precision/recall with d²≤tau,default tau=0.002;the corresponding distance radius is sqrt(tau). get_normalized_pcd scales the longest bounding-box side to1;pose-token space[-1,1] is separate. The formal text states threshold0.002;match the squared-distance convention,normalization and caller parameters in comparisons.

### Results and ablations

Main EdgeRunner scene CD 98.8/F1 33.55% versus DepR 153.2/25.00%; object CD 4.04/F1 82.27% trails DepR 2.57/89.66%. BPT gives scene CD 98.4/F1 32.26% and object 4.57/80.30%, preserving backbone tradeoffs. Under GT masks, image features alone improve object CD 3.64/F1 84.64% versus full 4.04/82.27%, while scene F1 44.67% trails full 46.15%. Error analysis raises scene F1 from 33.55% to 46.15% with GT segmentation and to 68.48% with all GT inputs; these are oracle-input changes, separate from ordinary-input gains. Table4 object CD/F1 is4.13/81.64% in its row without GT depth/layout;its GT-layout row4.04/82.27% equals the main-table object values,and the fixed README object entry specifies GT layout/GT masks. Preserve this source mapping and determine input conditions from exact run configurations. Table2 joint/two-stage scene F1 is33.55/33.32%,with object F1 at82.27/80.85%;keep parameter counts and task endpoints separate.

### Conditions and limitations

The task is observed-scene-conditioned mesh-native generation/completion and pose assembly, with a different interface/generalization endpoint from unconditional scene design. Missed masks directly omit objects; hidden shapes rely on generative priors. Foreground meshes do not establish complete-room reconstruction or collision-free interactions. Evaluate absolute scale with unaligned cameras/dimensions; retain separate main, GT-mask and full-GT protocols. Match gravity axes, corner order and yaw/scale decomposition before pose comparisons. Compression ratios, training hours and model latency need perception and per-instance AR costs, separately from whole-scene completion. Corner recovery first fits in XZ,averages two yaw estimates and takes nonnegative scales;test degenerate boxes and corner-order changes through their own residuals. The object-alignment helper in evaluation.py permits rotation/scale/translation,while the formal scene protocol specifies global scale+translation. Check actual callers for scope and preserve pre-alignment errors and GT inputs used.

## MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks

Primary metadata authors: Che, Lirong; Wen, Shuo; Huang, Shan; Wang, Chuang; Yang, Yuzhe; Dudek, Gregory; Wang, Xueqian; Su, Jian

Read-version authors: Lirong Che; Shuo Wen; Shan Huang; Chuang Wang; Yuzhe Yang; Gregory Dudek; Xueqian Wang; Jian Su

CVPR 2026 conference body, 11 pages;first preprint 2026-03-12;observed arXiv 2603.11554v1 dated 2026-03-12;exact release day of the read formal PDF unspecified. Formal-record month2026-06;exact publication day unspecified.Surname-first metadata and natural first-page names are stored separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.pdf) · [Code](https://github.com/AgibotGeneral/MANSION)

### Method

LangGraph separates building planning, floor bubble graphs and cutting seeds. Subtract stair/elevator core footprints, then let MLLMs propose one room seed/area along the topological front. Constrained growth generates candidates, filters violated realized relations and ranks feasible cuts by energy. Instantiate materials, openings and objects using anchors, matrix/paired relations and priority placement, pruning unreachable/low-quality objects. UseStairs/UseElevator encapsulate floor-scene transitions. The task editor checks paths, surfaces/containers and required objects before provisioning missing preconditions on reusable buildings. Each step selects one room along the circulation-hub topology front,then performs constrained growth using its seed/area. Energy ranks feasible candidates while preserving realized relations. Subtract core footprints from free regions and check them separately against high-level connectivity graphs and executable cross-floor skills.

### Experimental protocol

Compare micro/macroIoU using a shared polygon→raster label pipeline on T2D/RPLAN. MA supplies GT room-centroid seeds and GT areas; end-to-end runs use Moonshot-v1-8k or Gemini-2.5-Pro separately. ResPlan uses a 1K subset mapped into CHD categories; CHD remains zero-shot without retraining, and nearly 50% exceed 8 rooms. Object placement uses 4 room types×10 runs/method plus 52 preference participants. Retrieval/delivery tasks use 10 trials each for 1/2/4-floor settings. Full LLM/API cost, seeds, geometric resolution and duplicate-family controls are incompletely specified. The selected fixed core validator has max_rounds2,core_size2.0 and enable_snap defaultTrue. Failed repairs or round limits can return normalized cores;the regular branch also snaps/quantizes. Map experiment launches,returned cores and final rejection checks explicitly.

### Data and split units

Authors report MansionWorld with >1,000 buildings, 2–10 floors and >10,000 rooms. Buildings, floors, rooms and task variants are distinct units. The author repository links the official [MansionWorld entry](https://huggingface.co/datasets/superbigsaw/MansionWorld); check scene assets, customized AI2-THOR, floor-transition skills and data versions/licenses separately. T2D derives from RPLAN and ResPlan-1K is an external-distribution subset. MA uses geometric supervision, separate from text-only input; group variants by building/asset families. The 100% reachability endpoint concerns retained objects after pruning and does not establish full requested-object coverage.

### Metrics

MicroIoU aggregates pixels; macroIoU averages room classes. Shared rasterization still has finite-resolution effects: preserve coordinate/quantization conventions. Placement #Obj counts objects, with small items in parentheses; #CN counts collided object pairs, #OB out-of-bound objects and #Rch reachable floor objects in percent. Keep Realism/Diversity/Layout preferences separate from task success, retrieval progress and navigation progress. Cross-floor skills unload the current floor and load a target floor, providing high-level transitions; continuous stair dynamics and real-robot tasks have separate endpoints.

### Results and ablations

T2D Gemini micro/macroIoU is 69.98/66.40 versus CHD 76.34/72.24. MA gives 81.67/80.66 versus CHD 82.81/79.04, preserving the two-IoU tradeoff. ResPlan-1K end-to-end gives 63.56/61.65 versus 45.65/42.42 without hierarchical splitting and zero-shot CHD 29.36/22.25. Retained-object reachability is 100% across 4 room types; Classroom object count 57.3 trails Holodeck 64.4 and diversity preference 45.1 trails 51.0. BUMBLE with object types reaches 60% success on single/double floors, while all methods score 0/10 on 4 floors. Navigability and long-horizon policy success remain separate. ResPlan-1K MA micro/macro76.74/76.64 is separate from end-to-end63.56/61.65. Single/double-floor object-type BUMBLE retrieval/navigation progress is90/70 and80/60,with task success60% in each;four-floor success is0/10.

### Conditions and limitations

Aligned vertical cores/topological filtering constrain generated geometry and high-level graphs; reachability pruning can reduce requested-object coverage. Separate MA/text inputs and retrained/zero-shot CHD protocols. RPLAN-derived versus ResPlan domain shifts, room counts and near-duplicates affect generalization. AI2-THOR skills provide scene transitions, separate from continuous stair locomotion or real-building code compliance. Match buildings, tasks, assets/APIs and simulator versions when comparing structure, coverage and task success; account separately for wall-clock/API and scene-editing costs. The fixed source has core repair and fallback paths. Hard geometric guarantees require linking final boundary/core-overlap/connectivity validation to actual outputs. Retaining fallback paths does not show an error occurred in the reported scenes;group task variants from the same building together.

## SAGE: Scalable Agentic 3D Scene Generation for Embodied AI

Primary metadata authors: Xia, Hongchi; Li, Xuan; Li, Zhaoshuo; Ma, Qianli; Xu, Jiashu; Liu, Ming-Yu; Cui, Yin; Lin, Tsung-Yi; Ma, Wei-Chiu; Wang, Shenlong; Song, Shuran; Wei, Fangyin

Read-version authors: Hongchi Xia; Xuan Li; Zhaoshuo Li; Qianli Ma; Jiashu Xu; Ming-Yu Liu; Yin Cui; Tsung-Yi Lin; Wei-Chiu Ma; Shenlong Wang; Shuran Song; Fangyin Wei

CVPR 2026 conference body, 11 pages;first preprint 2026-02-10;observed arXiv 2602.10116v2 dated 2026-02-20;exact release day of the read formal PDF unspecified. Formal-record month2026-06;exact publication day unspecified.Surname-first metadata and natural first-page names are stored separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.pdf) · [Code](https://github.com/NVlabs/sage)

### Method

An MCP agent invokes room initialization and Asset Placer/Mover/Remover. MatFuse supplies wall/floor textures, TRELLIS assets and VLM estimates of size/mass/PBR. Floor/wall/on-top categories guide DFS-constrained placement. A visual critic reads top-down plus 4 corner views; after each edit, an Isaac Sim physics critic rejects unstable/colliding candidates and returns alternatives. Augment object poses, same-category geometry/textures and background layouts. M2T2/Curobo generate grasps, RRT navigation and execution filtering produce demonstrations, and Diffusion Policy learns actions. Mobile manipulation uses 4 sequential policies with termination signals. Placement branches into floor/wall/on-top categories. The mover removes an object then reuses the placer;after edits,the physics critic suggests alternate positions or smaller objects. The visual critic uses top-down and four corner renders.

### Experimental protocol

Use gpt-oss-120b for agent/tool language reasoning and Qwen3-VL-30B-A3B-Instruct for vision. Main scene comparison uses 10 scenes for each of 3 room types; critic ablations use 5 each, a different population. Instability means translation >0.2m or rotation >8° after 120 simulation steps; trimesh checks collision separately. IsaacLab/L40S policy evaluation uses 3 held-out scenes×90 random initial states. Pick-and-Place uses one policy and Mobile uses 4 stages. Complete generation/simulation/model/API budgets, physical calibration and all seeds/splits are unspecified. Pick-and-Place is mug→bowl;Mobile navigates to a coke can,picks it up,navigates to another desk and places it. Franka Panda and Omron LD-60 configurations are specified in simulation. Each of three held-out scenes has90 initial states;aggregate within scene before reporting the mean.

### Data and split units

Paper policy data includes >28K pick-and-place demonstrations/264 unique objects and nearly 50K mobile demonstrations/50 scenes. Demonstrations, objects, scenes and repeated initial states are distinct units. The author [resource page](https://nvlabs.github.io/sage/) separately describes SAGE-10k as 10,000 scenes, 50 room types/styles and 565K generated objects; this resource collection is separate from the paper’s 50-training-scene task protocol. Exact resource version dates/licenses and complete splits require checks. Pose/category augmentations share scenes/generative teachers: group by scene/asset family for leakage control. SAGE-10k with10000 scenes/50 room styles/565K objects is the author resource-page collection;the paper nearly50K demonstrations/50 training scenes are task data. Preserve their versions and splits separately.

### Metrics

GPT-4.1 rates Realism/Functionality/Layout/Completeness. Collision is mesh-intersection ratio; stability is the fraction stable after short simulation under the 0.2m/8°/120-step criterion. Match masses, friction and collision geometry. Near-100% static stability does not establish grasp reachability, articulated/deformable dynamics or real-robot success. Policy success averages held-out scenes and 90 initial states; the privileged planner has full 3D access, while learned policies see partial RGB-D. Policy baselines remove critics, replace generated assets with retrieval and/or fix orchestration to emulate prior approaches, separately from official-code scene baselines. When the timestep is absent from the same setup,do not convert120 simulation steps to seconds. Match mass,friction,collision decomposition and fixture welding when comparing against Drake durations/displacement thresholds.

### Results and ablations

Main-scene average: 48.2 objects, collision 1.9%/stability 99.9%, versus SceneWeaver 24.4/32.8%/67.7%. On 15 ablation scenes, no critics gives 35.3/7.8%/80.3%, visual-only 50.1/3.7%/84.1%, physics-only 36.8/1.9%/99.6%, and both 53.7/0.8%/100%. Test policy success is pick-and-place 50.0% versus privileged 57.7%, and mobile 46.0% versus 52.8%; training gives 63.4%/54.6% separately. Cross-evaluation gives SAGE-trained policies 39.1%/24.7% on baseline1/2 scenes and 46.0% on its own source, under the specified simulation/distribution conditions.

### Conditions and limitations

VLM-estimated properties and short rigid-body stability tests need separate checks under prolonged actions, contact perturbations and physical-parameter error. Trajectory filtering selects successful planning/execution: data volume differs from effective coverage. 3 held-out scenes and 90 states are hierarchical units, with shared generator priors across augmentations. Separate component-emulation policy baselines from official scene comparisons, matching demonstration/scene budgets. Articulation, deformation, outdoor scenes and real-robot closed loops require different endpoints. Include critic, asset-generation, simulation and action-planning costs in scaling comparisons.

## Gen3R: 3D Scene Generation Meets Feed-Forward Reconstruction

Huang, Jiaxin; Yang, Yuanbo; Yang, Bangbang; Ma, Lin; Ma, Yuewen; Liao, Yiyi

**Read version and byline:** CVPR 2026 CVF OA body (12 pages) · Jiaxin Huang; Yuanbo Yang; Bangbang Yang; Lin Ma; Yuewen Ma; Yiyi Liao

CVPR 2026 conference body, 12 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/JaceyHuang/Gen3R)

### Method

An asymmetric causal adapter maps 2048-dimensional VGGT tokens from blocks 4/11/17/23 into 16-channel geometry latents. Reconstruct tokens and teacher camera/depth/point outputs; KL(qG∥qA) aligns geometry and Wan appearance posteriors. Concatenate appearance/geometry along width for joint diffusion with image masks, text and optional cameras. Sample 1-view, first-last 2-view and all-view inputs with probability 1/3 each. Separate decoders recover RGB and VGGT geometry; generated depth/cameras unproject into scene points. Geometry participates in denoising for unseen-region completion and sequence reconstruction.

### Experimental protocol

Train the adapter on 24 H20 GPUs at 560×560: 25 frames/15K iterations, per-GPU batch2/accum4, total192; then 49 frames/6K with batch1/accum8. Fine-tune the Wan2.1 image-camera model for 49 frames/8K iterations, batch4 on 24 H20; text dropout20%, camera dropout50%. Appearance: 200 camera-conditioned sequences each from RE10K/DL3DV. Geometry: 300 each from Co3Dv2/WildRGB-D and80 TartanAir sequences. All-view reconstruction uses those geometry sequences without camera conditions. Authors reimplement WVD under the same training strategy and use official implementations for other baselines. The 2-Stage baseline generates RGB on the same training data then applies VGGT; match conditions/budgets separately.

### Data and split units

10 mixed sources supply >300K calibrated multi-view scenes: RealEstate10K, DL3DV-10K, ACID, TartanAir, KITTI-360, Waymo, Co3Dv2, MVImgNet, Virtual KITTI 2 and WildRGB-D. MLLMs supply text. RE10K uses the official train/test split; other datasets randomly allocate about90% of scenes to training and the remainder to test. Geometry supervision comes from VGGT outputs. Scenes, sequences, frames and sampled points are distinct units; cross-source near-duplicates, teacher-pretraining overlap and split seeds are incompletely specified. Original dataset licenses/access/version conditions apply separately. The paper and [author project](https://xdimlab.github.io/Gen3R/) provide method entry points; a separate aggregate-data license and complete scene list are unspecified.

### Metrics

Evaluate RGB with PSNR/SSIM/LPIPS and VBench I2V Subject/Background/Imaging Quality, separately from geometry. Umeyama-align points to GT, FPS-sample20K from each cloud, and compute Accuracy/Completeness/CD, lower better. Aligned distances exclude absolute-scale assessment; report directed precision and coverage together. Camera control uses AUC@30 involving relative rotation/translation. Preserve camera-conditioned generation versus camera-free all-view reconstruction. VAE-only reconstruction, full diffusion and two-stage generation have separate endpoints.

### Results and ablations

1-view RE10K PSNR20.51 versus Gen3C20.26; 2-view27.05 trails LVSM29.58. On 1-view Co3Dv2, CD1.1047 improves on VGGT2.3561 and Completeness1.3811 on4.3830, while Accuracy0.8284 trails0.3291. All-view WildRGB-D CD0.1260 trails VGGT0.1165; TartanAir1.5101 improves on1.5957 while Completeness1.0959 trails0.8985. Removing KL gives 1-view RE10K PSNR16.31/Co3D CD1.9620; 2-Stage17.38/1.6223; full20.51/1.1047. RE10K camera AUC0.7443 versus0.4100 without KL supports alignment and joint generation under these settings.

### Conditions and limitations

Teacher supervision can retain VGGT floaters/scale bias: evaluate adapter reconstruction and generative correction separately. Filling unseen regions can improve coverage while reducing visible-surface accuracy; group by view count and GT region. Umeyama alignment removes absolute-scale error. All-view geometry shows dataset tradeoffs, and full sequences versus camera-assisted sparse generation use different information. Report sampling steps, decoding/unprojection/filtering, memory and training costs end to end. A multi-step diffusion pipeline described as feed-forward has separate latency requirements. WVD reimplementation, mixed-data/teacher overlap and scene splits affect comparability.

**Versioned protocols:** [Objectives and training branches](#gen3r-paper-objectives-and-pinned-training-branches) · [Source and components](#gen3r-pinned-source-license-and-components) · [Validation and restoration](#gen3r-validation-subsets-and-restoration-settings)

## HOG-Layout: Hierarchical 3D Scene Generation, Optimization and Editing via Vision-Language Models

Primary metadata authors: Jiang, Haiyan; Zhang, Deyu; Weng, Dongdong; Song, Weitao; Duh, Henry Been-Lirn

Read-version authors: Haiyan Jiang; Deyu Zhang; Dongdong Weng; Weitao Song; Henry Been-Lirn Duh

CVPR 2026 conference body, 11 pages;first preprint and observed arXiv 2604.10772v1 dated 2026-04-12;exact release/publication day of the read formal PDF unspecified,CVPR record month2026-06.Metadata and natural first-page bylines are stored separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.pdf)

### Method

Qwen3-Embedding-4B embeds rule chunks into a1024-dimensional FAISS store; top3 rules guide LLM object/room/size/functional-group planning. A VLM reads coordinate-grid top-down views, placing groups sequentially after optimizing earlier groups. Support surfaces define parents/levels: predict XY/yaw, then derive Z from parent and object dimensions. SBERT top60 assets are reranked by CLIP and size. Accumulate same-level planar, cross-level vertical and rotational constraint forces; Euler updates poses. Push sideways to escape planar deadlock or shrink Z for vertical deadlock. Stop at a net-force residual threshold or iteration limit. Add/delete/move edits trigger optimization. After retrieval,actual asset dimensions replace predicted sizes before support-hierarchy optimization. Deadlock detection requires cumulative window movement>D1 with net start-to-end movement<D2;planar escape applies a perpendicular push and vertical escape directly shrinks Z. Preserve adjusted dimensions together with requested sizes.

### Experimental protocol

SceneEval-100 supplies100 text scenes/10 room types/3 difficulties. Methods share GPT-4o and 3D-FUTURE/Objaverse assets. LayoutVLM receives this method’s object list and text, sharing retrieval conditions. GPT-5 rates SP0–100; LONG-CLIP-L measures image/text agreement. Editing:10 scenes/30 instructions;5 simple scenes with<5 objects and5 complex scenes with>7 objects; add/delete/move per scene. 15 participants rate10 scenes per method on a7-point scale; preserve reported means±dispersion, with participants and scenes as different repetition units. Complete hardware/API/token budgets, seeds and end-to-end timing boundaries are unspecified. Time rule/asset retrieval,VLM group generation and the Euler solver separately. Common SceneEval generation uses GPT-4o,while GPT-5 is the evaluator;retain the independent human7-point endpoint. Keep Table4 fixed-object-list retrieval experiments separate from Table1 full generation.

### Data and split units

SceneEval-100 provides indoor text descriptions/constraints; 3D-FUTURE and Objaverse supply retrieved assets. Outputs are new layouts/renderings with object IDs, positions, yaw, scale and support relations. The100 evaluation scenes,30 edit prompts and15 participants are distinct units. No new layout-generating network is trained: pretrained LLMs/VLMs use rule/asset retrieval. Fix rule coverage, asset-family near-duplicates and benchmark overlap with the retrieval corpus. The paper cites original resources; complete rule/asset subsets, version dates and license/access conditions require source-specific checks.

### Metrics

CNT/ATR measure object count/attributes; OOR/OAR measure object-object/architecture relations, percentages higher better. COLob/COLsc are object/scene collision percentages, lower better; SUP/NAV/ACC measure support/navigation/accessibility, higher better; OOB measures bounds violations, lower better. Report SP, CLIPsim and generation seconds separately. Eq10 sums per-object norms of net forces/torques; a small residual can include cancellation between opposing constraints, separate from individual constraint satisfaction. Support/collision proxies and VLM semantics have different endpoints from dynamics/robot closed loops. The Euler static force/torque residual sums constraint forces within each object before taking a norm. Report collision,boundary and support violations independently to test opposing-force cancellation. Record edit-completion latency by operation and object-density distribution.

### Results and ablations

HOG OOR43.09%/OAR75.74% versus LayoutVLM38.09%/61.99%; COLob5.28%/COLsc16.00% versus29.44%/55.00%, time70.44s versus321.47s. ATR60.01% trails LayoutVLM61.79%; OOB2.45% exceeds Holodeck0.34%; NAV97.15% trails LayoutGPT99.52%. Removing HierOpt yields collision36.46%/65.00%; replacing it with GradOpt gives11.64%/28.00% and147.93s, illustrating optimizer tradeoffs. Human plausibility5.33±0.88/semantic alignment5.75±0.87. Complex add23.93±6.15s versus simple18.39±1.38s: edit latency varies with operation/object count. Table4 CNT/ATR for CLIP,CLIP+SBERT and CLIP+SBERT+SIZE is75.34/63.05,76.30/61.13 and77.86/64.21;retain table scopes separately from main-table77.84/60.01. Move simple/complex latency is15.64±1.55/16.35±3.58s,and Delete15.55±1.14/18.99±11.56s;keep the Add values separate.

### Conditions and limitations

Assess net-force balance separately from individual constraints, retaining the16% collision-scene residual. Parent support and projected bounding boxes simplify contact geometry/stability. Shrinking Z during vertical deadlock changes intended dimensions: evaluate geometric fidelity and constraint completion together. Giving LayoutVLM the same object list affects retrieval/layout attribution; ATR/navigation/bounds show tradeoffs. Editing covers10 scenes and subjective evaluation15 participants; report scene/participant repetitions and dispersion meaning. Generation70.44s and complex-add23.93s have separate frame-rate requirements. Split API, retrieval, rendering and optimization costs; test new asset families, rooms and rules.

## GaussianZoom: Progressive Zoom-in Generative 3D Gaussian Splatting with Geometric and Semantic Guidance

Primary metadata authors: Shi, Jiale; Hu, Jiarui; Yang, Zesong; Luan, Kaixuan; Bao, Hujun; Cui, Zhaopeng

Read-version authors: Shi, Jiale; Hu, Jiarui; Yang, Zesong; Luan, Kaixuan; Bao, Hujun; Cui, Zhaoepng

CVPR 2026 conference body, 10 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.pdf)

### Method

Build initial geometry/depth from posed LR images with RaDe-GS; replace DLoRAL optical-flow feature warping with depth reprojection. A VLM reads coarse/zoomed views for material/texture prompts conditioning multi-view SR. Add finer Gaussians at each level while freezing old layers. Store creation scale ψ=d/f and modulate opacity with Eq9 max(0,1−|log_s(ψ′/ψ)|). Combine generated HR supervision, bicubic-downsampled LR observations and geometric regularization. Persistent3D Gaussians carry generated detail; evaluate cross-scale transitions separately from source-scene geometric truth.

### Experimental protocol

Mip-NeRF360 images are about3000×4000: LR1/8→HR1/2; Tanks&Temples1/4→1, both4×. Hold out every8th frame. The64× ROI intersects camera frustums, with focal1→64 trajectories. Initialize RaDe-GS for30K iterations; use DLoRAL SR and Chain-of-Zoom-tuned Qwen-VL-2.5-3B-Instruct prompts. Each step uses s=4, HR/LR/geometry loss weights0.6/0.4/0.05 on one RTX4090. SuperGaussian substitutes BasicVSR for VideoGigaGAN; fix this alternative configuration. SRGS/Sequence Matters follow their implementations to make SR images then train GS. Complete timings/memory/per-level iterations/VLM-call budgets are unspecified.

### Data and split units

Mip-NeRF360 and Tanks&Temples supply real multi-view images/cameras and downsampled reference targets. Fix input/supervision resolutions and held-out viewpoints separately. Correlated frames and same-scene repetitions differ from independent scenes; complete scene counts and per-level ROI-image counts are unspecified. Reference HR exists at4×; generated16/32/64× details have no matching GT, within the frustum-intersection domain. Original dataset license/access/version conditions apply independently. The paper and [author project](https://zju3dv.github.io/GaussianZoom/) provide method entry points; layered Gaussians and pretrained SR/VLM versions/rights are separate resources.

### Metrics

At4×, report PSNR/SSIM higher better and LPIPS/FID lower better; FID compares rendered/GT feature distributions. At16/32/64×, CLIPIQA/MUSIQ higher and NIQE lower measure no-reference perceptual quality, separately from authentic high-frequency geometry/material recovery. SR-sequence FVD lower is a temporal/cross-view distribution proxy, separate from geometric correspondence/occlusion error. For LoD checks, fix ψ=d/f,s=4, creation/rendering cameras and cross-layer opacity composition. Eq9 symmetrically attenuates log-ratio distance: a primitive peaks at ratio1 and has 0 weight at 4 and1/4.

### Results and ablations

At4× Mip, PSNR27.16/SSIM0.781/LPIPS0.261/FID19.38 versus Sequence Matters26.95/0.771/0.276/26.64; Tanks23.40/0.812/0.265/14.91 versus23.39/0.806/0.270/15.92. At64×, CLIPIQA0.436/MUSIQ42.21/NIQE5.53 versus SRGS0.346/17.27/15.54. Full FVD is Mip107.99/Tanks79.98, versus168.36/180.45 without depth warping. VLM/LoD ablations visually compare semantic/cross-scale changes. Extreme zoom has no GT;1024× still yields semantically weak textures.

### Conditions and limitations

Errors in LR geometry propagate through warping and generated supervision; evaluate depth consistency, perceptual sharpness and authenticity separately. Extreme details reflect VLM/generator priors, with extrapolation bounded by frustum intersections. For LoD comparisons, fix creation/rendering cameras and cross-layer opacity composition. In a conditional example with distance d held constant and rendering focal length2 times the creation focal length, ψ′/ψ=1/2; at s=4, Eq9 gives that primitive weight1/2. Attribute the symmetric window's per-primitive weight, prose scale-direction descriptions and actual cross-layer priorities separately, then test trajectories, depth boundaries and occlusion. Report added Gaussian counts, frozen layers, SR/VLM and per-level reconstruction costs end to end, retaining the specific substituted SuperGaussian backbone configuration.

## Extend3D: Town-Scale 3D Generation

Primary metadata authors: Yoon, Seungwoo; Kim, Jinmo; Park, Jaesik

Read-version authors: Seungwoo Yoon; Jinmo Kim; Jaesik Park

CVPR 2026 conference body, 10 pages;first preprint and observed arXiv 2603.29387v1 dated 2026-03-31;exact release/publication day of the read formal PDF unspecified,CVPR record month2026-06.Metadata and natural first-page bylines are stored separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/SNU-VGILab/Extend3D)

### Method

Expand TRELLIS sparse structure/SLAT by factors a/b along x/y. Sliding windows at stride N/d or M/d yield overlapping patches; inverse-map local velocities and average per location, with dilated sampling in the structure stage. Voxelize a MoGe-2 single-image point cloud for initialization and iteratively complete gaps with under-noised SDEdit where t_noise<t_start. At each ODE step, Adam optimizes predicted velocity: a negative-log-sigmoid structure loss preserves occupancy at prior points; SLAT uses full-scene GS rendering with LPIPS−SSIM against the input image. Shared global feedback couples patches. Pretrained weights stay fixed while each input requires iterative generation/optimization. Equation10 mixes encoded occupancy with noise at t_noise,labels it t_start and integrates from there;t_noise<t_start changes the relation between noise amplitude and solver time. Equation11 gives positive occupancy signals only at observed prior locations;L_SLAT uses LPIPS-SSIM in the input camera,with a global render coupling patches.

### Experimental protocol

Main setting a=b=2, division d=4. Render100 wide-scene images back to the input view with estimated cameras for RGB; use45 UrbanScene3D image/GT-mesh pairs for geometry. 10 participants compare14 images/scenes on geometry, faithfulness, appearance and completeness. SynCity uses text; the comparison first converts keywords to images with ChatGPT before Extend3D, adding an upstream conditioning stage. Separate d=2/4/8 and initialization/SS/SLAT ablations. Under-noising uses n_iter=1 without optimization:0.6/0.8 versus equal-noise0.6/0.6,0.8/0.8 and over-noise0.8/0.6. Complete hardware/iteration/time budgets are unspecified in the main body; training-free does not quantify cost. Increasing d reduces stride and increases repeated overlap computation. Under the main uniform sliding-window rule with a=b=2,each axis has(2-1)d+1 positions,so d2/4/8 yields9/25/81 patch pairs,excluding the separate dilated branch or data-dependent empty-patch handling. These are logical patch counts derived from the stated sampling rule;measure actual throughput separately.

### Data and split units

The100 wide-scene images combine synthetic/real sources;45 UrbanScene3D images with GT meshes assess geometry separately. The14 human-evaluation scenes and10 participants are hierarchical units. Input is a single image plus MoGe-2 geometry; output is wide-scene structure/SLAT and renderable3D. Point priors cover visible surfaces; generative priors complete occlusions. Training-free freezes TRELLIS; distinguish its pretraining data and evaluation near-duplicates. Overlap/splits between100 images and45 pairs, asset families and exact versions are incompletely specified. Original images, UrbanScene3D and pretrained models retain separate license/access conditions.

### Metrics

Input-view LPIPS lower/SSIM/PSNR higher measure conditioning-image reconstruction, separately from unseen-camera quality. Geometry uses CD lower/F-score@0.05 higher with matched GT alignment/normalization units. Main text incompletely specifies physical units for0.05 and point sampling/alignment: fix these for comparisons. Human preference reports four win-rate percentages, with50% interpreted as a tie. CLIP/HPSv3 higher measure text/appearance; Intra-LPIPS lower measures within-scene patch distances, separately from exact geometry. The36× latent extension concerns representational extent; measure physical coverage with calibrated scale.

### Results and ablations

Main LPIPS0.240/SSIM0.611/PSNR20.4, CD0.0086/F0.694; SS-only0.400/0.333/13.8,0.0078/0.708: SLAT improves images while geometry degrades. For d=2/4/8, CD0.0088/0.0086/0.0079 and F0.692/0.694/0.699, with separate costs. Under-noise0.6/0.8 yields CD0.0078/F0.680 versus equal-noise0.6/0.6 at0.0081/0.657. Geometry preference versus TRELLIS is a50.0% tie; faithfulness66.4%/appearance67.1%/completeness62.1%. SynCity CLIP0.251→0.276/HPS3.254→3.519/IntraLPIPS0.631→0.571 include upstream image-conditioning differences. Table5 patch-flow-only→initialization→SS→SLAT gives CD0.0348/0.0083/0.0078/0.0086 and F0.261/0.693/0.708/0.694. Full d2/4/8 LPIPS is0.251/0.240/0.237 and PSNR19.8/20.4/20.5;compare these with patch budgets.

### Conditions and limitations

The structure prior preserves positive observed occupancy; negative space/thickness rely on the generator. Monocular scale and projection alignment affect patch correspondence. Input-view rendering can improve texture while reducing GT geometry scores: report visible/occluded regions and unseen views separately. Under-noising is an empirical completion strategy with remaining holes; street-view vanishing points cause x/y scale imbalance. SLAT optimization uses substantial memory. Frozen pretrained weights still require SDEdit/per-step Adam and potentially ChatGPT image generation; report full budgets by scene area, patch/overlap and solver steps. Physical coverage still depends on monocular depth/camera scale;keep36× representational extension separate from main a=b=2. Patch counts alone do not determine wall-clock time or memory;separate SS/SLAT,sparse occupancy and per-step Adam iterations.

## Pano3DComposer: Feed-Forward Compositional 3D Scene Generation from Single Panoramic Image

Primary metadata authors: Qiu, Zidian; Wu, Ancong

Read-version authors: Zidian Qiu; Ancong Wu

CVPR 2026 conference body, 10 pages;first preprint and observed arXiv 2603.05908v1 dated 2026-03-06;exact release/publication day of the read formal PDF unspecified,CVPR record month2026-06.Metadata and natural first-page bylines are stored separately. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.pdf) · [Code](https://github.com/qiuzidian/Pano3DComposer)

### Method

Project panorama masks into perspective crops to reduce local ERP distortion. TRELLIS generates canonical objects by default, optionally Amodal3R for severe occlusion. Alignment-VGGT takes the target crop, generated multi-view renderings and known K/local cameras, predicting rotation/translation/anisotropic scale and composing relative-pose chains into object-to-world transforms. Offline fitting uses bidirectional CD to GT meshes or partial GT-RGBD-point-to-generated CD plus masks for pseudo-geometry supervision. Train with sign-aligned quaternion L1, translation/scale, mask and CD losses. Inpaint backgrounds with LaMa/DiT360 and reconstruct Flash3D-style GS with Depth-Anywhere, then compose assets. C2F rerenders and predicts rigid increments while fixing scale. Equations8/10 use squared Euclidean CD;the directed GT-depth-point-to-generated-shape term constrains visible surfaces. Mesh transforms update vertices,while Gaussians also transform covariances with rotation/anisotropic scale. Store geometric deformation separately from rigid pose.

### Experimental protocol

About30K rooms/1,200 held out from3D-FRONT and Structured3D: mesh versus GT-depth/mask supervision; real panoramas are mainly qualitative. Freeze DINOv2/VGGT frame attention, batch1,lr1e-4 cosine; CD/PGD/mask weights0.1/1.0/0.1. Alignment uses2 days on one4090; C2F totals4 GPU-days. Adapt SceneGen with8×4090×7 days. C2F stops within5 steps when CD improvement to estimated-panorama-depth points is<0.001. Each step avoids gradient optimization but still rerenders/runs a predictor. Text tasks first generate panoramas with Diffusion360; account for that upstream stage. The pinned selected release defaults to amodal3r,first-pair pose fusion,upright/refine True,maxsteps5/minimprovement1e-3,physics False and seed42;target depth samples are capped at10000 points. Local rendered views precede world crops in depth-conditioned OmniVGGT. Keep c2w/normalized K/ray-length-to-z-depth interfaces separate from the paper w2c equations.

### Data and split units

3D-FRONT supplies rooms/GT meshes and Structured3D photorealistic panoramas/GT depth. Pseudo-geometry first fits the generated shape, addressing mismatched GT-object poses. Count rooms, objects, rendered views and test panoramas separately; asset-family/near-duplicate isolation beyond room holdout, real-image counts and all version dates are incomplete. The paper’s30K/1,200 protocol differs from release-README lists of6,240 training/200 test scenes. Preserve both records. Original datasets, generators and background models have separate license/access conditions; the [author project](https://qiuzidian.github.io/pano3dcomposer-page/) provides the method entry. The paper approximately30000 rooms/1200 holdouts and release README6240 training scenes/200 test scenes need scene→room→panorama/object ID mapping and separate Structured3D provenance. Count rooms and scenes separately and preserve source IDs for their mapping.

### Metrics

CD-S/CD-O lower measure scenes/objects; F-Score-S/O and IoU-B higher measure point coverage and bounding-box overlap. Complete F thresholds, point counts and normalization scales are unspecified in the main text: match them across papers. GT-mesh bidirectional CD, partial-GT-depth-to-generated CD and estimated-depth stopping CD use different information. Separate C2F fixed-scale pose refinement from true geometry gains; report seconds per object/step and full background/generation/alignment/refinement costs. The fixed refiner rejects a candidate and stops when its CD≥best;it accepts a positive improvement below threshold before stopping,with scale fixed. Upright removes pitch/roll while preserving yaw. Optional physics translations can change CD again;returned best_cd precedes contact resolution while stages separately store post-physics CD,so identify the residual stage.

### Results and ablations

Main3D-FRONT: CD-S0.0787/CD-O0.0765/FS-S0.6923/IoU-B0.5679,20s; C2F0.0784/0.0762/0.6930/0.5699,24s. GT pseudo-geometry oracle CD-S0.0119/IoU0.8141 is a separate upper bound. Background inpainting0.02s/GS0.16s; generation about4s/alignment0.36s per object; refinement0.18s per step. Within Table3, CD-S changes from CD-only0.8688 to+PGD0.1266 to+mask0.1120; no-camera0.1850. Keep these ablation runs separate from main-table0.0787.

### Conditions and limitations

Pseudo-geometry training requires GT meshes/depth and offline fitting; isolate supervision, generated assets and pretraining overlap. Partial directed CD weakly constrains hidden backsides. C2F monitors estimated-depth residuals, separately from true pose/size correctness.20s depends on object count, generator and background branch. Real-panorama/text results are mainly visual, without complete collision/dynamics/robot-task protocols. Release multi-panorama, Amodal3R/OmniVGGT/DepthAnything3 defaults and upright interfaces differ from the paper’s single-panorama TRELLIS/Alignment-VGGT/Depth-Anywhere profile; compare versions explicitly. Map checkpoints,configuration and splits separately for the paper single-panorama TRELLIS/Alignment-VGGT/Depth-Anywhere profile and selected release depth-conditioned OmniVGGT/DA3,upright,multi-panorama and optional contacts. Evaluate supervision fitting,observable depth residuals and true geometry/placement separately.

## SceneMaker: Open-set 3D Scene Generation with Decoupled De-occlusion and Pose Estimation Model

Primary metadata authors: Shi, Yukai; Li, Weiyu; Wang, Zihao; Li, Hongyang; Chen, Xingyu; Tan, Ping; Zhang, Lei

Read-version authors: Yukai Shi; Weiyu Li; Zihao Wang; Hongyang Li; Xingyu Chen; Ping Tan; Lei Zhang

CVPR 2026 conference body, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.pdf) · [Code](https://github.com/IDEA-Research/SceneMaker)

### Method

Grounded-SAM supplies masks and MoGe unprojects scene/object points. Fine-tune Flux Kontext with10K de-occlusion triplets; feed completed images to Step1X-3D. Pose flow matching denoises R/T/S from Gaussian noise:6D rotation, separate rotation/translation/size encoders plus geometry make 4 tokens per object. Local self-attention acts within objects and global self-attention across them. Rotation cross-attends canonical crops/normalized points; translation/size attend scene images/points. Freeze3D VAE, DINOv2 and point encoders; train pose MLPs/DiT.

### Experimental protocol

De-occlusion:10K masked-image/text/target triplets,1K validation images across>500 classes. GPT captions/FLUX targets plus cutout/right-angle/brush masks simulate occlusion. Merge MIDI3D/InstPIFu indoor data by roomID into20K scenes,1K held out; train pose from scratch for25K steps. Mix200K open scenes for40K steps and hold out1K open tests. Training scenes contain2–5 objects;6/9-object generalization is visual. Pose-attention ablations use GT meshes to isolate geometry error; Complete points is an additional-observation upper bound. Complete GPU-hours/seeds/geometry point counts/thresholds are unspecified. Table3 compares25K-step indoor training and40K-step mixed training as distinct profiles. Preserve room/scene/asset IDs,actual updates and sampling proportions by domain before separately testing data coverage and training budgets. Table5 GT meshes and complete points define separate input conditions;compare each with the final predicted-geometry pipeline.

### Data and split units

Curate90K Objaverse assets into200K scenes/8M images: filter transparent materials, missing BSDF/albedo and flat/dark albedos; use Polyhaven environments/textured floors and random object rotations. Assets, scenes and images are distinct units; scene holdouts alone do not eliminate asset-family/generator leakage. MIDI1K, severe-occlusion indoor1K and open1K tests are different groups; real images are mainly qualitative. The author [data entry](https://huggingface.co/datasets/LightillusionsLab/SceneMaker) and paper provide resources. Dataset version dates, licenses/original-asset access and exact splits are source-specific; keep release counts separate from paper training counts. Track90K assets,200K scenes and8M images separately. An asset may recur across scenes and views;inspect test splits by asset family and source room. Map the formal20K indoor/1K test and200K open-set/1K test populations to actual loader indices,object lists and renderer versions,retaining valid counts,filtered samples and failure denominators.

### Metrics

De-occlusion PSNR/SSIM use synthetic targets; CLIP uses class labels. Separate object-generation CD/F-Score/VolumeIoU from scene CD-S/FS-S, object CD-O/FS-O and bounding-box IoU-B. GT meshes in pose ablations differ from final predicted geometry; Complete points supplies extra geometry. Fix thresholds, normalization and point budgets. CD distances, F coverage and box overlap can move in different directions: group by indoor/open domain and occlusion. Pose IoU has a separate endpoint from collision/settling or downstream task success, which are unevaluated here.

### Results and ablations

De-occlusion PSNR15.03/SSIM0.7566 versus Flux Kontext13.91/0.7309; object CD0.0409/FS0.7454 versus Amodal3R0.0443/0.7124. MIDI scene CD0.051/FS0.5642/IoU0.671 versus MIDI0.080/0.5019/0.518. Open-data mixing improves open CD0.1538→0.0285 while indoor CD0.0381→0.0470/FS0.6840→0.6312 regress. GT-mesh pose ablation full CD0.0242/IoU0.7555; no-LSA CD0.0293 is worse while IoU0.7733 improves; no-LCA0.0274/0.7882 also trades off metrics. Complete points CD0.0064/IoU0.8550 uses extra information. In Table3,indoor CD-S changes.0381→.0470,an increase of.0089;FS-S falls.6840→.6312 by.0528;open CD-S improves.1538→.0285 by.1253. Indoor CD-O.0681→.0885 and FS-O.6160→.6812 move differently,so retain object-level endpoints. Table5 no-LSA/no-LCA IoU-B.7733/.7882 both exceed full.7555 while their CD-S is worse.

### Conditions and limitations

De-occlusion/single-image3D completion learn plausible priors; hidden true geometry requires separate observations. Report indoor regressions alongside open-domain gains. Pose normalization, estimated depth and mask errors propagate into layout. Quantitative dense-scene tests are needed beyond2–5 training objects. Separate GT-mesh/complete-point upper bounds from final pipelines, retaining local-attention IoU exceptions. The author release declares Flux Kontext+Step1X-3D upstream components; selected pose YAML uses16 layers/50 steps/sep_both. Preserve this version separately from the24-layer body diagram and experimental generator configuration. Complete end-to-end time/memory/model-call budgets remain unspecified. Retain the formal24-layer diagram separately from the pinned release’s16-layer,50-step,sep_both configuration;map attention dispatch and actual checkpoints before interpreting ablations. Release de-occlusion/geometry backends and depth/mask errors also change final scenes;evaluate input preservation,collision/support and task success together.

## MajutsuCity: Language-driven Aesthetic-adaptive City Generation with Controllable 3D Assets and Layouts

Primary metadata authors: Huang, Zilong; He, Jun; Huang, Xiaobin; Xiong, Ziyi; Luo, Yang; Ye, Junyan; Li, Weijia; Chen, Yiping; Han, Ting

Read-version authors: Zilong Huang; Jun He; Xiaobin Huang; Ziyi Xiong; Yang Luo; Junyan Ye; Weijia Li; Yiping Chen; Ting Han

CVPR 2026 conference body, 11 pages;first/observed arxiv2511.20415v1 2025-11-25 is a version record;the exact release day of the read formal CVF body is unspecified. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.pdf) · [Code](https://github.com/LongHZ140516/MajutsuCity)

### Method

An LLM structures Layout/Assets/Materials/Skymap specifications. SD2.1+LongCLIP generates semantic layouts; layout-conditioned ControlNet predicts heights. Extrude building footprints with heights for coarse geometry, then use isometric renders with image editing/VLM calibration, or optional point-cloud/reference-image conditioning, to generate independent3D assets. Fine-tune Qwen-Image for materials/skyboxes. Organize ground/road/water/vegetation into4 planar layers; place trees with Poisson sampling and roadside objects with distance transforms, mapping buildings through similarity transforms. MajutsuAgent designs5 atomic edit/add/delete/move/replace operations, assessed separately from geometric/traffic constraints. The supplied instance helper records building metadata using connectivity2 components,external contours,minAreaRect and mean height within each mask,then exports rectangular polygons in pixel coordinates. Compare this metadata interface separately with original footprints,courtyards/thin structures and generated meshes;the enclosing rectangle has a distinct scope from the full building boundary.

### Experimental protocol

Layout/height512×512; AdamW lr1e-5,4 A100 GPUs/100 epochs/global batch128. Both stages use DDIM50 steps/CFG9.0; generation uses one A800. Case-study3D assets all use Hunyuan3D; other generators construct the asset dataset, a separate condition. Layout FID/KID/IS compare InfiniteGAN/CityDreamer/CityCraft. Scene comparisons against CityDreamer/GaussianCity/UrbanWorld/CityCraft use GPT-5 and20 people for SVC/SRC/MTF/LA. AQS uses1–10 absolute ratings; RDR uses at least10 pairwise comparisons per image followed by TrueSkill. Complete test counts/splits, stage calls/latency/memory and evaluator uncertainty are unspecified. The pinned release configuration uses an Omni shape backend,50 surface points,seed42 and at most3 VLM attempts;CLI VLM review requires explicit enablement. The supplied wrapper forwards the enable flag and attempt count downstream,and cache/skip-existing versus overwrite changes the executed stages. Save each building’s inputs,switches,reuse state and retry/failure denominators before comparing total costs.

### Data and split units

OSM supplies13,300 layout/height samples with5 semantic classes and GPT-5-mini captions across multiple continents. Split near-duplicates by region/city. 10 building styles×20 types×5 commercial systems yield1,000 generated3D assets, distinct from layout samples or real-building counts. Another2,300 PBR sets/1,000 HDR skyboxes come from sources including AmbientCG/PolyHaven with text metadata. The paper assigns a CC0 framework to materials and source-specific terms to generated buildings; these are separate rights records. The author [data entry](https://huggingface.co/datasets/SereinH/MajutsuDataset) provides a collection path. Exact version dates, full splits and asset-level terms remain source-specific.

### Metrics

FID/KID lower and IS higher evaluate2D layout distributions; test condition satisfaction/road connectivity separately. Scene SVC measures structural/view consistency, SRC richness/complexity, MTF material/texture fidelity and LA lighting/atmosphere through multi-view render ratings. AQS1–10 and TrueSkill RDR have different scales. GPT/users, people/images/pairwise comparisons are distinct repetition units; aggregate repeated image judgments by image/scene. Render preferences and VLM shape calibration have separate endpoints from point/mesh GT errors, collision, navigation and engineering constraints.

### Results and ablations

Layout FID22.7/KID0.013/IS3.14 versus CityCraft28.4/0.016/3.11. Ablations: short prompts35.7/0.025/3.08; detailed spatial text28.0/0.023/3.07; adding LongCLIP22.7/0.013/3.14. IS is nonmonotonic between the first two. SVC AQS GPT8.56/user8.35 and RDR34.13/26.76; LA AQS6.67/7.67 and RDR32.68/25.78, different scales. GaussianCity versus UrbanWorld GPT SVC AQS6.73 versus6.17 reverses under RDR23.56 versus25.31, showing protocol-sensitive ranking; the proposed method leads within both protocols. Formal Table2 gives GaussianCity SVC AQS GPT6.73/user7.63 and UrbanWorld6.17/7.16;their RDR values are23.56/20.40 and25.31/23.89. Preserve the SVC/SRC columns,GPT/user judges and AQS/RDR scales as separate axes when comparing endpoint-specific rankings.

### Conditions and limitations

Layout/height and shape conditions constrain generation; VLM calibration thresholds/loops require separate comparison with true geometric deviation. Similarity placement and planar roads do not establish complex terrain/traffic topology. Test combined generator/material/API costs, long edit-sequence stability and constraint success under matched conditions. AQS/RDR describe render ratings with retained ranking reversals; specify image repetitions and region/asset leakage controls. Distinguish author LongCLIP/ControlNet/pipeline-wrapper scope from upstream generators and separate editing-agent interfaces. Record the paper’s case-study Hunyuan3D/optional point-cloud strategy separately from the release Omni+2.1 Paint/50-point profile;the image-only compatibility path and optional review also affect observation and compute budgets. The LongCLIP wrapper keeps its768→1024 projection trainable while freezing the encoder;map this implementation interface to the actual training checkpoint and data split.

## Yo'City: Personalized and Boundless 3D Realistic City Scene Generation via Self-Critic Expansion

Primary metadata authors: Lu, Keyang; Zhou, Sifan; Xu, Hongbin; Xu, Gang; Yang, Zhifei; Wang, Yikai; Xiao, Zhen; Long, Jieyi; Li, Ming

Read-version authors: Keyang Lu; Sifan Zhou; Hongbin Xu; Gang Xu; Zhifei Yang; Yikai Wang; Zhen Xiao; Jieyi Long; Ming Li

CVPR 2026 conference body, 12 pages;first/observed arxiv2511.18734v1 2025-11-24 is a version record;the exact release day of the read formal CVF body is unspecified. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.pdf)

### Method

A Global Planner sets city size/functional districts; GPT-4o-mini distills a Wikipedia urban-structure RAG corpus. A Local Designer jointly refines district-grid descriptions. Generate grids in parallel as isometric images with a shared platform; edit away the platform/refine appearance, apply VLM produce–refine–evaluate feedback, convert to Hunyuan3D assets and assemble roads/ground. Expansion uses VLM new-grid descriptions and qualitative-distance scene graphs. BFS supplies finite feasible positions X; minimize signed-weighted Euclidean distance plus negative SentenceBERT neighboring-grid similarity over X. Positive weights pull, negative weights repel and λ weights semantics. The finite argmin has a specified candidate domain. Eq2 sums neighboring embedding similarities,so semantic-reward magnitude changes with neighborhood size. Fix BFS candidate boundaries,grid spacing,the definition of N(x) andλ,then compare distance,semantic and hard-constraint success separately before interpreting the new grid’s position.

### Experimental protocol

100 city prompts:30% human/70% GPT-4o. GPT-4o plans, GPT-Image-1 edits and Hunyuan3D API generates3D. Compare TRELLIS/Hunyuan3D/CityCraft/SynCity using identical prompts and VQAScore. GPT-5 and10 people compare5 visual dimensions pairwise, repeating each comparison2 times. Hierarchical/single-stage planning ablations share a one-shot example. Quantitative expansion uses5 cities×4 tasks, evaluating each step against the global city prompt; longer examples are qualitative. Complete API charges/generation/retry counts, end-to-end latency, scene/judge sampling and error bars are unspecified. Figure5 has5 city sequences,each with step0 and4 expansions:20 added steps and25 city-state score positions. Preserve within-city dependence and aggregate by city. Record produce/refine/evaluate calls,termination rules and parallelism separately from subsequent sequential expansion,and report complete source-to-city time and cost.

### Data and split units

Evaluate100 city prompts and generated city/grid collections, with Wikipedia as reference planning knowledge. Prompts, cities, districts, grids, views and judgments are distinct units. Human/GPT prompts span styles/functions, separately from real-city reconstruction GT. Maps are absent as inputs; generator pretraining, Wikipedia and reference-city overlap can affect generalization. No new task-specific training split is defined. API versions, Wikipedia snapshots, scene/view counts, raw expansion-task lists and resource-license details are incomplete. Fix prompt/asset families and regional conditions for comparison.

### Metrics

VQAScore measures city-prompt/render semantics. Geometric Fidelity/Texture Clarity/Layout Coherence/Scene Coverage/Overall Realism are GPT-5/human pairwise visual-preference dimensions: percentage win rates are separate from true mesh errors. Grid Alignment uses VQA with a city query; Aesthetic uses a10-point predictor. Keep scales separate. Expansion VQA coefficient of variation describes relative fluctuation in finite sequences; report means, worst steps and failure proportions alongside it. A stable global score differs from new-grid constraint satisfaction, road connectivity and collision. CV=standard deviation/mean is unchanged when the same scores are reordered. Also report first-to-last change,worst steps,new-grid instruction completion and road/boundary constraints. Map the precise across-city/step aggregation of3.34% to the raw score table;global-city VQA and local expansion tasks use different queries.

### Results and ablations

City VQA0.7151 versus SynCity0.6975. Overall Realism versus SynCity wins88.00% human/84.50% GPT, separate judges. Grid Alignment0.6927/Aesthetic5.52 versus0.6572/4.95. With the same one-shot example, hierarchical VQA0.7151 versus single-stage0.7034; GPT Layout wins73.00%/Overall75.50%. Expansion over5 cities×4 steps has VQA coefficient of variation3.34%, under this sample/protocol; preserve city grouping and worst-step analysis. Table2 grid Alignment gains.6927−.6572=.0355 and Aesthetic gains5.52−4.95=.57,retaining their distinct scales. Against SynCity,Table1 Layout Coherence win rates are GPT86.00%/human89.50%,Scene Coverage82.00%/84.50%,and Overall84.50%/88.00%;record these endpoints separately.

### Conditions and limitations

Finite BFS candidates define the signed-distance argmin: boundaries, grid spacing, relationship weights and λ affect placement. Semantic similarity is a contextual proxy with separate functional-adjacency/pollution-separation requirements. VLM feedback inspects renders; generated assets need independent geometry/collision/traversability tests.100 prompts/5 cities×4 steps, API versions and correlated repeated judgments limit generalization. Sustained growth requires cumulative drift, local failures/resource growth and full-budget measurements. Time parallel-grid generation separately from sequential expansion, image editing and3D conversion. Initial parallel-grid generation and interactive sequential expansion have different dependency structures. Evaluate long sequences by added grids,changes to existing assets,road connectivity and retry growth separately. Render-based self-critique supplies visible-quality feedback;hidden structure and actual navigation can be measured through geometry checks or task execution.

## WonderZoom: Multi-Scale 3D World Generation

Primary metadata authors: Cao, Jin; Yu, Hong-Xing; Wu, Jiajun

Read-version authors: Jin Cao; Hong-Xing Yu; Jiajun Wu

CVPR 2026 conference body, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/jin-cao-tma/WonderZoom)

### Method

Reconstruct E0 from the input; users specify zoom cameras/prompts. Chain-of-Zoom refines coarse renders, then editing inserts new structure. Fine-tune MoGe on valid existing-depth masks, align SAM segments and isolate new objects with Grounded-SAM. Gen3C synthesizes neighboring views; GeometryCrafter estimates video depth. Append pixel-aligned surfels with native scale=d/√(fx fy), modulating opacity by parent/native/child log interpolation. Freeze old surfels; optimize new opacity/rotation/scale while fixing position/color/native scale, using Adam and photometric loss0.8L1+0.2D-SSIM. Eq4 gives unit-sum modulation weights for aligned adjacent scales. For two alpha-composited layers at one pixel,with unit kernels and no other surfels,transmittance is T=(1−o_aα_a)(1−o_bα_b). At o_a=o_b=1 and α_a=α_b=.5,T=.25,while a single-layer endpoint gives T=0. This is a conditional compositing example;test continuous weights separately from constant transmittance/color.

### Experimental protocol

8 source images:6 real/2 synthetic;4 new scales each yield32 new scenes. E0–E4 belong to the same hierarchy. Fix camera paths/prompts across methods. Evaluate each new scene at9 sudoku-like novel views for CLIP/perceptual quality;200 2AFC results cover zoom accuracy/visual quality/prompt match, separately from independent scenes or participant counts. Use official WonderWorld/HunyuanWorld/Gen3C/Voyager implementations, with distinct3D/video output interfaces. Complete generation hardware, depth-tuning/new-layer iterations, calls and worst-case multi-scale budgets are unspecified; generation seconds and rendering FPS are different stages. Fix renderer filter_scale,weight cutoffs and focal masks,then measure opacity,color,depth and active primitive counts across scale boundaries. Preserved old surfels,depth-estimator fine-tuning,new-surfel optimization and auxiliary-view generation have separate costs. The browser viewer and native scale-aware renderer use different implementations;keep demo FPS separate from paper Table3.

### Data and split units

8 source images span fields/cities/forests/underwater; sunflower/coral are synthetic and the rest publicly available real images.32 counts generated finer-scale states;9 views repeatedly observe each state. Aggregate by source/hierarchy/view. Prompts may insert objects absent at coarser scales; authentic fine-scale GT is unavailable. Initial scenes, prompt families, camera paths and generator/pretraining overlap affect comparisons. Source-image licenses, released scenes and upstream model versions/conditions are separate. The paper and [author project](https://wonderzoom.github.io/) provide entries. Small examples and long-term stability at arbitrary scale counts need different tests. The32 added-scale states×9 views specify288 scene-view positions;aggregate by8 original source hierarchies and list valid positions and failures separately. Map the200 2AFC results to participants,method/criterion assignments and repetitions;percentages such as77.8% do not determine unique vote counts.

### Metrics

CS is prompt CLIP; CIQA is CLIP-IQA+; QIQA/QIAA are Q-align quality/aesthetics, with NIQE lower better. These measure render semantics/perception, separately from true geometry/occlusion consistency. Keep2AFC preferences and automatic scores separate. Time is seconds per new-scale scene; FPS/GB measure rendering of a given representation. Eq4 sums adjacent colocated surfel log weights to1. Alpha compositing also depends on base opacity, color and order: complementary weights and constant final pixels are separate properties.

### Results and ablations

CS0.3432/CIQA0.7035/QIQA3.926/NIQE3.695/QIAA2.986 versus WonderWorld0.2687/0.5064/1.081/21.74/1.339. New-scale generation62.1s is slower than WonderWorld9.3s and faster than Gen3C306.7s, preserving pipeline-cost distinctions. Against Gen3C,2AFC favors zoom accuracy77.8%/visual quality83.8%/prompt match96.1%. Without opacity modulation:7.96GB/1.4FPS; full:3.40GB/97.2FPS. Depth-registration/auxiliary-view ablations visually compare distortion/holes, without separate numerical tables. Table3’s7.96→3.40GB change saves4.56GB,a57.29% reduction relative to7.96GB;97.2/1.4 gives a69.43-fold rendering-FPS ratio. Table1’s62.1 seconds measures new-scale generation;compare its corresponding pipeline with9.3 or306.7 seconds separately,and retain independent budgets for native rendering ratios and generation time.

### Conditions and limitations

Generated details reflect priors; coarse-depth errors propagate into fine-tuning/segment alignment. Authentic hidden geometry from single/generated views needs separate observations. Freezing old layers still involves depth tuning/new-surfel optimization;62.1s generation and97.2FPS rendering describe different stages. Log weights summing to1 alone do not establish constant alpha-composited colors/transmittance. Test layer ordering, scale-boundary details and increasing primitive counts.8 sources/4 new scales/32 states with correlated views limit long-horizon inference; report model/view/iteration budgets and memory growth.

## FreeScale: Scaling 3D Scenes via Certainty-Aware Free-View Generation

Primary metadata authors: Jiang, Chenhan; Chen, Yu; Zhang, Qingwen; Song, Jifei; Xu, Songcen; Yeung, Dit-Yan; Deng, Jiankang

Read-version authors: Jiang, Chenhan; Chen, Yu; Zhang, Qingwen; Song, Jifei; Xu, Songcen; Yeung, Dit-Yan; Deng, Jiankang

CVPR 2026 conference body, 11 pages · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.pdf) · [Code](https://github.com/mvp-ai-lab/FreeScale)

### Method

Reconstruct GS from real multi-view images. Accumulate opacity/(Gaussian volume+ε) in a128³ relative voxel grid as certainty. 10 trajectory modes plus anchors/jitter create>2000 candidate cameras; certainty-weighted projection-frustum min/max WIoU defines a view graph for redundancy removal. BRISQUE/black/depth filters and anchor interpolation rectify poses; one-step DIFIX3D enhances images using graph-selected references. Train LVSM with high-to-low-overlap graph curricula or supply quality-decayed pseudo-targets to the same scene’s GS. The task augments view data and reconstruction of existing scenes.

### Experimental protocol

LVSM uses4 inputs/2 targets,1,900 DL3DV training scenes/official110 tests, filtering image/COLMAP mismatches/corruption. OOD Mip-NeRF360+Tanks contains16 scenes. Small motion has maximum frame distance≤20; large motion minimum≥20, separately from physical baseline. Per-scene reconstruction trains on the first70% DL3DV/80% Tanks trajectory frames; Nerfbusters follows its official protocol. Virtual poses are generated without test-camera-distribution knowledge. Table5 feed-forward ablations train8K iterations, separate from main runs. Sparse initialization uses5% training data;10/20/40/50% overall density is a different ablation. The same view graph serves distinct selection objectives:reference selection uses high overlap for compatible rectification,new pseudo-target selection uses low overlap for added coverage,and feed-forward batches follow an overlap curriculum. The read WIoU implementation takes minimum intersections of nonnegative weighted masks and union as summed weights minus intersection,adding1e-6 to the denominator.

### Data and split units

Inputs are posed real-image sequences/reconstructed GS; outputs are free-view image/pose pairs for original-scene/NVS training. DL3DV, Mip-NeRF360, Tanks&Temples and Nerfbusters have separate source/version/license conditions. Scenes, real/generated views and training batches are distinct units. The formulation expands captured Sk into the same scene’s Fk. Complete synthetic-view counts/distributions, regional near-duplicates and pretraining overlap are unspecified. Preserve official held-out scenes/temporal splits and prevent reference/graph selection from reading test images/poses. Record quality-filter selection bias.

### Metrics

PSNR/SSIM higher and LPIPS lower assess target-view renders; Time records per-scene reconstruction minutes. Independent mesh/depth GT error is unevaluated. Certainty is an opacity/volume heuristic; WIoU projection masks have different semantics from true visibility or calibrated probabilities. Keep dataset groups, small/large frame motion, zero-shot models and per-scene training separate. Retain Table5 random-FV PSNR gains alongside LPIPS regressions. Budget graph generation/filtering/DIFIX/training end to end with generated-view counts. At fixed real training views,pseudo-view counts and DIFIX-reference budgets,compare selected-overlap distributions,quality-filter retention and downstream PSNR/LPIPS separately. Frustum masks describe projection support;evaluate actual occlusion visibility and certainty calibration against GT geometry or held-out observations.

### Results and ablations

Large-motion DL3DV LVSM PSNR18.75→21.45,LPIPS0.352→0.247; OOD Mip13.88→17.27/Tanks13.89→14.67. Per-scene DL3DV PSNR19.18→19.57,SSIM0.714→0.723,LPIPS0.233→0.219,time35.19→37.22min. The DIFIX variant has lower LPIPS0.211 but PSNR19.12. Table5 8K-trained LVSM baseline17.75→random-FV18.68→graph19.11 is separate from main21.45. Per-scene random FV gives PSNR19.20 while LPIPS0.240 trails0.233; graph gives0.219.

### Conditions and limitations

Reconstruction errors and DIFIX pseudo-labels propagate; certainty/quality filtering changes coverage. Frustum overlap and actual visible surfaces need separate assessment. Additional cameras supply data for existing-scene NVS/reconstruction with distinct new-object/world generation requirements. Frame distance20 can reflect different speeds/parallax; keep zero-shot and temporal-extrapolation protocols distinct. Match reconstruction-time increases/reference-rectification costs to added view counts; separately assess calibration, GT geometry and robust extrapolation.

## ShapeR: Robust Conditional 3D Shape Generation from Casual Captures

Siddiqui, Yawar; Frost, Duncan; Aroudj, Samir; Avetisyan, Armen; Howard-Jenkins, Henry; DeTone, Daniel; Moulon, Pierre; Wu, Qirui; Li, Zhengqin; Straub, Julian; Newcombe, Richard; Engel, Jakob

CVPR2026 formal main PDF, 12 pages; selected methods/setup/results and ablations · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.pdf) · [Code](https://github.com/facebookresearch/ShapeR)

### Method

A Dora VecSet VAE encodes uniform/edge samples into256–4096 latent tokens of width64, with an SDF decoder and marching cubes. A FLUX-style rectified flow combines sparse3D ResNet point tokens, frozen DINOv2 images, Plücker rays, projected point masks and T5/CLIP captions. Pretraining uses600K artist meshes with compositional noise/background/occlusion augmentation, followed by Aria Synthetic object-crop tuning. It generates complete object shapes and restores their input-point scale/placement; scenes compose independently generated objects. This latent shape-generation endpoint belongs in conditional generation.

### Experimental protocol

Visual-inertial SLAM,3D detection and SAM2 cleaning of spurious points precede view selection and machine captions. Training uses2 views/object; inference uses up to16 images at280×280. The main evaluation covers178 objects in7 recordings of distinct cluttered scenes. Complete reference meshes are produced by internal image-to-3D modeling under ideal conditions and manually refined/aligned. Single-image generators receive manually selected clear views and interactive SAM2 masks; ShapeR receives automatic multiview poses/metric points, so compare within input-condition groups. The preference table totals660 responses;81.11% is its win rate against Hunyuan3D-2.0, with response and participant counts kept separate. Pinned code offers quality16views/50steps, balance16/25 and speed4/10. The main paper does not associate these presets with end-to-end timing or specify a training GPU budget.

### Data and split units

600K artist-created meshes support object pretraining; Aria Synthetic Environments supplies object crops with realistic occlusion and SLAM noise for tuning. The main paper does not break down source libraries, individual licenses or overlap control for the600K assets. ShapeR Evaluation contains7 real-scene sequences and178 object references, calibrated images/poses, SLAM points and machine captions. Its complete references are generated and manually corrected;178 is not a count of independently scanned ground-truth meshes. Official entry: https://huggingface.co/datasets/facebook/ShapeR-Evaluation. Access data and weights under their separate data/model cards. Official data-card metadata dated2026-01-21 marks CC BY-NC4.0 and non-gated access; the main paper does not detail object-level training/evaluation deduplication or validation splits. Code CC BY-NC4.0 and NOTICE dependency terms apply to their own scopes.

### Metrics

The paper specifies normalized-space Chamfer ℓ2 Distance, NC and F1@1%, displaying CD×100; interpret2.375/.810/.722 under that paper protocol. Pinned evaluation/eval.py instead computes the bidirectional mean nearest-point L1 distance, scales both meshes by2×max(bounds), and uses F threshold linspace(1/144,2,1000)[10]≈0.026895. The bridge between this length and normalized units determines comparability. Keep paper-table and release-evaluator conventions distinct; fix distance power, scale, point sampling, F threshold and postprocessing before cross-implementation ranking. Report normalized shape scores and absolute-size errors separately.

### Results and ablations

The main table reports ShapeR CD2.375/NC.810/F1.722 versus4.514/.765/.486 without SLAM points. Removing point augmentation yields CD3.276, removing image augmentation3.397, and removing the two-stage curriculum3.053, supporting complementary geometry conditioning and noise training. Removing point-mask cues worsens CD2.568/F1.701 while NC.813 slightly exceeds full .810; gains depend on the metric. Preference is81.11% against single-image Hunyuan3D-2.0 and86.67% against TripoSG, with660 responses across4 baselines. These compare multiview/metric-point inputs against manually selected single views and do not establish an equal-input generator ranking.

### Conditions and limitations

Useful for complete-shape inference given a metric trajectory, detected objects and partial points. SAM2 still cleans points in preprocessing; an automatic pipeline and a model interface without segmentation inputs are separate properties. Manually corrected generated references and normalized metrics leave reference bias and metric-scale accuracy as separate questions; the main table does not isolate absolute-size error, material/articulation quality or physical interaction. The default release integrates midpoint from noise along0→1; the paper labels noise z1 and shape z0 while updating decreasing t with a positive step. Relate these time labels by an explicit reparameterization before comparison. Selected inference/evaluation files require upstream MPS/detection, independent checkpoints and a separate full training/preprocessing environment.

**Evaluation protocol:** [Distance moments, scale and thresholds](#shaper-distance-moments-scale-and-thresholds)

## GIFSplat: Generative Prior-Guided Iterative Feed-Forward 3D Gaussian Splatting from Sparse Views

Primary metadata authors: Chen, Tianyu; Xiang, Wei; Han, Kang; Lu, Yu; Wu, Di; Liu, Gaowen; Kompella, Ramana Rao

Read-version authors: Chen, Tianyu; Xiang, Wei; Han, Kang; Lu, Yu; Wu, Di; Liu, Gaowen; Kompella, Ramana Rao

CVPR2026 formal main PDF, 10 pages; selected methods/setup/results and ablations · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.pdf) · [Code](https://github.com/terencepp/GIFSplat)

### Method

An AnySplat initializer removes voxelization and is partially tuned to predict cameras and initial GS. Each step renders views and pools input/rendered feature residuals onto Gaussians with normalized front-to-back alpha weights; feature differences from frozen DIFIX-enhanced renderings provide a separate prior cue. A shared local3D window-attention head predicts position, scale, color and opacity residuals, using3 iterations in the main setting and forward-only inference updates. The task recovers a photometrically consistent GS of the observed uncalibrated scene. Its generative prior supports reconstruction; the endpoint is listed separately from new asset/world-content generation. Observation and prior cues each pool to Gaussians with the same front-to-back visibility weights,normalized by the summed weights plus epsilon. Frozen image-encoder/DIFIX parameters preserve the feature-residual interface;each step still renders and extracts features,and local3D windows connect pixel evidence to spatial neighborhoods.

### Experimental protocol

Train the initializer, then freeze it and supervise an unrolled3-step head with stage2 weights[0.4,0.3,0.3]. Training uses ground-truth pose supervision; inference requires no supplied intrinsics/extrinsics. DL3DV follows the FLARE split with112 unseen scenes,8 input/9 target views at448×448. RE10K follows NopoSplat with2 input/3 target views at256×256 and small/medium/large overlap groups. The RE-trained model is evaluated cross-domain on DTU with2 input/4 target views. Experiments use4 H200141GB GPUs; DL initializer/head train30K/300K steps, and RE50K/100K. Sharing keeps head parameter size fixed while rendering, feature encoding and DIFIX calls grow with step/view budgets. The main paper lacks a complete end-to-end latency table.

### Data and split units

DL3DV and RealEstate10K provide indoor/outdoor scene training and held-out NVS; DTU evaluates only the RE-trained model out of domain. DL112 counts unseen scenes;8/9,2/3 and2/4 count input/target views. Preserve official FLARE/NopoSplat evaluation splits and avoid treating target views as independent scenes. The main paper does not fully enumerate training scenes, validation subsets, cross-corpus deduplication or individual licenses. Follow its cited official DL3DV, RealEstate10K and DTU resources under their separate access terms. Resources include the CVF open main paper and verified author implementation, with separate access terms for data and weights.

### Metrics

PSNR↑, SSIM↑ and LPIPS↓ assess held-out rendering, with input views, resolution, overlap and pose conditions fixed. Separate RE small/medium/large groups and average from DL and cross-domain DTU. Observation residuals, enhancement residuals and true geometry error measure different quantities; main tables do not independently score mesh/depth/material accuracy. Multistep supervision and shared parameters do not ensure strictly decreasing per-scene error at every step. Timing comparisons need a common hardware budget for initialization and repeated rendering/encoding/DIFIX calls. Report input-view error,held-out rendering,Gaussian visibility-weight coverage and full per-step cost together,and compare by scene. Fix target/reference-view counts and prior calls before assessing PSNR/SSIM/LPIPS changes and hidden-geometry error as the shared head receives more iterations.

### Results and ablations

RE average GIFSplat reaches26.559/.867/.138 for PSNR/SSIM/LPIPS versus observation-only IFSplat26.291/.854/.145; small-overlap scores are24.617/.827/.181. DL reaches24.91/.824/.164 versus AnySplat23.76/.762/.187, and DTU20.214/.716/.251 versus18.122/.632/.276. Ablation PSNR is24.901 without refinement,25.327 without windows,26.291 without the prior and26.559 in full, under the same table protocol. From3→4 steps, GIF PSNR26.559→26.561 and LPIPS.138→.137 improve slightly while SSIM.867→.865 falls; IFSplat LPIPS.145→.146 worsens. Separate saturation from metric-specific tradeoffs.

### Conditions and limitations

Useful for same-scene reconstruction and out-of-domain NVS under sparse observations. Plausible details supplied by frozen DIFIX still need true-geometry evaluation. Count forward-only inference separately from a single network call: initialization and repeated rendering/encoding/enhancement remain in the pipeline. Eq2 and Eq3 use different residual superscripts; interpret the current-state/residual/next-state loop using Fig2 and Eq5–6 while preserving the printed equations. This conceptual update supplies no monotonic-convergence guarantee. The paper lists position/scale/color/opacity residuals; the pinned implementation additionally exposes 4 raw-quaternion entries and normalizes them during decoding. Record paper results and source configuration separately, and compare orientation effects with rotation settings and angular-error ablations. The author implementation exposes refinement and prior configurations; report comparisons by active branch and checkpoint.

**Author implementation profile：** The author implementation initializes from AnySplat and reads observation/prior feature residuals. Observed RefinementHeadCfg defaults are enabled=False,num_refine=3,num_blocks=6,state_channels=256,num_heads=4,window_size=128,grid_resolution=384 and loss_weights=[0.4,0.3,0.3]; experiment configuration determines active branches. Match configuration, checkpoint, views and refinement rounds when comparing observation-only and DiFiX-cue branches. Author-owned source declares CC-BY-NC-4.0; AnySplat-derived and other components retain their own terms, with model/data conditions checked separately.

## Affostruction: 3D Affordance Grounding with Generative Reconstruction

Primary metadata authors: Park, Chunghyun; Lee, Seunghyeon; Cho, Minsu

Read-version authors: Chunghyun Park; Seunghyeon Lee; Minsu Cho

CVPR2026 formal main PDF, 11 pages; selected methods/setup/results and ablations;first preprint and observed arXiv 2601.09211v1 dated2026-01-14;formal read-version release day/exact publication day unspecified,CVPR record month2026-06. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.pdf) · [Code](https://github.com/chrockey/Affostruction)

### Method

Depth/camera information fuses multiview RGBD DINOv2 features into a shared sparse voxel grid. Averaged features at overlapping coordinates plus3D position encodings condition a TRELLIS structure flow to generate unobserved surfaces; existing SLAT/mesh decoders produce complete objects. A separately trained CLIP-text-conditioned sparse flow predicts affordance logits with frozen structure/text encoders, using BCE+Dice on the target recovered from ε−velocity. Heatmap visibility selects the next observation from40 hemisphere cameras. Complete-shape generation and subsequent functional grounding have separate endpoints. The fixed release groups observed view features by voxel hash with scatter-mean and adds3D positional encoding. A fixed voxel domain bounds conditioning-token count,while DINO encoding,depth projection and merging still grow with observations;record these costs separately.

### Experimental protocol

Reconstruction trains on3D-FUTURE/HSSD/ABO and Affogato train, replacing the source-overlapping Objaverse-XL with Affogato train; affordance training uses only Affogato train. Training uses1M steps,8 A100 GPUs, batch8/GPU, AdamW lr1e-4 and10% unconditional dropout, randomly sampling1–8 views each iteration. Toys4K evaluates1250 objects; partial Affogato uses the first RGBD view, while complete-input grounding receives GT shape. Active-view evaluation uses the Furnitures test subset, selecting the initial view by minimum GT-heatmap visibility, then comparing predicted heatmaps, random selection and a fixed trajectory. RTX A6000 timing separates reconstruction/affordance; paper reconstruction uses5 sampling steps against TRELLIS25. The paper active-view protocol selects the initial camera by minimum GT-heatmap visibility,then uses predicted heatmaps for later views;this defines a difficult-start evaluation population. The release defaults to voxel raycasting,with a separate mesh backend. Blender c2w flips columns1/2 before inversion to OpenCV w2c,and intrinsics are FoV-normalized. The release README defaults affordance sampling to50 steps,CFG1.0,noise scale0.1 and a zero negative condition. The paper Table4 five-step setting belongs to reconstruction,against TRELLIS25. Record seed,noise and sampler parameters by stage before comparing runtime.

### Data and split units

3D-FUTURE, HSSD and ABO supply object/scene assets; Affogato train supplies functional annotations. Excluding Objaverse-XL addresses its known overlap with Affogato test sources; other cross-corpus duplicates and class-level train/validation counts are not detailed in the main paper. Reconstruction evaluates1250 of Toys4K’s4000 toy objects, counted in objects. Affogato complete/partial use its test split with different inputs. The pinned release README lists1000 test objects and a partial protocol using the first query per object by default, with an all5queries option; query counts do not create new objects. Official paper/project entry: https://chrockey.github.io/Affostruction/. Upstream data, models and robot platforms retain separate access/licenses; the root MIT text credits Microsoft, with third-party/data rights treated separately. The release partial protocol defaults to the first query per object,with all_queries enabling all5 queries;the same1000 objects can receive different query weights. Preserve Toys1250 object IDs,Affogato1000 object IDs and query/threshold/view sequences separately,and audit intersections by asset family and source.

### Metrics

Reconstruction uses volumetric IoU, CD and F-score@0.05; RGB/normal renderings from a random radius2/FoV40° view use PSNR/LPIPS, with -N marking normals. GT-complete-shape grounding reports aIoU/AUC/SIM/MAE. Partial-input evaluation averages IoU/CD over thresholds0.1/0.2/0.3/0.4/0.5 on complete-object point sets including unobserved regions, coupling geometry and functional localization.32.67 is reconstruction IoU,19.1 is GT-shape aIoU, and9.26 is single-RGBD full-object aIoU; preserve their distinct inputs/populations. Report reconstruction/grounding time and peak memory. Heatmap scores and actual manipulation success require separate measurements. The voxel backend normalizes camera rays and samples the ray-length interval0.4–3.6,with1 sample per voxel length by default;it accumulates probability at the first sampled occupied voxel. Its pixel grid is R² and depth count is ceil((far−near)R q)+1. Compare score rankings at identical cameras/heatmaps to measure thin-surface misses and backend differences;finite sampling has its own surface-visibility conditions.

### Results and ablations

Toys reconstruction reaches IoU32.67/CD.2427/F.0997 against TRELLIS19.49/.3694/.0496 and RGBD MCC21.11/.3299/.0648, with RGB/RGBD inputs grouped separately. GT-shape aIoU19.1 exceeds Espresso13.6, while AUC72.0 trails79.0 and MAE.217 exceeds.111. Partial scores9.26/.1044 compare with MCC+Espresso4.74/.1354. Active-view aIoU is9.2 versus random6.2 at the second view,12.4 versus11.0 at the fourth and13.3 versus13.2 at the eighth; its advantage shrinks with larger budgets. On A6000, reconstruction4.74s+affordance2.46s=7.20s with16.35GB peak versus MCC pipeline35.37s/4.36GB: faster inference uses more memory. Fig4 stochastic multiview training goes from single-view IoU33.32 to8-view46.65;keep that run separate from the main-table single-view32.67. The pinned README released-checkpoint profile gives reconstruction36.27/.2269/.1105,GT-geometry grounding19.3/72.7/.414/.207 and partial11.56/.0988. Keep these release results separate from paper32.67/.2427/.0997,19.1/72.0/.426/.217 and9.26/.1044.

### Conditions and limitations

Useful for object-centric completion and functional prediction with calibrated RGBD. Multi-object demonstrations use SAM3D separation and do not jointly validate multiview active capture. A fixed voxel domain bounds conditioning tokens while per-view DINO encoding/projection grows with observations. Paper view selection renders a heatmap mesh; the release defaults to voxel raycasting with mesh opt-in. Fix finite ray samples versus mesh surfaces before comparing scores. The release README separately reports reconstruction36.27 and partial11.56, distinct from paper32.67/9.26. Occlusion-induced geometry errors propagate to affordances; incorrect initial heatmaps can misdirect later views. Robot grasp success needs independent evaluation.

## CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling

Primary metadata authors: Huang, Binbin; Duan, Haobin; Zhao, Yiqun; Zhao, Zibo; Ma, Yi; Gao, Shenghua

Read-version authors: Binbin Huang; Haobin Duan; Yiqun Zhao; Zibo Zhao; Yi Ma; Shenghua Gao

CVPR2026 formal main PDF, 12 pages; selected methods/setup/results and ablations;first preprint and observed arXiv 2510.20776v1 dated2025-10-23;formal read-version release day/exact publication day unspecified,CVPR record month2026-06. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.pdf) · [Code](https://github.com/cupid3d/Cupid)

### Method

A TRELLIS cascaded flow jointly samples occupancy and a UV cube, assigning each3D voxel an input-pixel2D coordinate. Correspondences determine a camera matrix decomposed into K/R/t. The second stage samples DINO features at estimated-pose projections, compresses them through the SLAT encoder and adds shallow convolutional detail, concatenating these with noisy latents to condition shape/appearance flow. Outputs are complete canonical meshes/Gaussians. Probabilistic complete-object generation jointly modeled with camera correspondences is the conditional-generation endpoint. Scenes segment/generate objects independently, then compose them using a MoGe pointmap and Umeyama similarity transforms. The UV cube stores normalized pixel coordinates at canonical voxels;the second stage bilinearly samples DINO and shallow visual features at camera-projected positions. Separate canonical per-object scale from global scene scale;scene composition uses MoGe pointmap correspondences followed by Umeyama similarity transforms.

### Experimental protocol

Main evaluation uses approximately3K synthetic Toys4K objects and1K real GSO objects. Depth/cameras unproject GT points; full3D methods render only visible depth to obtain point sets, followed by MoGe scale–shift alignment. VGGT additionally receives GT masks. Input consistency re-renders each method’s estimated camera, supplying GT intrinsics to OpenLRM/LaRa. Full3D quantitative evaluation uses4 uniformly spaced views around the vertical axis on Toys4K for CLIP. Pose-conditioning ablations separate GT coarse geometry/pose from first-stage samples. The main paper does not specify exact train/validation splits, training GPU/step budgets or common-hardware end-to-end latency. Scene/multiview extensions are mainly qualitative; subsequent GenSfM results are separate. Before camera decoding,the fixed release maps voxel centers as(coord+0.5)/resolution−0.5;DLT is default and EPnP optional. UV support defaults to structure occupancy and relaxes the logit threshold by0.05 until at least10 voxels activate. This provides a count floor;test geometric rank and outlier correspondences separately. The camera is de-cropped before final output;preserve pixel normalization,crop parameters and K/R/t together.

### Data and split units

Toys4K and GSO support the main object tests; approximately3K/1K describe the authors’ evaluation, distinct from the overall Toys4K corpus size. Training builds on TRELLIS canonical-asset priors and uses random conditioning masks for scene occlusion adaptation. The main paper does not enumerate the complete training asset composition, object-level deduplication, validation split or evaluation sample IDs. Real GSO objects do not supply an independently measured hidden-surface endpoint in this experiment. Official entry: https://cupid3d.github.io. Author code has a root MIT license; README lists separate diffoctreerast/Modified Flexicubes terms. Data, weights and submodules retain their respective licenses/access conditions. The arXiv v1 title is CUPID: Pose-Grounded Generative 3D Reconstruction from a Single Image,while the formal CVF title is CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling. Retain these version-specific titles under the same ID with unchanged author order and first submission2025-10-23.

### Metrics

Visible geometry uses MaskIoU, mean/median CD and F@0.01/0.05, preserving MoGe scale–shift alignment and VGGT’s GT-mask condition. Input re-rendering uses PSNR/SSIM/LPIPS; SSIM appears on a percentage scale such as96.81. Complete-object quantitative evaluation measures CLIP image similarity from4 novel views, with ViT-B/16 and ViT-L/14 separately. Semantic similarity, visible geometry and true hidden-surface error are distinct endpoints. Report UV/camera fitting separately from multi-object global-scale/pose alignment; input PSNR gains alone do not establish scene-wide geometry gains.

### Results and ablations

Input PSNR is30.05 versus OpenLRM26.41 on Toys and28.68 versus25.79 on GSO. GSO visible mean CD1.823 improves on OpenLRM3.741 but trails MoGe1.743 and VGGT1.396. Toys mean CD2.534 trails MoGe1.284 while median.236 improves on MoGe.581, exposing tail-error versus typical-sample tradeoffs. Full3D CLIP ViT-B/16 is.9501 versus TRELLIS.9465; ViT-L/14 is.9291 versus.9210, both4-view semantic endpoints. PAC with GT coarse geometry/pose reaches PSNR34.86, while first-stage sampling reaches30.05 versus the same sampled baseline27.47. Preserve GT versus complete-pipeline results. Table4 full PAC reaches PSNR34.86 with GT coarse geometry/pose and30.05 with sampled inputs;without PAC the values are31.84/27.47. Visual latents without the shallow feature give32.37/27.85,and the occlusion-masked variant32.39/27.74. Compare GT-input gains,predicted-pose errors and visual-detail contributions separately.

### Conditions and limitations

Useful for masked single-image complete-shape generation and joint camera inference. Mask boundaries, centered synthetic training and baked-in lighting affect real inputs. Scene composition still uses a global MoGe pointmap and per-object similarity alignment. Preserve the distinction between the paper’s occlusion-aware training and the pinned release README’s non-occluded-assets interface restriction. Release pose_solver defaults to dlt,with epnp optional;fix solver branches,RQ signs,outlier handling and degeneracy conventions for comparisons. 4-view CLIP and aligned visible points provide semantic/visible-surface evidence; hidden-surface truth and material disentanglement need separate protocols.

## Meshy T2: Fast Native Mesh Generation with Flow Matching

Primary metadata authors: Xu, Jiale; Liang, Rendong; Long, Yuhao; Shen, Siyuan; Xian, Zangyueyang; Wu, Xiaofei; Xu, Zeyi; Hu, Yuanming

Read-version authors: Jiale Xu; Rendong Liang; Yuhao Long; Siyuan Shen; Zangyueyang Xian; Xiaofei Wu; Zeyi Xu; Yuanming Hu

arXiv v3,2026-08-12,17pages; first2026-07-28, separate preprint · arXiv

[Paper](https://arxiv.org/abs/2607.28675) · [PDF](https://arxiv.org/pdf/2607.28675)

### Method

The mesh VAE retains one32-dimensional continuous token per vertex, leaving coordinates unquantized and coincident vertices separate. A256³ sparse-voxel surface/normal context supports graph/self-attention encoding. The decoder predicts edges with positive time²−space² logits and oriented faces through root/prev/next embeddings,10 Sinkhorn iterations and single-fan linear assignment. NULL transitions support open boundaries; training non-manifold inputs are repaired by splitting edges/vertices. A64³ occupancy-scaffold flow supplies coarse structure, followed by a mesh flow conditioned on DINOv3 images, scaffold and vertex-slot budget. Sobol optimal transport assigns RoPE positions; an existence channel removes pads.

### Experimental protocol

Evaluation uses115 reference photographs spanning objects, architecture, creatures and characters, with Meshy6-generated geometry decimated to100K triangles. Budget-aware methods target roughly4K faces/2K vertices. Retopology gives MeshyT2/MeshFlow image+high-poly mesh and AR methods high-poly or MC-preprocessed inputs. Image-to-mesh receives only images; AR baselines run image→dense mesh→artist mesh. Geometry uses10K surface points with bbox normalization; FD compares fixed-front-camera wireframe renders with photographs. Success requires completion within20min, no CUDA error and at least one triangle. Time is the median over successes; report success rates, timing boundaries and excluded outputs together. Complete training-asset inventories, GPU/step totals and common-hardware budgets are not detailed. The768×768 image with16-size patches supplies2304 tokens;the16³ coarse latent grid supplies4096 condition tokens. During mesh-flow training,the voxel encoder is fine-tuned at0.25 times the learning rate. Include these condition tokens,the33-channel latent with existence and output-mesh size in memory/throughput budgets.

### Data and split units

The115-asset curated evaluation pairs photographs with same-provider Meshy6-generated100K-triangle references, distinct from scanned ground-truth geometry. Training artist-mesh totals, licenses, train/validation/test deduplication and source distribution across the115 examples are not fully enumerated. Mesh-flow training uses GT-voxelized scaffolds while inference uses first-stage samples, preserving their conditioning-distribution difference. The Lighthouse photograph alone is credited under CC BY-SA4.0. Resource entry: arXiv2607.28675, first submitted2026-07-28; the read version is v3 dated2026-08-12. Open paper access, code/weight terms and training-asset rights have separate scopes.

### Metrics

CD/HD use10K uniform surface samples for average/maximum deviation; NC is the bidirectional nearest-face-normal absolute-dot-product mean↑. Report Inception-v3 and DINOv2 FD separately as wireframe-render versus reference-photo distribution distances. Mean non-manifold edges are counts, while the positional-encoding ablation uses an edge ratio. Tri-to-quad measures the percentage of triangles mergeable by Blender defaults, separate from semantic parts/articulated usability. With N latent slots, retained vertices satisfy≤N; pad ratio p describes the intended training range[N/(1+p),N], while learned existence decisions do not enforce its lower bound. Face counts depend on Euler characteristic and boundaries. Position-encoding ablation bands are10-step-window min–max envelopes and curves use a10-tap EMA;uncertainty inference requires separate independent-training or resampling statistics. List absolute retopology NME,the VAE-validation NME ratio and output sizes across face budgets separately.

### Results and ablations

Retopology reaches CD.020/HD.044/NC.860, mean non-manifold edges.14, tri-to-quad70.1% and median3s/100% success. MeshAnythingV2 has CD.037/HD.151 but tri-to-quad75.0%, exposing geometric versus quad-conversion tradeoffs. Image-only generation takes median6s/100% success versus TripoP1 at12s. DINO FD2312.01 improves on Tripo2442.27 and MeshFlow2577.00, while Inception255.77 slightly exceeds Tripo255.76 and MeshFlow254.06. SobolOT ablations report CD.0070 versus indexPE.0127, HD.0225 versus.0783 and non-manifold ratio.0043 versus.0102, all VAE-validation endpoints.

### Conditions and limitations

Useful for compact image-to-mesh generation and high-poly-conditioned retopology. Same-provider generated references can influence geometric preferences. Continuous/unwelded coordinates and VAE representational capacity require separate validation from sampled-mesh topology. F=2V−4 assumes a closed connected genus0 triangulation; generally F=2V−2χ−B, with B boundary edges, so multiple components, handles and open boundaries alter budgets. Connected components and editable semantic parts/assembly interfaces have distinct definitions. Cross-method speed comparisons need matching success cutoffs, timing scopes and success-conditioned statistics. Preserve T2’s own3s/6s protocol without a universal input/hardware speed guarantee.

## Nexus: Native Mesh Generation with Diffusion

Primary metadata authors: Wang, Hanxiao; Liu, Ying-Tian; Guo, Yuan-Chen; Feng, Qi-Yuan; Zou, Zi-Xin; Liang, Ding; Zhang, Biao; Cao, Yan-Pei

Read-version authors: Wang, Hanxiao; Liu, Ying-Tian; Guo, Yuan-Chen; Feng, Qi-Yuan; Zou, Zi-Xin; Liang, Ding; Zhang, Biao; Cao, Yan-Pei

arXiv v1,2026-07-15,13pages; ACM TOG45(4)Article71 registry publication2026-07-03, publisher pages1–14 recorded separately · ACM TOG 2026

[Paper](https://doi.org/10.1145/3811344) · [PDF](https://arxiv.org/pdf/2607.13563)

### Method

Vertex probabilities factor across octree depths. A shared flow predicts8 child occupancies per occupied parent, conditioned on depth embeddings/3D RoPE and point-VecSet or image-DINOv3 features. Leaf centers yield9-bit quantized vertices. A topology VAE encodes a vertex–face incidence graph with interleaved SAGEConv/Transformers and separate edge/face embeddings. Edges use space²−time²>0; faces use positive differences between spatial/temporal squared triangle areas. A vertex-conditioned latent flow generates topology, recovering edges before closed3-cycle enumeration and face validation. Faces require previously confirmed edges, avoiding enumeration of every triplet. Separate embedding channels encode edges and faces using first-order space²−time² and second-order triangle-area² differences. Training balances edge candidates across TP/TN/FP/FN groups,and uses all positive faces with sampled negatives. Edge-first closed3-cycle validation establishes face-edge compatibility;test manifoldness,orientation and closure separately.

### Experimental protocol

Training uses approximately1M Objaverse/XL meshes with<20K faces, holding out500 Objaverse models and900 Toys4K models with<4K faces. Point inputs contain8192 surface points/normals; images are512×512. Evaluation normalizes meshes to bbox[-1,1] and samples50K surface points.32 A100 GPUs train vertex/topology-AE/topology-flow for400K/50K/200K steps. DPM-Solver uses20 steps per octree depth and another20 for topology. The paper reports roughly60s for≤20K faces on a single24GB GPU; account separately for tree levels, topology, orientation postprocessing and complete budgets. User evaluation collects1221 pairwise comparisons, distinct from participant/asset counts.

### Data and split units

Approximately1M Objaverse/ObjaverseXL training meshes pass the<20K-face filter. The500 Objaverse tests come from the non-training portion;900 Toys4K tests pass<4K faces. Both tests are declared excluded from training. Per-asset licenses, cross-corpus content deduplication and validation splits are not fully detailed. Real images are mainly qualitative;50 random image-conditioned outputs form a gallery, distinct from a separate ground-truth geometry test. Formal entry: DOI10.1145/3811344, ACM TOG45(4)Article71, publication metadata2026-07-03. The read arXivv1 is dated2026-07-15 and has13 pages; registry pagination1–14 is a separate version record. Paper CC BY4.0, data/code/model terms are independent; Code is blank.

### Metrics

Point conditioning uses50K-sample CD/HD, with edge-only sampled ECD separate. Image conditioning adds CD/HD and ULIP/Uni3D image–3D embedding cosine similarities. AE edge/face precision, recall and F1 assess connectivity recovery separately from generation. Human evaluation estimates Elo/preference from1221 comparisons; Elo1440.4 is not a sample count. The paper describes NC as a neighboring-face-normal average dot product but gives range[0,2] and value1.5441. Cross-method normal ranking requires an explicit unit/transform convention; compare CD/HD/ECD and clearly specified AE connectivity metrics here.

### Results and ablations

Point-conditioned Toys CD.027/HD.071 improve on BPT.037/.091; Objaverse.031/.104 compare with BPT.043/.126. Image-conditioned CD.0681/HD.2309 improve on TRELLIS.0802/.2503, and ULIP.1438/Uni3D.2738 compare with.1317/.2510. At50K AE steps, face F1.99994 and edge1.00000 are reconstruction scores. The8K ablation gives full face.99985 versus no-split.98016 and Euclidean.85948. Increasing density512→16384 changes CD.0355→.0231; noiseσ.003 changes.0233→.0256 in normalized coordinates. Human Elo1440.4/preference93.0% use1221 comparisons; participant count is unspecified.

### Conditions and limitations

Useful for native triangle-mesh generation under point/image conditions. Vertices remain9-bit quantized; wrong edges can remove downstream face candidates. Validate face-edge consistency separately from manifoldness, closure and normal orientation. Face normals are not predicted, so orientation correction remains postprocessing. NC’s dot definition, direction and range require calibration;1.5441 does not support a normal-quality ranking. Image semantics, point-conditioned retopology and high-F1 AE reconstruction have distinct conditions. Sparse candidate graphs reduce practical work while worst-case triangle enumeration still depends on graph density;60s is not a fixed latency for every budget. The GCN-ablation edge F1 is0.80327 in Table9 and0.88448 in the adjoining prose;retain both values and locations,with version/setup clarification required for attribution from that endpoint. Independent CD/HD/ECD,image embeddings and explicitly defined AE split/Euclidean table values retain their own comparison conditions.

## LATO: 3D Mesh Flow Matching with Structured TOpology Preserving LAtents

Primary metadata authors: Zhao, Tianhao; Zhang, Youjia; Long, Hang; Zhang, Jinshen; Li, Wenbing; Yang, Yang; Zhang, Gongbo; Hladký, Jozef; Nießner, Matthias; Yang, Wei

Read-version authors: Tianhao Zhao; Youjia Zhang; Hang Long; Jinshen Zhang; Wenbing Li; Yang Yang; Gongbo Zhang; Jozef Hladký; Matthias Nießner; Wei Yang

Author-hosted arXivv1 PDF,16pages; stamp2026-03-06/typeset2026-03-09, formalPMLRversion separately recorded · ICML 2026

[Paper](https://proceedings.mlr.press/v306/zhao26bw.html) · [PDF](https://tianhaozhao668.github.io/LATO/static/paper/2603.06357v1.pdf) · [Code](https://github.com/TianhaoZhao668/LATO)

### Method

VDF records each surface point’s displacements to its triangle’s3 vertices, alongside normals/coordinates. PointNet mean pooling and sparse Transformers compress these into 128³ T-Voxels with 16 channels. Hierarchical subdivision/pruning locates vertices; an order-symmetrized pair-feature MLP predicts connectivity, exhaustively scoring all vertex pairs at inference. Two flows sample structure and then topology latents conditioned on log(vertex count). The author release converts predicted-edge3-cliques into triangles, with optional hole filling, elongated-face removal and normal repair. Evaluate edge information separately from the complete face set.

### Experimental protocol

Approximately 400K training assets come from TRELLIS-500K/Objaverse/Toys4K/ABO, retaining open meshes. Artist tests contain200 held-out G-Objaverse/Toys4K/ShapeNet assets; dense tests contain200 TRELLIS-generated samples. The VAE samples 819200 surface points/mesh and trains 4 days on 8 H100s at batch 8/GPU; the two flows train7 days total at effective batch 128. Main geometry-conditioned comparisons derive structure voxels from the same source geometry as baseline point clouds; image-generated structure is demonstrated separately. Single-batch H100 timing spans200 meshes and lists actual output face counts, distinct from equal-face pairings. The read author v1 has16 pages; the formal17-page PMLR identity is recorded separately. Fix directional symmetrization together with the edge threshold. The pinned release uses σ(l_ij+l_ji);the paper’s average of two outputs needs a specified logit or probability domain. With both directional logits equal to1,sigmoid after summation is.8808 versus.7311 after averaging logits,producing different selections at threshold.8. This is a conditional example. At threshold.5,both logit scalings retain the same sign decision.

### Data and split units

Approximately 400K mixed training assets and 200 artist/200 generated-dense tests have separate units. Generated dense references differ from scanned ground truth. Artist tests are described as held out; cross-source deduplication, source proportions and validation splits are not fully detailed. Urban examples use website-collected data without a specified reusable corpus size/license. First arXiv2603.06357 submission is 2026-03-06; the author PDF typesetting footer says2026-03-09. ICML2026 PMLR306:162865–162881 is a separate formal record. Author code has root MIT terms; third-party/data/weight rights are separate.

### Metrics

VAE tables report dense/artistic CD-L2, CD-L1, HD and absolute NC. Geometry-conditioned generation reports CD-L2/HD/absolute NC, separating populations and AE endpoints. Timing includes actual face counts on a single H100. Exhaustive vertex-pair connectivity has quadratic scaling; parallel flow does not remove size dependence. Evaluate edges, triangle faces, manifoldness, open boundaries and normal orientation separately. Identical edge graphs can represent different open/closed face sets, requiring additional face decisions.

### Results and ablations

Geometry-conditioned dense/artistic generation reports CD-L2 .043/.044, HD .084/.081 and absolute NC .832/.835, versus DeepMesh .051/.046, .092/.089 and .828/.827. AE CD-L2 .042/.040 ties MeshGPT’s dense .042 and compares with its artistic .050; this is not strict improvement in every cell. Full VDF ablation gives CD .039/HD .075 versus .043/.092 without displacements. H100 timing examples include 5.031s/2702faces and 9.873s/14809faces. FastMesh5.289s/4001faces uses a different output size, so these points do not establish one universal pipeline speedup.

### Conditions and limitations

Useful for conditional generation of explicit vertex/edge structures. The pinned author release conditions on an input mesh's128³ occupancy with a512-output configuration; account for the image-to-structure chain separately. Compare three endpoints: vertex positions and edges, triangle faces, and the training objective. An open tetrahedron with3 faces and a closed tetrahedron with4 faces share the same K4 graph with6 edges; all-3-clique assembly yields4 triangles. Tasks requiring open boundaries should evaluate faces and record hole filling, isolated-vertex rescue, elongated-face removal and normal repair. In the read2026-03-06 v1, the ASL positive-class term at gamma+=0 is log(p), with derivative1/p; minimizing that literal term favors decreasing p. Check the correspondence among the training-loss sign, optimization direction and formal version separately. The existing inference snippets cover the stated conditional generation and assembly workflow.

## Topology-Preserved Auto-regressive Mesh Generation in the Manner of Weaving Silk

Primary metadata authors: Song, Gaochao; Zhao, Zibo; Weng, Haohan; Zeng, Jingbo; Jia, Rongfei; Gao, Shenghua

Read-version authors: Gaochao Song; Zibo Zhao; Haohan Weng; Jingbo Zeng; Rongfei Jia; Shenghua Gao

Native arXivv3 HTML,2026-03-02; formalICLR2026 identity separately verified, actual reading in HTML · ICLR 2026

[Paper](https://arxiv.org/html/2507.02477v3) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b739d7ae14c0dd4c7619476f3f80ec98-Paper-Conference.pdf) · [Code](https://github.com/gaochao-s/Mesh-Silksong)

### Method

A coordinate-selected halfedge initializes BFS layers in each component; previous-layer halfedge order determines vertex order. Within-layer symmetric matrices use a W=8 window with COO fallback; between-layer matrices use run-length/stars-and-bars coding. A vertex usually uses 4 tokens: block/offset coordinates and two topology tokens, with C/U/E marking component/layer/end. A Michelangelo point encoder trains jointly with the cross/self-attention AR model. Source code builds layer faces and removes duplicates; the manifix option separately removes non-manifold faces and fills boundaries. Distinguish grammar output from repaired meshes.

### Experimental protocol

Approximately 100K training meshes mix gObjaverse/ShapeNetV2/3D-FUTURE/Toys4K, excluding >10000 tokens or >200 vertices/layer .1000 gObjaverse+200 other-source meshes are reserved; the main comparison samples 500 held-out gObjaverse meshes. A separate non-manifold fine-tuning ablation uses new 50K versus manifold-only 13K with 1000 tests. The 24-layer/hidden1024 model has roughly 500M parameters, trains about 15 days on 16 H800s and conditions on 4096 surface points with 7-bit quantization. Roughly100 instance-balanced epochs precede200 epochs transitioning to class balance. Image/text extensions first obtain dense meshes from TRELLIS/LumaGenie, then sample4096 points, distinct from direct image/text AR conditioning. Use separate checkpoints for7-bit quantization,training-time non-manifold processing,sampled-token validity,layer-face decoding and manifix postprocessing. The pinned release raises on mismatched layer-matrix dimensions and can exit early after some decode exceptions;retain counts for complete,truncated and invalid outputs. For manifix,record the switch,actual removed/added faces and exception fallback,and inspect the test caller’s defaults separately.

### Data and split units

The approximately 280K gObjaverse parent corpus differs from the final 100K mixed training set. The 1200 reserved tests and main 500 examples are not new training corpora. Non-manifold preprocessing follows quantization/augmentation; connected components differ from semantic/articulated parts. Preserve complete meshes, training-token limits and long-tail resampling. Cross-corpus duplicates, category splits and per-asset licenses are not fully documented. The formal ICLR 2026 title/6 authors match the author MeshSilksong project and arXiv 2507.02477v3 frontmatter. First submission is 2025-07-03; read v3 is 2026-03-02; exact formal publication month/day remain blank. Paper CC BY4.0 and code MIT have separate scopes from Michelangelo, weights and data. Table5 groups Manifold,Non-manifold and Manifold-to-Non-manifold by pre/post-quantization status. The third column’s whole-population fraction has a different denominator from the conditional probability of conversion among originally manifold samples. Keep IDs/counts separate for the approximately100K main training set,280K parent corpus,approximately250K window-statistics set and50K/13K fine-tuning sets. When preprocessing follows rotation/scaling and quantization,audit splits by the same source asset.

### Metrics

CD/HD assess geometry; NC and absolute NC distinguish oriented/unsigned normal agreement. CompressionRatio=token_length/(9×faces); bits-per-face=token-per-face×log2(vocab). Compare vocabulary and sequence lengths under the same 7-bit quantization. About 4 tokens/vertex and 2 tokens/face yield approximately .22 compression, with boundary/Euler conditions affecting the face–vertex relation. Vocabulary 10267, token cap 10000 and layer-width cap 200 are different budgets; component counts also differ from independent-asset counts. For a triangular2-manifold,let B count boundary edges and χ denote the Euler characteristic. Face/edge counting gives F=2V−2χ−B;a closed sphere has χ=2 and B=0. Approximately4 tokens/vertex yields an approximately2/9 compression ratio when F is large relative to topology and boundary terms. Actual statistics should include C/U/E,COO and multi-token rows,and report components,layers,V/E/F,boundary edges and valid sequences separately. Graph components differ from semantic parts.

### Results and ablations

Main CD .025/HD .087/NC .792/absoluteNC .924 compare with BPT .027/.094/.770/.909. Bits-per-face26.652 improve on 28.478, and compression .22 on .26, while TreeMeshGPT also reaches .22. Resampling changes CD .032→.025, HD .103→.087 and NC .700→.792. Separate fine-tuning with manifold+non-manifold data gives CD .022/HD .080 versus manifold-only .027/.090 under different training-set sizes. The m=200 width cap covers approximately 99.3% of data .7-bit detail and 10K-token complexity limits remain; this main table does not quantify complete-mesh latency. Relative to BPT,bits-per-face decreases by1.826,approximately6.41% of28.478. TreeMeshGPT ties the.22 compression ratio while its42.000 bits-per-face uses a different vocabulary. Resampling reduces CD.032→.025 by.007 and HD.103→.087 by.016,and increases NC.700→.792 by.092. The50K-versus13K fine-tuning comparison also changes data volume;report geometric improvements together with these training-data conditions.

### Conditions and limitations

Useful for point-conditioned low-poly generation and geometric retopology. Measure valid layer encoding, post-quantization fidelity, sampled-token validity and repaired topology separately; adjacent-BFS-layer edges alone do not establish manifold validity. Source manifix=true returns raw/fixed faces, deleting faces and filling holes; repair exceptions fall back to raw faces. Fix this option and failure handling in comparisons. The release README’s100K lite checkpoint is separate from the original training/upstream-model conditions. Component tokens help represent small structures; semantic-part editability and physical articulation/assembly interfaces need independent evaluation. The pinned release constructs triangles from layer matrices,using length-3 cycles from cycle_basis for within-layer faces and then deduplicating. This particular face constructor and arbitrary3-clique enumeration define different output rules. Selected comments label this decoder an older version and note orientation errors for some topologies;measure normal consistency separately on raw/fixed outputs. manifix removes non-retained faces and fills boundary cycles up to length6;repair exceptions return raw faces. Map these release conditions separately to the paper’s constructive properties and formal version.

## Muses: Designing, Composing, Generating Nonexistent Fantasy 3D Creatures without Training

Primary metadata authors: Lu, Hexiao; Sun, Xiaokun; Cai, Zeyu; Guo, Hao; Tai, Ying; Yang, Jian; Zhang, Zhenyu

Read-version authors: Hexiao Lu; Xiaokun Sun; Zeyu Cai; Hao Guo; Ying Tai; Jian Yang; Zhenyu Zhang

CVPR2026 open-access proceedings, 12 pages; publication month2026-06; exact day unknown;first/observed arxiv2601.03256v1 dated2026-01-06,v2 date2026-06-06 is metadata only;release day/exact publication day of the read formal CVF version unspecified. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.pdf)

### Method

TRELLIS generates source assets; Puppeteer supplies skeletons/skinning. Graph cleanup and root, orientation, symmetry and branching rules identify body/head/wings/legs/tail. Qwen-Plus plans rotation, translation, scaling and duplication. Normalized inverse-distance neighbors transfer skinning-region weights to SLATs; interpolation first uses a 16³ structure space, then merges overlapping weights/features in 64³ sparse latents. FLUX .1 Kontext edits a coarse rendering before detail latents are regenerated at the coarse voxel positions. Skeleton graphs, local latents and final decoded surfaces have separate preservation conditions. Region weights first aggregate and normalize joint skinning,then transfer to SLAT through k-nearest inverse-distance averaging over mesh vertices;overlapping voxels mix features with normalized weights. Skeleton-copy constraints handle prompt multiplicities such as multiple heads/tails,and fish-like cases can assign the entire cleaned graph to the body. These rules define the supported skeleton prior.

### Experimental protocol

TRELLIS uses CFG5.0 and 25 sampling steps; Puppeteer block depth1, Qwen-Plus and FLUX .1 Kontext complete the pipeline. A single RTX A6000 produces a reported instance in under1 minute, without a stagewise/remote-service timing breakdown. Automatic metrics use 30 random samples;60 volunteers choose visual/text preferences over10 examples. Robustness uses 100 skeletons per complexity bin: joint counts<25/[25,40]/>40 and counts of degree≥3 nodes<3/[3,5)/≥5. Classification and LLM failures are separate marginals without a joint-failure table. Fix source assets,skeleton initialization and part labels separately before comparing LLM layout,skinning,16³/64³ interpolation,image editing and final SLAT refinement. Record stage success conditions,retries,generated/manually assembled inputs and remote-call latency,while retaining the original timing scope of the A6000 under1minute statement.

### Data and split units

The method adds no new training and uses pretrained TRELLIS/Puppeteer/LLM/image-editing priors; source assets and skeletonizable categories determine coverage. Automatic30 examples, human10 examples/60 participants and 3 bins of 100 skeletons are different units, not one total of independent generated assets. The main paper gives no unified train/validation/test split, prompt deduplication or complete source-asset license list. The author project links the paper/examples; backbone, generated-asset and third-party-model rights remain separate. First arXiv2026-01-06 and formal CVPR2026-06 are distinct timelines.

### Metrics

CLIPScore and VQAScore measure text–render alignment. Main-table visual/text numbers are human preference shares; VQA 1 uses CLIP-FlanT5 and VQA 2 ShareGPT4V. Keep complexity, per-bin denominators and serial dependencies for module-failure rates; unknown overlap prevents adding them into a pipeline failure rate. Surface CD, seam geometry, topology, articulation and contact mechanics need separate endpoints. Fixed voxel support and image-style agreement alone do not guarantee these properties. If both modules label failures on the same100-case cohort with matched events,the union failure rate lies between max(pA,pB) and min(1,pA+pB). Table3 marginals conditionally imply easy5–9%,medium7–12% and hard11–19%. These are mathematical bounds under the same-population assumption;measured pipeline rates still require a joint table and stage-gate denominators.

### Results and ablations

Main CLIP .2878/VQA .9254 compare with OmniPart .2690/.8151; visual preference is 66.67% and text preference 85.40%. Removing LLM reasoning gives CLIP .2573/VQA 1 .6967, removing skinning .2664/.7090, and direct64³ interpolation .2695/.7326; full VQA 2 is .8496. Classification failures across easy/medium/hard are 5/5/8%, versus LLM4/7/11%, each with 100 cases per bin. These marginals do not uniquely determine an overall roughly10% failure rate. Under1 minute on a single A6000 is the reported condition, without a stagewise table fixing source assets/service latency. Table2 removes geometry-aligned image editing at CLIP.2532/VQA1.7990/VQA2.7075 and style consistency at.2806/.8359/.7902,versus full.2878/.9254/.8496. The no-interpolation label actually uses direct interpolation in64³ explicit SLAT space;retain its comparison with connecting16³ implicit structure before decoding.

### Conditions and limitations

Useful for creative composition when usable source assets and skeletons exist. Abstract unskeletonizable shapes, upstream generation failures and skeleton initialization limit coverage. Regenerated features still pass through a decoder at fixed SLAT coordinates, so test vertex/seam preservation and actual articulation independently. The 10-example preference study and 30 automatic examples support a finite comparison. Account separately for manual OmniPart assembly and other baselines’ inputs/manual work; adaptation-free inference, pretrained calls, source-asset generation and remote editing have separate budgets. Eq8 regenerates detail features at existing coarse voxel positions before decoding. Fixed support,preserved structure in a rendered image,and mesh vertex/normal/boundary correspondence impose different constraints. Check final edit fidelity through world-coordinate error,seams and multiview renders on matched edited/unedited regions.

## M3DLayout: A Multi-Source Dataset of 3D Indoor Layouts and Structured Descriptions for 3D Generation

Primary metadata authors: Zhang, Yiheng; Cai, Zhuojiang; Wang, Mingdao; Guo, Meitong; Li, Tianxiao; Lin, Li; Wang, Yuwang

Read-version authors: Yiheng Zhang; Zhuojiang Cai; Mingdao Wang; Meitong Guo; Tianxiao Li; Li Lin; Yuwang Wang

CVPR2026 open-access proceedings, 10 pages; publication month2026-06; exact day unknown;first2509.23728v1 dated2025-09-28,observedv3 dated2026-03-18 is a version record;the exact release day of the read formal CVF body is unspecified. · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.pdf) · [Code](https://github.com/Graphic-Kiliani/M3DLayout-code)

### Method

The output is a set of 3D OBBs with semantic class, center, size and yaw. Rule templates describe3D-FRONT; global/local multiview renderings let GPT-4o describe Matterport3D/Infinigen, followed by sampled human review. Diffusion jointly denoises object attributes; AR predicts objects from text and preceding objects. Asset retrieval fills layouts before rendering. These models generate3D structural state directly; new textured object geometry belongs to the later asset stage. Distinguish the dataset contribution from generative baselines.

### Experimental protocol

The formal CVPR version has 21367 layouts/433842 objects. FID/KID use separate source references with the same 1500 prompts across methods; retrieval/rendering also affect distributions. Human ratings use 42 participants/15 scenes/3 room types and 6 dimensions on a 1–5 scale. The main paper delegates exact train/validation splits, complete budgets and data ablations to a separate document; no details are inferred for its main table. Pinned configs specify120 diffusion slots, AR length121,1000 training timesteps, v-parameterization and loss_iou=true. Their actual-run relation to the printed epsilon objective is separate, with no measured collision rate. The training entry merges the same dataset configuration with train_data and val_data separately. A validation sampler with shuffle=false controls ordering;dataset switches still govern random description rewriting and small-object filtering. Fix evaluation samples and texts,and disable or record augmentation before comparing layout density and text matching.

### Data and split units

Formal layout counts are 5754/1684/13929 and instance counts39494/21212/373136 across the three sources; Inf contributes65.2% of layouts. The registered total is 433842, while size columns169966+263866=433832 differ by 10; preserve both original fields. Global descriptions, major-furniture relations and small-object arrangements use templates/GPT-4o/sampled human checks. Code is MIT; assets, scans and derived data at the author entry [Dataset](https://huggingface.co/datasets/Metaverse-AI-Lab/M3DLayout) require separate license checks. Keep versions and scene/room/house units distinct. Source-specific train/validation files alone do not establish house-level isolation or freedom from asset leakage. In formal Table1,Inf large/small counts117700/255426 sum to373126,10 below its Total373136;this row accounts for the total discrepancy,so retain the printed columns. The current author-repository inventory of Infinigen15999 scene rooms,15864 rendering rooms and5173 3D-FRONT rooms belongs to different versions/processing levels from the formal21367 layouts;do not merge them into one split total.

### Metrics

FID and KID use 3D-FRONT/Matterport/Inf references separately; the KID table uses a×0.001 display scale. CLIP is text–render cosine, and 1–5 human ratings cover text, visuals, richness, position, orientation and overall preference. Evaluation code uses ViT-B/32, truncates to 300 characters before tokenization and averages surviving pairs after exceptions. Preserve valid-pair denominators and long-text token settings:300 characters do not guarantee fitting the token window. Object count, density, collision/support relations and new-geometry quality are independent endpoints. CLIP first asserts equal numbers of text records and PNGs,then opens images by scene_index;equal counts still require ID-level correspondence. Long text keeps the first300 characters plus an ellipsis,and tokenization exceptions are skipped. FID/KID independently process image directories,so each metric family needs its own valid-population record.

### Results and ablations

Inf-reference FID is DIFF 70.85/AR 57.90 versus DiffuScene 102.12; Matterport gives 87.89/107.58 versus 98.03;3D-FRONT gives 57.64/87.98 versus 29.47. Inf KID is 50.94/41.04 versus 75.49 under the same×0.001 scale. CLIP is DIFF .2001/AR .2026 versus .1982. Density examples with 8/26/41 boxes form one qualitative prompt family, not test-wide count accuracy. The paper describes most3D-FRONT scenes as5–12 objects and most generated scenes as>12; fixing object counts and retrieval helps interpret FID tradeoffs.

### Conditions and limitations

Useful for structured-text-conditioned indoor OBB layouts and small-object distributions. Rendered FID gains, an IoU-loss switch and physical feasibility need separate acceptance criteria. Original split IDs, cross-source duplicates and test statistics are not fully specified alongside the main table; complete budgets remain unknown. Release-level augmentation settings reach both train/validation loaders, including random small-object filtering and description sampling. Fix evaluation switches, seeds and valid-pair counts before comparing density/CLIP. Paper totals and repository scene/room/house inventories are distinct; code MIT does not grant all data/weight rights. Map the formal epsilon objective,release v configuration,normalization statistics,augmentation switches and rendering/retrieval version to one experimental profile. Fix test IDs stratified by source,room/house and object count,then report FID/KID alongside collision/support metrics to separate density-distribution changes from structural quality.

## PrITTI: Primitive-based Generation of Controllable and Editable 3D Semantic Urban Scenes

Tze, Christina Ourania; Dauner, Daniel; Liao, Yiyi; Tsishkou, Dzmitry; Geiger, Andreas

**Read version and byline:** CVPR 2026 CVF OA body (12 pages) · Christina Ourania Tze; Daniel Dauner; Yiyi Liao; Dzmitry Tsishkou; Andreas Geiger

CVPR2026 open-access proceedings, 12 pages; citation month2026-06; exact release day unknown · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.pdf)

### Method

Ground rasters for 5 classes and object branches for 11 cuboid/ellipsoid classes form a joint LVAE. Objects encode3 center coordinates and 6 Cholesky extent parameters, plus category/existence features. A Transformer followed by center-based scatter-mean maps them into a 2D grid, concatenated with CNN ground latents. DETR queries and Hungarian matching reconstruct objects. A frozen LVAE supplies DiT training latents with vegetation-density conditioning through adaLN-Zero. RePaint fixes ground channels/spatial regions;50% overlapping windows extend scenes. Photorealistic views use a separate semantic-map-conditioned ControlNet.

### Experimental protocol

KITTI-360 provides ego-centered64×64m blocks at 61913 training/1233 test poses and 16 merged classes. The paper aims to minimize spatial overlap; exact split IDs are outside the main table. Ground resolution is 256², channels per branch32, with 6 layers each in object encoder/decoder and 514 queries. Generation uses training references and 256² semantic BEV maps for FID/IS; P/R use 1000 maximally spaced references and k3. Each method generates as many outputs as references with 250 DDPM steps. PrITTI balances3 vegetation labels without CFG; baselines are unconditional. Timing averages100 samples, accumulating hierarchical stages. Main-text hardware/full training budgets remain unknown.

### Data and split units

The 61913/1233 counts are pose-centered layout blocks, potentially sharing nearby city content; preserve spatial grouping and scene identities. KITTI-360 supplies primitive/ground annotations merged into 16 categories, with 11 object and 5 ground representations. The paper delegates Argoverse2 to a separate supplement; its main table supports KITTI-360 only. Original data, annotations and backbone rights follow their respective terms. Formal CVF June2026 and first arXiv2025-06-23 are separate dates; the formal PDF release day is unknown.

### Metrics

Reconstruction IoU is foreground occupancy; mIoU excludes empty space. AP3D excludes vegetation ellipsoids and averages IoU thresholds .05–.50, while AP50 fixes .50; height MSE has a×10^-2 table scale. Generative FID/IS/P/R describe semantic BEV distributions against training references. Native 2.52MB is per-sample representation storage, not peak GPU memory or model weights. Primitive editing, ground–object consistency, road connectivity/collisions and photorealistic texture have separate endpoints. Match conditioning distributions, reference selection and budgets before ranking generation metrics.

### Results and ablations

DiT-B P/R .712/.491 and FID73.952/.58s compare with XCube level2 at .482/.230 and 94.822/3.50s. DiT-L gives FID71.028/1.78s, versus XL71.735/2.11s; XL recall .616 exceeds L .545 while FID moves oppositely. Native 2.52MB comprises2.50 ground/.02 primitives. Voxel mIoU70.27 trails XCube79.47 and SemCity-1M93.81. Split latents give AP62.12 versus 53.78 and MSE .0075 versus .0355. Separate ground training lowers MSE to .0059, while joint object AP62.12 exceeds60.28.

### Conditions and limitations

Useful for coarse3D semantic layouts and primitive-parameter editing; photorealistic appearance requires another generator. The encoder writes h=H/2^d, while settings call d=8 the downsampling factor. With H=256, the two scale interpretations yield1 or32; exact latent grids/compression budgets require a fixed implementation convention. Retain this local notation boundary. Training references, balanced conditions and one semantic BEV view do not establish unseen-city generalization, road connectivity or driving safety. Editable primitives and physically usable scenes have separate endpoints.

## Breaking the 3D Dataset Bottleneck: Fast Scalable Generation of Aligned 3D Assets from Scratch for Category 6D Pose Estimation and Robotic Grasping

Primary metadata authors: Guillaume, Duret; Mazurak, Danylo; Zara, Florence; Peters, Jan; Chen, Liming

Read-version authors: Duret Guillaume; Danylo Mazurak; Florence Zara; Jan Peters; Liming Chen

CVPR2026 open-access proceedings, 10 pages; citation month2026-06; exact release day unknown · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.pdf)

### Method

An LLM expands category geometry prompts; SD3.5-medium generates images that are manually filtered. DepthFM supplies depth, and a depth-conditioned SD3.5 ControlNet generates 10 texture variants per parent before Hunyuan3D-v2.0 produces meshes. BlenderProc supports fully synthetic and real-background/shadow mixed rendering with RGBD, masks, NOCS and 6D labels. SAPIEN uses V-HACD collision decomposition, category-based scales/densities and pile/packed scenes for grasp supervision. Attribute gains separately to assets, rendering domains and policy training.

### Experimental protocol

Each category uses 100 depth parents×10 textures for 1000 outputs. GenNOCS has 6 categories/6000 meshes/600K images; GenOmni has 153 categories/153K meshes/1.2M images. The 5 roughly 100K-image data ablations evaluate DualPoseNet on REAL275; full-data/refinement Avg 58.49 is separate. Grasp training selects100 objects per category,600 meshes total, and crosses native/randomized textures. Real tests report36 unique objects/108 pose estimates with separate detection/grasp percentages; actual grasp-trial denominators are unknown. Filtering under 10min/category and about 2h manual NOCS preparation are distinct. Image-to-mesh under 1min and roughly 3min/asset for the pipeline cover different stages. For the roughly100K-image Table5 comparisons,fix DualPoseNet and the REAL275 test before changing mesh source and shadows separately. Retain all four texture train/test cells:native→native,random→native,native→random and random→random. Record real grasp attempts/successes and detection conditions by category;108 pose estimates do not supply every grasp denominator.

### Data and split units

GenNOCS3D/6D and GenOmni3D/6D distinguish meshes, categories and annotated-image counts. Texture siblings sharing100 depth parents call for parent-grouped leakage checks; full parent IDs/train–validation/category isolation are unspecified. Mixed rendering reuses real RGBD backgrounds/depth/shadows, so synthetic target labels and real pixel sources are separate. NOCS REAL275 is a downstream test, distinct from simulated grasping and the 6-class real evaluation. dataset, backbone-model and asset rights require separate confirmation. Formal CVF month is 2026-06; first-draft and exact formal-PDF dates remain unknown. Split all10 texture siblings from each depth parent together. Carry parent ID,prompt,filtering selection,geometry-generation seed and real-background ID through meshes/images. Keep separate inventories for the full153-category generation population and6-category grasp subset before testing unseen parents,backgrounds and categories.

### Metrics

Canonical-orientation consistency is reported separately for NOCS/Omni categories without one explicit angular tolerance or sampling confidence interval. Pose evaluation uses symmetry-aware rotation/translation thresholds and IoU 50/75. Avg averages10 heterogeneous threshold metrics; it is not one pose-correctness probability. Simulation measures grasp success, bidirectional surface error bi and voxel IoU. Real detection/grasp percentages retain separate denominator semantics. Measure template-related shape diversity, alignment, downstream completion/grasping and source-asset quality independently.

### Results and ablations

Depth conditioning gives NOCS orientation consistency 97% versus text 57%, with 96% across 153 Omni classes. Around100K mixed/shadow images yield Avg 34.75 versus fully synthetic 33.10 and no-shadow30.83; full-training/refinement 58.49 uses another protocol. Native simulation gives grasp .8679/IoU .475 versus CenterGrasp .7896/.314. Randomized training/testing gives .8784, whereas native training→random testing .8264 slightly trails CenterGrasp .8271. All three real laptop grasp rates are 0 despite100% detection for two custom models. NOCS-model bottle grasp 46% trails the baseline50%; retain category tradeoffs. Calculated from Table5:adding shadows changes Avg by34.75−30.83=3.92 for generated meshes and33.24−29.07=4.17 for original NOCS meshes;replacing meshes with shadows fixed gives34.75−33.24=1.51. These are score differences under that training protocol;the gap to full-data/refinement58.49 cannot be attributed independently to meshes or shadows.

### Conditions and limitations

Useful for category-conditioned aligned assets and task-data generation; pretrained models, manual filtering and real backgrounds are input conditions. The 1000 outputs share100 depth parents, so output counts do not imply independent shape samples. Keep full-data,100K ablations, simulation texture crossings and real percentages separate:87.8% is simulated. Alignment criteria, parent splits and real grasp denominators constrain generalization comparisons.  Real laptops have detection100% for both custom models and grasp0%,supporting separate diagnosis of localization and executable grasping. Per-category sample counts,geometry quality,collision proxies and gripper constraints determine the scope of that finding. Specify rotation tolerance,symmetry handling and independent-parent denominators before comparing alignment rates with downstream pose/grasp success.

## OMGTex: One-stage Multi-style Facial Texture Reconstruction without Geometry Guidance

Primary metadata authors: Xiao, Zitong; Qiu, Yuda; Ye, Zisheng; Han, Xiaoguang

Read-version authors: Xiao, Zitong; Qiu, Yuda; Ye, Zisheng; Han, Xiaoguang

CVPR2026 open-access proceedings, 10 pages; citation month2026-06; exact release day unknown · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.pdf) · [Code](https://github.com/XZT24/OMGTex)

### Method

A conditional LoRA on FLUX.1-dev learns face-image-to-corresponding-UV texture mapping with flow matching. A specialized texture-landmark detector and squared L2 energy against canonical positions provide iterative inference-time gradient correction. CANVAS pairs use AvatarTex3D geometry/NICP registration, projection/completion and StyleGAN optimization, followed by FLUX.Kontext augmentation and artist revision. Editing replaces single/double-stream features and supervises intermediate block groups to separate identity, style and regions. The primary task reconstructs the corresponding face texture.

### Experimental protocol

Tests use 1000 random FFHQ images,1000 LPFF images and 500 dedicated CANVAS examples. Results share FLAME UV and FreeUV geometry for rendered PSNR/SSIM/LPIPS/FID. Main-text training pair totals, identity-level train/validation isolation, compute and exact sampling steps are unknown. Reported time is 7s versus AvatarTex90/Soap360/FreeUV20, without one main-text hardware/preprocessing boundary. Figure 1 explicitly overlays cropped input glasses on display renderings; distinguish display processing from UV-model output. That caption alone does not establish whether all quantitative tables use this overlay.

### Data and split units

CANVAS pairs multistyle face images with UV maps through existing face textures, AvatarTex geometry, Kontext augmentation and artist edits; FFHQ/LPFF supply real-face tests. The 500 CANVAS test examples are sample counts; identity/style-family independence, source-pair sibling groups and total training size are incompletely specified. Face-only inference, geometry-dependent training targets and shared rendering geometry are separate conditions. arXiv v1 was first submitted on 2026-05-25; the reviewed CVF paper has a proceedings month of 2026-06. Original-data, backbone and derived-texture rights remain separate.

### Metrics

Rendered PSNR/SSIM/LPIPS/FID and landmark L2 measure appearance and UV component position separately. Interpret comparisons under fixed canonical UV/shared geometry. RGB maps, relightable PBR, occlusion completion and local-edit preservation need distinct tests. Spectral SNR concerns observability; training gradients also depend on loss/time weighting, so a natural-image spectrum alone does not fix high-frequency supervision strength. One-stage describes pipeline organization; report exact NFE and gradient-correction counts with the configuration. For structural guidance,report UV landmark L2 from the same landmark detector alongside rendered metrics,and aggregate by identity/source-pair family. Record measured canonical-energy improvements,the natural-image spectrum hypothesis and actual loss/time weighting separately;fix the backbone and sampling budget when comparing gradient guidance with ControlNet.

### Results and ablations

CANVAS gives PSNR27.22/SSIM .77/LPIPS .26/FID43.55 versus FreeUV24.46/.75/.31/50.89. Removing gradient guidance gives 25.16/.73/.30/50.19 and landmark L2 of 2.98 versus full 1.35. ControlNet gives 25.93/.75/.29/48.64 with L2 of 2.64. FFHQ full 29.75/.82/.18/28.12 trails optimization-based AvatarTex30.03/.85/.16/22.15; LPFF full gives 28.92/.80/.23/36.78. Style/eyebrow/mouth edits are mainly qualitative, without a complete local-preservation success rate.

### Conditions and limitations

Useful for canonical UV reconstruction of an observed identity and its style/regional editing. Canonical UV, specialized landmarks and geometry-built training targets are structural priors. Rendered gains alone do not establish new object geometry, PBR decomposition or arbitrary-topology transfer. Main evaluation targets same-identity reconstruction; editing distributions and local preservation have separate tests. Match identity families and rendering geometry when comparing style generalization/occlusion recovery. Retain the reported 7s condition; unknown steps/hardware prevent interpreting one-stage as1 NFE.

**Author implementation profile：** The author infer.py example uses FLUX.1-dev,single-condition LoRA,512×512 output,cond_size=512,max_sequence_length=512,25 steps,guidance_scale=3.5 and gradient_guided_refine=False. Specify this switch and the actual checkpoint when comparing base diffusion output,gradient-guided texture alignment and subsequent texture optimization. The repository describes two checkpoint variants; report fidelity and style generalization by selected version. Author-owned source has a root MIT license; EasyControl and FLUX model conditions are separate.

## FISHuman: Fine-grained Single-image 3D Human Reconstruction via Multi-view 4D Remeshing

Primary metadata authors: Liu, Hanxi; Men, Yifang; Lian, Zhouhui

Read-version authors: Liu, Hanxi; Men, Yifang; Lian, Zhouhui

CVPR2026 open-access proceedings, 12 pages; citation month2026-06; exact release day unknown · CVPR 2026

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.pdf)

### Method

Dual-stream Wan2.1 LoRA first learns RGB/normal distributions, then replaces1 of every 4 shared DiT blocks with a cross-modal module. Second-stage training disables cross-modal attention with 30% probability. Inputs include the observed image, estimated normals and DWPose; an independent repose model optionally prepares an A-pose. Normal/silhouette differentiable rendering optimizes canonical mesh vertices with split/collapse/flip. A separate view-index MLP predicts offsets from detached coordinates. Laplacian and edge-length-difference ARAP regularize deformation; each deformed view fits one shared UV map. The final output is the front-view deformed mesh.

### Experimental protocol

Training selects 1559 THuman2.1 scans with 25 RGB/normal views each at 480p on 2 A100s, using AdamW lr1e-4. Full training duration/LoRA rank are unknown. Optimize a static mesh for 300 steps, canonical/offsets jointly for 200 and UV for 500; Lap/ARAP weights are .4/.03 and TV .5. Tests use 100 random2K2K subjects and 50 Sizer subjects. Arbitrary poses receive quantitative evaluation; A-pose conversion is mainly qualitative. Human3Diffusion training includes 2K2K, a separate baseline-overlap condition. Single-A6000 stages take5min video,2min remeshing and 10s UV, totaling 430s.

### Data and split units

THuman2.1 training scans,2K2K/Sizer test subjects and SHHQ/self-collected qualitative images are different sets. The 25 paired RGB/normal views per scan are correlated observations; complete identity-level cross-source deduplication, validation proportions and synthetic-view isolation are unspecified. Video priors complete backs/occlusions, while later mesh fitting targets the input identity. Data, Wan2.1, repose models and external rigging tools have separate rights/access terms. Formal CVF month is 2026-06; first-draft/exact PDF dates remain blank.

### Metrics

Geometry uses CD/P2S in centimeters and NC separately. Rendered PSNR/SSIM/LPIPS evaluate the observed identity’s appearance. The 4D index is a view: distinguish canonical mesh, view-specific deformations and the final front-view output from physical-time motion. Shared connectivity/UV correspondence and unique canonical decomposition need separate verification. Canonical/offset compensation can preserve the same deformed result, so canonical interpretation requires explicit anchors. Editable appearance, standard rigging and measured animation stability have different endpoints. Detached canonical coordinates control the offset network’s backward-gradient interface;canonical and offset states still receive joint supervision through deformed rendering. Export canonical geometry,per-view deformations and the front-view mesh separately,and compare regularization/anchoring conditions under the same normal/silhouette supervision.

### Results and ablations

On 2K2K, CD .817/P2S .778cm, NC .858 and PSNR24.49/SSIM .917/LPIPS .086 compare with PSHuman1.133/1.062, .828 and 23.03/.906/.105. Sizer gives CD1.243/P2S1.161, NC .768 and PSNR20.38 versus PSHuman1.570/1.462, .753 and 19.61. Without CMA, PSNR23.14/SSIM .9064/LPIPS .1015; without 4DR,23.87/.9142/.0970; full 24.49/.9173/.0858. Video/geometry/UV stages take5min/2min/10s separately, beyond one feed-forward pass.

### Conditions and limitations

Useful for inverse reconstruction and occlusion completion of a person from one image. Video priors generate guidance; the 3D stage fits that case’s renderings/normals. View-conditioned deformation absorbs guidance differences; physical motion and canonical uniqueness need independent constraints. Report front-view mesh export, external A-pose conversion and standard rigging budgets separately. Arbitrary-pose errors and qualitative animation/garment edits concern different populations. Retain the roughly 7min10s pipeline and training-overlap conditions; this main table does not directly test real-motion reconstruction or new-identity distribution coverage.

## FullPart: Generating each 3D Part at Full Resolution

Ding, Lihe; Dong, Shaocong; Li, Yaokun; Gao, Chenjian; Chen, Xiao; Han, Rui; Kuang, Yihao; Zhang, Hong; Huang, Bo; Huang, Zhanpeng; Wang, Zibin; Xu, Dan; Xue, Tianfan

arXivv1,2025-10-30,15 pages; formalICLR2026 identity recorded separately from the read preprint · ICLR 2026

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.26140v1)

### Method

Three stages use conditional flow matching. TripoSG vecsets encode each box as an 8-vertex/12-triangle mesh latent; TRELLIS-style explicit voxels generate part structure and refine textured meshes. Each part is normalized to[-1,1]³ with its own64³ grid. A global branch/part IDs preserve holistic context while intra/inter-part attention alternate. Centers and 8 corners map to 2048³ global addresses;9 positional embeddings plus the part ID encode physical voxel extent. The 2048 address scale is distinct from each local64³ geometry grid.

### Experimental protocol

PartVerse-XL reports 40K objects/320K parts across over 200 categories, with 100 manually selected untrained test objects. Training uses 8 A100s: layout 96h/batch 64, structure 144h/batch 8 and texture 144h/batch 8. Training keeps the 30 largest boxes. Select 1 of 24 rendered views/object, drop conditions with probability .1 and use CFG3.5. Inference filters malformed boxes and applies NMS IoU .7; sequential sampling for over 30 parts fixes previous global tokens. Part-CD uses matching layout boxes; layout-generation error and local geometry are separate. The main table does not give complete inference latency/memory.

### Data and split units

PartVerse-XL draws from Objaverse-XL. Connectivity/UV/material cues and SAM-2/Samesh presegmentation precede Blender-based human merging/splitting/filtering, retaining textures. Qwen2.5-VL captions use corresponding whole-object/isolated-part views. Distinguish40K objects,320K parts and 100 test objects; identity/asset-family split IDs, validation proportions and per-asset licenses are not fully listed. The author [project](https://fullpart3d.github.io/) links resources; data, models and source assets have separate rights. First/read arXivv1 is 2025-10-30. Formal ICLR2026 identity is separate, with exact publication month/day unknown.

### Metrics

Global F-score at threshold .1, CD and ULIP alignment differ from Part-CD under matching boxes. Full distance-normalization/squaring conventions are not detailed; match scales for absolute cross-dataset comparisons. Per-part 64³ resolution,2048³ address coordinates and the 30-part cap are different budgets. All-token inter-part attention scales with the total part/token population. Semantic parts, mesh-interface correspondence, articulation and collision/assembly validity need separate measurements; visual edit preservation and quantified stability are separate endpoints.

### Results and ablations

On 100 objects, FullPart gives F-score .81/CD .11/Part-CD .36/ULIP .24 versus OmniPart .77/.15/.42/.22. TRELLIS gives global .71/.16/ULIP .21, without applicable Part-CD. Center-only encoding, raw-metadata parts and a shared global grid receive same-budget qualitative ablations without a numerical table. Adding/deleting/stretching boxes fixes clean/noised latents for unchanged parts; visual examples support local detail preservation without a population-wide zero-drift or physical-part success rate.

### Conditions and limitations

Useful for native image/text-conditioned part-aware3D assets. A fixed grid per part improves small-part capacity, while training retains only the 30 largest boxes: report coverage alongside detail accuracy. Multiround extension also needs duplicate-part/layout-stability checks. The 100 manually selected tests and box-matched Part-CD constrain generalization. Frozen part latents and invariant world-coordinate meshes/interfaces require separate verification; textured meshes do not alone establish articulation or physical usability. The methods and experimental values above correspond to the15-page arXiv2510.26140v1 dated2025-10-30. The ICLR2026 proceedings record spans45856–45876, totaling21 pages, and supplies the formal conference identity. Match content between the two versions against their respective bodies.

## Structured 3D Latents for Scalable and Versatile 3D Generation

Primary metadata authors: Xiang, Jianfeng; Lv, Zelong; Xu, Sicheng; Deng, Yu; Wang, Ruicheng; Zhang, Bowen; Chen, Dong; Tong, Xin; Yang, Jiaolong

Read-version authors: Jianfeng Xiang; Zelong Lv; Sicheng Xu; Yu Deng; Ruicheng Wang; Bowen Zhang; Dong Chen; Xin Tong; Jiaolong Yang

Formal CVPR 2025 paper,12 pages; exact release day unknown · CVPR 2025

[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2025/papers/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.pdf) · [Code](https://github.com/microsoft/TRELLIS)

### Method

A default 64³ sparse grid has roughly 20K active voxels. Project and average DINOv2 features from 150 views per asset into 8-dimensional local latents. Gaussian rendering first trains the encoder; freeze it and separately train RF and FlexiCubes mesh decoders, upsampling meshes to 256³. Two independent rectified-flow models generate structure and then local SLATs. Count shared latents and specialized output heads separately. Fixed structure enables detail variation; Repaint-style local edits resample only selected regions.

### Experimental protocol

Use roughly 500K Objaverse-XL/ABO/3D-FUTURE/HSSD assets, GPT-4o captions and 150 rendered views per asset, with CFG drop0.1. Basic/Large/XL have 342M/1.1B/2B total parameters. XL uses64 A100 40GB GPUs for 400K steps/batch256 at lr1e-4. The paper describes CFG3 and 50 sampling steps. The pinned source has independent structure/SLAT sampler configurations; record each stage configuration and call count. Quantitative tests use Toys4K, normally Gaussian appearance and mesh geometry. Preference tests use 68 AI text/67 AI image conditions and over 100 participants. Table4 changes the current stage at Large scale while keeping the other stage at XL;interpret structure/local-generation ablations separately. Table5 reports the overall B/L/XL capacity comparison independently. Record each sampler’s time coordinate,step sign,CFG and actual call count before summing structure,SLAT and output-decoder time.

### Data and split units

The 500K assets come from Objaverse-XL, ABO,3D-FUTURE and HSSD; Toys4K is described as excluded from training. Assets,150 rendered views per asset and 68 text/67 image preference conditions have different units. Complete asset-family splits, validation proportions and near-duplicate IDs are unspecified in the main text. Novel AI conditions do not establish semantic isolation from training assets. Official [project](https://trellis3d.github.io/) and [source](https://github.com/microsoft/TRELLIS) provide entry points. MIT root-source, data, model and upstream-component terms differ. First manuscript date2024-12-02 is retained from the existing arXiv record. The read 12-page formal CVPR2025 paper has proceedings month2025-06, exact release day unknown.

### Metrics

Group AE appearance PSNR/LPIPS separately from mesh CD/F-score/normal rendering. Generated FD/KD uses distinct Inception-v3, DINOv2 and PointNet++ features; Table2 displays KD×100. CLIP and human preferences have their own condition populations. Gaussian/RF appearance and mesh geometry come from different decoders. The 64³×8 and 32³×64 configurations change spatial organization and channels; preserve sparse active-token counts and time complete sampling separately from decoding. The paper’s CFM path is x(t)=(1−t)x0+tε,with target velocity ε−x0. Sampling from noise to data requires checking integration direction in that same time coordinate. Evaluate fixed-structure detail variation,local-latent editing and complete-mesh surface preservation through separate endpoints.

### Results and ablations

AE Gaussian PSNR/LPIPS is 32.74/0.025 and mesh CD/F-score is 0.0083/0.9999; RF appearance PSNR32.19 is separate. Toys4K image generation gives Inception FD9.35 versus InstantMesh20.22 and PointNet++ FD2.03 versus 9.63. These image results use Large; the XL image columns are blank. At64³×8, PSNR32.74 exceeds31.85 for 32³×64. Text Large→XL DINO FD improves238.60→237.48 modestly. Text67.1%/image94.5% human preferences are separate from FD populations.

### Conditions and limitations

Useful for native multi-format asset generation and local latent editing. Shared SLATs still require specialized decoders and separate structure/local sampling stages. Gaussian translucency differs from full physical PBR or transparent mesh materials. Test frozen latents/coarse structures and invariance of complete decoder surfaces separately; edits are primarily qualitative. Match features, renderers, training/semantic coverage and AI preference conditions for FD/KD comparisons. Mesh decoding uses rendering supervision and finite 256³ output, requiring separate topology evaluation.

## HilbertGen-3D:Hilbert--Multifractal Conditioning for Topology-Aware 3D Generation

Zhang, Ziyi; Li, Shixuan; Nakahira, Yorie; Bogdan, Paul; Qu, Guannan

**Read version and byline:** arXiv 2610.22720v1 (2026-10-15) · Ziyi Zhang; Shixuan Li; Yorie Nakahira; Paul Bogdan; Guannan Qu

arXiv2610.22720v1,2026-10-15;accepted at NeurIPS2026,formal proceedings publication date unspecified. · NeurIPS 2026 (accepted)

[Paper](https://neurips.cc/virtual/2026/poster/152101) · [PDF](https://arxiv.org/pdf/2610.22720v1) · [Code](https://github.com/shixuanli01/HMC-DiT3D)

### Method

HilbertGen-3D serializes normalized voxel masses along a Hilbert curve and encodes windowed multiscale sequences with a Transformer. An MLP embeds generalized dimensions at q=1/2/3 as global conditions. Geometry patches and HMC sequences fuse through 128 Perceiver bottleneck latents, with global descriptors modulating AdaLN and a DiT-3D denoiser predicting point-cloud noise. Training extracts conditions from clean shapes; generation separately uses a train-bank sample or a standalone condition VAE, followed by the same encoder. Hilbert sequences provide spatial ordering; generalized dimensions summarize mass scaling.

### Experimental protocol

Chair/Airplane/Car from ShapeNet form the main experiment. The configuration uses 2048-point clouds, 32³ voxels, patch4 and1000 DDPM steps, with batch512 for10000 epochs, HMC scales3/4/5, window64 and bottleneck depth4. The separate condition VAE uses latent64, batch256, 2000 epochs and beta0.05. Main tables separate bank/VAE conditions. Airplane ablations use batch128/2000 epochs; sensitivity uses4 seeds0/11/12/13 and validation N664. Source also exposes a default reference/test condition path; explicitly choose the corresponding bank/VAE source for those tables and fix the evaluation split/grouping protocol.

### Data and split units

The ShapeNet overview contains51127 shapes/55 classes; main comparisons train Chair/Airplane/Car, with Lamp/Vessel in the samePDF appendix. Category scope and whole-library size are separate. Build the inference bank from the train split; the VAE learns training-shape condition distributions, and evaluation references have a separate split. Code configurations sample2048 points per shape; the validation scorer selects points10000:12048 per file and averages8-vs-8 groups over3 permutations. Identify this interface separately from main-table/sensitivity settings. The author repository provides method code; ShapeNet access/licenses follow the original dataset release.

### Metrics

CD/EMD define generated-to-reference point-cloud distances for percentage1-NNA and COV. Interpret1-NNA using absolute distance from50%, including values below50; COV measures the reference-shape share covered by generated samples, with geometry quality assessed separately. Keep main bank/VAE tables, smaller ablations and validation-group statistics distinct. Hilbert reordering preserves voxelized mass and generalized dimensions are order-invariant; holes, connectivity and Betti/persistent-homology properties need independent topology measurements.

### Results and ablations

Chair VAE CD/EMD1-NNA is50.25/48.42 versus TopoDiT48.87/46.53; COV is54.32/54.83 versus TopoDiT56.67/57.12, while bank COV is57.62/57.98. Car VAE1-NNA is51.14/49.81 and bank COV56.82/57.86. Condition sources trade distribution matching against coverage. In Airplane ablation, removing the global embedding gives EMD1-NNA53.58, closer to50 than the full53.66. Removing the bottleneck gives CD1-NNA60.00 versus full55.57, and COV55.92/55.83 versus60.98/59.27.

### Conditions and limitations

Calibrate mass statistics/spatial sequences across orientation, sampling density and normalization; finite-scale descriptors do not establish topological equivalence. The bank is a nonparametric condition library, the VAE a learned prior, and reference conditioning a separate input task; compare them with explicit provenance/splits. Main experiments have limited category scope and long DDPM sampling. Bottleneck latent count excludes HMC extraction, encoding and complete sampling costs. Point-cloud distribution metrics remain separate from editable meshes, materials, physics and downstream tasks.

**Versioned protocols:** [Condition provenance and identities](#hilbertgen-3d-condition-provenance-and-sample-identities)

## Dream-Cubed: Controllable Generative Modeling in Minecraft by Training on Billions of Cubes

Primary metadata authors: Merino, Tim; Earle, Sam; Iwai, Ryunosuke; Togelius, Julian; Cetin, Edoardo

Read-version authors: Tim Merino; Sam Earle; Ryunosuke Iwai; Julian Togelius; Edoardo Cetin

arXiv2604.22847v1,2026-04-22;accepted at NeurIPS2026,formal proceedings publication date unspecified. · NeurIPS 2026 (accepted)

[Paper](https://neurips.cc/virtual/2026/poster/139806) · [PDF](https://arxiv.org/pdf/2604.22847v1) · [Code](https://github.com/SakanaAI/DreamCubed)

### Method

Dream-Cubed generates native32³ Minecraft categorical block IDs. A shared approximately280M-parameter, 25-layer, width768, 8-head DiT injects biome/time through AdaLN. It compares MD4 masked categorical diffusion with v-prediction DDPM on fixed16-dimensional block-name embeddings. MD4 updates masked positions while preserving unmasked blocks, enabling hard user-block conditions. The paper extends worlds by sequential window generation with fixed overlap blocks. Native blocks carry geometry, appearance and game semantics without a learned geometry-codec interface.

### Experimental protocol

Generate100 samples per biome, 1500 rendered images across15 classes. Compute FID against validation references and subtract a real-reference FID using100 held-out chunks. Compare MD4/DDPM at patch2 with the same backbone; MD4 also uses patch4. Appendix training uses batch512/4 H100 GPUs, 20 epochs for patch2 and160 for patch4 to match patch-token counts, CFG dropout0.2 and sampling scale4.0. Training text reports approximately192 GPU-hours for all models, without per-model allocation.19 Minecraft-experienced institutional participants perform2AFC with rotatable views; retain clustering of repeated trials by participant.512 model-vs-model trials assess FID agreement. Patch2/4 use4096/512 patch tokens. Matching token exposure with20/160 epochs gives patch4 an8-fold greater number of chunk exposures;attention/MLP costs and measured GPU time remain separate. Each2AFC side displays4 chunks from one source,so a trial compares source sets;retain dependencies from shared biome,participant and repeated sampling.

### Data and split units

Minecraft1.12.2 uses32³ chunks as asset units. The core vocabulary has117 blocks; 6 human-authored maps add358762 chunks and expand it to177 blocks. The p3 overview reports1667781 core chunks, while the15 Table1 rows sum to1846052, including178271 Village chunks; excluding that row gives1667781. The Natural subsection1521781 plus Cave146000 also equals the overview. Preserve these source-specific counts; unique deduplicated core size and set overlap are unestablished. Human maps were collected with creator permission; data, game assets and software have separate terms. The official repository links original data entry points.

### Metrics

Adjusted per-biome FID subtracts real-reference FID from generated FID and measures rendered appearance distributions. Separately assess block frequencies/vocabulary coverage, hollow interiors, subsurface structure, traversability and interaction tasks. Report2AFC win rate, trial counts and participants as separate units. Analyze FID/human agreement using the same generated samples, stratified by biome FID gap; distinguish CFG-prototypical preferences from realism. Keep training allocation, chunk sampling and H100 world-extension latency separate. Subtracting a fixed real-reference FID preserves model ordering within that biome;cross-biome means additionally require fixed class sets and weights. The fixed-source calc_fid path takes directory-to-directory FID and averages successful biome results,skipping a class if its reference directory is missing;the inspected path performs no real-reference FID subtraction. Record raw/adjusted conventions,actual class coverage and cached reference statistics before comparing run output with Figure2. Vocabulary coverage and JS exclude air;underground structure,traversability and user-condition accuracy each require separate endpoints.

### Results and ablations

The main text reports mean FID59.26/59.29 for MD4 patch2/DDPM patch2;Tables5,8 and9 retain these values without reference subtraction. Figure2 shows adjusted means13.36/13.38,and14.28 for MD4 patch4. Keep the main-text patch4 mean FID60.64 and Village patch2/4 values61.65/78.27 under their respective metric conventions. MD4 patch2 wins49.4% against DDPM patch2(158 trials) and67.1% against real chunks(173 trials),with biome adherence included in the judgment. Across512 model-versus-model trials,the lower-FID source wins54.3%;at FID gaps of at least15,it wins66.1%(109 trials). Tables8/9 report MD4 mean FID59.26/79.55/174.53 at1000/100/10 steps,versus DDPM59.29/55.15/65.79;sampling steps change the comparison between model families. Tables10/11 give non-air vocabulary coverage.503/.304 and block-name distribution JS.011/.022 for MD4/DDPM patch2. Each5×5 world takes over1 H100 inference hour;4×4 and user-block examples demonstrate finite-scale extension.

### Conditions and limitations

Rendered FID covers appearance; interior, subsurface and reachability properties require actual block-level measurements. CFG strengthens biome prototypes, and repeated preferences from19 experienced users support a limited participant population. Preserve original overview/per-biome count scopes without inferring a unique nonoverlapping total. Window-overlap consistency and long-horizon playable planning are separate endpoints. User conditions also include air to prevent burial. The older game version and vocabulary compression constrain expression; maps, rendering and complete training environments have resource requirements beyond selected code components. The base model’s15-class mean and Table5’s human-augmented21-class mean cover different class sets. The59.26-versus87.69 aggregate difference cannot isolate the effect of adding human data;first compare the shared15 classes. The selected fixed MD4 branch updates only masked positions,explaining preservation of given tokens;empty-mask training fallback,forced final reveal and sampling fallback still require their actual call configuration.

## Hi3DGen: High-fidelity 3D Geometry Generation from Images via Normal Bridging

Primary metadata authors: Ye, Chongjie; Wu, Yushuang; Lu, Ziteng; Chang, Jiahao; Guo, Xiaoyang; Zhou, Jiaqing; Zhao, Hao; Han, Xiaoguang

Read-version authors: Chongjie Ye; Yushuang Wu; Ziteng Lu; Jiahao Chang; Xiaoyang Guo; Jiaqing Zhou; Hao Zhao; Xiaoguang Han

ICCV2025 proceedings PDF,12pages,conference/proceedings month2025-10;independent PDF release day unspecified.First2025-03-28 retained from existing arXiv record. · ICCV 2025

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.pdf)

### Method

Hi3DGen bridges RGB to geometry through normal maps. Clean/noisy regression streams estimate normals:real-domain training precedes synthetic-domain finetuning of the noisy stream while freezing the clean stream. Geometry-latent training decodes predicted clean latents online and regularizes rendered normals from multiple views. DetailVerse supplies detailed synthetic geometry through prompt processing, FLUX images, TRELLIS generation and cleaning. Normal conditioning, online geometric supervision and synthetic data are three separately comparable components.

### Experimental protocol

Normal training combines real-domain data with20M RGB-normal pairs rendered from500K DetailVerse assets; geometry training uses170K cleaned Objaverse and700K DetailVerse assets. Evaluate normals on LUCES-MV and render generated geometry normals from22 views. The3D user-study pool contains300×6 generations:50 amateur users assess100×6 sampled outputs and10 professionals assess20×6. Images, methods and participants are distinct units. Dora comparisons use project-page examples; retain available inputs, sampling and training budgets for public/commercial methods separately. The main text gives no unified GPU budget.

### Data and split units

DetailVerse contains700K synthetic meshes; normal training uses500K of these assets to form20M image pairs, and geometry training also uses170K Objaverse assets. Approximately14M DiffusionDB raw prompts pass through LLaMA processing, FLUX.1-Dev generation, OrientAnything filtering, TRELLIS lifting and human/automatic cleaning. LUCES-MV evaluates real-world normals; complete train/test overlap controls are not detailed in the selected main text. Assets, RGB-normal pairs, prompts and rendering views are distinct units. Dataset, foundation-model and software terms follow their original releases.

### Metrics

NE is normal angular error in degrees; SNE emphasizes sharp-edge regions. Geometry-normal evaluation uses22 views, with image-to-normal scores separated from complete3D geometry and user preference. Preference concerns overall shape/local-detail consistency with the input image. Retain the original sharp-edge detector and mean/median convention for DetailVerse statistics. Visual sharpness, visible-surface consistency, hidden-surface accuracy and material quality are separate endpoints. Preserve the original inputs and populations for NiRNE normal metrics,22-view normal-to-geometry evaluation and the two preference groups. Track700K training assets,the500K subset and20M image pairs in their respective units.

### Results and ablations

LUCES-MV NE/SNE is21.837/26.628 degrees versus Lotus-d26.386/31.232. Removing DetailVerse gives22.209/28.324, removing dual streams21.918/29.520, and removing domain-specific training23.288/29.690. Final-geometry support for normal bridging and online regularization primarily comes from comparison images and the user study; normal-score tables do not directly measure complete3D accuracy or all surface error. DetailVerse sharp-edge mean/median is45773/14521, a detector statistic separate from mesh validity or absence of spurious detail.

### Conditions and limitations

Normal errors, noise and spurious high-frequency details can propagate into geometry; evaluate exact input-detail alignment independently. Frequency-domain SNR motivates the design, while supervision-gradient strength depends jointly on loss, noise and network. Eq4 calls a conditional score the true velocity; fix the probability path and target conversion when comparing them. Conditional example: for the specified path x_t=(1−t)x_0+tε with standard Gaussian ε, x_0=0, t=0.5 and ε=1 give x_t=0.5, path velocity1 and conditional score−2. This example concerns that specified path. Map the author model's target through its actual path, network output and score/velocity conversion separately. Compare Dora project examples, commercial outputs and differing budgets within their own settings. The paper focuses on geometry; full textures/PBR, manufacturing and physics have separate endpoints. Complete costs include normals, latent sampling, decoding and online training-time rendering.

## Baking Gaussian Splatting into Diffusion Denoiser for Fast and Scalable Single-stage Image-to-3D Generation and Reconstruction

Primary metadata authors: Cai, Yuanhao; Zhang, He; Zhang, Kai; Liang, Yixun; Ren, Mengwei; Luan, Fujun; Liu, Qing; Kim, Soo Ye; Zhang, Jianming; Zhang, Zhifei; Zhou, Yuqian; Zhang, Yulun; Yang, Xiaokang; Lin, Zhe; Yuille, Alan

Read-version authors: Yuanhao Cai; He Zhang; Kai Zhang; Yixun Liang; Mengwei Ren; Fujun Luan; Qing Liu; Soo Ye Kim; Jianming Zhang; Zhifei Zhang; Yuqian Zhou; Yulun Zhang; Xiaokang Yang; Zhe Lin; Alan Yuille

ICCV 2025 formal open-access main paper, 11 pages; proceedings month2025-10, separate release date of the read PDF unspecified. · ICCV 2025

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.pdf) · [Code](https://github.com/caiyuanhao1998/Open-DiffusionGS)

### Method

DiffusionGS adds noise to multiview RGB images. At each denoising step, clean conditioning views, noisy views and camera rays map to pixel-aligned 3D Gaussians, whose joint renderings predict clean x0 views. Shared Gaussians couple views through one 3D representation; 30 DDIM steps produce the final Gaussians. Mixed training constrains viewpoint position/orientation angles to retain overlap and uses separate object/scene depth decoders. RPPC encodes the closest point on each ray to the world origin together with direction, supplying a geometric parameterization bias.

### Experimental protocol

Object decoding uses depth0.1–4.2 and clips centers to[-1,1]³; scene depth is0–500. After mixed training, only the corresponding branch is fine-tuned. Mixed training uses32 A100 GPUs for40000 steps with batch16 per GPU, followed by64 A100 GPUs for object80000 steps/batch8 or scene54000 steps/batch16; increasing256² to512² adds20000 steps. RGB L2/VGG19 supervise denoising and novel views, with an object-distribution warm-up. Each evaluation instance has1 input/10 test views. The5.8-second256² A100 timing covers image-to-Gaussian inference; external text-to-image/video frontends require separate timing.

### Data and split units

Object training uses730000 Objaverse assets and220000 MVImgNet samples, retaining each source definition of a3D asset or multiview sample. Objaverse renders32 random views per object at50° field of view. Scene sources include approximately80000 RealEstate10K video clips and10510 DL3DV-10K videos spanning96 complex scene categories; video counts and mesh counts have different units. RealEstate10K uses its standard train/test split; object tests use ABO and GSO. Audit cleaning, cross-source overlap and true hidden-surface geometry by asset ID. The paper/author project provide resource entry points; original dataset access and licensing terms remain separate.

### Metrics

PSNR/SSIM/LPIPS assess selected test views; FID assesses rendered distributions. Measure consistency from shared3D rendering separately from hidden-geometry accuracy. The user study has27 participants rating14 objects on a1–7 scale; distinguish participants, objects and ratings. Table2 adds modules cumulatively, so each increment depends on previously enabled modules. For unit ray direction d, RPPC point p can be obtained from Plücker moment m by p=d×m, with inverse m=p×d. Fix rays, normalization and camera ranges when testing the learning effect of this parameterization. Record noisy RGB,predicted Gaussians and rerendered x0 at each step,then compare image denoising,cross-view shared state and final3D geometry separately. Table2’s17.63/20.57/20.94/21.73/22.07 forms a cumulative ablation;compare marginal results against the preceding configuration. Account separately for30-step DDIM,training and image-generation frontend costs.

### Results and ablations

ABO PSNR/FID is25.89/9.03 versus DMV3D23.69/32.28; GSO gives22.07/11.52. RealEstate10K gives21.63/15.87 versus Flash3D20.29/35.03. GSO cumulative PSNR follows17.63→20.57→20.94→21.73→22.07 for baseline, diffusion, distribution loss, mixed training and RPPC; FID follows118.31→47.86→28.41→17.79→11.52. User scores are5.89 versus DMV3D4.07, with inference5.8 versus31.4 seconds; LGM4.1 and DiffSplat4.3 have shorter reported latency.

### Conditions and limitations

A single image permits multiple hidden-surface interpretations; pair pixel metrics with mesh/depth measurements and occlusion strata. Overlap filtering and separate depth ranges define the mixed-training generalization setting. Fix one alpha_bar convention when comparing DDPM expressions: the formal Gaussian distribution gives conditional mean sqrt(alpha_bar)x_0, while the sampling expression uses alpha_bar x_0. For the conditional example alpha_bar=0.25 and x_0=2, the means are1 and0.5 respectively; specify the noise schedule, notation and target conversion. The later author Open-DiffusionGS is a separately reimplemented and retrained version, so interpret its configuration, speed and experiments within that version and evaluate original-paper tables under their original protocols. Selected implementation scope covers diffusion, decoders, renderer and pipelines; check complete training configurations, data conditions and environment settings separately.

## MS3D: High-Quality 3D Generation via Multi-Scale Representation Modeling

Primary metadata authors: Luo, Guan; Zhang, Jianfeng

Read-version authors: Guan Luo; Jianfeng Zhang

ICCV 2025 formal open-access main paper, 13 pages; proceedings month2025-10, separate release date of the read PDF unspecified. · ICCV 2025

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.pdf)

### Method

MS3D reconstructs meshes from posed multiview RGB and normals. Hierarchical structured latents progress from coarse to fine, with Transformers modeling global relations and sparse convolutions injecting local information. Occupancy prediction retains voxels and splits them into8 children. Concatenated interpolated multiscale features feed an MLP continuous-SDF decoder; view-aware local cross-attention injects corresponding SAMv2 image-feature scales. A subsequent lightweight texture autoencoder integrates RGB, geometric positions and normals while completing unseen regions. Hierarchical occupancy, TSDF and multiscale color/normal rendering provide joint supervision.

### Experimental protocol

Geometry and texture train separately on8 A800 GPUs with batch1 per GPU: geometry100000 steps/5 days and texture40000 steps/2 days. SDF supervision combines512³ grid centers with near-surface points; Dual Marching Cubes extracts meshes and nvdiffrast renders them. In main single-image comparisons, MS3D, InstantMesh, MeshFormer and TRELLIS* use Zero123++ views/normals, while CRM/LGM retain original frontends. Module ablations instead use GT posed views; the fixed24-hour supervision comparison is separate. Under5 seconds refers to reconstruction, with under1 second for the texture module; external generation frontends require additional timing. The main table uses generated multiview frontends,while Table2 module ablations use posed GT images. Treat the image frontend,camera correspondence,structure/features and rendering supervision as separate comparison axes. Preserve the actual budget of the24-hour rendering-supervision experiment and list the full table configuration independently.

### Data and split units

Training uses a filtered Objaverse subset whose asset total is unspecified in the main text. Each object has36 views, with24 and12 at two elevation levels; preprocessing makes meshes watertight for SDF computation. Testing uses all1030 GSO objects. OmniObject3D text states5 randomly sampled per category and1038 total shapes; preserve both source statements and verify the category/sample list. Evaluation uniformly samples20000 surface points per shape and aligns predictions to GT. Text demonstrations use480 prompts from DreamFusion/MVDream sources. Record train/test asset IDs, cross-source duplication and frontend-pretraining overlap separately. Dataset access/licenses follow their releases.

### Metrics

Color/normal PSNR and LPIPS assess view reconstruction; F-score and Chamfer distance assess aligned mesh surfaces, using20000 points per shape. The selected main-text scope does not specify the F-score distance threshold. Separate real multiview inputs, generated multiview frontends and text conditioning, pairing comparisons by frontend and asset split. Fix inputs/training budget for multiscale/single-scale, DINO/SAMv2 and sparse-convolution ablations. Keep GT-view module-ablation values distinct from the main single-image pipeline, and report texture-module time separately from full latency.

### Results and ablations

Main-table GSO PSNR/F-score/CD is20.54/0.979/0.026 versus TRELLIS20.34/0.955/0.035. OmniObject3D gives21.86/0.963/0.033 versus21.09/0.933/0.039. In GT-view module ablations, full-model color PSNR is34.08, DINO gives32.10 and single-scale SAM30.16; full-model normal PSNR/CD is34.71/0.010. The text reports33.52/32.32 for the24-hour multiscale/single-scale supervision comparison; retain that budget provenance. Main-text text-to-3D results are illustrative, while quantitative geometry results belong to specified image/multiview settings.

### Conditions and limitations

Camera, texture and normal consistency of generated views determine backend input quality; stratifying these inputs against real posed views isolates frontend errors. Watertight preprocessing and continuous SDFs need dedicated tests for open thin surfaces and complex interiors; occupancy-based refinement also needs small-structure recall checks. Preserve input/budget definitions for the fixed24-hour supervision comparison, full-model ablations and main single-image evaluation. Compositions with external image/text generation frontends require separate budgets, licenses and leakage controls for frontend, reconstruction and texture.

## ProlificDreamer: High-Fidelity and Diverse Text-to-3D Generation with Variational Score Distillation

Primary metadata authors: Wang, Zhengyi; Lu, Cheng; Wang, Yikai; Bao, Fan; LI, Chongxuan; Su, Hang; Zhu, Jun

Read-version authors: Zhengyi Wang; Cheng Lu; Yikai Wang; Fan Bao; Chongxuan Li; Hang Su; Jun Zhu

NeurIPS 2023 formal36-page paper with merged appendices; metadata publication date2023-12-15, separate PDF release day unspecified. · NeurIPS 2023

[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/1a87980b9853e84dfb295855b425c262-Paper-Conference.pdf) · [Code](https://github.com/thu-ml/prolificdreamer)

### Method

ProlificDreamer optimizes a KL objective between rendered-image distributions and a 2D diffusion prior over a distribution of 3D parameters, approximated by NeRF/mesh particles. Pretrained noise predictions minus camera-conditioned LoRA predictions of the current render distribution form geometry/appearance gradients, while LoRA adapts alternately on noisy renders. Even a single particle learns a parametric render score; substituting a Dirac empirical distribution recovers SDS. Additional design axes include512² rendering, two-stage noise-time annealing and hollow scene-density initialization. VSD first optimizes NeRF, SDS refines DMTet geometry, and VSD then refines texture.

### Experimental protocol

Default experiments use1 particle and at most4 under resource limits; an identity-rendering 2D isolation experiment also tests8 particles. Noise time changes from U(0.02,0.98) to U(0.02,0.5), with VSD CFG7.5 versus SDS100. Each of100 prompts renders10 uniformly spaced views at30° elevation, totaling1000 images; the reference has500 images per prompt,50000 overall, from50-step DPM-Solver++. The25-prompt multiparticle comparison randomly selects1 particle per prompt. Source README examples use25000/15000/30000 steps, approximately27GB/<20GB/512² texture rendering, and100000 steps for4 particles. Keep these entry-point budgets separate from paper results; time scheduling, backbone inference and all stages together for the end-to-end budget.

### Data and split units

The3D evaluation uses100 text prompts from DreamFusion/Magic3D/Fantasia3D;25 are a randomly selected subset. Count objects, views and reference images separately. The2D FID experiment randomly selects1000 MSCOCO2014 validation prompts and1 generated image per prompt, comparing against the entire validation image distribution. Human evaluation uses15 prompts/109 volunteers, with1635 pairwise judgments reported in the text; baseline displays use original-paper figures. Cluster repeated judgments by participant and prompt. No new3D training dataset is required; access/licenses for the pretrained2D backbone, COCO and base models follow their releases. The author code has a root Apache2.0 license.

### Metrics

The3D-FID metric is FID between2D renders of3D outputs and teacher2D images; assess true surfaces, hidden-view geometry, Janus artifacts and editability separately. Matched512² rendering and annealing help isolate SDS/VSD score updates; identity-rendering2D experiments isolate sampling. Distinguish random seeds of single-particle runs, joint multiparticle optimization and FID from1 randomly selected particle per prompt; full diversity needs coverage/quality over all particles. Specify effective conditional/unconditional CFG coefficients: the source training-guidance and2D sampling-helper interfaces use same-named scales whose coefficients differ by1. The100 prompts with10 views each yield1000 renders;500 reference images per prompt yield50000 references. Record these units separately. The25-prompt multiparticle comparison randomly selects1 particle per prompt and evaluates that selected marginal distribution;report coverage and inter-object diversity across all particles separately.

### Results and ablations

Across100 prompts,3D-FID is107.02 for VSD versus118.92 for SDS. The25-prompt comparison gives SDS191.82, VSD n1 186.87 and n4 185.88, retaining sample counts and particle-selection rules. In2D over1000 prompts, FID is90.09 for SDS,68.02 for VSD n4,66.68 for n8 and47.91 for DPM++. Sequential ablations move from64²/SDS to512², add annealing, then VSD; scene initialization, CFG and texture refinement have separate comparisons. Geometry-stage VSD and SDS have similar overall detail, so the final pipeline selects SDS for efficient geometry refinement and VSD for NeRF/texture.

Table3 reports baseline/ProlificDreamer preferences of6.87%/94.13% against DreamFusion,5.50%/94.50% against Magic3D,and9.73%/90.27% against Fantasia3D. The printed DreamFusion column sums to101.00%,while the other two columns each sum to100.00%. Using these as mutually exclusive pairwise shares or pooled estimates requires the original votes and per-column denominators.

### Conditions and limitations

Ideal distribution-space gradient flow, exact render scores and convergence assumptions require separate evaluation from finite particles and finite LoRA updates. Image-distribution matching also depends on multiview compatibility and camera sampling. Generation takes hours, with failures on complex prompts and Janus cases. Teacher FID reflects backbone appearance preferences, while human comparisons against original-paper figures do not share a rerun budget. Author code provides components for LoRA, score interfaces, NeRF fields and main, while scheduling, dependencies, data and models require separate configuration. Account for memory and latency across all generation stages.

## Advancing Text-to-3D Generation with Linearized Lookahead Variational Score Distillation

Primary metadata authors: Lei, Yu; Liu, Bingde; Xie, Qingsong; Lu, Haonan; Deng, Zhijie

Read-version authors: Yu Lei; Bingde Liu; Qingsong Xie; Haonan Lu; Zhijie Deng

ICCV 2025 formal10-page main paper; proceedings month2025-10, separate PDF release day unspecified. · ICCV 2025

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.pdf)

### Method

L²-VSD addresses mismatch between current3D render distributions and lagging LoRA updates. It computes the LoRA denoising gradient on current samples, then linearizes noise prediction along that parameter direction. Pretrained predictions minus the original LoRA prediction plus its first-order lookahead correction update the3D particle. Diagnostics find large, unstable higher-order changes in full nonlinear one-step lookahead; linearization retains the local response. Approximating only the final LoRA layer reduces cost. Forward-mode autodifferentiation computes prediction changes along the gradient direction, and the correction can enter VSD, ESD and HiFA pipelines.

### Experimental protocol

Compare SDS/VSD/ESD/L-VSD/HiFA within threestudio at rendering resolutions64 and256. LoRA-step/order diagnostics mainly use a hamburger prompt with γ=1/2/5/10; L-VSD additionally tests learning rate scaled to0.1. The first-/higher-order norm diagnostic sets η0.01. Qualitative η ablations use0.001/0.01/0.1/1, with a separate last-layer approximation. Each iteration adds1 LoRA forward pass over VSD, while complete generation still takes hours. The main text does not specify a complete GPU or pipeline training/generation budget; the incremental step cost is separate from total latency.

### Data and split units

Quantitative evaluation randomly selects20 text prompts from the DreamFusion gallery; a2D Gaussian example isolates update order and overfitting. Report prompt, view and teacher-reference image counts separately. The selected main text does not fully specify the latter two, so prompt counts cannot supply image sample sizes. No new3D training set is required; the method depends on an existing2D diffusion backbone. Record backbone-pretraining overlap, prompt selection, cameras and reference-sampling settings separately during verification. Data/model terms follow original releases.

### Metrics

CLIP takes the angle after image/text embedding cosine similarity; the table uses↓ for smaller angles, with units unspecified in the selected main text. FID compares randomly rendered images against the text-conditioned teacher distribution. Evaluate hidden-surface geometry, cross-view identity and Janus separately, distinguishing teacher2D-image FID from geometry truth. LoRA denoising loss, prediction norms and first-/higher-order correction norms diagnose optimization and do not independently measure3D output quality. For the20-prompt comparison, preserve prompt lists, views and repeated seeds; last-layer approximations need total budgets and floater measurements. For current LoRA prediction f and denoising gradient g,record the first-order response along−ηg separately from nonlinear prediction after the actual parameter update. Use identical rendered samples,noise and cameras for both. Report floaters,final geometry and complete optimization time for the last-layer approximation.

### Results and ablations

L²-VSD CLIP angle is0.285 versus VSD0.324, HiFA0.313 and L-VSD0.337. FID is284.06 versus301.54,292.88 and496. More LoRA updates reduce denoising loss without sustained output improvement, and full L-VSD can oversaturate or collapse. The last-layer approximation improves realism while introducing floaters. ESD combinations use sunflower/bulldozer examples, and HiFA combinations use elephant-skull/pumpkin-zombie examples to demonstrate compatibility. Combination and η results are mainly qualitative; the principal quantitative conclusion covers20 prompts under specified inputs/backbones.

### Conditions and limitations

First-order lookahead is a local approximation around current parameters. The main text leaves a full distribution-based objective for this update open; convergence conditions for the ideal VSD gradient flow require separate establishment. Optimization diagnostics concentrate on few prompts, and last-layer projection omits responses from other layers. Complex prompts and hidden geometry require independent tests. Directional autodifferentiation, base-score forwards, rendering and all optimization iterations jointly determine cost; one extra forward does not mean one-pass generation. Stratify complex-target performance by prompt and view, recording seed sensitivity and sparse geometry.

## UniLat3D: Geometry-Appearance Unified Latents for Single-Stage 3D Generation

Primary metadata authors: Wu, Guanjun; Fang, Jiemin; Yang, Chen; Li, Sikuang; Yi, Taoran; Lu, Jia; Zhou, Zanwei; Cen, Jiazhong; Xie, Lingxi; Zhang, Xiaopeng; Wei, Wei; Liu, Wenyu; Wang, Xinggang; Tian, Qi

Read-version authors: Wu, Guanjun; Fang, Jiemin; Yang, Chen; Li, Sikuang; Yi, Taoran; Lu, Jia; Zhou, Zanwei; Cen, Jiazhong; Xie, Lingxi; Zhang, Xiaopeng; Wei, Wei; Liu, Wenyu; Wang, Xinggang; Tian, Qi

CVPR 2026 Findings formal13-page version; conference month2026-06, separate formal publication month/day and PDF release day unspecified. · CVPR 2026 Findings

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.pdf) · [Code](https://github.com/UniLat3D/UniLat3D)

### Method

UniLat3D projects multiview visual features to surface voxels, applies sparse encoding, fills empty positions with zeros and compresses them into low-resolution dense joint geometry/appearance latents. One flow Transformer generates UniLat. Upsampling predicts occupancy for pruning, followed by sparse Gaussian or mesh decoders. Mesh decoding uses octree refinement from64³ to512³: train to256³, then freeze that path and train the256→512 branch. Zoomed depth/normal supervision adds detail; decoding is followed by degenerate-face removal and small-hole filling.

### Experimental protocol

VAE and flow train on64 GPUs within two weeks; GPU types and allocation between components are unspecified. Approximately450000 public3D assets train the system, with reconstruction supervised by color L1/LPIPS/SSIM, KL and occupancy/geometry losses. Generation uses4-view DINOv2-feature FD, with Blender rendering at FOV40°, resolution512 and object normalization. Report A100 timing and parameters separately for Gaussian/mesh outputs.19 participants choose the best among4 models over23 image prompts; account for repeated votes by person/prompt. The pinned commit is a reference inference entry; include condition encoding, sparse libraries, decoding/repair and sampling in the budget. The selected reference pipeline chooses DINOv2 or DINOv3 from the pretrained image_cond_model configuration;record this conditioning field separately from the DINOv2 encoder used for FD evaluation. The default run entry uses50 steps/CFG5;align paper-table sampling,attention implementation and output type before comparing latency.

### Data and split units

Training draws approximately450000 curated assets from Objaverse(XL), ABO,3D-FUTURE and HSSD. Testing uses all3218 Toys4K objects. The complex set combines500 Sketchfab and500 Toys4K assets,1000 overall; its Toys4K component shares source membership with the main test, so compare groups separately. GSO provides additional geometry evaluation; the selected main text does not enumerate its test size or a cross-source train/test deduplication list. Conditions come from previous methods or VLM generation and should be stratified against real photographs. Dataset, base-model and website access terms are separate from the author-code root Apache2.0 license; code provides reference inference.

### Metrics

CLIP measures rendered/conditioning-image similarity and FD uses DINOv2 features. Table ULIP/Uni3D values are multiplied by100. GSO CD table values use the10⁻³ scale, with F-score threshold0.01. Compare VAE PSNR/SSIM/LPIPS separately from generation-distribution metrics. One flow counts generative stages; end-to-end cost still includes sparsification, the two decoder types and mesh post-processing. Interpret parameter-scaling and joint/split dense-VAE ablations under their fixed tasks, with separate endpoints for Gaussian appearance, mesh geometry and physical materials. The formal Findings version’s32s mesh and8s/3s Gaussian timings each retain their output and attention conditions;the19-page draft’s36s remains separate. Treat the complex test’s500 Toys4K members as a source-overlap group,aggregate by asset,and cluster repeated user votes by person/prompt.

### Results and ablations

The formal Findings table gives Toys4K Gaussian FD47.68 versus TRELLIS52.54, with ordinary-attention timing8/5 seconds; FlashAttention-3 gives3 seconds for both. Mesh FD is71.81 versus79.52 and timing32/21 seconds. The earlier19-page preprint reports36 seconds; retain version-specific timing. GSO CD is2.01 versus2.08 and F-score0.30 versus0.29. Scaling TRELLIS to1.81B gives FD52.20, while UniLat1.55B gives47.68. Split dense VAE PSNR/FD is34.67/52.98 versus joint34.80/47.68. Four-way user choices are UniLat38.6%, Hunyuan28.9%, TRELLIS22.7% and Step1X9.8%.

### Conditions and limitations

Joint geometry/appearance gains depend on latent capacity, training sources, decoder resolution and repair strategy; hold these conditions fixed when testing the unified interface. Use the formal13-page Findings version to define output settings and comparison conditions. Distinguish one-flow structure from total latency: formal Gaussian timing equals TRELLIS at3 seconds with FlashAttention-3, while higher-resolution meshes add decoding cost. Verify reference-code DINOv2/v3 selection, the16³ normalization path, sparse dependencies and model configuration separately. Assess materials, hidden surfaces and post-processing sensitivity alongside reconstruction/rendering performance.

**Resources and license:** Pinned reference inference under root Apache2.0: encoder, GS/mesh decoders, flow and Euler sampler. Configure condition models, the16³ normalization path, sparse dependencies/submodules, weights and complete training environment separately.

## Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation

Primary metadata authors: Zhaorong Wang; Xingchao Yang

Read-version authors: Zhaorong Wang; Xingchao Yang

arXiv2612.04915v1,2026-12-03,26 pages including merged appendices. · arXiv

[Paper](https://arxiv.org/abs/2612.04915v1) · [PDF](https://arxiv.org/pdf/2612.04915v1)

### Method

Wayfarer conditions panorama generation on reprojected color, depth and normals from the accumulated3DGS world. Magnification thresholds0.8/2 divide regions into preservation, detail completion and new generation. Kept pixels are pasted back where depths agree; SAM3 instances and VLM object/panorama checks guide local repair. Depth-aligned new Gaussians are fused and pruned against historical free space to protect earlier observations. World checks combine far-field PSNR at previous positions with route-level VLM review. Failure triggers repair or a shorter step, supporting all-direction viewing and camera-route expansion.

### Experimental protocol

Each step tests distances1.5/1/0.5 times current median non-sky depth, with at most2 repair rounds. Delete new Gaussians inside0.9 times earlier radial depth; the previous far-field PSNR-drop threshold is1dB. Expand24 synthetic inputs once, including a12-scene outdoor subset, with matched routes/cameras:13 positions per segment×4 headings,8 lateral held-out cameras and the input camera. For5 long-route inputs, each method follows a suitable path and comparisons match distance normalized by initial median non-sky depth, with near0–3 and far3–10. Count all generation/check/optimization/repair calls; unified hardware/end-to-end cost tables are unspecified in the selected scope. Magnification divides the nearest earlier camera-to-surface distance by the new camera-to-surface distance. Thresholds0.8/2 define keep,detail and create regions,and paste-back additionally requires depth agreement. World checks use the preceding world as the retention reference;0.9 radial-depth pruning applies at initialization and after densification.

### Data and split units

Evaluation units are24 two-panorama scenes,12 outdoor scenes,5 long-route inputs,8 ablation worlds and4 free-space-pruning scenes. Human evaluation has27 participants over7 scenes and8 questions per opponent:4 route videos and4 screenshots. Sharpness/fidelity each have216 answers, stability/completeness each108, totaling648 aspect judgments. Distinguish participants, scenes, questions and aspect judgments, clustering repeats by participant/question. The system uses existing image generators, VLMs, PaGeR/WorldMirror and ArtiFixer without a new training dataset. External model/API, generated-asset and input-image access/license terms remain separate.

### Metrics

Start PSNR/LPIPS measure preservation of the input view, while CLIP-IQA+/Q-Align assess no-reference rendered appearance. Coverage is the pixel fraction with opacity at least0.5 and does not supply new-region geometric truth. Far-field PSNR measures retained observations; record VLM consistency and human preferences with question/model versions. Long-route tables sample paired distance ranges, so Wayfarer samples/values can differ by opponent. User overall pools648 aspect judgments, with27 participants retained as clustering units. Evaluate static-world exploration, lighting, physics and interaction as separate endpoints. Measure input preservation,far-field retention before/after a world update,route appearance and opacity coverage separately. Each opponent’s648 user-study judgments arise from27 participants×(4 videos×4 aspects+4 screenshots×2 aspects);cluster by participant and question. The216/108 aspect counts use different denominators.

### Results and ablations

Two-panorama start LPIPS is0.110 versus HY-World2.0 0.120 and PSNR29.87 versus30.61; without ArtiFixer, LPIPS/PSNR is0.101/30.05. Paired long-route far CLIP-IQA+ is0.452 versus HY0.342 or repaired HY0.416; near scores are0.498 for repaired HY and0.490 for Wayfarer. Cumulative ablation PSNR follows27.37→31.87→33.27→33.09→32.73 and average IQA0.389→0.486→0.498→0.496→0.515. Pruning reduces the worst earlier far-field drop from1.66dB to0.88dB. Human preference against HY is97.7% for sharpness and85.2% overall, retaining their aspect definitions.

### Conditions and limitations

New regions are primarily evaluated through no-reference appearance and VLM judgments; surface truth and dynamics need additional tests. Distance-matched long routes and same-path evaluation impose different conditions. Repair can improve appearance while reducing input preservation, and small steps add panorama/optimization calls, so compare coverage, quality and total budgets jointly. Occlusion/depth errors affect free-space pruning; a fixed PSNR threshold also depends on the previous representation. Complex lighting can produce inconsistent shadows across positions. Fix external generator/checker versions and human-study clustering, interpreting preprint conclusions under the specified v1 protocol.

## TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation

Primary metadata authors: Dongfang Sun; Xianze Fang; Jingnan Gao; Qiyuan Feng; Jiayin Zhu; Yunuo Chen; Jiangjing Lyu; Yichao Yan

Read-version authors: Dongfang Sun; Xianze Fang; Jingnan Gao; Qiyuan Feng; Jiayin Zhu; Yunuo Chen; Jiangjing Lyu; Yichao Yan

arXiv2612.05606v1,18 pages,2026-12-03. · arXiv

[Paper](https://arxiv.org/abs/2612.05606v1) · [PDF](https://arxiv.org/pdf/2612.05606v1)

### Method

TopoRefine corrects vertex displacement and local count errors in generated meshes using global latents shared by count/coordinate recovery. Input-occupied coarse cells define candidates. Prefix sums of slot logits select a count from0 to K; cell centers, fixed rank encodings and count construct coordinate queries. GT-count teacher forcing first learns reconstruction, then both decoders are frozen while reference-teacher latents and reconstruction losses adapt only the flawed-vertex encoder. A latent flow predicts symmetric edge scores from corrected vertices; three above-threshold edges form a triangle, oriented using predicted normals.

### Experimental protocol

Fine/coarse grids are512³/64³ with at most128 vertices per cell; the encoder has1024 latents of960 channels. Count decoding uses4 blocks/1024 channels/16 heads, and coordinate decoding9 blocks/960 channels/15 heads. Synthetic adaptation uses64 examples per GPU,300 warm-up updates and BF16. Clean-input probability is0.15, with local additions/removals of20%–50%. Coordinate training/adaptation use GT-count queries; inference uses predicted counts. Entire over-capacity pairs are discarded. Synthetic corruption precedes equal mixing with TaoFlowForge errors; MeshFlow is unseen during adaptation. Complete GPU counts, stage steps and latency are unspecified in the selected setup. Appendix adaptation equally mixes synthetic and TaoFlowForge examples while freezing both decoders. The512³ fine grid,64³ coarse grid and128-per-cell capacity separately constrain coordinates and counts. Corruptions preserve the original occupied coarse cells;evaluate entirely missing cells with a mechanism that expands candidate support.

### Data and split units

Reconstruction uses nearly900000 curated meshes from internal collections, Objaverse and TexVerse; private-data proportions and complete licensing are unspecified. Adaptation adds nearly400000 TaoFlowForge generated/reference pairs and synthetic reference-vertex corruptions. TaoFlowForge/MeshFlow each supply300 test meshes with the same reference-asset set, excluded from training. Compare generator outputs with paired references;600 outputs do not imply600 independent reference assets. Additional LATO.2 tests examine large structural omissions/distortions. Record data access, generator versions, reference frames and pair licensing separately; the author project is a resource entry point.

### Metrics

Compute per-asset metrics and macro-average within each generator: reported CD-L1/ECD/Euler values are multiplied by100, and HD/NC by10. Euler error is absolute Euler-characteristic difference divided by reference-face count; separate it from surface geometry, edge connectivity and manifoldness. T-F1 matches endpoints/reference edges at0.005D/0.01D, where D is the reference bounding-box diagonal. NME is the percentage of unique undirected edges incident to more than2 faces. eV/eF are absolute natural-log vertex/face-count ratios. Jointly assess vertex F1, geometry, T-F1, count errors and NME so that surface deletion remains visible. Within a candidate cell,the complete-prefix score sums the selected slot logits;the remaining Bernoulli prefix log-likelihood terms are shared across candidate lengths. Compare allocation,coordinates and connectivity on the same candidate-cell set,then evaluate surface distance,reference topology and NME as three endpoints.

### Results and ablations

TaoFlowForge original→TopoRefine gives CD3.368→3.138, HD2.481→2.018 and Euler7.035→4.974; MeshFix gives Euler0.860 but CD31.590. Connectivity-only CD is3.368, fixed-count coordinate correction3.287 and the full method3.138. Mixed-data frozen-decoder vertex F1 is91.6/29.4 versus91.7/28.9 with decoder updates. TaoFlowForge T-F1@0.01 changes18.949→19.185; MeshFlow changes5.622→5.700, while NME rises11.220→12.070. Interpret geometric recovery, reference connectivity and non-manifold behavior separately.

### Conditions and limitations

Candidate coarse cells come from input occupancy, so proposing entirely missing components or repairing large shape distortions requires additional mechanisms. Calibrate GT-count training versus predicted-count inference, cell-capacity filtering and generator domain shift separately. Three-edge cliques and normal orientation impose no explicit manifold/self-intersection constraint; low Euler discrepancy and reference-connectivity recovery are independent endpoints. Severe LATO.2 distortion retains low T-F1 and large geometry errors despite reduced Euler error. Private pretraining data, incomplete training budgets and input vertex/face-count distributions constrain cross-system comparisons.

## SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement

Primary metadata authors: Jia, Hanze; Wang, Chunshi; Liu, Ziao; Qu, Feiyuan; Tang, Tan; Deng, Dazhen; Luo, Yawei

Read-version authors: Jia, Hanze; Wang, Chunshi; Liu, Ziao; Qu, Feiyuan; Tang, Tan; Deng, Dazhen; Luo, Yawei

arXiv2612.05199v1,11 pages,2026-12-03. · arXiv

[Paper](https://arxiv.org/abs/2612.05199v1) · [PDF](https://arxiv.org/pdf/2612.05199v1)

### Method

SARe++ generates assembled query positions from a supplied fragment set, then rigidly aligns each fragment to recover SE(3) poses of the original object. Geometry/texture encoders extract tokens at the same surface queries, apply separate LN and fuse them with coordinates, normals and fragment identities. Synthetic texture is generated on training GT assemblies and baked while preserving geometry, poses and contact labels. RRF samples complete candidates with an EMA old generator, maps group rewards to[0,1], and performs forward-process post-training through clean-reconstruction losses on implicit positive/negative velocity branches plus frozen-reference regularization. The fusion projection initializes to preserve geometry tokens,then training injects appearance as a residual cue. RRF detaches sampled candidates and updates the generator at forward-noised states using clean predictions from positive/negative velocities and a frozen-reference constraint,with rewards normalized within each object’s candidate group.

### Experimental protocol

Each object has5120 surface queries allocated by area, with a frozen ShapeVAE geometry encoder and TriPoSG texture tokens;Fig2 marks the texture branch as trainable. Supervised training uses100 epochs,4 RTX4090 GPUs and AdamW learning rate10⁻⁴. RRF adds20 epochs on objects with at least15 fragments and samples8 complete candidates per object. Rewards combine pose/shape/contact/verify terms; the main paper does not specify all definitions/weights. Inference uses50 Euler steps, up to50 fragments and at least20 queries per fragment; hard-case budget tests use more than15 fragments. Training rewards use GT quality supervision, while inference requires no GT reward. Account for sampling, rigid alignment and optional second-pass structural refinement.

### Data and split units

Breaking Bad Everyday/Artifact use non-volume-constrained fractures with synthetic textures. OmniObject3D propagates original source-mesh texture to fragments, and RePAIR uses native scanned textures. Geometry, GT poses, contact graphs and fracture-region labels supply training supervision; evaluate synthetic texture separately from native RGB. Four dataset groups appear in the main paper, without complete training/validation/test asset counts or fixed split lists. Keep standalone supplementary Fantastic Breaks/FRACTURA results separate from main tables. Deduplicate/split by complete-object ID, then count fragments, queries and candidates per object. Original dataset licenses and texture-generation-tool access terms remain separate.

### Metrics

PA is the fragment share with placement CD below0.01, reported in percent. Object CD is displayed after multiplication by10³, rotation RMSE in degrees and translation RMSE after multiplication by100. PA counts fragments and object CD counts assemblies; queries are not independent evaluation samples. Separate SARe-Gen, zeroed-texture controls with the same branch, random/aligned texture and full RRF to test input evidence and post-training objectives separately. Compare50-step/query-budget timing under matched hardware and fragment difficulty, with independent measures for contacts, missing-fragment robustness and physical bonding strength. Separate the main-table geometry-only baseline from same-architecture zero/random/aligned texture controls before assessing RRF post-training. The query-budget table fixes training at5120;inference budgets1280/2560 yield PA66.65/83.25,CD5.35/2.19 and latency0.35/0.46s. Cluster by object when assessing fragment PA and assembly CD.

### Results and ablations

Omni Table1 SARe-Gen→SARe-Tex gives PA95.22→97.72 and CD0.40→0.23. Table3 zero/random/aligned-texture controls with the same branch give PA95.14/95.02/97.72 and CD0.40/0.41/0.23. RePAIR geometry baseline PA/CD is24.68/22.36 versus texture66.89/6.85; its same-branch no-texture control is26.70/22.85, a separate protocol. Full Omni Tex+RRF gives98.82/0.21 versus Gen+RRF97.30/0.26. Hard-case5120/10240-query PA is88.72/89.53, CD1.60/1.56 and time0.90/2.34 seconds, pairing accuracy with budget.

### Conditions and limitations

The method depends on supplied fragment geometry and surface relationships, targeting recovery of an existing object assembly. New-asset shape distributions, missing-geometry generation and physical bonding require separate tasks. Texture synthesis/baking inconsistencies, erosion, missing pieces and extraneous fragments weaken local correspondence. Reward details and complete split records are needed to reconstruct post-training settings; weighted rewards and the forward-process objective do not establish physical feasibility. Keep complete training costs, inference hardware and physical assembly operations separate from the query-budget table, interpreting generative pose-sampling gains under fixed fragments and native/synthetic texture conditions.

## DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation

Primary metadata authors: Jiarui Liu; Weiyu Li; Xiao Chen; Zihao Wang; Jiazheng Liu; Ping Tan

Read-version authors: Jiarui Liu; Weiyu Li; Xiao Chen; Zihao Wang; Jiazheng Liu; Ping Tan

arXiv2612.06105v2, 17 pages, 2026-12-07; method and result analysis retains source-version provenance. · arXiv

[Paper](https://arxiv.org/abs/2612.06105v2) · [PDF](https://arxiv.org/pdf/2612.06105v2)

### Method

DuetCrafter uses whole-object four-view images as a shared spatial plan, generates part views at matching cameras, and synthesizes complex free-form meshes with Step1X-3D while constructing regular parts procedurally. A VLM marks contact regions in rendered pixels; back-projection to meshes supports least-squares rigid alignment. Control handles, fixed anchors and ARAP propagate local deformations to address interpenetration. Slot/fit/hang relations define an assembly tree with neighbor edges; top-down assembly uses rendered feedback for revisions and can reuse meshes for repeated parts.

### Experimental protocol

Multi-view training uses approximately650000 assets,32 GPUs,27000 updates and batch4 per GPU. SMD distillation uses32 GPUs,6000 updates and batch8; the student generates each part in4 Euler steps with conditional-only evaluation. Global/part image synthesis uses the GPT Image2 interface. Agent comparisons share GPT6-Astra(high), with GPT6.1-Sol(high) and matched Sol ablations reported separately. The16 examples are centered, normalized by longest dimension and rendered in4 orthographic clay views. Timing uses one H100 for geometry/texture; record image-API, reasoning, assembly and retry costs together. Fig8 lists planning2min27s,decomposition8min25s,generation19min04s and assembly37min07s. Their sum is4023 seconds,while Fig7 reports4015 seconds for the complete pipeline. Preserve both original aggregates and their8-second difference,and check the aggregation conventions separately. A direct-assembly comparison with the same generated part meshes isolates the assembly-harness setting.

### Data and split units

Evaluation contains16 representative assets spanning characters, animals, furniture and architecture with differing part complexity. An asset is the evaluation unit; its4 views are repeated observations. The selected setup does not fully list the provenance/licenses of approximately650000 generator-training assets or their overlap with the16 examples. Fixed train/validation/test IDs and benchmark access terms require accompanying records. Control leakage by complete-asset ID and record part-count/layout prompts separately. The project page introduces the method; assets, base models and external image services have separate access and usage conditions.

### Metrics

CLIP-T/I average4 views with a100×2.5 reporting scale. CLIP-T uses a fixed reference-derived description; CLIP-I uses the original image. SigLIP2 So400m/16 at384×384 uses normalized image embeddings. VLM Geo/Aes/Sem scores on1–10 axes are normalized by clip((s−1)/9,0,1), assessing visible geometry, aesthetics and semantics. Report additional part counts for PartCrafter, masks for OmniPart,3D boxes for FullPart and2D prompts for FlexPart. The4-step claim concerns the native part student; measure end-to-end minutes and contact/interpenetration separately. Contact regions map through pixel-to-face correspondences to actual mesh vertices before SE(3) least-squares alignment. ARAP optimizes local rotations and vertices subject to control targets and fixed anchors. Evaluate contact correspondence,rigid registration,local deformation and complete-assembly geometry as separate endpoints.

### Results and ablations

Matched Astra comparison reports CLIP-I190.35 and Geo0.822 versus Procedura184.64/0.770. Sol full/no-contact/no-ARAP Geo is0.785/0.674/0.770; no-ARAP Sem0.867 versus full0.859 exposes a silhouette/contact tradeoff. Mean total Astra runtime is1 hour06 minutes55 seconds versus Procedura2 hours49 minutes31 seconds. Astra assembly takes37 minutes07 seconds and generation19 minutes04 seconds, with stage times listed alongside the separately reported total. Small-sample rendered scores and agent/prompt configurations jointly define the comparison scope; retain both geometry-tool gains and total costs.

### Conditions and limitations

Random whole-object/part imagery propagates to contact annotations, proportions and deformation; check ARAP local-rigidity regularization jointly with silhouettes, thin structures and assembly constraints. Render-judged Geo requires separate physical-stability, penetration-volume and manufacturability endpoints. The16-example study lacks repeated-seed uncertainty, while external image/reasoning interface versions affect portability. Native4-step costs cover a single student sample; assembly remains the dominant timed stage. Compare mesh reuse, parallel branches and total API-call budgets on matched cases.

## ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control

Primary metadata authors: Kangneng Zhou; Tao Wu; Linxuan Li; Yang Cheng; Haixin Liu; Weikun Liu; Jie Zhang; Kai Wang; Yaxing Wang

Read-version authors: Kangneng Zhou; Tao Wu; Linxuan Li; Yang Cheng; Haixin Liu; Weikun Liu; Jie Zhang; Kai Wang; Yaxing Wang

arXiv2612.05511v1, 15 pages, 2026-12-03. · arXiv

[Paper](https://arxiv.org/abs/2612.05511v1) · [PDF](https://arxiv.org/pdf/2612.05511v1)

### Method

ContiStyle3D constructs F00/F10/F01/F11 on shared sparse support. High-pass luminance/chromatic residuals and grouped attention build texture carrier F10; palette fits relative to source and texture carriers yield F01/F11. Group descriptors route attention while keys/values retain original tokens. K=(F11−F10)−(F01−F00) records carrier-dependent color-direction differences. The bilinear surface F00+αΔT+βΔCs+αβK recovers four corners and decodes intermediate states from cached endpoints.

### Experimental protocol

TRELLIS.1 image-large is frozen, with seed20260626 and sparse/auxiliary-SLAT/texture sampling of8/8/80 steps. Each color endpoint uses30 Adam iterations, learning rate0.015 and gradient clip1.0. The recorded device is RTX6000 Ada48GB; decoder-loss resolution is16³. Palette targets and preservation anchors are fixed before branch fitting; shared initialization undergoes texture-direction projection and RMS rescaling. Normalization, smoothing neighborhoods, palette spatial assignment and some loss subterms remain incompletely defined. Frozen weights retain per-instance generation/optimization costs; complete runtime is unreported. Regional appearance groups use normalized patch descriptors,luminance,detail and image coordinates,while attention keys/values retain original encoder tokens. Each color-fitting branch fixes its own carrier-relative target and preservation anchor. Frozen weights still incur per-instance sampling,30 Adam iterations and decoder-loss costs.

### Data and split units

Ten content images crossed with12 textures and cyclic assignment of15 palettes produce120 triplets and480 endpoint GLBs, drawing references from MorphAny3D, StyleSculptor and DiDE. Table7 limits reference agreement, geometry and component ablations to10 triplets from1 content object; generation coverage and quantitative coverage have distinct units. Interaction ablation uses two7×7 fireplace grids; a bull grid is qualitative. Full splits, reference deduplication, licenses and access terms remain unspecified. Split by content ID and count triplets/endpoints/views separately; record backbone provenance and audit evaluation-set/implementation matching for external rows.

### Metrics

Canonical256×256 F11 renders use CLIP-I,5-scale RGB MS-SWD, HSV Bhattacharyya C-Hist with8 bins per channel, and grayscale-reference LPIPS/SSIM; displayed SSIM is multiplied by1000. The main text names InternVL2.5-8B as VLM evaluator while the appendix calls identity/prompt/scale/aggregation unspecified; retain this reporting discrepancy and calibration gap. Geometry uses100000 sampled points after independent centering/unit-sphere normalization, with CD/HD multiplied by100, excluding absolute pose/scale error. Grid RGB MAE uses0–255 union foreground and42 adjacent pairs per direction; report25 strict interior points separately from the joint corner. The bilinear latent derivatives are ∂F/∂β=ΔCs+αK and ∂F/∂α=ΔT+βK,with mixed derivative K. Evaluate source-adjacent boundaries,joint-corner algebraic recovery and decoded target attainment at25 strict interior points separately;compare geometry and cross-axis change at matched palette attainment.

### Results and ablations

Table1 records CLIP-I0.778, MS-SWD17.50 and LPIPS0.64; SSIM81.84 means0.08184 versus DiDE0.12519. The appendix treats external comparisons with unmatched sets/implementations as contextual; precise rankings require matched-set reevaluation. Own joint geometry CD×100 is1.44, with self-comparison1.03 from independent sampling. Single-fireplace full/no-K texture-step MAE is8.52/8.77, color-step8.67/8.99 and joint-corner deviation0.00/36.40. The25 interior points differ by13.07±7.35 between variants. Corner zero follows algebraic recovery; interior change requires reference targets for a quality interpretation.

### Conditions and limitations

Shared sparse support fixes coordinate indices while latent changes can alter decoded geometry; soft preservation and projection constrain observed directions. Mixed derivative K describes a latent finite difference; perceptual monotonicity, cross-axis drift and multiview depth/silhouette preservation require measurement. The10 quantitative triplets use1 content object;120 generated triplets and the qualitative bull grid do not enlarge that sample. Compare carrier-relative fitting against shared residuals, direct color assignment and geometry-fixed Gaussian-color optimization at matched palette attainment. PBR decomposition and physical relighting require separate tasks; complete implementation definitions, repeated seeds and runtime budgets remain needed.

## TOPFlow: Tree-Structured Occupancy Posterior Flow for Mesh Vertex Generation

Primary metadata authors: Zhang, Kaiyi; Hao, Dehao; Weng, Haohan; Yang, Xianghui; Chen, Zhuo; Quan, Long

Read-version authors: Kaiyi Zhang; Dehao Hao; Haohan Weng; Xianghui Yang; Zhuo Chen; Long Quan

arXiv 2611.37005v1, 21 pages, 2026-11-27. · arXiv

[Paper](https://arxiv.org/abs/2611.37005) · [PDF](https://arxiv.org/pdf/2611.37005v1)

### Method

TOPFlow models the 8 child occupancies of each parent as a joint posterior over 255 nonempty patterns. A spatial conditional tree retains complete preceding decisions and adds log completion counts to branch logits, yielding a uniform pattern prior at zero logits. Complete-pattern likelihood trains the posterior. Shared DiT features support 127 tree states; an enumerated posterior mean drives continuous flow before level-wise refinement and Nexus connectivity. Three temperatures transform count K, coarse allocation L and fine-layout conditional factors, preserving the corresponding marginals at a fixed posterior. Each parent has255 nonempty occupancy patterns. Log-completion offsets telescope along a zero-initialized path to give a uniform distribution over complete patterns. Training sums active-decision losses over the complete path,preserving each pattern’s likelihood weight.

### Experimental protocol

Approximately 1.17M filtered Objaverse/XL assets use a 1024³ grid of depth 10. Training takes about 6 days on 8 H20 GPUs, with 350000 updates, global batch 128 and AdamW at 10⁻⁴. Inputs contain 16384 or 40960 surface points with normals; inference uses 20 Euler steps per level and CFG 2. Toys/Objaverse have no final-count condition; DenseMesh uses 4000. Nexus is a matched reimplementation; parameter overhead covers only the vertex denoiser. Search 125 temperature combinations on 128 development objects, then report fixed selections on 256 disjoint objects. Across 4 complexity groups, 10000 stratified paired bootstrap resamples yield 95% intervals for vertex DCD and mesh endpoints.

### Data and split units

Toys4K has 1068 test objects, Objaverse 500 and DenseMesh 222, excluded from training by UID. The first two contain existing meshes; DenseMesh contains dense generative outputs. Their surfaces supply both conditioning points and references for compact-mesh generation. The appendix normalizes the longest reference bounding-box extent to 1.98 and derives UID-dependent seeds from 42. The 128 development and 256 report objects are disjoint and balanced by reference-vertex complexity. Preserve object IDs, reference mesh/normal preprocessing, generator versions and licenses. Assets, conditioning points, generated meshes and sampled queries are separate units; follow paper references to original dataset publishers.

### Metrics

Mesh CD is the bidirectional mean unsquared distance to continuous triangles, multiplied by 1000. Sampled HD is multiplied by 100; NC uses absolute normal inner products and ignores orientation, with 100000 area-uniform queries per surface. V2S measures generated vertices against the reference surface. DCD penalizes nearest-match multiplicity among unique vertices, with exponential distance coefficient 1000. Surface F-score uses 20000 points per surface and threshold 1/128, equal to 4 finest voxel widths; percentages also depend on connectivity. Temperature confidence intervals resample paired objects. Record vertex/mesh endpoints with resolution and input conditions; rematch sets and normalization before cross-paper DenseMesh comparisons. At t≤1−δ,the appendix bounds local velocity error by16KL/δ²;evaluate finite-step integration,temperature and guidance through independent generation experiments. Metrics normalize the longest reference bounding-box extent to1.98;100000 area-uniform surface queries use a UID seed derived from42.

### Results and ablations

Toys 16K CD/HD is 1.66/4.35 versus Nexus 2.67/8.47. At 40K, DCD is 0.262 versus 0.317, while TOPFlow mesh CD of 2.07 exceeds its own 16K value 1.66. Flat-MLP discrete posterior CD is 2.48, spatial-tree 111 is 2.14 and 000 is 2.07, separating supervision, structure and temperature. On 256 independent report objects, DCD difference 000 minus 111 is −0.05853 with a 95% interval [−0.06577,−0.05118]. Joint tuning J minus 000 gives −0.000274, interval [−0.002533,0.002061], crossing zero. J still has lower mesh CD 2.29 versus 3.01 and HD 5.35 versus 6.49, showing distinct vertex/mesh endpoints.

### Conditions and limitations

Finite summation over 255 patterns is exact for the learned local posterior; posterior estimation, finite integration and connectivity remain approximate. Marginal preservation at a fixed posterior does not guarantee final counts after trajectory changes. Zero temperature selects conditional maxima, retaining mixtures at ties, with no full-pattern MAP or minimum-geometry-error guarantee. Level synchronization prevents cross-depth asynchronous refinement. Point clouds contain reference surfaces/normals; single-image occlusion generalization requires a separate experiment. Independent reporting supports low-temperature DCD trends, while the joint-tuning DCD interval crosses zero. Accept mesh quality and count control separately, and include connectivity/reference preprocessing in total costs.

## Rattan: Growing Meshes with Structured Discrete Flows

Primary metadata authors: Hao, Dehao; Zhang, Kaiyi; Weng, Haohan; Ye, Junliang; Gao, Xiangjun; Zhao, Zibo; Chen, Zhuo; Guo, Chunchao; Quan, Long

Read-version authors: Dehao Hao; Kaiyi Zhang; Haohan Weng; Junliang Ye; Xiangjun Gao; Zibo Zhao; Zhuo Chen; Chunchao Guo; Long Quan

arXiv 2611.36991v1, 19 pages, 2026-11-27. · arXiv

[Paper](https://arxiv.org/abs/2611.36991) · [PDF](https://arxiv.org/pdf/2611.36991v1)

### Method

Rattan factorizes vertices and connectivity into two continuous-time Markov chains. Octree Flow expands 255 nonempty child patterns; remaining target-subtree size defines event intensity, and a uniform topological order permits cross-depth growth. Generator Matching learns intensity λ and pattern Q. Edge Flow inserts edges from an empty graph, summing intensity-times-neighbor-pointer proposals from both endpoints of each undirected edge. Sparse states accompany candidate softmax competition. GT events support direct training-state sampling; inference uses frozen-rate tau-leaping. Edge temperature changes conditional beliefs, followed by 3-clique face extraction. Edge Flow adds proposals from both endpoints to form a symmetric edge rate. Its directed objective assigns half of each target-edge rate to each endpoint. The appendix decomposes this objective into the pair objective and an endpoint-allocation KL term;the optimal intensity is half the conditional expected missing degree.

### Experimental protocol

About 1.17M filtered Objaverse-XL meshes with fewer than 8K vertices use a 1024³ grid of depth 10. Octree/Edge training uses 500000/200000 updates, global batch 128, with 8 GPUs for point clouds and 16 for images. Inputs are 40960/16384 points with normals or DINOv2-L features from 518×518 images. Octree sampling uses a 50-point physical-time grid, ε 0.05, M 128 and pattern temperature 0.1; edges use 50 steps and β 0.3. CFG is 0 for Toys/Objaverse, 1 for DenseMesh and 2 for images. The appendix substitutes predicted means and drops posterior variance in the missed-expansion criterion; frozen-rate simulation is approximate. Both Nexus stages are controlled reimplementations with matched data, architectures and budgets. Among222 Dense Mesh objects,the main table uses the common195 objects on which BPT succeeds;track Rattan’s222 successful objects separately. Adaptive τ-leaping constructs its missed-expansion criterion from predicted first moments;inspect posterior second moments and actual NFE independently.

### Data and split units

Training and test sets are strictly disjoint. Toys4K has 1068 objects and Objaverse 500, filtered to at most 4000 faces with 64–8136 vertices. DenseMesh contains 222 generated assets of about 500000 triangles each. BPT produces no valid mesh on 27 cases, so Table1 compares all methods on the common 195 cases; Rattan succeeds on all 222. Keep the 222-object inventory, 195-case comparison subset and 27 failures separate. GT-vertex connectivity, predicted-vertex full meshes and qualitative single-image results have separate units. Preserve IDs, failure rules and generator versions, distinguish image/point-cloud conditions, and follow original paper-linked data/model access and licenses.

### Metrics

CD uses 100000 point-to-continuous-triangle queries in a symmetric unsquared mean multiplied by 1000; sampled maximum HD is multiplied by 100. NC takes absolute normal inner products in normalized [−1,1]³ coordinates. GT-vertex Edge F1=100×2|E∩Egt|/(|E|+|Egt|) differs from face orientation, manifoldness and full-mesh quality. Training speedups of 4.9–12.0 measure updates to fixed metrics; separately measure step time and topology-VAE training. H20 NFE/seconds cover only vertex generation. Match inputs for the controlled Nexus comparison, retain other baseline interfaces, and reevaluate the actual 195-case subset before cross-paper DenseMesh rankings.

### Results and ablations

Toys 40K full-mesh CD/HD is 1.46/3.88 versus Nexus 2.24/7.32; GT-vertex Edge F1 is 88.3 versus 85.3. Wiring Nexus vertices with Edge Flow gives CD 2.37 versus the original 2.24 but HD 6.45 versus 7.32, exposing distinct stage-swap effects. Uniform cross-depth vertex generation uses 136.6 NFE/5.15 seconds versus breadth-first 89.2/3.49 seconds, with CD 1.46/1.75. Image-conditioned GT-vertex ablation at β 0.5/0.3/0.1 gives F1 83.0/83.2/83.7 and CD 2.98/3.44/3.59. Improved edge F1 accompanies changing surface error. Vertex-stage 5.15 seconds and update-count speedups do not measure total end-to-end cost.

### Conditions and limitations

Pure insertion cannot retract early false edges; 3-cliques may include nonfacial cycles and leave orientation unspecified. NC ignores winding, so manifoldness, normals, intersections and editability require separate endpoints. Sparse state size does not make all candidate-pointer computation linear. The mean-based tau-leap criterion drops variance and provides no global error guarantee. Most quantitative results use reference-surface conditions; image occlusion inference needs matched-input benchmarks. Separate the 195-case DenseMesh comparison from success over 222 cases. Fix point count, stage combinations, temperature, baseline implementation and total costs; shared dataset names across papers still require subset/normalization checks.

## Mining and Simulating Engineer Workflows for Agentic CAD Modeling

Primary metadata authors: Fan, Sunqi; Yin, Runqi; Chen, Lingshan; Liu, Zhiguang; Rao, Yongming; Xu, Qunce; Hu, Shi-Min

Read-version authors: Sunqi Fan; Runqi Yin; Lingshan Chen; Zhiguang Liu; Yongming Rao; Qun-Ce Xu; Shi-Min Hu

arXiv 2611.38444v1, 47 pages, 2026-11-28. · arXiv

[Paper](https://arxiv.org/abs/2611.38444) · [PDF](https://arxiv.org/pdf/2611.38444v1) · [Code](https://github.com/workflowcad/Workflow-CAD/tree/042fda41a171add7d7237bf849123dc22c4b7399)

### Method

Workflow-CAD mines engineer-level actions from native feature trees and assembly relations. About 8500 parts yield 25 modeling workflows, with 8 profile types and 1 visual tool; about 97800 assemblies yield 20 actions plus pose/view tools, totaling 22. Shared coordinates, semantic references and profile prechecks map actions to native SolidWorks operations. Postchecks verify volume, connectivity and body count with rollback. Grounding, joints, loop closure and coupling strategies organize assembly; finishing requires saved state and sampled motion or prescribed-pose/mobility checks. The part interface has26 callable workflows:25 modeling workflows and1 inspection workflow. The8 profile primitives are shared parameter schemas. Assembly has20 actions plus pose/visual tools,totaling22 interfaces;compare tool coverage using these distinct units.

### Experimental protocol

Main comparisons use Qwen3.8-Flash-Next-FP8 at temperature 0, medium reasoning and no caching. Parts allow 40 calls; assembly allows 40 per generated part and 100 for assembly in SolidWorks 2025. Atomic API emits one complete plan without intermediate observation/repair, whereas Workflow is closed-loop; the 0.78 versus 0.21 comparison includes interaction-policy differences. A separate expert-designed/data-mined workflow comparison holds loop, backend and budgets fixed. The 3 mechanical-engineering students each attempt 200 tasks with 2 hours per task; record tool/time budgets separately. Code uses PolyForm Noncommercial 1.0.0, benchmark CC BY-NC 4.0, and commercial software requires its own license.

### Data and split units

Workflow-CAD-Bench has 200 tasks: 100 text-to-part, 50 three-view and 50 motion-aware assemblies containing 629 component occurrences. Experts directly author about 50 cases; an LLM creates about 150 with continuous expert guidance. Every case receives review, and prompts/drawings derive from finished models. Workflow mining uses CAD-1K, Fusion360 and AutoMate; constructive benchmark coverage and real-user generalization require separate evaluation. External Text2CAD deduplicates DeepCAD test models and samples 200 by sequence length. Preserve IDs, overlap with mining corpora and prompt-model versions. Tasks, component roles and source CAD models are different units; trace source terms separately from benchmark noncommercial licensing.

### Metrics

Pass@1 requires one autonomous multi-turn run to deliver an artifact passing every check. Weighted geometry/structure scores and core-form rates are separate; evaluation reads only final CAD and rubrics. For 33 rotary-input assemblies, trajectories normally use 121 frames/1 revolution; two multicycle systems use 361/3. Native interference is checked at only 13 frames. The other 17 assemblies use 3 prescribed poses, with collision/stability credit gated by key-point success. Three-view scoring compares silhouette/depth/thickness over 24 proper axis rotations, excluding reflections. Text2CAD IoU gives failures zero; CD/HD average successful cases only, so report success rate and cases above a fixed cube baseline. Assembly failures use the first failed stage in the order part generation,structure,motion. Of50 tasks,25 pass and1/8/16 fall in the respective failure classes. Motor cases use121 or361 trajectory frames with interference sampled at13 frames;pose cases use3 configurations. Preserve each group’s gates and coverage separately.

### Results and ablations

With the main backbone, assembly pass is 0.50 versus CADDesigner 0.28, motion 68.3 versus 36.3 and mean tokens 2691.0K versus 4373.2K; overall pass is 0.78 versus 0.69. Three-view full/no-canonical-frame/no-semantic-reference pass is 0.84/0.64/0.70; removing postcheck and rollback gives 0.80. Fixed-loop expert-designed/data-mined workflows score 0.60/0.78 overall, with changed tool coverage. Both systems succeed on 200 Text2CAD cases: IoU 0.186 versus 0.185 and CD 44.2 versus 43.1. Interpret pass rates and surface distances separately. Paper oracle/negative controls test evaluator sensitivity; independent reproductions require matched environments.

### Conditions and limitations

Atomic versus closed-loop comparisons change action granularity, observations and recovery together; matched-loop component ablations better isolate contributions. Sampled motion and 13-frame interference checks have finite coverage; dynamics, loads and continuous collision need separate validation. Constructive oracle coverage within the workflow space does not establish real-engineering coverage, and expert/data-mined catalogs expose different operations. Scope is native parametric solids/mechanisms, excluding full surface/sheet-metal modules, CAM and simulation. Human collaboration and editing existing CAD are outside the benchmark. Pair environment versions, commercial software, budgets and case IDs; assess repeated-run uncertainty and production use independently.

## Spe3DUp: Faithful Trajectory Distillation for Fast Image-to-3D Generation

Primary metadata authors: Liangchao Xu; Jiaye Fu; Youtian Lin; Feihu Zhang; Yao Yao

Read-version authors: Liangchao Xu; Jiaye Fu; Youtian Lin; Feihu Zhang; Yao Yao

arXiv 2611.34141v1, 11 pages, 2026-11-25. · arXiv

[Paper](https://arxiv.org/abs/2611.34141v1) · [PDF](https://arxiv.org/pdf/2611.34141v1)

### Method

Spe3DUp accelerates coarse geometry and refinement separately. It first regresses teacher CFG velocity into one conditional branch, then matches a multi-Euler teacher interval endpoint with one student step under identical starting latent, image and coarse geometry. The refinement null-image branch retains coarse voxel anchors. Decoding reuses lower-resolution fields, recomputes near-surface/sign-inconsistent regions and falls back to more queries when iteration budgets fail to converge. Spatially partitioned QEM protects boundaries before stitching/global simplification, reducing sampling, decoding and delivery-processing bottlenecks together.

### Experimental protocol

Hunyuan3D-2.1 coarse generation feeds UltraShape refinement. Teachers use 50/50 steps with dual-branch CFG; students use 10/5 without runtime CFG. Primary DMD costs about 570 A800 GPU-hours versus FTD 1300; extended DMD at 1400 is a separate budget study. Fixed teacher coarse geometry isolates refiner effects. Full-pipeline timing uses L20, decoder-configuration field timing uses A800, and simplification uses 16 workers. Keep hardware/stages separate. The main text delegates dataset and interval-grid details to an appendix. Exact sample counts, teacher substeps and version settings must accompany each experiment.

### Data and split units

Inputs are reference images; coarse meshes then condition refinement. The main paper does not list complete latent/image training pairs, train/validation/test counts or split lists. Define reference-asset reconstruction separately from category-level generation; input-fidelity claims do not replace leakage checks. The paper describes coarse, full-cascade and fixed-teacher-coarse experiments on the same test set. Preserve asset IDs, reference meshes, cameras, normalization and paired seeds before aggregation. Trace base-model data and condition encoders to original papers. Dataset scale, licenses, access conditions and weight terms remain unspecified where unverified.

### Metrics

Displayed CD is multiplied by 1000; F-score threshold is 0.01. Normal consistency, silhouette IoU and ULIP-2 measure geometry and image correspondence separately. Fixed-teacher-coarse refiner tables differ from cascades using each model’s own coarse output; silhouette examples use pose/scale alignment. Decoder deviation against original decoder outputs differs from target-reference CD, as field timing differs from total latency. Single-DiT speedups, the 5.9 full-pipeline speedup with matched processing and 7.7 against the original teacher have different baselines. Stage speedups of 10.0/19.9 cannot be combined directly as total speedup. The noise-to-data path is x(t)=(1−t)ε+tz. Starting from the same x(a),the student matches the teacher interval endpoint with one(b−a)v update. The refinement null-image branch retains the same coarse geometry;pair comparisons by image,coarse geometry and starting state.

### Results and ablations

Full teacher/FTD CD is 15.7/15.2 and F-score 0.575/0.583, while IoU is 0.839/0.837, so endpoints differ. Giving DMD the teacher coarse mesh changes CD from 29.1 to 15.9, locating coarse-stage error; fixed-coarse FTD gives 15.4. Distillation alone yields 2.7 end-to-end speedup; decoding/simplification raise it to 7.7 against the original teacher and 5.9 with matched processing. A800 field reuse takes 11.1 seconds with deviation 6.59×10⁻⁴; recomputation takes 12.3 with 1.52×10⁻⁴. Using 16 workers changes simplification from 53.2 to 7.8 seconds. Extending DMD from 570 to 1400 GPU-hours changes cascade CD 29.1 to 46.9 under this recipe. Table3 gives original/accelerated decoder CD of0.0356/0.0356 and F@.01 of0.2621/0.2620;Table4 uses the original decoder output as its deviation reference. With teacher coarse geometry fixed,the extended DMD refiner reaches CD15.8,while its complete cascade reaches46.9,separating local refinement from upstream coarse-generation changes.

### Conditions and limitations

Teacher interval-endpoint matching is a conditional trajectory objective; exact equality of finite-step student and teacher distributions needs additional justification. The main paper lacks complete counts, splits and uncertainty, so small teacher differences do not establish significant superiority. Primary DMD has a smaller budget than FTD; deterioration after extension under this recipe does not generalize to all distribution-matching methods. Fixed teacher coarse geometry exposes upstream cascade errors. Report recomputation fallback, QEM budgets and boundary/topology quality at matched face targets. Keep L20 total timing separate from A800 field experiments; complete parameters must match the appendix configuration for the target experiment.

## CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference

Primary metadata authors: Pavlov, Oleg; Gavrilov, Nikita; Kabisov, Soslan; Savrasov, Gennadii; Kuznetsov, Andrey; Konushin, Anton; Zhemchuzhnikov, Dmitrii

Read-version authors: Pavlov, Oleg; Gavrilov, Nikita; Kabisov, Soslan; Savrasov, Gennadii; Kuznetsov, Andrey; Konushin, Anton; Zhemchuzhnikov, Dmitrii

arXiv 2611.22563v2, 18 pages, 2026-11-18. · arXiv

[Paper](https://arxiv.org/abs/2611.22563) · [PDF](https://arxiv.org/pdf/2611.22563v2) · [Code](https://github.com/kulibinai/cadmageddon/tree/368fb87d5ff4c773c0c9ba79a4743c1ade50e813)

### Method

CADMAGEDDON recovers executable CAD from a complete target mesh. Geometry tools repair/alignment-preprocess the mesh and fit named sections, lines/arcs, levels, analytic surfaces and hole groups. A VLM selects entity names, operations and Boolean relations while fitted values provide numerical precision. Each call builds one feature, checking missing/excess volume and local surface discrepancy with undo/drop/replace. The driver selects saved versions by target-mesh residual. CadQuery and FreeCAD backends share measurement interfaces and produce editable construction sequences.

### Experimental protocol

Qwen3.8-27B FP8/vLLM uses temperature 0.2 and a 250K context; reported runs use 4-GPU tensor parallelism. Main tables use one attempt per part: 30 commands for DeepCAD/BenchCAD and 60 otherwise, with truncated-reply retries from 15K to 30K counted separately. Public BenchCAD-2 has 23 cases and best of up to 5 attempts, versus 2 for Qwen Code; its private 28-case/four-view leaderboard differs. Fig3 chooses the GT-best saved version within budget, an upper bound; the actual driver selects by input-mesh residual. Separate single-48GB model fit from multi-GPU reported quality/cost, and pair MIT code with CAD-kernel/serving requirements. After the model declares DONE,the driver continues when connected mismatch patches cover at least1% of the target surface;a clean residual also limits the total volume of tiny fragments to0.2%. Within budget it returns the saved version minimizing missing+extra volume;record evaluation GT and the budget-curve oracle selector separately.

### Data and split units

DeepCAD/Fusion360/MCB each have 300 cases, BenchCAD 1000 and CADENA-Bench 60, plus 23 public BenchCAD-2 cases. The first three sample 100 per face-count tercile; BenchCAD is randomly sampled. CADENA samples 10 per each of 6 families within the 5–95 percentile; 4 repaired reference meshes enter the main table, with 56 unrepaired-reference cases reported separately. Inputs are clean, single-part CAD-derived meshes. Audit training contamination, damaged scans and assembly generalization separately. Preserve sample IDs, repair versions, frames and source licenses; attempts and saved versions are not independent assets.

### Metrics

Reference-bbox longest extent is normalized to 1 and geometry compared in that frame. IoU/GMS average cases with geometry; report IR separately. CD uses 8192 surface points, a symmetric distance and the across-part median multiplied by 1000. Official BenchCAD 64³ voxel IoU scores delivered STEP with failures 0, separately from Table1 in-house IoU. BenchCAD-2 combines 0.8 corrected 128³ voxel IoU and 0.2 Betti topology, with sF1, counts at least 0.9 and all-attempt cost. Input-mesh residual uses no GT program; Fig3 GT-best curves and actual delivered means have different selectors and failure denominators. Table1 rescores CADENA/CADFather/StepCAD prediction meshes,while CADFit imports existing per-part metrics and handles timeouts under an external fixed compute budget. Record metric provenance,the conditional denominator of returned geometry,IR and all-attempt costs;combine volume residuals with surface-type GMS when assessing recovery quality.

### Results and ablations

MCB IoU/GMS is 0.933/0.818 versus CADFather 0.862/0.705, with IR 0.67%. BenchCAD in-house IoU 0.999 and official STEP voxel IoU 0.991 remain separate. BenchCAD-2 CadQuery/FreeCAD scores are 0.933/0.925, each with 20/23 at least 0.9; best of up to 5 attempts versus Qwen Code best of 2 at 0.790 is not a matched-budget ablation. Fig3 first-10-command GT-best IoU 0.980/0.966 on DeepCAD/BenchCAD is an upper bound. Measure residual selection, reference-surface fidelity and actual single-attempt delivery separately. Local model fit does not establish single-GPU main-table performance.

### Conditions and limitations

The complete mesh of the existing object is supplied; the target is parametric construction recovery. New-asset shape distributions, occlusion completion and missing-part generation require separate tasks. Validation covers clean CAD-derived single parts, excluding noisy/incomplete scans and assemblies. Dimensions are literals, and fillets/chamfers can be explicit solids; original intent and parameter-dependency recovery need separate evaluation. Initial slice spacing and instrument-detectable entities constrain expressiveness. Cross-leaderboard image/mesh inputs, public/private subsets and best-of budgets differ, preventing model-size attribution. Report complete costs for 30–60 long-context interactions on the serving hardware.

## Parametric CAD Bench v3: Evaluating Agentic Parametric CAD Authoring from Text and Engineering Drawings

Primary metadata authors: Chen, Mei; Xia, Yu; Mao, Haipeng

Read-version authors: Mei Chen; Yu Xia; Haipeng Mao

arXiv 2611.02659v1, 31 pages, 2026-11-02. · arXiv

[Paper](https://arxiv.org/abs/2611.02659) · [PDF](https://arxiv.org/pdf/2611.02659v1) · [Code](https://github.com/gNucleus-AI/freecad-validator/tree/e4c421239759826a40f361bd8319ed366a48a65d)

### Method

Parametric CAD Bench v3 studies delivery evaluation for native parametric CAD generation: 30 text-creation, 30 same-agent base-then-edit and 40 engineering-drawing tasks requiring FCStd solids and feature structure. An isolated verifier evaluates geometry/specifications separately. Geometry combines surface-type areas, volume, total area, inertia and face-center ICP after OBB, solid and feature-integrity gates. Specification rewards penalize failed/unmeasurable parameters against a fixed budget. Geometry and specifications use a harmonic mean; editing applies another harmonic mean to base/target rewards.

### Experimental protocol

The fixed 2026-09-24 snapshot evaluates 13 complete model-agent systems with one selected final trial per task. FreeCAD 1.1.0, Harbor 0.23.0, schema 1.3 and validator 0.6.0/v2 scorer are distinct version identifiers. References/graders are isolated from agents. The 95% intervals use the mean over 100 tasks ±1.96 standard errors; comparisons pair task IDs, not repeated-run variance. Harness versions, budgets and image-bridge configurations remain confounders. Cost is total API expenditure for 100 tasks divided by the 0–100 score; duration includes setup/agent/verifier rather than isolated inference.

### Data and split units

The 100 tasks use 30/30/40 workflow weights. Base/target pairs yield 130 reference documents; the 100 final references contain 687 feature objects. Document/object counts are not task counts. Generic Part::Feature objects count as features, so counts do not establish editability. Drawings provide dimensions/sections/views; full specifications and references remain grader-only. Create-and-edit supplies no external starting CAD, and two artifacts do not prove history inheritance. Public tasks create leakage risk: retain unknown training provenance, task IDs, versions and family dependencies. Official cadbench.ai, Harbor and HF provide protocol/runtime/data entry points; verify version-specific licenses/access separately. The100 final references have mean6.87,median6 and range1–20 features. Editing base/target means are2.47/5.60 over30 documents each. A pattern counts as one feature;preserve the native-object definition and reference-construction choices.

### Metrics

The primary metric is mean continuous task reward; perfect means reward exactly 1, with scored/positive/exception counts separate. OBB error at least 10%, more than 5000 faces or face/vertex-count discrepancy above 50% sets geometry to 0. Volume earns full credit within 0.1% error and zero at 1%. Specification failure budget is min(n,10), costing 0.1 per failure when n is at least 10. H(g,s) is zero when either axis is 0. Paired 95% intervals concern the fixed task sample; reward differences at most 0.05 are descriptively similar, not statistically equivalent. Cost/score is an observed ratio, not marginal cost per improved point. After geometry gates pass,the scorer weights surface-type/volume/area/moments by0.05/0.175/0.175/0.10 and divides by0.50,then multiplies by0.50+0.50qICP. This multiplier’s floor applies after all gates pass;a structure or OBB gate failure sets g=0. Editing takes another harmonic mean over the base and target H(g,s),constraining both deliverables.

### Results and ablations

The snapshot’s highest mean reward is 61.03%, with drawing 84.66% and create-and-edit 39.69%; these are not Pass@1. Two agents using Opus 5.5 differ by 3.08 points with paired 95% interval [−1.15,7.31], crossing zero under incompletely controlled versions/configurations. Among 1300 final trials, 393 receive 0: 326 include geometry zero, 33 fail only specifications, 23 are final exceptions, 7 missing outputs and 4 scorer crashes. The 326 geometry zeros already include 50 double-axis zeros. All five tasks with zero across systems are create-and-edit. Zero reward differs from execution failure; interpret complete-system capability by task family.

### Conditions and limitations

Geometry gates depend on face decomposition and feature construction, so valid equivalent geometry may not receive g=1. Encoded specifications cannot certify every function, future edit or manufacturability requirement. Two-stage construction tests neither external-document maintenance nor actual reuse of base history. The 100 curated single-body tasks exclude assembly mating, FEM and broad surface modeling; family dependencies constrain generalization. Unknown training data, public assets and changing provider implementations limit contamination claims, while one final trial does not estimate run-to-run robustness. CADBench, BenchCAD and CAD-bench are distinct benchmarks; separate the original snapshot from later leaderboards/validator versions.

## BrickWright: Agentic Creation of Physically Feasible Brick Builds

Primary metadata authors: Pun, Ava; Dai, Kevin; Chen, Sally; Jones, Maxwell; Liu, Ruixuan; Deng, Kangle; Liu, Changliu; Agrawala, Maneesh; Ramanan, Deva; Zhu, Jun-Yan

Read-version authors: Ava Pun; Kevin Dai; Sally Chen; Maxwell Jones; Ruixuan Liu; Kangle Deng; Changliu Liu; Maneesh Agrawala; Deva Ramanan; Jun-Yan Zhu

arXiv 2610.31651v1, 20 pages, 2026-10-22. · arXiv

[Paper](https://arxiv.org/abs/2610.31651) · [PDF](https://arxiv.org/pdf/2610.31651v1) · [Code](https://github.com/AvaLovelace1/brickwright/tree/cea7e4cf66948ebf37ff231a5c91a07270353d6a)

### Method

BrickWright uses pretrained coding agents and BrickLayer to generate new assemblies from a fixed catalog. Search covers 17000+ LDraw parts with BrickNet typed-connector annotations. Relative placement, mating and nested sub-builds replace per-part absolute matrices. Agents write create_build/custom tests, receive fixed collision/floating checks and task-specific feedback, inspect renders and finalize. Collision meshes are inset by 0.1mm for tight fits; floating checks use reachability through grounded connections or upward support. Joint forests support parameterized poses, with component policy specified by the task/custom tests.

### Experimental protocol

BrickNet-512 text prompts use 4 agent backends at High reasoning with a 5-dollar budget per case; budget exhaustion returns the latest completed artifact. Baselines have general file/script access, while BrickWright limits agents to build.py, tools and text-only exploration. Main-table values follow expert review of potential false positives, including collisions fixable by shifts at most 0.2mm and missing connector annotations. Removing the validator also removes rendering/built-in physical checks while allowing custom checks, confounding single-module attribution. Fixed-commit code is MIT, with no task-specific fine-tuning; external catalog/rendering terms remain separate. Main-table human review applies fixed rules to collisions fixable by shifts of at most0.2mm and missing connector annotations. For example,Codex(Sol) collision-free increases by1.4 percentage points. Automatic-validator rules,human-review rules and raw/post-review counts form distinct evaluation layers.

### Data and split units

The 512 prompts are VLM descriptions of human-made brick builds. LDraw’s 17000+ counts catalog parts; generated part count, distinct part IDs and connected components are different units from prompt samples. Image conditioning, scenes, examples up to 29667 bricks, editing, articulation and restricted catalogs are qualitative extensions. Pin the 512 prompt IDs, agent versions/seeds, catalog/connector versions and review rules. Complete overlap auditing against base-model training is unspecified. Follow BrickNet/LDraw original data/geometry sources; MIT code does not automatically cover parts, renderers or trademarks.

### Metrics

Main-table validity, collision-free, floater-free and component counts accompany VQAScore/PE/SigLIP2 prompt agreement. Geometric feasibility and semantic fidelity are distinct. valid@k is the share with at least one passing fixed/custom validation among the first k calls, not first-generation success; final validity can include more revisions. Tokens include cached input and reasoning/output; costs use 2026-10 cache-adjusted prices and time covers each complete prompt run. Checks cover tolerance-based collisions, support and connections; static stability, loads, executable assembly order and continuous-motion collision require separate endpoints. Table2 measures syntax/runtime/physical/custom outcomes over failed validate calls. Collision/floater/connectivity use the physical-test-failure subset as denominator,and one call can carry multiple physical labels. Keep call-level failures,prompt-level final validity,valid@k and post-review aggregates separate.

### Results and ablations

Luna baseline/full validity is 0.086/1.000, parts 21.1/27.4 and VQA 0.6504/0.6945. Removing the validator gives VQA 0.6975 above full, so prompt fidelity is not monotonic across configurations. All 4 full backends reach final validity 1.000 on the finite 512-prompt, post-review protocol. Luna valid@1/5 is only 0.268/0.814, showing the role of further revisions. Astra full takes 267 seconds/1.28 dollars versus Codex 244 seconds/1.21 dollars, with 89.3 versus 75.5 parts. Report feasibility, budget and fidelity endpoints separately.

### Conditions and limitations

Validity depends on catalog parts, connector completeness, 0.1mm inset tolerance and grounding/upward-support rules; 100% on finite tests is not a universal prompt guarantee. A single component suits one object, while multi-object scenes can have several. Connectivity is not a universally fixed one-component validator constraint. Joint-forest poses differ from closed-loop mechanisms and continuous paths; stability/assembly order need mechanics/planning evaluation. Validator removal also removes rendering, so component attribution needs matched observations. Image conditioning and approximately 29000-brick scenes are qualitative; agent versions, pricing/cache and catalog versions affect comparisons.

## Look Where You Can: Active View Selection for CAD Reconstruction under Occlusion

Primary metadata authors: Bali, Kartik; Guru, Mahish; Borjigin, Yiderigun; Starostina, Alexandra; Cyron, Christian J.; Aydin, Roland

Read-version authors: Kartik Bali; Mahish K. Guru; Yiderigun Borjigin; Alexandra Starostina; Christian J. Cyron; Roland Aydin

arXiv 2610.11954v1, 38 pages, 2026-10-08. · arXiv

[Paper](https://arxiv.org/abs/2610.11954) · [PDF](https://arxiv.org/pdf/2610.11954v1)

### Method

SightCAD selects K images from 36 already acquired, calibrated candidates for CadQuery generation. Frozen DINOv2 encodes every image; a cross-view transformer combines poses and predicts logits, with without-replacement training and top-K inference. SA-max distillation/mixed-view SFT precede selector group-relative optimization plus generator SFT on the best subset; generator GRPO then freezes the selector. Reward is executed-solid IoU, with −0.5 for invalid code. Gradients do not cross discrete selection or the CAD kernel, so phases assign module-specific credit.

### Experimental protocol

K ranges from 1–5 and the generator initializes from cadrille/Qwen2-VL at about 2B parameters. SA-max uses 8000 GT surface-point raycasts and a 0.01 visible-area threshold for feasibility/coverage; GT visibility gates are training assumptions. Joint training uses G4/4 GPUs/global batch 64; generator tuning uses G8/batch 12 per GPU, temperature 0.9 and KL 0.02, with 1 epoch per phase. Policy-neutral evaluation fixes one generator; co-adapted policies/K have matched generators. Real industrial inputs add align-net and 20° lattice snapping. Canonicalization additionally changes segmentation/exposure/background via SAM, requiring separate accounting. Joint-stage generator supervision gates require0.05 per-view and0.3 cumulative coverage;the0.01 SA-max feasibility threshold applies to candidate views. Separate visibility gates,selection policy and final-geometry evaluation. The inference generator consumes K images while the selector encodes all36.

### Data and split units

CAD-Recode 523K and Text2CAD 44K objects are embedded in 7 SceneNet room variants under floor/wall/corner occlusion. Each placement yields 36 images at 256×256, with image/object units separate. Policy evaluation uses 4000 objects with fixed placements. External DeepCAD/Fusion each use 100; T-LESS has 30 synthetic/138 real multiview sets and MP6D 20 synthetic/200 real sets. Raw/canonicalized conditions reuse captures with different pixels, not new objects. Preserve object IDs, train/test/family overlap and camera/anchor/scene versions; follow original licenses/access. Real camera poses use GT annotations.

### Metrics

IR counts failed execution or empty solids. Median CD multiplied by 1000 and mIoU use valid cases; mIoUeff assigns failures 0. Policy comparisons share canonical frames and absolute scale, while external methods independently normalize to unit cubes, removing absolute-scale error. K limits generator inputs, excluding acquisition/encoding of all 36 selector images. Paired 4000-object bootstrap 95% intervals and Wilcoxon tests characterize the fixed set. Separate co-adapted generator gains from policy-neutral selection effects and report raw-real/canonicalized inputs independently.

### Results and ablations

At K4, co-adapted learned/SA-max mIoUeff is 60.52/55.16, versus policy-neutral 47.81/46.30. The latter difference is 1.5 points with 95% interval [0.7,2.3], versus co-adapted 5.4 [4.8,6.0], separating selection from adaptation. DeepCAD scores 68.49 versus cadrille 47.09. Raw T-LESS real performance 8.26 trails CAD-Recode 25.66; canonicalized 32.48 uses a different input protocol. MP6D real mIoUeff is 25.58 with IR 0.50%. Retain alignment/snapping and GT-camera conditions. Low IR concerns executability; geometry, absolute dimensions and physical acquisition require separate endpoints. AppendixTable8 pairs the same4000 objects,with1305/933/1762 in floor/wall/corner groups. At K4,report the policy-neutral gap of1.5 percentage points with interval[0.7,2.3] separately from the co-adapted gap of5.4 with interval[4.8,6.0],preserving view-selection and generator-adaptation effects.

### Conditions and limitations

The learned policy selects from existing candidates after all 36 are encoded, rather than controlling a camera that acquires only K. GT geometry/scenes construct simulated feasibility and annotated real poses support deployment protocols; practical systems need replacements for these observations/alignment assumptions. Selector RL plus generator SFT precede frozen-selector generator RL, without an end-to-end differentiable CAD path. Independent unit normalization does not test absolute dimensions, and canonicalized gains include changed input domains. Single-object sketch/extrude priors, synthetic rooms and align-net constrain transfer to real occlusion, complex surfaces and assemblies. Hidden-geometry inference from partial images differs from full-target-mesh recovery.

## CADWorld: Computer-Use Benchmark for Long-Horizon Computer-Aided Design

Primary metadata authors: Dong, Zihan; Liu, Yuanzhe; Ma, Zhiyuan; Zhan, Qishi; Kong, Dehan; Li, Guohao; Li, Kaixin

Read-version authors: Zihan Dong; Yuanzhe Liu; Zhiyuan Ma; Qishi Zhan; Dehan Kong; Guohao Li; Kaixin Li

arXiv 2609.16251v2, 24 pages, 2026-09-21. · arXiv

[Paper](https://arxiv.org/abs/2609.16251) · [PDF](https://arxiv.org/pdf/2609.16251v2) · [Code](https://github.com/Zdong104/CADWORLD/tree/5e9529ff984b5426a5c194b94a09dc84cbe7fa7a)

### Method

CADWorld packages instructions, optional native starting documents, reference images and task-specific checks into FreeCAD interaction tasks. Agents observe screenshots/recent history and issue mouse/keyboard sequences. After termination, host evaluators inspect saved FCStd and auxiliary outputs for entities, dimensions, constraints, feature histories, assembly joints and manufacturing/simulation results. Every required check must pass; continuous geometric errors remain diagnostics. The 11 first-applicable failure classes distinguish saving, structure, geometry and process while leaving unidentifiable mid-episode UI causes unattributed.

### Experimental protocol

The 200 tasks and 7 agents share Ubuntu22.04 under Docker/QEMU/KVM, with at most 100 GUI model steps and 10 recent context turns. One step may contain multiple actions, so average actions104.6 and the step cap use different units. Main GUI runs exclude direct filesystem/FreeCAD scripting; a separate terminal subset has 50 tasks. VM defaults are64GB disk/8GB RAM/8CPUs, with1920×1080 screenshots. The87% human score is one expert reference pass. Provider reasoning, coordinate conversion and open-model serving differ. Pin VM, FreeCAD, task/check versions, budgets and model interfaces for comparisons. Input packaging places precondition files in the VM and exposes them through screenshots;image/file-limited models receive the current screenshot,compact trajectory or labeled multi-image reference. Fix observation packaging,action-sequence length,allowed interfaces and the native-artifact evaluator together when comparing persistent GUI state with terminal code interfaces.

### Data and split units

The200 tasks span11 workflows and183 concepts, authored from FreeCAD capabilities, tutorials/documentation and targeted coverage gaps over about1300 person-hours. Sketch63/Part77/Assembly25/CAM15/FEM3 leave17 appearance, point-cloud, macro, measurement, mesh and TechDraw tasks.100 tasks have preconditions;122 counts instruction images.190 coverage tasks plus10 short tasks form the evaluation suite, with unequal category sizes. Author project links provide tasks, VM and references. Check code, VM, FreeCAD and task-resource terms separately. Training allocation and base-model leakage lack a complete audit.

### Metrics

Success/Score is binary all-checks-pass, without partial credit for near geometry. Appendix E defines Finish as absence of normalized execution errors, including successful episodes. Table3 caption instead says finished but wrong; use the explicit workbook definition and avoid treating Finish as a disjoint failure rate. Report all-run/finish-only/success-only tokens, actions, cost and time, excluding only fixed startup grace from time. The11 diagnostic classes use first-applicable checks;F11 denotes unavailable evaluation infrastructure. Tokens include provider-reported reasoning, unavailable cost remains blank, and action efficiency requires the success denominator. AppendixE defines Finish by an empty normalized execution-error field and Success/Score by passing all task checks. Compute Fin./Succ. efficiency on their respective filtered populations;interpret17.5% success and62.5% Finish against the same200-task population.

### Results and ablations

GUI GPT5.4 reaches success17.5% and Finish62.5%, while Opus4.8 reaches success16.0%. Every agent scores0 on CAM/FEM/TechDraw; the expert reference is87.0%. GPT averages104.6 actions overall versus46.9 on successful tasks, exposing long failed trajectories and the action/step distinction. On the terminal50-task subset, Opus passes8/50 and GPT7/50; all7 models total30/350=8.6%. Differences from GUI200 do not isolate an interface effect. Stronger agents still fail feature structure, geometry and process after saving, and native parameters/history distinguish visually similar outputs.

### Conditions and limitations

Checks enforce task-specified native features, steps and dimensions, so geometrically equivalent construction trees may fail; this supports comparisons of editable engineering workflows. Sketch/Part dominate the200 tasks, and small categories plus one expert reference limit population claims. Explicit goals and supplied assets cover closed tasks; requirement elicitation and design trade-offs need additional settings. GUI/terminal permissions, subsets and model interfaces/context differ. The archived Harbor adapter schedules verification but depends on external native getters/metrics and the task VM; selected sources do not establish a complete runtime or the paper environment.

## IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views

Primary metadata authors: Wu, Yuchuan; Niu, Ke; Yu, Haiyang; Chen, Zhuofan; Xue, Xiangyang; Li, Bin

Read-version authors: Wu, Yuchuan; Niu, Ke; Yu, Haiyang; Chen, Zhuofan; Xue, Xiangyang; Li, Bin

arXiv 2608.24020v2, 9 pages, 2026-09-05. · arXiv

[Paper](https://arxiv.org/abs/2608.24020) · [PDF](https://arxiv.org/pdf/2608.24020v2)

### Method

Wu and colleagues formulate dimension-annotated orthographic-view-to-CadQuery generation as REVISE/STOP repair, distinct from Hu and colleagues’ EMNLP method with the same name. State contains the original views and previous think/decision/code history. Training first learns drafts, then revisions/correct stopping, then whole trajectories. ShapeSpec injects one or two semantic perturbations into workplanes, profiles, extrusions, cuts, holes and edge finishes, filtering degenerate/unchanged cases to obtain executable wrong geometry. Correct/equivalent states supervise STOP. The main state definition does not specify external execution feedback or newly rendered observations.

### Experimental protocol

StageI uses8960 view-code pairs and StageII22000 revise/stop samples from the same SFT split; StageIII4480 samples are disjoint from the earlier stages. Qwen3.5-9B and Qwen3-VL-8B use1epoch per stage and lr1e-5, with4 GRPO rollouts per sample and at most4turns. A terminal STOP without code falls back to the latest valid code. Eq2 defines state using original orthographic views and prior think/decision/code history; define any fresh per-turn inference-observation interface separately. Eq10 adds format/syntax/decision terms to Rfinal with weights0.10/0.05/0.20, constraining format, syntax and revise/stop decisions respectively. The main text gives the combination and term roles. Numerical comparisons require an explicit Rfinal geometry function, sufficiently-good STOP threshold, training/test IDs and inference-timing boundary, with training reward, execution evaluation and inference observations recorded separately.

### Data and split units

All experiments use CADExpert dimensioned orthographic drawings and editable CAD programs. IterCAD-RS supplies intermediate-state supervision, not an independent cross-domain test. The8960 source pairs and22000 derived samples do not count disjoint objects; the additional4480 RL examples also require family-level split/leakage checks. Body, cut, hole_pattern, edge_finish and extra-modifier perturbations preserve executability to focus learning on geometry errors and timely stopping. The main text does not enumerate full test size, derivation mappings or access/license details; verify them at the original CADExpert source.

### Metrics

IoU measures volumetric overlap, Mean/MedianCD point-cloud geometry, and Exec the executable fraction; preserve subsets, failure handling and normalization. Cumulative STOP fractions by turn quantify adaptive budgets. Effective-code fallback differs from the last textual code block.99.33% is finite-test executability and does not establish equal success in tolerances, design intent or engineering use. The paper reports one-/multi-turn average time without hardware, timing boundaries or synchronization details, so speed values remain report-local context. Full reward/decision thresholds and CD scaling require implementation calibration.

### Results and ablations

Q3.5 obtains IoU91.61/MeanCD0.5387/MedianCD0.1038/Exec99.33 versus CME80.71/1.00/0.11/98.25. Q3VL scores85.10/0.8564/0.1069/97.31, with Exec below CME98.25, separating geometry and execution endpoints. Full one-/multi-turn Q3.5 IoU is89.91/91.61 and Q3VL83.17/85.10. Q3VL S1+S2 multi-turn28.30 falls below S1 one-turn37.37, showing revision supervision depends on later trajectory training. Cumulative STOP at turns2/3 is90.8/98.9% for Q3.5 and88.4/96.5% for Q3VL. Most trajectories terminate early; gains combine training and inference revision. Main-text Fig3 reports mean latency from0.338s one-turn to0.397s multi-turn for Q3.5,and from0.258s to0.435s for Q3VL;read each with its cumulative STOP curve. These timings remain report-local measurements requiring matched hardware and timing boundaries.

### Conditions and limitations

One CADExpert benchmark and executable ShapeSpec perturbations bound the task distribution; real execution errors, assemblies and cross-domain drawings need separate tests. The main state contains original views and self-generated history. Interpret execution evaluation and inference-time tool observations separately, fixing concrete rewards, decision thresholds and observation interfaces by version. Within-backbone stage/turn ablations analyze contributions from training recipes and inference revision; compare cross-model main-table results under their respective configurations. Executability99.33%, IoU91.61 and report-local timing have separate meanings; cross-system timing requires matched hardware, synchronization and scope.

## RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation

Primary metadata authors: Yan, Shuhao; He, Changhao; Hu, Peng; Peng, Xi

Read-version authors: Shuhao Yan; Changhao He; Peng Hu; Xi Peng

arXiv 2608.05714v5, 24 pages, 2026-11-28. · arXiv

[Paper](https://arxiv.org/abs/2608.05714) · [PDF](https://arxiv.org/pdf/2608.05714v5)

### Method

RA-CAD uses one policy to generate parameter sequences, read execution outcomes, produce post-execution critiques and rewrite. State explicitly includes the text goal, current code, execution status/errors and critique. Execution belongs to the environment; generation and critique are policy actions. Supervised CCB bootstrapping precedes FAO trajectory GRPO over the complete Generate–Execute–Critique–Rewrite loop. Terminal reward assigns the same group advantage to policy-generated code and critique tokens. Critiques accept/stop or guide revision without a separate critic/value model. The outcome objective trains task utility; factual correctness of critique content requires separate evaluation.

### Experimental protocol

Meta-Llama3-8B uses9 CCB LoRA epochs, rank/alpha32 and lr1e-4. FAO uses lr1e-6,8 trajectories per input,batch16 and at most5turns. Terminal reward is0.1 mean basic-sketch-token F1+0.9exp(-gamma CD), with gamma1; the CD term is0 for failed execution. KL beta is1e-3 and lower/upper clips0.2/0.3. The main text reports2 RTX4090 GPUs with48GB in parentheses, without establishing per-card memory. Repeat-5 takes the first executable sample; Turns-5 can revise using feedback. Match execution budgets and geometric selection rules, and separate8-shot general models from domain-trained models. AppendixD samples8 trajectories per input:16 prompts yield128 trajectories,with mini-batch8 and per-GPU micro-batch4. Prompt and per-turn response caps are1024 tokens each;overlong sequences raise errors. The main text names AgentLightning,while the appendix describes verl with asynchronous vLLM;record both interfaces and versions when matching the training environment.

### Data and split units

CADFusion and Text2CAD are reparameterized into one sequence format. Removing non-instantiable GT leaves about20000/60000 examples, retaining train/validation/test90/5/5. Only intermediate-level Text2CAD descriptions are used; more detailed levels change input information. Basic line/arc/circle F1 and extrusion F1 use distinct semantics, while code sequences, CAD objects and text-annotation versions need separate records. Cleaned IDs, family duplicates and split mappings are needed for generalization/leakage checks. Follow both original datasets’ official access/license terms; full derived-set terms are unspecified.

### Metrics

All main-table indicators are multiplied by100; retain this scale for mean/median CD, IR and token F1 before comparing CAD reports. Avg F1 averages line/arc/circle only; Ext F1 is separate. CD measures instantiated geometry and IR execution invalidity. The terminal exp(-CD) reward uses its distance convention, without substituting displayed table values directly into the exponent. Critique acceptance/turn counts and final geometry need separate endpoints. Reward improvement does not verify each critique statement, and text/execution diagnostics differ from image-conditioned settings. The policy uses the same group-relative advantage for code and critique tokens within each trajectory and normalizes by that trajectory’s generated-token length. Continuous parameters use6bit quantization over0–63;dequantize with source coordinate/extrusion ranges before execution and geometry evaluation. Set separate endpoints for executability,token matching,final geometry and critique semantics.

### Results and ablations

On CADFusion, RA-CAD AvgF1/CD/IR is85.04/29.04/1.05 versus CADFusion Repeat-5 at84.35/40.43/3.15. On Text2CAD it is76.57/33.35/0.89 versus Hu and colleagues’ IterCAD77.16/37.81/1.49, so F1 is not uniformly better. Fixed G&R with only critique training gives CD36.97/IR4.42; fixed critique with only G&R training gives32.72/7.05, separating geometric and execution effects. Removing critique gives CD44.24/IR11.46 and also collapses inference to one round, confounding attribution to critique text. Without CCB, IR100 highlights cold-start dependence. Joint training improves the task-specific geometry/validity combination.

### Conditions and limitations

Inputs are text, parameter sequences and execution status/diagnostics, without direct rendered observations. A bounded sketch/extrude grammar limits transfer across CAD code spaces. Critique removal also changes multi-turn control; isolate critique quality at fixed turns/budgets. General models with8-shot prompting and task-trained policies use different training conditions. Removing non-instantiable GT changes the distribution, and90/5/5 ratios do not replace family-leakage audits. Per-round convergence, semantic critique accuracy and author implementation remain unverified; terminal F1/CD do not establish each reasoning step or engineering intention.

## ArtiCAD: Articulated CAD Assembly Design via Multi-Agent Code Generation

Primary metadata authors: Shui, Yuan; Guan, Yandong; Zhang, Zhanwei; Hu, Juncheng; Zhang, Jing; Xu, Dong; Yu, Qian

Read-version authors: Yuan Shui; Yandong Guan; Zhanwei Zhang; Juncheng Hu; Jing Zhang; Dong Xu; Qian Yu

arXiv 2604.10992v2, 19 pages, 2026-04-14. · arXiv

[Paper](https://arxiv.org/abs/2604.10992) · [PDF](https://arxiv.org/pdf/2604.10992v2)

### Method

ArtiCAD plans connector-local frames, semantics and a joint tree before geometry. Generation agents create FreeCAD parts with realized connectors, and a deterministic solver aligns the assembly. Local generation fine-tunes connector placement; repeated/mirrored parts derive through rigid transforms. Review uses multiple views and motion keyframes, while CODE/DESIGN routing rolls back affected parts or upstream plans. FAISS Good/Issue cases provide positive/negative design retrieval; Generation uses Good cases only and API documentation is separate. Experience updates occur across tasks with fixed model weights.

### Experimental protocol

Default Gemini3Flash evaluates120 tasks:90 open designs and30 Fusion assemblies with2–6parts. The90 include50 articulated/40 static designs, with text/image/both shares30/30/40. The single-VLM baseline also permits up to5 repair retries.3 judges score geometry/detail/motion on1–5; static Motion defaults to5 but is excluded from its average. Success only requires all parts and valid compilation. CADPrompt200 uses matched Gemini3Pro,Refine-2,1000 points,ICP and unit-cube normalization. ACD354 uses bounding-box-diagonal normalization then ICP, separate from preserving native dimensions. When evaluating the evolving store,fix initial Good/Issue contents,task order and retrieval snapshots after each write. Derived symmetric parts apply the same rigid transform to geometry and connectors. Account separately for memory updates,geometry generation and deterministic assembly,with matching backbones and a5-repair limit.

### Data and split units

The120-item ArtiCAD-Bench open designs have no unique GT geometry;30 Fusion assemblies have assembly/per-part reference images. CADPrompt200 tests single-part text generation and ACD354 single-image articulated containers. Keep tasks and counting units separate. An evolving Good/Issue store carries earlier task information forward, requiring fixed task order, initial memory and retrieval snapshots plus leakage checks. Verify source/Fusion licenses, VLM access and FreeCAD versions separately. The paper project supplies resource entry points; author implementation is unverified here. Views/keyframes are judge observations, not independent object samples.

### Metrics

Geometry/Detail/Motion are judge Likert scores; compilation Success is separate from geometric/kinematic correctness.3-rater mean ICC(2,3)>0.81 and Krippendorff alpha0.58–0.64 describe judge agreement, not engineering truth. CADPrompt failures receive PCD/HD sqrt(3) and IoGT0; IoGT is bounding-box overlap, not full solid IoU. ICP/unit-cube normalization removes pose/absolute-scale errors. ACD resting CD/IoU and movable type/F1 are separate; correct joint type does not ensure axes or continuous paths. Preserve static-Motion defaults and averaging rules, and account for retries independently. Sum nominal tree-joint freedom using Fixed0,Revolute/Slider1,Cylindrical2 and Ball3. Evaluate limits,geometric consistency and collision through additional checks. Treat connector-conditioned independence as a generation-factorization assumption;record local-frame alignment cost,affected-part retries and actual whole-assembly query budgets separately.

### Results and ablations

On120 tasks, Flash full/matched single-model geometry is3.41/3.06,Detail2.92/2.58,Motion3.82/3.53 and Success100/99.2%. Removing experience raises mean iterations3.1→4.4 but Detail2.94 exceeds full2.92, so gains are not monotonic across endpoints. Removing rollback gives Success95.0% and also removes visual validation, a combined ablation. CADPrompt meanPCD is0.034 versus single0.044 and IoGT0.897 versus0.873. ACD restingCD is0.030 versus PAct0.036 and movableF1 0.841 versus0.450. Preserve cross-method models/representations/alignment; finite compilation rates do not establish real assembly success.

### Conditions and limitations

Joint trees exclude closed loops. Tree topology, consistent frames/dimensions, continuous collision avoidance, static stability and real loads need separate checks; acyclicity alone does not establish all constraints are satisfiable. The claimed exponential-to-linear retry argument relies on conditional independence and retry-distribution assumptions, so it does not provide a general complexity guarantee. Motion judging uses finite keyframes and agreement does not replace mechanics validation. Rollback removal also removes VLM checks; evolving memory, different backbones and normalization affect attribution. Preserve the finite120-task and all-parts-compilation definition of success.

## Instruct-Particulate: Scaling Feed-Forward 3D Object Articulation with Kinematic Control

Primary metadata authors: Ruining Li; Yuxin Yao; Matt Zhou; Chuanxia Zheng; Christian Rupprecht; Joan Lasenby; Shangzhe Wu; Andrea Vedaldi

Read-version authors: Ruining Li; Yuxin Yao; Matt Zhou; Chuanxia Zheng; Christian Rupprecht; Joan Lasenby; Shangzhe Wu; Andrea Vedaldi

arXiv 2606.14699v1,17pages,2026-06-12. · arXiv

[Paper](https://arxiv.org/abs/2606.14699v1) · [PDF](https://arxiv.org/pdf/2606.14699v1)

### Method

Instruct-Particulate predicts surface-part labels and joint axes/limits for a given mesh and kinematic condition. Part text, a specified tree/joint types and optional points disambiguate annotation granularity. Surface points/normals/PartField features form shape tokens; part tokens combine CLIP text and points. Queries cross-attend shape/part tokens without query self-attention. Per-query axis direction, closest-axis point and limit-pose locations are aggregated into axes before fitting motion ranges. Image mode first reconstructs the mesh with external HY3D3.1; the learned module recovers articulation on static assets. Part tokens aggregate structure through self-attention and shape cross-attention;query tokens read shape/part tokens,defining an information-flow boundary for query batching under fixed conditions. Motion decoding first averages axis-direction/closest-point votes from predicted child-part queries,then fits lower/upper limits through forward kinematics;segmentation assignment errors change the fitting population.

### Experimental protocol

The v1 PDF has17pages. Training uses16 Blackwell GPUs,100000steps/global batch128,10240 shape points compressed to2048tokens,6blocks/dimension768,4096 training queries and102400 inference queries. Direction/axis-point/limit loss weights are5/5/10. Source sampling weights0.17/0.10/0.18/0.22/0.33 differ from uniform object sampling. Lightwheel243 is evaluated as image-only,GT mesh,or GT mesh+kinematic/point input. The first two also use VLM conditions; image mode adds HY3D3.1. Data ablations select each run’s best checkpoint; selection criteria and validation/test separation require calibration. Symmetric parts sharing captions retain point prompts. Augmentation drops text and points separately while retaining at least one condition per part. Training routes joint losses with GT part assignments,and inference aggregates after predicted segmentation;compare this switch separately from102400/4096 query scaling and best-checkpoint selection.

### Data and split units

Table4 lists PartNet-Mobility2300,GRScenes1800,generic part-segmented117000,pseudo-kinematic27000 and Articraft10000 assets. Existing articulated collections and agent assets supply motion supervision;117000 adds captions/parts,while27000 uses multiview color masks projected into3D with occlusions possibly unlabeled. Total objects therefore differ from complete joint-ground-truth counts. Pseudo assets span432 categories and agent assets200;Lightwheel243 objects/14 categories define evaluation. Pin source IDs/splits,family/category overlap,VLM/annotation versions and licenses. Follow the author project’s original resource entries; no single combined-asset license is established.

### Metrics

Part sets are Hungarian-matched by centroid distance;matched gIoU≥0 defines valid pairs,with precision/recall separate from geometry. Rest-pose gIoU/PC/mIoU describe segmentation;articulated gIoU/PC/OC are measured with every movable joint at its predicted upper limit,and OC is whole-object Chamfer. AE measures axis-angle error and LE location error. One limit pose does not test full-path collisions or static stability. GT conditions/points and VLM conditions carry different information budgets. Account for external mesh/VLM calls,dense queries and geometric fitting; a feed-forward network does not make the whole pipeline a single call.

### Results and ablations

Mesh-mode mIoU0.724/OC0.004 compares with Particulate0.576/0.009,and AE13.9 with20.9. GT conditions+points yield mIoU0.821 but OC0.006,so endpoints are not uniformly better. Image LE0.139 trails SINGAPO0.077 despite mIoU0.405 versus0.182. Adding27000 pseudo-labeled assets changes PC0.032→0.009 but AE12.3→13.1;adding10000 agent assets then gives AE11.0. Part supervision and joint GT have different effects. Preserve Table2/3 full mIoU0.825 separately from Table1 GT-mode0.821,with their checkpoint/conditioning protocols;best-run selection does not establish independent test selection.

### Conditions and limitations

The learned input already supplies the mesh surface;outputs partition it and assign joint parameters. An external generator supplies new image-conditioned geometry,so module comparisons concern static-asset articulation/recovery. Tree/type conditions do not establish unconditional joint discovery,and local mask errors propagate into axis votes. The authors identify missing physical properties,incomplete meshes and excessive face counts;exporting articulated formats still requires simulation preparation/physical checks. Large heterogeneous weak supervision differs from complete joint supervision. Best-checkpoint selection needs independent validation,and GT/automatic conditions,external generator/VLM versions and costs need separate controls.

## Seek-CAD: A Self-refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek

Primary metadata authors: Xueyang Li; Jiahao Li; Yu Song; Yunzhong Lou; Xiangdong Zhou

Read-version authors: Xueyang Li; Jiahao Li; Yu Song; Yunzhong Lou; Xiangdong Zhou

ICLR 2026 proceedings paper,21pages;conference2026-04;PDF publication date unspecified. · ICLR 2026

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/97e5dedbffc41f621d9cf8082f0ec00c-Paper-Conference.pdf)

### Method

Seek-CAD generates SSR parametric CAD with local DeepSeek-R1,while Gemini compares step-wise renders with generated reasoning and returns revision feedback. SSR combines sketches,extrude/revolve and optional fillet/chamfer/shell,with START/SWEPT/END CapType references. Hybrid vector/full-text RAG supplies examples and system constraints specify functionality,schema and an example. Intermediate renders emphasize the current operation while fading earlier entities;the final render preserves the whole object. Local language generation and external VLM feedback have separate roles,so the entire pipeline is not offline.

### Experimental protocol

The10000-model retrieval corpus uses bge-m3/full-text weights0.3/0.7 and top3 examples. DeepSeek-R1 32B Q4 runs on1 RTX3090,with context15000,temperature0.7/top-p0.8 and Gemini2.0 feedback. Implementation/Table2 use1 refinement round and compare0/1/2;the method paragraph separately states a maximum2 and the diagram labels k2. Compare the experiment-specific rounds/call budget. Geometry uses2000 sampled points,500 main tests and200 ablations;DeepCAD uses4000 retrieval/300 test models. Account separately for versions/costs,retrieval and rendering. Table2 reports Pass@2 .77/.72/.55 for0/1/2 rounds on500 inputs,while geometric scores condition on compilable outputs. Report initial/final success sets,all attempts and failures,and compare paired geometry on the common successful-ID intersection. Pass@2 involves two generations and cannot directly weight single-output quality;count feedback,syntax repair,rendering and retrieval calls separately.

### Data and split units

SSR data parse ABC through Onshape Developer API/FeatureScript,retaining supported sketch/extrude/revolve/fillet/chamfer/shell operations. Models are filtered only when unsupported-command share exceeds0.2;remaining unsupported operations are ignored. Refinement references to intersection edges/faces outside CapType are removed,so target geometry can reflect processing. The10000 corpus and500 tests are declared disjoint,and external4000/300 use a separate setting. Pin source/family IDs,text annotations and processing maps for leakage checks;retain ABC/Onshape licensing/API conditions without inferring one combined license. The [author resource repository](https://github.com/Sunny-Hack/Seek-CAD) separately lists approximately40000 JSON CAD models and23313 Text–SSR pairs,in four parts of5199/6825/6275/5014 pairs. Keep these distinct from the paper’s10000 retrieval assets,500 main tests,200 ablations and DeepCAD4000/300 setup;map actual asset IDs,text derivations,filters and intersections. Check root MIT software terms separately from ABC/Onshape and source-data access rights.

### Metrics

CD/HD/IoGT and Gemini1–5 G-Score exclude compilation failures,requiring Pass@k coverage alongside conditional quality. Novel uses ResNet50 rendering similarity with threshold0.8 and proportion0.8;it measures image distance from retrieval assets,not copyright status or engineering novelty. Pass@k counts at least one compilable result among k generations,and revisions can introduce errors. Human helpfulness categories for feedback differ from independent blinded geometry truth. Report initial/final/failure denominators and complete API/rendering budgets. In Table4,67 Yes responses confirm image–CoT alignment,374 No responses identify misalignment and59 Unsure responses are classed as unhelpful;(67+374)/500=88.2% is the manually reviewed classification fraction. Independent evaluation should also check original user constraints,parameters,CapType references and post-edit compilability,and retain actual outcomes before/after VLM feedback.

### Results and ablations

On500 tests,Seek CD0.1979/HD0.5566/IoGT0.7226/G3.5185 compares with same-framework CADCodeVerify0.2164/0.5917/0.6562/3.3927. Novel64.04% trails CAD-Llama77.64%. Refinement0/1/2 improves CD0.2275/0.1979/0.1966 but Pass@2 falls0.77/0.72/0.55. On200 ablations,full Pass@1/2 is0.68/0.81;removing CoT gives G3.6120 versus3.8409. The500 feedback cases comprise67Yes/374No/59Unsure;88.2% classified helpful is specific to that manual review,not a universal correctness rate. From1 to2 rounds in Table2,CD falls by.0013 and IoGT rises by.0121,while Pass@2 falls by.17,or17 percentage points. Present these conditional geometric changes alongside compilation coverage.

### Conditions and limitations

Geometry/G-Score condition on compilation success,so additional revisions change the evaluated subset and require failure coverage. CapType cannot reference some Boolean-intersection entities;preprocessing removes such references/ignores unsupported operations,limiting complex engineering/tolerance claims. Local LLM deployment still uses Gemini API feedback and depends on schema/corpus preparation and retrieval leakage controls. Method text/diagram round counts differ;use the explicit implementation/Table2 one-round setting while retaining variants. VLM/CoT agreement does not establish complete intent satisfaction.

## CAD-Tokenizer: Towards Text-Based CAD Prototyping via Modality-Specific Tokenization

Primary metadata authors: Ruiyu Wang; Shizhao Sun; Weijian Ma; Jiang Bian

Read-version authors: Ruiyu Wang; Shizhao Sun; Weijian Ma; Jiang Bian

ICLR 2026 proceedings paper,21pages;conference2026-04;PDF publication date unspecified. · ICLR 2026

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ef770eff01386cd58f6c9712ba19f7d9-Paper-Conference.pdf)

### Method

CAD-Tokenizer encodes sketch-extrusion sequences into primitive VQ tokens. Masked pooling preserves primitive identity and sequence context,and bidirectional adapters align frozen LLM embedding/logit spaces. One LLaMA then learns text generation and editing conditioned on original CAD. An FSA constrains curve,numeric,end-marker and extrusion states at decoding. VQ pretraining,adapter alignment and LLM LoRA are staged. Grammar constraints reduce invalid sequences;geometry,editing intent and preservation of the original object require separate evaluation.

### Experimental protocol

VQ encoder/decoder use5layers each,codebook2048/dimension512,lr3e-4,up to250epochs and early-stop25;alignment trains only2 adapters. LLaMA3-8B uses context1024/dimension4096,LoRA rank/alpha32 and20epochs/lr1e-4. VQ runs on1 A10080GB and LLM on4 A600048GB GPUs. Training has about100000pairs/testing1000,with editing/generation sampling5:1. The12-primitive cap is9loops+3extrusion slots,filtering about900/90000 sequences. Algorithm1 multiplies masks/logits before argmax;binary multiplication cannot hard-mask negative logits,so reproduction needs explicit invalid-to-negative-infinity semantics. Inspect the FSA candidate-token set separately from VQ primitive masked-max pooling. AppendixB.1 describes zero-mask multiplication before max,while Figure8 labels max over selected tokens. If features may be negative and max runs over the complete tensor,zero padding can exceed selected values. Specify selected indices,padding values and encoder ranges,then compare pooling outputs for the same primitive.

### Data and split units

Data combine SkexGen-derived CADFusion/CAD-Editor formats. VQ uses half the training data,while the LLM also sees samples unseen by the VQ encoder. The authors merge task data without further deduplication because content differs. CAD-Editor follows original SkexGen splits;all CADFusion originates from its training pool,with200 additionally annotated test pairs. Pin source/family-level cross-deduplication,derivation maps,task denominators and test provenance;pair counts differ from independent objects. Retain original SkexGen/derived-dataset license conditions.

### Metrics

F1-sketch/extrusion measures sequences,CD paired geometry,COV/JSD/MMD distributions and IR invalidity;distribution values/CD are multiplied by100. VLM uses0–10 scores and HE lower-is-better mean rank.5 humans rank50 cases(40editing/10generation)without model identifiers;GPT4o is excluded from HE,so it is not a human success rate over1000 tests. Copying original CAD can score well distributionally,requiring instruction satisfaction,intended edits and preservation of untouched structure. Report FSA syntax,solid validity,dimensions and edit correctness separately.

### Results and ablations

Editing CD13.5/IR8.38 compares with CAD-Editor40.7/1.50:closer geometry but higher invalidity. Text-to-CAD CD26.7/IR1.50 compares with CADFusion38.5/22.5,while VLM3.82 trails5.41 and HE1.62 improves on1.91. FSA/same-backbone top-p/beam IR is4.94/17.2/45.2 and CD20.1/66.4/49.8. Curve/loop/single reconstruction F1 is94.1/91.5/76.5,showing compression/reconstruction trade-offs. Main curve and appendix loop wording differs in pooling granularity;retain concrete variants/table rows rather than treating names as complete reproducible configurations. For editing,HE is1.72 versus CAD-Editor1.63,so the former has a higher numerical rank under the lower-is-better convention;VLM5.09 versus4.28 moves oppositely. Editing IR8.38 exceeds1.50 by6.88 percentage points,while text-to-CAD IR1.50 improves on22.5 by21.0 percentage points;retain task-specific and human-study populations.

### Conditions and limitations

The FSA supplies candidates under a finite grammar and ranges such as0–63 discrete values. Closed geometry, tolerances, editing intent and preservation of untouched structure each have separate endpoints. Fix Algorithm1 candidate-token selection, numeric-mask semantics and primitive-pooling indices/axes separately. Conditional example: multiplying values[-2,-1] by binary mask[1,0] yields[-2,0]. As logits, argmax selects the excluded second entry, whereas restricting the candidate set selects the first. As features, full-tensor max gives0, while selected-token max gives−2. Index selection, padding exclusion and encoder ranges determine the actual operators and should be mapped to the author implementation. Two same-source derived tasks are merged based on content differences; audit family/test relations using source IDs. Distribution metrics can favor preserving the original object. Interpret VLM and50-case human ranks within their respective populations/tasks, and evaluate complex-CAD transfer from the single sketch-extrude distribution alongside concrete curve/loop variants and settings.

## Seed3D 2.0: Advancing High-Fidelity Simulation-Ready 3D Content Generation

Primary metadata authors: Gu, Diandian; Lin, Jing; Liu, Gaohong; Liu, Jiahang; Ma, Su; Shi, Guang; Wang, Jun; Wang, Qinlong; Wu, Qianyi; Xu, Zhongcong; Yi, Xuanyu; Yu, Zihao; Zhang, Jianfeng; Zheng, Zhuolin; Zhu, Yifan; Chen, Rui; Guo, Hengkai; Guo, Xiaoyang; Han, Mingcong; Han, Xu; Li, Xiu; Liang, Yixun; Lou, Weiqiang; Lu, Junzhe; Luo, Guan; Qin, Minghan; Wang, Shuguang; Wang, Yuang

Read-version authors: ByteDance Seed

arXiv 2605.13862v1,18pages,2026-04-22. · arXiv

[Paper](https://arxiv.org/abs/2605.13862v1) · [PDF](https://arxiv.org/pdf/2605.13862v1)

### Method

Seed3D2.0 combines a locality-aware VecSet VAE and sparse SDF-query routing with image-conditioned rectified-flow DiTs. Coarse structure precedes detail refinement using partially noised coarse latents and voxel-position priors. A unified two-stream MMDiT generates albedo and metallic/roughness maps,with MoE capacity and VLM semantics introduced during SFT. PartSeg regions condition PartDiT geometry completion. Separate layout/articulation modules use geometric axis candidates,VLM selection,generated-video motion priors and differentiable-rendered range fitting. PartSeg accepts sparse point prompts on sampled surface points,then projects NMS-filtered masks to faces and propagates labels. PartDiT completes parts jointly from global shape latents,partial point clouds and the input image;inter-/intra-part attention connects local completeness with the global arrangement.

### Experimental protocol

The v1 report has18pages. Geometry Stage1 grows from256latents/256image resolution to4096/512 before curated SFT;Stage2 initializes from Stage1 with coarse/voxel priors. Coarse meshes use sparse512³ grids,with pruned queries supporting1536³ extraction before QEM/UV processing. CFG distillation combines conditional/unconditional predictions,then progressively maps teacher2steps to student1step;this does not make the full pipeline single-step. The preference study recruits60 experienced3D raters,randomly assigning15 per comparison over more than200 image prompts,allowing better/same/inferior. Hardware,full training budgets and sampling-step counts remain incompletely specified. Re-encoded coarse-mesh latents complement the Stage2 occupancy prior from GPU voxelization/morphological dilation.1536³ denotes hierarchically pruned SDF extraction support,and1024³/15s describes the separate remeshing module. Stratify preferences by prompt,rater and opponent,preserving the same category and actual vote counts.

### Data and split units

Data pass format/geometry/UV cleansing,category-adaptive multiview deduplication,six-axis VLM scoring/captioning,pretraining/SFT curation with human checks,sharpness-preserving watertight remeshing and condition rendering. The report describes processes without total asset counts,source proportions,train/validation/test IDs or overlap audits. More than200 prompts and60/15 raters use different units;do not multiply them into independent objects or total votes. Official access is a model service/technical report,with access,pricing and asset rights governed by current author terms rather than one open data/weight license.

### Metrics

Blind paired preferences use shape-only and end-to-end textured settings,retaining a same option alongside reported win rates. Exact prompt/vote denominators,rater reuse across comparisons and uncertainty intervals are incompletely reported. Figures compare5 recent external models plus the in-house Seed1.0 baseline;keep external and all-comparison ranges distinct. Perceptual preference does not directly measure physical parameters,collisions or manipulation success. URDF export,VLM mass/friction estimates and IsaacSim examples require measured parameters/task protocols. The1024³/15second remeshing claim concerns that module only. Pair sparse-query routing,Stage2 refinement,MoE material generation and CFG/step distillation with their own budget and quality endpoints. Full-pipeline accounting includes mesh decoding,UVs,material completion,parts,video priors and joint-range fitting. Organize simulation evaluation around joint type/axis/range errors,collisions,task success and measured parameters.

### Results and ablations

Shape-only win rates against Hunyuan3D3.1/2.5 are55.2/65.1%,against Tripo3.0/RodinGen2v1.9/HiTemv2.0 are92.8/89.6/79.2%,and against Seed1.0 are98.3%. Textured rates against the same5 external models are69.0/81.2/81.1/89.9/84.7%,and87.3% against Seed1.0. The69.0–89.9 range concerns external textured comparisons,not the lowest shape-only score. Scene,part-completion and force-interaction examples are qualitative,without an equally scaled quantitative suite-physics success table. Comparable distillation quality also lacks detailed per-budget quantitative reporting.

### Conditions and limitations

VLM material descriptions,mass/friction and generated-video motion are priors/estimates rather than measured material/dynamic truth. URDF export or isolated simulation examples do not establish broad sim-to-real safety. Undisclosed training sizes/splits,model/budget details and limited quantitative ablations constrain independent reproduction/attribution. The cover credits ByteDance Seed;28 individuals appear in core/other contribution groups,retained separately from arXiv authorship. Actual v1 cover/submission history date2026-04-22 overrides inference from the2605 identifier prefix,and service-release and paper dates remain separate. The appendix separates15 core contributors,13 contributors and20 acknowledgments. The first two groups correspond to28 metadata individuals,with the ByteDance Seed corporate cover byline retained separately. Formal-proceedings dates remain blank;version dates follow the cover and archived submission history.

## Interp3D: Correspondence-aware Interpolation for Generative Textured 3D Morphing

Primary metadata authors: Xiaolu Liu; Yicong Li; Qiyuan He; Jiayin Zhu; Wei Ji; Angela Yao; Jianke Zhu

Read-version authors: Xiaolu Liu; Yicong Li; Qiyuan He; Jiayin Zhu; Wei Ji; Angela Yao; Jianke Zhu

arXiv 2601.14103v1,22pages,2026-01-20;ICLR 2026 identity independently verified in official proceedings. · ICLR 2026

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2601.14103v1) · [Code](https://github.com/xiaolul2/Interp3D)

### Method

Interp3D generates textured intermediate 3D states from source/target images using pretrained TRELLIS. DINOv2 condition patches establish semantic correspondences. Endpoint SLAT features are projected to the structure-stage KV grid,with patches shrinking during denoising. Reordered target KV maps join source and intermediate-state KV maps through outer-attention fusion. Texture tokens independently retrieve their most similar source/target tokens,add their own features,and restore the original feature norm;both K/V are updated to accommodate unequal active-voxel counts. Decoding produces 3D Gaussians for concept-shape exploration and continuous appearance transitions.

### Experimental protocol

The read v1 has22pages. TRELLIS uses25 denoising steps separately for structure and SLAT generation,with grid N=64 and SLAT C=8. Maximum patch side length is4 and decreases during sampling. Beta(5,5) supplies nonuniform coefficients for7 states,on one NVIDIA RTX A5000. Training-free freezes the existing prior;complete inference still includes endpoint generation and two-stage sampling of intermediate states. Baselines are MorphFlow,DiffMorpher/FreeMorph followed by image-to-3D lifting,and AID-I/AID-O adapted to the 3D prior. Per-case full-pipeline timing,peak memory and repeated-seed budgets are unspecified. LN3Diff/3DTopia-XL transfers have qualitative examples. Preserve one-to-one correspondence indices,similarity thresholds and unmatched-position handling. If a retained match maps1→2 while unmatched2 falls back to2,two sources occupy one target. This conditional example shows that identity fallback also needs a global bijection constraint;inspect the actual implementation step by step.

### Data and split units

Interp3DData contains57 source–target pairs,with19 each at easy/medium/hard levels,collected from Objaverse-XL,TRELLIS repositories and Sketchfab. Geometry/topology differences and texture richness define levels across humans,objects,buildings and cartoons. Each pair produces7 states;pair,state and rendered-view counts use separate units. Object IDs establishing endpoint reuse across pairs are absent. This is an evaluation set for a frozen prior,with no new training split. Prior-training overlap,train/validation/test asset lists and grading agreement remain incompletely specified. Authors state research-use license compliance per asset;this does not establish one open license for the collection. Use the official project/paper entry and check individual asset rights before downloading or redistribution.

### Metrics

FID compares source/target rendering distributions with2 randomly selected intermediate states and1000 renders per state. Main text averages PPL/LPIPS across64 views;the appendix also refers to64 intermediate frames and path accumulation,requiring an explicit camera-by-state nesting and sampling seed. PPL normalizes by endpoint perceptual distance;LPIPS measures adjacent frames. Low variation can reduce these metrics,so include endpoint retention and geometry/texture quality. Appendix P-KID uses PointNet shape distributions;CLIP-Dis/Sim assess adjacent-frame semantics. The survey has30 participants and15 cases each. Its54.12% overall preference cannot be recovered directly as a two-decimal fraction of450 unweighted single choices;raw choices,aggregation and missing-response rules are needed. Retain this as a reported percentage.

### Results and ablations

Table1 reports average FID/PPL/LPIPS78.97/2.47/0.086 versus AID-O81.03/2.92/0.102. Hard-level FID82.54 exceeds AID-O81.81,so the average improvement does not cover every cell. Cumulative ablations change average FID85.55→83.51→81.62→78.97 and LPIPS0.113→0.105→0.098→0.086 as semantic,structure and texture modules join initial condition interpolation. This ordered path does not isolate independent causal effects. Table4 gives P-KID0.3961,CLIP-Dis0.0529 and CLIP-Sim0.9471. Reported fidelity/smoothness/plausibility/overall preferences are54.12/50.20/58.04/54.12%,with denominators and uncertainty intervals requiring clarification. Visual continuity is demonstrated;animation rigs,PBR materials and physical executability are unmeasured. Average FID improves by2.06 relative to AID-O while hard FID increases by.73;compare both endpoints using the same endpoint pairs,difficulty and view/state sampling.

### Conditions and limitations

Large semantic or structural gaps can collapse transitions toward an endpoint; flat cartoon and other OOD inputs inherit geometry constraints from TRELLIS. In the read2026-01-20 v1, Eq2/4 sum over all j,k or p,q, so complete target permutations preserve the all-pairs total. Conditional example: both permutations of a2×2 identity similarity matrix have double-sum2, while paired objectives give2 or0. Fix the actual pairwise-assignment objective, threshold, unmatched-patch rules and one-to-one constraint when comparing implementations, and attribute the printed expression and author implementation separately. Official proceedings establish ICLR2026 identity. The methods and values discussed here are read from2026-01-20 v1; correspondence with formal-body equations and results requires a separate version check, and the exact formal publication day remains unspecified.

## LATO.2: Factorized 3D Mesh Generation with Vertex and Topology Flow

Primary metadata authors: Hang Long; Tianhao Zhao; Junkai Lin; Youjia Zhang; Huipeng Guo; Rendong Liang; Jiale Xu; Jozef Hladký; Matthias Nießner; Yuanming Hu; Wei Yang

Read-version authors: Hang Long; Tianhao Zhao; Junkai Lin; Youjia Zhang; Huipeng Guo; Rendong Liang; Jiale Xu; Jozef Hladký; Matthias Nießner; Yuanming Hu; Wei Yang

arXiv 2607.10623v2,18 pages,2026-07-20;first submission 2026-07-12. · arXiv

[Paper](https://arxiv.org/abs/2607.10623v2) · [PDF](https://arxiv.org/pdf/2607.10623v2)

### Method

LATO.2 separates vertices and connectivity into V-VAE/V-Flow and T-VAE/T-Flow branches sharing a coarse voxel scaffold. VDF position,normal and displacement-to-face-vertex features are aggregated at high resolution. Sparse subdivision/pruning and sub-voxel offsets recover continuous vertices. During training,the topology encoder receives edges through a ground-truth adjacency attention mask;its decoder sums both ordered vertex-pair logits before applying sigmoid. At inference,T-Flow samples topology latents conditioned on realized vertices and coarse structure,then loop detection recovers faces. Vertex budgets,connectivity resampling after deformation,and parts normalized to full latent capacity support design,local refinement and topology adaptation.

### Experimental protocol

The read v2 has 18 pages. Each mesh supplies 819200 surface points,aggregated at 1024³ before compression to a 64³/32-channel vertex latent,with width 512/8 heads. V-Flow has 12 blocks;T-VAE uses 1024 vertex bins,width 768 and latent dimension 16. Trainable V-VAE/V-Flow/T-VAE/T-Flow parameters are approximately 320M/160M/180M/240M. VAE counts include encoder/decoder and exclude frozen conditioning encoders. AdamW uses learning rate 10^-4 on 8 H100 GPUs. The VAEs train for 4/1 days and flows for 7/2 days;V-Flow effective batch is 256 and T-Flow batches by vertex-token budget. A unified sampling-step/full-pipeline timing table is absent. Partwise generation requires per-part synthesis followed by one or more T-Flow passes. The vertex-count condition log2N passes through an MLP and enters adaLN with the time embedding. Random coarse-context dropout trains T-Flow to resample connectivity over given edited vertices;the sum of both ordered vertex-pair logits before sigmoid enforces edge symmetry.

### Data and split units

Approximately 450K natural assets combine TRELLIS500K,Objaverse/Objaverse-XL,3D-FUTURE,Toys4K and ABO. Another 100K procedural meshes use cubes,cylinders,cones,spheres,subdivision,deformation,twisting and composition. Source assets and synthetic meshes are different units. Cross-source deduplication,source proportions,complete train/validation/test IDs,held-out test counts and category splits are unspecified;450K+100K does not establish unique independent objects. Ground-truth-vertex T-VAE reconstruction and V-Flow generation have different input assumptions. The author project/paper provides the method entry;check each original dataset license and access route separately. A unified redistribution license and training-overlap audit for the merged collection are not provided.

### Metrics

CD(L2),CD(L1),HD and |NC| assess surface errors and normal consistency. A displayed 0.0000 does not imply exact zero error,closed surfaces or freedom from intersections. Vertex occupancy uses ACC/F1/Recall/IoU separately;offsets can improve continuous coordinates without changing voxel classification. Training candidates include positive edges,nearest-neighbor hard negatives and random easy negatives. Default inference scores all vertex pairs at O(N²);loop-based face recovery requires separate manifold,boundary and orientation checks. Table2 uses available checkpoints/released results at default resolutions without additional post-processing. Complete splits,point-sampling counts/seeds and normalization/alignment remain necessary. Full V-Flow/T-Flow HD/|NC| differ between Table2 and Table3;retain each table and match test protocols before cross-table rankings. GT adjacency enters T-VAE only through the encoder attention mask;compare reconstruction and generation separately for GT-Verts,V-VAE and V-Flow vertex sources. Preserve each Table2/Table3 full-pipeline CD(L2)/CD(L1)/HD/|NC| tuple,and establish a cross-table bridge after matching splits,sampled points,budgets and normalization.

### Results and ablations

Table2 geometry-conditioned generation reports CD(L2)/CD(L1)/HD/|NC| of 0.0407/0.0596/0.0657/0.8341 versus LATO 0.0421/0.0617/0.0738/0.8262. Table3 full V-Flow/T-Flow reports 0.0407/0.0570/0.1029/0.8051,while GT-Verts/T-VAE gives 0.0351/0.0478/0.0859/0.8615;the test-protocol bridge is unspecified. Removing V-VAE offsets changes CD(L1) 0.0003→0.0011 and HD 0.0069→0.0082,with F1 remaining 0.9735. Removing VDF downsampling gives CD(L1) 0.0034 and F1 0.9025. Removing T-Flow coarse structure changes HD 0.0657→0.0694 and |NC| 0.8341→0.8238. Partwise examples include 9 parts/15690 faces and 34/24003;these examples do not establish budget-matched universal speedups or success rates.

### Conditions and limitations

T-Flow connects realized vertices and cannot correct V-Flow position errors. Parts increase latent capacity while adding independent generation and global connectivity costs. Requested vertex budgets span 0.2K→4K,with example actual outputs 231/4235;the condition is an adjustable budget rather than a strict exact-count guarantee. Edge/face,manifold and self-intersection measures are needed to assess topology. UVs,textures,materials and rigs are outside this method target. Metadata list 10 authors in v1;v2 metadata/cover list 11,adding Yuanming Hu after Matthias Nießner and before Wei Yang while preserving other relative order. This is recorded as an author addition and version change,without inferring a name change. First submission is 2026-07-12 and read v2 is 2026-07-20;LATO is a distinct earlier canonical paper.

## HI3D 3.0 (Twinkle3D): Object-specific 3D Asset Generation with High Resolution

Primary metadata authors: Ziying Li; Shengchu Zhao; Huiang He; Yiyang Chen; Jianwen Huang; Bailin Li; Changhao Li; Jianhui Li; Jie Li; Ruiyang Liu; Yibo Luo; Tengjiao Sun; Pei Tang; Shiwen Wang; Jiaqi Wu; Kang Wu; Kaiqiao Yang; Zherui Yang; Hu Zhang; Xuezhi Zhao; Zihan Zhao; Xinhe Zheng; Yukun Li; Heliang Zheng; Rongfei Jia

Read-version authors: Hi3D Team

arXiv 2610.11685v2, 18 pages, 2026-10-24 · arXiv

[Paper](https://arxiv.org/abs/2610.11685v2) · [PDF](https://arxiv.org/pdf/2610.11685v2)

### Method

Twinkle3D is the geometry model of Hi3D3.0,targeting inscriptions,marks and repeated thin structures specific to an input object. The report improves autoencoding and watertight extraction over multi-sheet-per-cell O-Voxel/FaithC representations at 2048³ precision. Redesigned DiT/distributed training supports up to 300K geometry tokens,with stronger initial generation and fine image–3D interaction. Network/loss details and the watertight construction are incompletely disclosed. Single-stage describes generation stages,without establishing one denoising step or artist-style topology.

### Experimental protocol

The 18-page v2 compares 33 production-request images across Hi3D3.0/2.1,Meshy7,Tripo3.1 and RodinGen2.5 at their highest available geometry resolution. Approximately 10 minutes→10 seconds per training step,about 60×,is a thousand-GPU-scale report claim;complete hardware,batch and total budgets are unspecified. It does not measure single-GPU inference acceleration. Autoencoder comparisons use 2 objects and single-stage versus two-stage 512³ refinement uses 3 inputs,with qualitative examples and no budget-matched causal ablation. The2048³ surface representation,up to300K geometry tokens,thousand-GPU-scale training-step time and single-stage generation describe representation,capacity,training throughput and pipeline factorization. Record sampling steps,inference hardware and input/budget conditions of autoencoder/generator ablations separately.

### Data and split units

Keep 33 inputs,526 ground-truth inscription characters and 328 Q-Judger renderings as separate units. Training sources,sizes,splits and evaluation overlap are undisclosed. 2 views per system across 5 systems and 33 inputs nominally give 330 images;the 328-image selection/missingness map is unspecified. Normal scoring uses a high-confidence-pose subset requiring per-system IDs and thresholds. Metrics need not share a denominator. The technical report is the research entry;service,data,code and weight rights require separate checks.

### Metrics

Silhouette IoU fits each system pose under a 35° vertical FOV. Multiscale normal-bandpass richness penalizes both excess and missing detail;its envelope tolerates small misregistration. The reference is a monocular normal estimate,so this measures estimator agreement rather than true 3D error. Back-view VLM completeness lies in 0–1. Qwen-Image-Bench uses a 0/60/100 rubric and depends on appearance. PaddleOCR reads clay renderings. Human same-or-better shares include ties;participant/vote counts and confidence intervals are unspecified. OCR counts give432 correct characters from526 GT minus87 missed and7 wrong. Precision uses432/(432+7+1),with440 recognized characters;hallucination uses1/(526+1). Preserve IDs/denominators separately for the33-input high-confidence normal-pose subset,328 Q-Judger images and human judgments including ties before comparing metrics or strict preferences.

### Results and ablations

Hi3D3.0 scores 0.9184/0.3782/0.757/50.91 versus Meshy7 at 0.9013/0.3694/0.638/50.00. Their normal-score gap is 0.0088;33 samples do not establish stable within-group rankings. OCR missed/wrong/extra counts are 87/7/1,leaving 526−87−7=432 correct characters:recall 82.1%,precision 98.2%,F1 89.4%. Meshy7 recall is 21.7%. Structure same-or-better shares against 4 systems span 78.0–89.8%,and detail shares 88.1–95.5%;these include ties and require raw denominators. Completeness 0.757 and character miss rate 16.5% preserve relevant failure conditions.

### Conditions and limitations

Resolution,watertight extraction and object-specific detail are separate endpoints. Closed meshes do not establish editable topology,correct UVs or physical parameters. Limited architecture disclosure,training budgets and evaluation-selection IDs constrain reproduction and attribution. Normal references,pose filtering and VLM rubrics impose distinct conditions. The cover credits Hi3D Team;25 individuals comprise 4 core contributors,18 contributors and 3 leaders,retained separately from metadata authors. First submission is 2026-10-08 and read v2 is 2026-10-24.

## SAM3D-Part: Interactive Part Selection and Generation from 3D Objects

Primary metadata authors: Jiahao Chang; Dong Du; Wanhu Sun; Yujian Zheng; Chuanyu Pan; Bowen Zhao; Chongjie Ye; Yuanming Hu; Xiaoguang Han

Read-version authors: Jiahao Chang; Dong Du; Wanhu Sun; Yujian Zheng; Chuanyu Pan; Bowen Zhao; Chongjie Ye; Yuanming Hu; Xiaoguang Han

arXiv 2609.15639v1, 12 pages, 2026-09-14 · arXiv

[Paper](https://arxiv.org/abs/2609.15639v1) · [PDF](https://arxiv.org/pdf/2609.15639v1)

### Method

SAM3D-Part generates a complete queried part from a source mesh and a click-derived 2D mask. DINOv2 RGB/mask features and point-map features fuse channel-wise at matching patches,then join Hunyuan ShapeVAE mesh anchors. Two stages generate occupancy/dense source-frame XYZ and refine geometry. Corresponding local/global voxels give a closed-form isotropic scale/translation fit. Training centers/scales parts without rotational canonicalization,leaving orientation consistency learned. A binary voxel cache of prior parts augments anchors for sequential queries,interactive decomposition and reuse. The2D stream encodes both a full view and a part crop for each signal. RGB,mask and point-map features fuse by channel at the same view/patch location,then concatenate with4096 mesh anchors along the token dimension. These operations supply token compression and source-mesh geometry conditioning respectively.

### Experimental protocol

The 12-page v1 samples 81920 mesh points:40960 uniform and 40960 curvature-weighted,yielding 4096 anchors. Stage1 uses a 24-block DiT with 16³ occupancy/XYZ latents decoded to 64³;Stage2 refines SLat. Training uses 8 H100 GPUs,60k/40k Stage1/2 iterations,global batch 128 and AdamW peak rate 5×10^-5. XYZ VAE adds 70k iterations at 1×10^-4,TV 0.01,KL 10^-3 and EMA 0.9999. Inference uses one H100 in fp16 with 25/12 steps. Profiling uses batch 1 and means over 10 runs after 2 warmups. Stage1 profiling fixes H100/fp16,batch1,25 steps and CFG,and averages10 runs after2 warm-ups. Count the full mesh encoder,12-step Stage2 and interactive cache updates separately. Preserve the9-person byline and its relationship to the author v1’s SIGGRAPH Asia2026 citation/DOI.

### Data and split units

Objaverse/Objaverse-XL/ABO/3D-FUTURE/HSSD yield about 446k initial assets with 2–32 parts. Connectivity splitting,collision-proximity merging and manual removal of unsuitable decompositions leave 187k assets. Asset counts differ from parts/queries. A 500-asset test is separated from training,alongside PartObjaverse-Tiny and commercial-generator in-the-wild inputs without ground truth;the latter are qualitative. Complete split IDs,cross-source family deduplication and total part counts are unspecified. Original dataset rights remain separate;the paper CC BY4.0 license does not cover all data,code or weights.

### Metrics

All methods receive the same 2D target mask. P3-SAM decomposition baselines select the component with maximal ground-truth-part BBox IoU,an oracle advantage retained in comparisons. CD/F1-0.05/F1-0.1 follow a ground-truth-bbox-to-[−0.5,0.5]³ convention;BBox IoU separately assesses alignment. Training retains SAM2 masks with IoU>0.6. Robustness uses 100 cases with 6 views/6 click seeds:view tests use ground-truth masks,and click tests use SAM2. Reported ± values describe variation under these settings,not population confidence intervals. Table5 profiles Stage1 sampling;complete encoding,Stage2 and interaction costs are separate. For centered corresponding voxel coordinates,Eq6 least squares gives s=Σ⟨local,global⟩/Σ‖local‖² when the local squared-norm sum is positive,and o=mean(global)−s·mean(local). Record fit residual,scale sign,local-coordinate spread and axis consistency before assessing source-frame placement.

### Results and ablations

Main-test BBox/CD/F1-0.05/F1-0.1 are 0.641/0.053/0.716/0.849 versus OmniPart 0.552/0.192/0.666/0.756;Tiny scores are 0.688/0.054/0.694/0.851. Cumulatively adding mesh,fusion,XYZ,cache and Stage2 mesh conditioning changes BBox 0.275→0.426→0.518→0.611→0.625→0.641,without isolating independent effects. Fusion reduces tokens 12314→6836 versus SAM3D 8218;FLOPs 5.99T→3.51T,latency 13416.1→10450.7 ms and VRAM 23.73→21.53 GB. The −7% latency versus SAM3D applies to this profiling protocol.

### Conditions and limitations

Thin structures below the 64³ voxel scale,the ShapeVAE bottleneck and overlapping depth layers can cause smoothing,wrong-layer assignment or fragmentation. Single-view masks and learned axis consistency constrain scale/translation alignment;cache conditioning does not guarantee contact or nonintersection. The read arXiv v1 was submitted 2026-09-14 and carries an author-version SIGGRAPH Asia2026 citation for 2026-12-01 to 2026-12-04 and DOI10.1145/3829340.3842187.


## DreamFusion: Text-to-3D using 2D Diffusion

Ben Poole; Ajay Jain; Jonathan T. Barron; Ben Mildenhall

arXiv 2209.14988v1;read HTML version dated 2022-09-29,with conference identity separate. · ICLR 2023

[Paper](https://arxiv.org/abs/2209.14988) · [PDF](https://arxiv.org/pdf/2209.14988v1)

**Method：** SDS sends frozen Imagen noise residuals through the renderer into NeRF parameters. Density/albedo,random lighting and textureless views constrain shape.

**Experimental protocol：** 64x64 Imagen;15000iterations on4TPUv4 chips take approximately1.5h. CFG uses(1+omega)conditional−omega unconditional with omega100.

**Data and split units：** 153object-centric COCO validation prompts;retain separate prompt,seed,view and image counts. Audit pretraining exposure/prompt duplication separately;asset/backbone access follows original sources.

**Metrics：** CLIP R-Precision measures retrieval among distractor captions,with Color and textureless Geo separate. Fix prompts,cameras and seeds;add surface/cross-view checks.

**Results and ablations：** L/14 Color79.7/Geo58.5;view,lighting and textureless changes form cumulative ablations. Albedo scores and volumetric shape can move differently.

**Conditions and limitations：** Optimize per prompt;check reverse-KL concentration,saturation/smoothing and multi-face artifacts. Separate rendered retrieval from hidden geometry,and budget backbone calls plus NeRF computation.

## Magic3D: High-Resolution Text-to-3D Content Creation

Chen-Hsuan Lin; Jun Gao; Luming Tang; Towaki Takikawa; Xiaohui Zeng; Xun Huang; Karsten Kreis; Sanja Fidler; Ming-Yu Liu; Tsung-Yi Lin

arXiv 2211.10440v2;read HTML version dated 2023-03-25,with conference identity separate. · CVPR 2023

[Paper](https://arxiv.org/abs/2211.10440) · [PDF](https://arxiv.org/pdf/2211.10440v2)

**Method：** Low-resolution eDiff-I supervises a hash-grid coarse field;LDM then refines a mesh extracted from deformable tetrahedral SDF,backpropagating through the latent encoder and high-resolution renderer.

**Experimental protocol：** Coarse5000/fine3000iterations,batch32,on8A100:15+25=40min.64x64→512x512 changes linear image dimensions;prior latents remain64x64.

**Data and split units：** 397DreamFusion-gallery prompts,3judgments each,produce1191pairwise comparisons;unique participants are a separate count. Retain prompt/helper-caption versions and upstream-model terms.

**Metrics：** Video preferences compare realism/detail. Cluster by prompt and fix cameras,seeds and baseline provenance before comparing geometry and complete budgets.

**Results and ablations：** Combined preference61.7%,realism58.3%/detail66.0%;fine versus coarse87.7%. DreamFusion’s approximately1.5h and40min use different hardware;test speed ratios on matched hardware.

**Conditions and limitations：** Coarse initialization,camera close-ups and mesh extraction jointly influence detail. Test topology,seams,hidden surfaces and edit-region preservation separately.


## Easy3E: Feed-Forward 3D Asset Editing via Rectified Voxel Flow

Shimin Hu; Yuanyi Wei; Fei Zha; Yudong Guo; Juyong Zhang

arXiv 2602.21499v2;read version dated 2026-03-22 · CVPR 2026 · CVPR2026 acceptance stated by author project

[Paper](https://arxiv.org/abs/2602.21499) · [PDF](https://arxiv.org/pdf/2602.21499v2) · [Code](https://github.com/linchanyi/Easy3E)

**Method：** Voxel FlowEdit edits TRELLIS sparse structure with target-minus-source velocities. Silhouette gradients and trajectory residuals jointly correct the path;SLAT repainting retains source regions,and normal-guided multi-view synthesis refines textures.

**Experimental protocol：** Inputs are a source 3D asset,a 3D edit mask and one edited target image. Integrate1→0 for25steps;target CFG5–15,source CFG5,noise averaging2or4. Match silhouette-gradient and edit-velocity norms;use silhouette weight0.2 and trajectory weight0.1. Freeze ControlNet/ERA3D and train only Ctrl-Adapter.

**Data and split units：** Evaluate100assets from Sketchfab,NPHM,THuman2.1 and Objaverse. Train the adapter on an Objaverse subset using6views of512×512 with normals per asset.100counts assets;46participants compare10groups of edits,with participants,cases and ratings separate. Follow author protocols for source counts,subset size and split isolation;original dataset terms govern access and reuse.

**Metrics：** CLIP-T↑/DINO-I↑/LPIPS↓/FID↓measure semantic,image-feature and distributional endpoints. Fix assets,masks and cameras;also measure edit attainment,retained-surface displacement,seams and hidden geometry. Text-guided baselines receive a shared text prompt;Easy3E receives an edited image and a3D mask,so retain the input difference.

**Results and ablations：** Table1 reports0.326/0.952/0.138/25.8 versus VoxHammer0.295/0.938/0.193/31.7. Table2 best-rated proportions are88.98% prompt,94.63% identity,94.92% edit quality,97.51%3D consistency and97.00% overall. Fig5 toggles silhouette and trajectory terms jointly;Fig6 compares texture refinement.

**Conditions and limitations：** Useful for local geometry/appearance edits on existing assets with coarse3D masks. Evaluate feathered transition bands,extreme deformations and high-frequency details from512×512 auxiliary views separately. The joint ablation measures the combined correction. The author implementation entry covers geometry editing.

## SceneTok: A Compressed, Diffusable Token Space for 3D Scenes

Mohammad Asim; Christopher Wewer; Jan Eric Lenssen

arXiv 2602.18882v2;read version dated 2026-02-26 · CVPR 2026 · CVPR2026 acceptance stated by author project

[Paper](https://arxiv.org/abs/2602.18882) · [PDF](https://arxiv.org/pdf/2602.18882v2) · [Code](https://github.com/mohammadasim98/scenetok)

**Method：** SceneTok compresses view sets into shared scene tokens and decodes them with a ray-conditioned rectified-flow renderer. SceneGen freezes that encoder/decoder and generates new scene tokens conditioned on images and anchor poses.

**Experimental protocol：** SceneTok uses4A100 40GB,batch128,760K steps;SceneGen uses4A100 80GB,batch96,1M steps. Authors label the costs approximately250 and238 GPU+CPU hours. Single-image generation evaluates200scenes with192target views and12anchor poses each. On H100 80GB,time token generation and192-view rendering separately.

**Data and split units：** RealEstate10K narrow-view:270scenes,5context/64target;wide-view:136scenes,12/128. DL3DV:140scenes,16/64;ACID follows wide-view zero-shot transfer. Pair the140DL3DV scenes into70pairs for trajectory swapping;cluster by scene. Track original train/validation splits and similar scenes across videos;official dataset terms govern access and reuse.

**Metrics：** Measure representation size as float32 values. Report PSNR/LPIPS/SSIM,reconstruction rFID/rFVD,generation gFID/gFVD and MEt3R separately. TPS evaluates novel-trajectory pose accuracy. Keep UniDepthV2 pseudo-depth decoding separate from true geometric error.

**Results and ablations：** RE10K wide-view uses32.76K float32 values:PSNR23.99,LPIPS0.159,rFVD79.80,rFID11.12. SceneGen gFVD157.89/gFID18.90/MEt3R0.0156 versus SEVA133.00/17.69/0.0164. The H100 table lists26s total with11s generation and16s rendering;RTX4090 separately gives5+5=10s.

**Conditions and limitations：** Useful for sampleable compact scene states and novel-trajectory view generation. Match images,anchors,data and hardware before comparing compression,generation,decoding and consistency. Give high-frequency detail,sampling variance and explicit-surface/physical tasks their own endpoints. Retain the H100 total and rounded components separately. The author repository supplies a training entry.


## Towards Scalable and Consistent 3D Editing

Ruihao Xia; Yang Tang; Pan Zhou

ICML 2026 formal-proceedings PDF;also read 2510.02994v1 HTML dated 2025-10-03

[Paper](https://proceedings.mlr.press/v306/xia26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/xia26h/xia26h.pdf) · [Code](https://github.com/LVLab-SMU/3DEditFormer) · [Dataset](https://huggingface.co/datasets/XiaRho/3DEditVerse/tree/main)

**Method:** Freeze TRELLIS and add two source cross-attention branches per layer. Empty-image features near t≈0 encode structure;target-image features near t≈1 encode semantic transitions. A timestep MLP gates their fusion during asset editing.

**Experimental protocol:** Inference conditions are the source asset and edited target image;data construction uses70-view voting masks and SLAT repainting. The paper reports252M added parameters,40K steps,batch16 and AdamW. Released commands specify40K steps per stage with4processes×batch4 each;compare stage budgets separately.

**Data and split units:** The formal 3DEditVerse catalogue lists116309training edit pairs and1500test pairs.108characters×500poses produce54000intermediate posed assets;4998counts candidate poses. Keep these units separate from final edit pairs. Appearance pairs use DeepSeek-R1/Flux/Qwen-VL,SAM2 and TRELLIS with filtering. Audit similar source assets/characters and prompt families across splits. Use the author-released3DEditVerse entry;author and upstream asset terms govern access and reuse.

**Metrics:** Formal Table2 Full uses1500test pairs;w/o Char-Anim is a separate subset supporting mask-dependent inputs. Sample100000points per mesh and render10fixed views;F1 threshold0.01. The author metric function reports CD as the mean of two directed Euclidean nearest distances×1000,F1 in percent,and NC as the mean absolute normal dot product. Match export coordinates and normalization.

**Results and ablations:** Full CD/NC/F1:13.84/0.830/64.30;PSNR24.40,SSIM0.918,LPIPS0.068,DINO-I0.963. On w/o Char-Anim,the method gives7.04/0.904/86.05 versus VoxHammer9.84/0.885/77.22;SSIM is0.938 versus0.942. Cumulatively adding structural,semantic and gating components changes CD16.230→14.586→14.084→13.843.

**Conditions and limitations:** Useful for native3D editing specified by target images. Match Full or mask-available subsets and measure edit attainment,retained surfaces,detail loss and high-resolution export separately.70-view localization belongs to data construction;added-branch training and inference preprocessing have their own budgets. Author Code includes the surface-metric implementation.

## DreamCS: Geometry-Aware Text-to-3D Generation with Unpaired 3D Reward Supervision

Xiandong Zou; Ruihao Xia; Hongsong Wang; Pan Zhou

ICLR 2026 formal-proceedings PDF;also read 2506.09814v3 HTML dated 2026-03-20

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/a951f595184aec1bb885ce165b47209a-Paper-Conference.pdf)

**Method:** RewardCS fuses meshes with text and combines scalar-score regression with negative CS divergence to separate preferred/dispreferred distributions. DreamCS connects geometric rewards through DMTet and mesh adaptation,optimizing existing3D generators with SDS−α(t)reward.

**Experimental protocol:** Main evaluation:110GPTEval3D prompts with12views each;20000optimization steps,and10000extra refinement steps for some baselines. Render64×64 for the first5000steps,then256×256;increaseα linearly from10to20. RewardCS uses8L40-S GPUs,100epochs,approximately90GPU hours and batch m+n=256;the mesh interface is256patches×64faces.

**Data and split units:** 3D-MeshPref has30000+prompt/mesh/score samples:8000ABO and15000Objaverse candidates yield20000+after meshing/filtering,then add10000+early SDS meshes. Average3independent Llama-Mesh scoring runs;humans refine samples scoring above2. Preferred/dispreferred thresholds are≥4.0/≤3.5. Group original assets,prompts and SDS trajectories when auditing split leakage. GA is separately trained on approximately10000Cap3D/Objaverse-XL samples;original source terms govern data access and reuse.

**Metrics:** CLIP/VR evaluate rendered images;GA is trained with another RewardCS configuration and remains a same-family evaluator. Report MiniCPM-o,human ratings and Janus proportions separately. The formal main text and Table2(b) state60human-evaluation prompts,while the Table2 lead caption and Appendix E.3 state30. Keep30rating participants and60Janus judges as distinct units.

**Results and ablations:** DreamFusion CP/VR/GA:0.22/−3.21/2.53;+RewardCS:0.25/−2.11/2.96;combined rewards:0.25/−2.77/3.22. Under15prompts,one L40S and20000steps,the cost table lists MVDream8.5h/21872MiB and+RewardCS11.0h/23784MiB;isosurface64/128/256 gives0.59/0.50/0.38it/s.

**Conditions and limitations:** Useful for learned geometric/text preference signals in3D generation. Ablate regression,distribution separation,meshization,reward frequency and complete budgets separately. Treat asymptotic CS kernel-mean claims and same-prompt ranking as distinct comparison targets. Audit AMF surface deviations separately from gradients through topology selection;retain the human-prompt populations under their corresponding table labels.


## Stroke3D: Lifting 2D strokes into rigged 3D model via latent diffusion models

Ruisi Zhao; Haoren Zheng; Zongxin Yang; Hehe Fan; Yi Yang

ICLR2026 formal-proceedings PDF;also read arXiv2602.09713v2 HTML dated2026-02-16.Exact formal-PDF version date is blank.

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a4e2c6a07ede771fbe53201d31df1e9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/3a4e2c6a07ede771fbe53201d31df1e9-Paper-Conference.pdf) · [Code](https://github.com/Whalesong-zrs/Stroke3D)

**Method:** Convert canvas-clicked 2D joints,edges E and text into a 3D skeleton,then use skeleton-conditioned multi-view generation and mesh reconstruction to obtain textured assets,followed by external Blender auto-skinning. Sk-VAE encodes joint graphs with GCN/TransformerConv and reconstructs XYZ;Sk-DiT denoises over graph adjacency,concatenates 2D coordinate conditions and cross-attends to CLIP text. Input E also specifies the target skeleton connectivity.

**Experimental protocol:** Skeleton training uses the 0–30-node MagicArticulate subset. Sk-VAE/Sk-DiT each train for500K steps with AdamW,learning rate1e-4,batches64/128 and KL weight1e-8,on A10040GB. Mesh training combines approximately24000SKDream samples with approximately6800TextuRig samples in the paper:SFT9000steps at1e-5;2000skeleton-caption inputs each produce2candidates for SKA preference selection,followed by DPO1000steps at5e-6. Complete training time and the final filtered preference-pair count require their specific release manifests.

**Data and split units:** TextuRig reprocesses textures/vertex colors from the UniRig rigged subset of Objaverse-XL and uses VLM category/pose captions. The paper describes approximately6800training samples;the current author repository describes a6633-sample release format.Keep these versions distinct. Numerical skeleton tests use GT-skeleton 2D projections with perturbations;mesh testing uses108SKDream samples,4random seeds per sample and4views per candidate. Check precise skeleton train/test splits and final preference pairs against author manifests;group source assets,skeletons and captions for leakage audits.Author-release and upstream Objaverse-XL asset terms govern access and reuse.

**Metrics:** Skeleton metrics are CD-J2J,CD-J2B and CD-B2B;mesh metrics are MeanInst/MeanClass SKA.SKA also selects preference pairs.Compare complete-mesh rigging baselines and projected-2D inputs in separate input groups,treating seeds and views as repeated measurements of each instance.Use separate endpoints for independent geometry,skinning deformation,joint ranges and collisions.

**Results and ablations:** Table1 overall CD:0.048/0.039/0.034;MagicArticulate:0.052/0.041/0.034.Character J2J is0.039 versus0.032;retain category results.Table2 SKA MeanInst/MeanClass changes from SKDream80.43/74.38 to+TextuRig82.37/76.84,+SKA-DPO85.57/81.12,and both87.83/84.36.Table3 preference-score margins0.10and0.15 yield87.83/84.36and87.84/84.21,respectively,with different instance/class tradeoffs.

**Conditions and limitations:** Useful for sketch-guided character/animal/plant assets with user-specified topology.Match joint graphs,2D projection noise,captions and seeds when comparing depth completion,mesh synthesis and external auto-skinning.Tune the0.10preference-score margin separately from DPO weightβ.Interpret minor-joint-drop robustness and1/5-sample overfitting/convergence experiments under their respective tasks.Use the reported animations for qualitative inspection and independent evaluators for geometry/physical endpoints.


## 3DrawAgent: Teaching LLM to Draw in 3D with Early Contrastive Experience

Hongcan Xiao; Xinyue Xiao; Yilin Wang; Yue Zhang; Yonggang Qi

arXiv2604.08042v1,2026-04-09;author project confirms CVPR2026 acceptance.The read PDF is the arXiv version.

[Paper](https://arxiv.org/abs/2604.08042) · [PDF](https://arxiv.org/pdf/2604.08042v1) · [Code](https://github.com/Qi-CVLab/3DrawAgent)

**Method:** A frozen LLM turns text or reference images into cubic Bézier curves,each with4three-dimensional control points.Multi-view CLIP ranks candidates;the LLM converts preferred/dispreferred pairs into geometric and formatting experience,editing an external library with Add/Delete/Modify/Keep before inserting it into generation context.The method uses a few correct-format examples;CKE GT=False refers to generated-result/CLIP feedback during comparison.

**Experimental protocol:** DeepSeek-V3.2-Exp or Gemini-2.5Pro;CKE draws K=5candidates per query at temperature0.7.Inference uses temperature0.3,first-output Pass@1 and a32768output-token limit.Render16fixed views at512×512 on one RTX3090.The paper reports approximately2minutes/0.09USD per DeepSeek sample and approximately11USD for experience extraction over100prompts,3epochs and K=5.Record experience-construction and per-sample inference budgets separately.

**Data and split units:** Category prompts use representative ModelNet40/QuickDraw themes;the exact category-evaluation N is unspecified.Diff3DS-Text has28fine-grained prompts;Diff3DS-Image has37reference images.Keep100CKE cost-analysis prompts,200single-task rollouts and100displayed samples as distinct units.Audit theme/paraphrase overlap between experience and test prompts;actual versioned split manifests and API-model versions determine generalization comparisons.Use author-project and original dataset entries under their respective source terms.

**Metrics:** Paper CLIP-S_T/I is mean cosine similarity over16views.AES averages view predictions from CLIPViT-L/14 and an MLP using768-dimensional features.The current author core.py reward is(cosine+1)/2;match scale,text templates,cameras and invalid-output scoring when checking numerical tables.Measure control-point depth distributions,degenerate/repeated curves and formatting validity independently to separate rendered preference and3D structure.

**Results and ablations:** Gemini category CLIP/AES:0.649/4.161;Dream3DVG:0.660/4.150.Fine-grained:0.669/4.175versus0.670/4.174.Image-conditioned CLIP/AES:0.873/4.255;3Doodle:0.869/4.264.K=5CKE changes0.5735→0.6461→0.6643→0.6428→0.6416.K=10epoch2is0.5612;GT=True epoch1is0.6648.Retain epochs and input groups for each comparison.

**Conditions and limitations:** Useful for editable3D concept curves.Match LLMs,examples and total experience-extraction budgets when comparing empty experience,random pairs and CLIP-ranked pairs on identical test prompts.Use a separate validation set for epoch-based library selection.Author Code supplies parsing,projection,rendering and reward examples;check branch pixel styling,projection approximations and metric scaling against the paper version separately.Aggregated human judgments,exact camera/FOV correspondence and full-code reproduction have separate evidence requirements.


## ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation

Hanlei Guo; Jiahao Shao; Xinya Chen; Xiyang Tan; Sheng Miao; Yujun Shen; Yiyi Liao

Formal CVF OA PDF,CVPR2026 pp.40291–40302;also read arXiv2601.15221v1(2026-01-21).Exact formal-PDF version date is unknown.

[Paper](https://arxiv.org/abs/2601.15221) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guo_ScenDi_3D-to-2D_Scene_Diffusion_Cascades_for_Urban_Generation_CVPR_2026_paper.pdf) · [Project](https://xdimlab.github.io/ScenDi_website/) · [Dataset](https://www.cvlibs.net/datasets/kitti-360/)

**Method:** Metric monocular depth,camera poses and cross-view filtering construct RGB voxels.An occupancy/feature-branch VQ-VAE emits a3D Gaussian per occupied voxel.A3D latent diffusion model generates scenes from noise,optionally conditioned on3D boxes,road-semantic volumes or text.Coarse rendered RGB conditions video diffusion for high-frequency appearance and distant regions beyond the volume;coarse3D assets and refined videos are distinct output layers.

**Experimental protocol:** Use32×128×192voxels,128×256reconstruction images,640×960videos and4reconstruction-supervision images per scene.On8A100GPUs,VQ-VAE uses300Ksteps/batch8/approximately2days;3D diffusion uses100Ksteps/batch32/approximately3days at1e-4.SVD uses12Kspatial and25Ktemporal steps with clips up to5frames;WAN2.1-1.3B uses25Ksteps/up to17frames.Both add15Kdiffusion-forcing steps;the2D stage separately reports approximately5days with AdamW3e-5.

**Data and split units:** Approximately20000Waymo and35000KITTI-360spatially overlapping scene subvolumes come from posed images and monocular-depth pseudo3D.Filter large turns,slow ego-motion and substantial dynamic objects.Volume bounds are height[-3,9.8]m,width[-25.6,25.6]m and forward[-20,56.8]m;subvolumes and independent source scenes/trajectories have separate counts.FID/KID uses5000samples;FVD uses1000clips.Audit train/val/test isolation by source trajectory and overlapping spatial blocks;exact split counts are unspecified in the read main text.Official KITTI-360uses CCBY-NC-SA3.0 with registration/intended-use declaration;Waymo follows its official Open Dataset access terms.

**Metrics:** Report image FID/KID,video FVD,Met3R and DUSt3R-estimated camera TransErr/RotErr separately.Match input groups for3D boxes/roadmaps,BEV semantics,semantic voxels and reference images.I2V observed-image support differs from noise-generated3D scene support.Use separate endpoints for nativeGaussian geometry,refined pixels and pose-estimator success;match training budgets before comparing SVD/WAN or RGB/depth conditions.

**Results and ablations:** KITTI-360SVD FID/FVD/Met3R:36.9/400.3/0.2141;WAN:22.9/262.6/0.1247.TransErr changes0.23→0.06,RotErr0.13→0.23.Under equal SVDtraining steps,depth/RGBcondition FID is78.6/36.9on KITTI-360and77.4/41.3on Waymo.Waymo VQ-VAE with BCE andG=1/G=6givesPSNR21.56/21.53andLPIPS0.321/0.317.Separate rendered-image quality and representation budgets.

**Conditions and limitations:** Useful for cascades combining explicit road-scene state with camera-controlled video.Match generation volumes,layoutinputs,pretrained backbones and total training budgets;measure coarse3D surfaces,loop revisits,distant regions and pose proxies separately.Evaluate2D pixel refinements and distant synthesis as video endpoints;native3D quality comes from the Gaussian stage.GaussianCity/UrbanArchitect comparisons are qualitative only.Report estimator failures together with generation failures.


## Hunyuan3D-Buffalo 1.0: A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing

Junliang Ye; Kenkun Liu; Guocun Wang; Yang Li; Yansong Qu; Chunshi Wang; Jingwei Xu; Yunhan Yang; Zibo Zhao; Jiachen Xu; Jiaao Yu; Lifu Wang; Zhihao Liang; Xin Huang; Zhuo Chen; Chunchao Guo

arXiv2608.02711v3,2026-08-13.First-page team byline:Tencent Hunyuan;section7,page25 lists16individual authors.

[Paper](https://arxiv.org/abs/2608.02711) · [PDF](https://arxiv.org/pdf/2608.02711v3)

**Method:** Hunyuan3D-VLM encodes geometric XYZ/normals and RGB semantics with VecSet and a Q-Former into512 3D tokens.An MLP connector maps VLM hidden states into a DiT initialized from Hunyuan3D-2.1.Flow matching generates native geometry;editing and semantic-part extraction concatenate the source-object representation with noisy latents in self-attention.Understanding,generation and source-conditioned editing share interfaces;continued pretraining branches into three task-specific paths.

**Experimental protocol:** Four stages train the3D-VLM,text-to-3D on approximately50million text–asset records,omni mixtures and task-specific branches.The VLM first aligns with its language backbone frozen,then receives full instruction tuning;later generative stages freeze the VLM.Omni sampling balances text-to-3D:(editing+parts)=1:1,repeating the latter4times.Editing/part branches retain half text-to-3D data.There are133special tokens,including128coordinate symbols over[0,127].Exact GPU,step,batch and inference budgets are unspecified in the selected methods/main experiments.

**Data and split units:** Approximately87million training records comprise25million understanding,50million text–asset pairs and12million editing-related records.Understanding includes7million text-only,3million image–text and15million point-cloud–text records;editing-related data includes7million human,3million object and2million part records.Each asset has6caption tiers;record counts and unique assets remain separate.Nano3D-v2 combines anchor images,predicted3D boxes,TRELLIS voxel merging,LATTICE refinement and multi-view filtering.Part data merges geometric fragments into semantic macro parts with shared object normalization.

**Metrics:** UniPart-Bench separates box IoU from SBERT/SimCSE/BLEU-1/ROUGE-L/METEOR.Text generation uses the same100prompts in anonymous,randomized four-way comparisons with ties allowed;data-scale ablation uses three-way selection.Edit3D-Bench reports Add/Remove CD/F1;retain the official normalization,F1 threshold and test-sample count as protocol fields requiring separate verification.Asset-level train/evaluation leakage controls and matched baseline budgets require a separate audit.

**Results and ablations:** Four-way text-alignment/geometry/overall preference is55.2%/57.1%/56.6%,with25%random-choice baseline.In the three-way3million/15million/50million data ablation,overall preference is8.4%/28.6%/57.5%,with33.3%random baseline.CLIP→3D-VLM conditioning changes average CD0.0158→0.0091 andF1 0.6336→0.6515;Add F1 changes0.5657→0.5610.The1000additional chicken text-to-3D samples support a qualitative editing example inFig.10;part-generation results are qualitative too.

**Conditions and limitations:** Useful for separating understanding features,source-object conditioning and generative data scale.Match source assets,edit regions,caption tiers and total training budgets;evaluate Add/Remove,retained regions inside/outside the box,boundaries and textures separately.Record checkpoints for shared omni training and final task branches.Nano3D-v2 data-production box-exterior replacement/texture inpainting and the final model’s end-to-end geometry editing have separate output contracts.Participant/vote counts,exact splits and budgets remain blank in the selected reading;extend comparisons with the same protocol.


## LumiTex: Towards High-Fidelity PBR Texture Generation with Illumination Context

Jingzhi Bao; Hongze Chen; Lingting Zhu; Chenyu Liu; Keyang Luo; Runze Zhang; Zeyu Hu; Yingda Yin; Weikai Chen; Xin Wang; Zehong Lin; Jun Zhang; Xiaoguang Han

FormalICLR2026proceedings PDF,23pages.Published header and13first-page authors verified.Exact formal-PDF version date is unknown;arXiv2511.19437v1(2025-11-24)metadata only.

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/9067f9e64c6868279e9af14c796aef25-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/9067f9e64c6868279e9af14c796aef25-Paper-Conference.pdf) · [Code](https://github.com/LumiTexPBR/LumiTex) · [Dataset](https://objaverse.allenai.org/)

**Method:** Given a mesh and reference image,VAE/DINOv2 image features,normal/XYZ geometry tokens and material embeddings condition a multi-view DiT.First train a shaded-illumination branch,then freeze it;shared shaded keys/values guide separate albedo and metallic–roughness branches.A geometry-guided LVSM synthesizes additional material views for back-projection,angle-weighted fusion and UV baking into PBR-textured assets.

**Experimental protocol:** FLUX.1-dev initialization uses6views,19double-stream and38single-stream blocks,C3072 andL1024at512×512.Illumination/material branches each use20000steps,batch32,warmup2000 andProdigy;768×768adds10000steps.Reported total is approximately106GPU-days.LVSM uses24layers,patch8,d768,6input/8trainingtarget views,and10000steps/batch16/AdamW4e-5on8GPUs.Inference selects18views from48candidates and includes test-time training.Per-view512/768resolution costs approximately1.5/3minutes and28/40GB;inference GPU type is unspecified in the selected reading.

**Data and split units:** Objaverse/XL supplies92000training objects.Each object has30views:6fixed material views and24random LVSM views,under3environment maps.Render1024×1024then downsample for training.Evaluation uses133objects excluded from training.Relighting uses32Fibonacci-sphere views/object with random environments;renderings and independent objects remain separate counts.A23-person3D-modeler study rates quality,completeness,diffuse,metallic and roughness from1to5.Exact validation splits,duplicate-asset screening,total ratings and released-data licenses are unspecified in the selected sections. Official source data:Objaverse/XL.Objaverse-XL collection use follows ODC-By v1.0;individual objects retain their own licenses.Separate the source entry from the exact92000-object curated asset list and split used by this paper.

**Metrics:** Separate fixed-mesh material generation,texture evaluation and novel-light rendering.Report FID,CLIP-FID,CMMD distribution distance,CLIP-I andLPIPS;distribution metrics and per-object material-ground-truth errors have distinct meanings.Image prompts includeGPT-4ogenerated examples;meshes come fromHunyuan3D-2.5andObjaverse.Keep commercial/private-training-data baselines in their own information groups.One-stage/two-stage,multi-branch/multi-channel and illumination-removal ablations are qualitativeFig.9comparisons.

**Results and ablations:** Texture FID/CLIP-I/LPIPS is160.8/0.9417/0.1903versusHunyuan3D-2.1at196.6/0.9268/0.2413.Relighting FID/LPIPS is99.6/0.0831versus103.7/0.0808,preserving the distribution/perceptual-error tradeoff.Human quality/completeness/diffuse/metallic/roughness ratings are4.48/4.61/4.34/4.14/4.07.Output UV textures are2048×2048;per-view768×768and UV-map dimensions have separate units.

**Conditions and limitations:** Useful for comparing illumination context,material branches and view completion with geometry fixed.Match meshes,reference images,lighting,UVs and view budgets;measure albedo shading leakage,MR error,seams and occluded-region coverage.Include LVSM/test-time training,inverse rendering andGLBexport in costs.The representation covers albedo/metallic/roughness;transparency/transmission requires additional channels.Small text and fine detail depend on per-view resolution.Reuse implementations with matched checkpoints,material channels and dependency versions;measure outputs and costs under the same configuration.


## Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image

Ming Qian; Zimin Xia; Changkun Liu; Shuailei Ma; Wen Wang; Zeran Ke; Bin Tan; Hang Zhang; Gui-Song Xia

Formal ICLR2026 proceedings PDF,23 pages; Published header and9 first-page authors verified. Exact formal-version date and proceedings publication date/month are unknown. arXiv2605.14984v1 first submission2026-05-14 is metadata only;2026-04 denotes the conference month.

[Paper](https://arxiv.org/abs/2605.14984) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/7edc4f114647cea088db4e27ff330d03-Paper-Conference.pdf) · [Code](https://github.com/qianmingduowan/Sat3DGen/tree/70763aff4d9fc5508e67685c906f84d3cebb34fe) · [Dataset](https://github.com/Jeff-Zilence/VIGOR)

**Method:** A frozen DINO-v3 encoder and decoder map one satellite image to a tri-plane NeRF. Density/color MLPs support street-view rendering, Marching Cubes meshes and DSM export; a separate spherical feature represents the sky. Zero-padding the 16×16×1024 grid by 2 cells per side yields 20×20×1024; 16-fold upsampling produces 320×320×32×3 tri-planes. Per-image scale/shift-aligned relative depth, an epsilon-slack upward-density penalty and joint panorama/perspective training constrain the field.

**Experimental protocol:** Input resolution is 256×256; training uses 512×128 panoramas and 256×256 perspective crops. Train for 600000 iterations on 8 NVIDIA H20 GPUs with batch32. Depth Anything v2 supplies relative-depth pseudo-labels; reconstruction, LPIPS, adversarial and sky losses are optimized jointly. In Table1, this method and Sat2Density/Sat2Density++ each receive a randomly selected global illumination feature from the training set. ControlNet/ControlS2S retain their published within-city results as a separate split group. Match splits, illumination inputs and resolution before comparison.

**Data and split units:** VIGOR supplies 78188 satellite–panorama pairs from Chicago/New York/San Francisco for training and 11875 Seattle pairs for quantitative image evaluation. Pairs and independent 3D scenes have separate units. Registration uses zoom20 and relative GPS positions with upright panoramas, locally flat ground and orthographic satellite imagery. DSM evaluation uses 6 GeoTIFF tiles from King County West 2021 QL1 LiDAR: estimate footprints from WGS84/zoom, reproject bilinearly, select the single tile with greatest valid coverage, convert feet to meters and retain NaN≤5%. The post-filter DSM pair/pixel counts, independent validation split, location near-duplicates and imagery permissions require source-specific checks; 11875 image pairs do not define the valid DSM sample size.

**Metrics:** Image endpoints include FID, DINO similarity, SSIM, PSNR and LPIPS. DSM reports MAE/RMSE in meters and fractions within 2.5m and 7.5m. Per-image scale/shift alignment trains relative depth; metric DSM errors are a separate evaluation endpoint. Group images by city and DSM measurements by valid tile/pixel; examine temporal differences between imagery and 2021 LiDAR, occlusion and source changes.

**Results and ablations:** Table1 reports full-model FID19.2, DINO0.525, SSIM0.37, PSNR12.83 and LPIPS Alex/Squeeze0.38/0.30; matched Sat2Density++ reports40.8/0.465/0.34/12.51/0.44/0.34. Table3 full-model DSM MAE/RMSE is3.47/5.20m, with62.69%/88.68% within2.5m/7.5m; Sat2Density++ reports4.72/6.76m and49.69%/83.65%. The same-DINO-v3 canonical model has FID/RMSE35.6/6.21m; the geometry-constrained base with perspective training removed has21.6/5.23m; adding perspective training gives19.2/5.20m.

**Conditions and limitations:** Useful for separating geometric constraints from view supervision in satellite-conditioned 3D fields. Using the base with perspective training removed, depth removal gives FID/RMSE23.7/5.75m; padding removal gives24.8/5.64m; upward-density regularizer removal gives25.9/5.21m. Retain its88.94% within7.5m to show the tradeoff between image distributions and local height errors. The penalty is an optical-density prior; physical support, mesh closure and temporal consistency need their own endpoints. Sparse static panoramas delimit these comparisons. Author source uses MIT licensing; VIGOR imagery and LiDAR retain their own data conditions. Record the backbone, checkpoint and dependency versions in runtime comparisons.


## FlashWorld: High-quality 3D Scene Generation within Seconds

Xinyang Li; Tengfei Wang; Zixiao Gu; Shengchuan Zhang; Chunchao Guo; Liujuan Cao

Conference identity follows the official ICLR2026 proceedings title/6-author record. Analysis and table values use arXiv2510.13678v1(2025-10-15,19 pages). Exact formal-PDF date and equivalence to v1 are unknown;2026-04 denotes the conference month.

[Paper](https://arxiv.org/abs/2510.13678) · [PDF](https://arxiv.org/pdf/2510.13678v1) · [Code](https://github.com/imlixinyang/FlashWorld) · [Dataset](https://github.com/haoyi-duan/WorldScore)

**Method:** A dual-mode DiT initialized from WAN2.2-5B-IT2V predicts multi-view latents in MV mode and decodes1024-channel auxiliary features into depth/quaternion/scale/opacity/SH in3D mode. Camera rays locate pixel-aligned Gaussians;3D denoising renders and re-encodes the current Gaussian state. DMD2 distills a four-step3D student using a frozen MV real-score teacher and an updated fake-score network. A0.1-weight cross-mode consistency term connects a shared-DiT MV student to regularize local floating/duplicated artifacts.

**Experimental protocol:** The read v1 uses24 key views,16-fold spatial compression and480P. Pre-training takes20000 steps/about3 days;post-training10000 steps/about2 days. Both stages use64 NVIDIA H20 GPUs,batch64,bf16,FSDP and activation checkpointing. Adam betas are0.9/0.95;pre-training lr is2e-6,post generator/discriminator lrs are1e-6/5e-7. Four timesteps are1000/900/750/500;the fake-score network gets4 updates per generator update. MV/3D-input-view/3D-novel-view task probabilities are1:3:1;multi-view/OOD data is2:1. OOD co-training removes the GAN term.

**Data and split units:** Multi-view training uses MVImgNet,RealEstate10K and DL3DV10K. The latter two use704×480;MVImgNet uses480×704. Actual training sequence/scene counts and independent validation splits are unspecified. OOD training pairs proprietary-video image/text conditions with RealEstate10K/WorldScore trajectories,and Echo4O images with WildRGBD trajectories. Text evaluation takes200 prompts each from T3Bench,DL3DV and WorldScore,600 prompts total. The WorldScore static source pool has2000 test cases containing an image,text and trajectory;actual valid completed counts need separate verification. Track train/test scene,prompt and trajectory ID overlap and proprietary-subset access conditions separately.

**Metrics:** Text endpoints are Q-Align IQA/IAA,CLIP IQA+,CLIP Aesthetic and CLIP Score. WorldScore reports3D/photometric consistency,object control,content alignment,style consistency and subjective quality. Authors replace anchor-only evaluation with randomly sampled frames within intervals and remove camera control. Keep the six-metric arithmetic mean separate from the original official protocol. IQA/VLM scores are perceptual/proxy endpoints;geometric truth,hidden surfaces and physical feasibility require independent tests.

**Results and ablations:** In v1 Table1,T3Bench/DL3DV/WorldScore each contain200 prompts;Q-Align IQA is4.12/3.96/3.76 and CLIP Score27.68/27.63/29.13. Retain T3Bench Director3D CLIP Score27.84 and this method’s CLIP Aesthetic4.49 versus4.70. Table2 WorldScore components are85.87/86.72/49.61/53.96/81.52/54.63,mean68.72;LucidDreamer reports90.37/90.20/43.48/59.41/66.41/48.02,mean66.32. This method’s9 seconds uses1 H20;Table2 baselines use1 H100. Table1 text-task timings are reported on a single H20.

**Conditions and limitations:** Useful for testing how high-quality MV teachers transfer through render/re-encode constraints into few-step Gaussian students. In Table3,CMC removal/full-model DL3DV Q-Align IQA is4.02/3.96 and CLIP Score27.90/27.63;retain this tradeoff with qualitative floating/duplication observations. Match inputs,trajectories,resolution and seeds to measure floating fractions,hidden surfaces and local geometry. Image-conditioned baselines use author-project videos with ViPE-estimated cameras and support protocol-specific qualitative comparisons. A shared Gaussian state links renderings of the same representation;depth,support,mirror and articulation accuracy require independent measurements. Public source uses Apache-2.0;training source access is through an author form. Source,dependency,data and weight conditions apply separately.


## PixWorld: Unifying 3D Scene Generation and Reconstruction in Pixel Space

Sensen Gao; Zhaoqing Wang; Qihang Cao; Dongdong Yu; Changhu Wang; Jia-Wang Bian

arXiv2607.05373v1, 2026-07-06, 22 pages; 6 actual first-page authors verified. Paper scratch-trained configuration and current author5B conversion release are separate.

[Paper](https://arxiv.org/abs/2607.05373) · [PDF](https://arxiv.org/pdf/2607.05373v1) · [Code](https://github.com/SensenGao/PixWorld) · [Dataset](https://github.com/haoyi-duan/WorldScore)

**Method:** Partition posed views into clean/noisy subsets and supervise Gaussian renderings with pixel-space flow matching. Each stream has independent QKV/MLP/adaLN projections; concatenated tokens undergo joint attention, with shared text cross-attention and time embeddings. Predicted depths unproject pixel-aligned Gaussian centers, with additional heads predicting their attributes. At least 1 clean view conditions generation; all-clean inputs perform reconstruction. Geometry perception matches frozen π³ multi-view features by cosine distance, stopping reference-branch gradients and backpropagating through rendered views.

**Experimental protocol:** The read v1 uses 1.044B parameters, 24 layers, width 1024, 16 heads and 16×16 patches; 336×448 gives 588 tokens/view. Train from scratch for approximately 200000 steps on 32 A800-SXM4-80G GPUs. AdamW lr decays 1e-4→1e-5, EMA is 0.9995, gradient clip1.0 and text drop0.2. Per GPU, alternate32 single images with a multi-view batch of up to 32 images, using 4–8 views; sample another 4–8 novel views for supervision. Depth/LPIPS/geometry weights are 1.0/0.1/0.1; the latter two activate at t>0.3. DA3 pseudo-depth uses log-Huber supervision.

**Data and split units:** Training combines approximately 67000 posed scenes from RealEstate10K and DL3DV-10K with 10000000 BLIP-3o single images as an appearance prior. Scenes, images and views are distinct units. Evaluate 200 wide-pose-range test scenes per dataset:1-view uses 100 First-Frame and 100 Bidirectional scenes; 2-view uses 100 Interpolation and 100 Extrapolation scenes. Keep4/8-view all-clean reconstruction separate. WorldScore follows the official static 2000-case split and 7 metrics. Exact validation/scene IDs and cross-source duplicates are unspecified in the selected setup. A controlled geometry ablation separately uses 10000 sequences and 30000 training steps.

**Metrics:** NVS uses PSNR/SSIM/LPIPS. VBench endpoints measure I2V subject/background and image/aesthetic quality. Camera evaluation recovers poses with π³ and computes AUC@30/15/5 degrees. Training and pose evaluation share π³, so add an independent estimator and geometric ground truth. The official 7-metric WorldScore mean and FlashWorld v1’s random-frame 6-metric mean retain separate protocols. Match GT input poses and optional text; LVSM is the text-free information group. Report interpolation, extrapolation, first-frame and bidirectional conditions separately.

**Results and ablations:** Table 2 single-image generation gives RealEstate10K PSNR/SSIM/LPIPS18.88/0.702/0.325 and AUC@5=0.614; DL3DV gives 16.50/0.527/0.449 and 0.485. Table 1 4-view reconstruction PSNR is 26.21/23.18, a separate task. Controlled full/geometry-removal ablations give PSNR19.12/17.99, LPIPS0.310/0.332 and AUC@5=0.642/0.562; retain I2V subject0.972/0.973. The official seven-metric WorldScore mean is 71.04 versus FlashWorld70.85 under that protocol; retain individual endpoint tradeoffs.

**Conditions and limitations:** Useful for separating rendered-image objectives, depth pseudo-labels and 3D feature supervision. In v1 Table 9, the undistilled model uses 8 key frames, 100 NFE and 15 seconds on 1 A100-SXM4-80G; FlashWorld uses 24 frames, 4 NFE and 10 seconds. Keep resolutions and view budgets explicit. The current author release converts a5B Wan model and its launcher disables geometry loss by default; the paper trains1.044B from scratch. Match initialization, loss switches, data and resolution to the actual configuration. Pair pixel errors and shared3D representations with hidden-surface, collision, reflection/articulation and extrapolation-geometry tests. Source, data and weight licenses apply separately.


## Lyra: Generative 3D Scene Reconstruction via Video Diffusion Model Self-Distillation

Sherwin Bahmani; Tianchang Shen; Jiawei Ren; Jiahui Huang; Yifeng Jiang; Haithem Turki; Andrea Tagliasacchi; David B. Lindell; Zan Gojcic; Sanja Fidler; Huan Ling; Jun Gao; Xuanchi Ren

Official ICLR 2026 member; actual author arXiv2509.19296v1 HTML, 2025-09-23, 13 authors. Formal-PDF equivalence unverified.

[Paper](https://arxiv.org/abs/2509.19296)

**Method:** Freeze GEN3C video generation and its RGB decoder; train a 3DGS decoder by matching renders to generated multi-view RGB. Patchified latent and Plücker-ray embeddings are added. Two reconstruction blocks each contain 1 Transformer and 7 Mamba2 layers, with width 512 and 14 output channels for position, scale, quaternion, opacity and RGB. Scale-invariant ViPE pseudo-depth regularizes geometry; opacity regularization and pruning retain the highest-opacity 20% of Gaussians. Original body: [author v1 HTML](https://arxiv.org/html/2509.19296v1).

**Experimental protocol:** Generate 6 camera trajectories of 121 frames at 704×1280 per input. The VAE has 16 channels and temporal/spatial compression 8, mapping 121 frames to 16 latent times. RGB/LPIPS/depth/opacity weights are 1/0.5/0.05/0.1. Six static stages use 10000/2500/2500/2500/57500/7000 steps, followed by 10000 dynamic steps. Decoder training takes 6 days on 8 A100 80GB GPUs. Joint fusion uses all 6×121 views. Reverse-video generation and reversal back provide same-time dynamic coverage. Account separately for upstream pretraining and trajectory sampling.

**Data and split units:** Sources are 59031 static images and 7378 dynamic videos, each expanded into 6×121 views: 354186 static and 44268 dynamic base camera-path videos. These are generated observations of shared sources, distinct from independent scenes; list dynamic reverse augmentation separately. Synthetic-only supervision describes decoder training. Real targets come from RealEstate10K, DL3DV and Tanks and Temples; synthetic Lyra OOD teacher RGB supports decoder ablation. Dynamic evaluation uses 100 OOD source videos and 512×512 crops. Exact real-test scene IDs and validation splits are unspecified in the selected body; foundation-model source isolation requires separate verification.

**Metrics:** Report PSNR/SSIM/LPIPS separately for real targets and synthetic teacher consistency. Several Table1 baselines use numbers reported in their own papers. BTimer uses the same GEN3C-generated sequences but samples 12 frames; keep its view budget explicit. Separate decoder-forward time from render-only time under 6×121×704×1280 input, and both from complete GEN3C generation. Gaussian counts progress from 654213120 per-pixel primitives to 10222080 after 8×8 spatial compression and 2044416 after retaining 20%.

**Results and ablations:** RealEstate10K PSNR/SSIM/LPIPS is 21.79/0.752/0.219; DL3DV is 20.09/0.583/0.313 and Tanks and Temples is 19.24/0.570/0.336. Lyra OOD full gives 24.77/0.837/0.224, joint-view-fusion removal 17.73/0.632/0.446, and depth removal 24.31/0.811/0.247. Full decoder forward takes 3213 ms versus Transformer-only 20922 ms; pruned/unpruned rendering takes 18/30 ms. Dynamic evaluation on 100 source videos gives 23.07/0.779/0.231 versus BTimer 20.29/0.687/0.315.

**Conditions and limitations:** Useful for comparing explicit 3D decoding of video priors, cross-view fusion and pseudo-depth. Self-distillation plus real data gives 24.74/0.823/0.236 on this synthetic teacher distribution. Keep BTimer’s 12-frame input and this method’s 726-frame input separate; 18 ms is a rendering stage. Robot demonstrations convert through 3DGUT to USDZ and Isaac Sim 5; collision, contact and task success require independent measurements. Official ICLR 2026 membership and the read 2025-09-23 author-v1 HTML are separate observations. Formal-PDF equivalence is unverified and formal publication dates remain empty. The author repository now contains Lyra-1/2; pinned source, licenses and model conditions remain separate checks.


## LucidLyra: Feed-Forward Generative 3D Scene Reconstruction and Joint Understanding via Multi-Task Distillation

Oliver Hahn; Rodrigo Marcuzzi; Sangeetha Grama Srinivasan; Alessandro Burzio; Sherwin Bahmani; Jiahui Huang; Stefan Roth; Shengyu Huang; Qunjie Zhou; Laura Leal-Taixé

arXiv2610.40495v1, first/version 2026-10-29, 37 pages, 10 actual first-page authors; document dateline 2026-10-30.

[Paper](https://arxiv.org/abs/2610.40495) · [PDF](https://arxiv.org/pdf/2610.40495v1)

**Method:** Distill RGB, RADSeg semantics and SAM/SAM2 instances from frozen video-generated multi-view latents into a Gaussian decoder. Input-image C-RADIOv3 features condition a shared trunk; reconstruction and understanding branches each use 7 Mamba2 and 1 Transformer layer. Each Gaussian carries 128-D semantic, 12-D object and 4-D part features. Shared-first-frame masks propagate along trajectories; track pooling yields semantic centroids. Direct per-Gaussian semantic loss complements rendered-feature loss. HDBSCAN groups instances within predicted semantic classes.

**Experimental protocol:** Initialize the trunk/reconstruction branch from Lyra and the understanding branch from scratch, then train the entire decoder at 704×1280. Five stages use 10000/20000/20000/10000/10000 steps on 8 GPUs, with 1 scene/GPU and global batch 8. Trunk lr is 1e-5 and other modules 1e-4 after 100 warm-up steps. RGB/LPIPS/depth weights are 1/0.5/0.05; semantic weight is 0.5 initially and 4 afterward. Object/part contrastive weights are 0.05, temperature 0.05, with at most 4096 tracked pixels. Retain the top-opacity 20%. Teacher preprocessing costs 1580 A100 80GB GPU-days; the 1152→128 projector takes 2 days on 8 A100 GPUs and decoder training 10 days on 8 A100 GPUs. Keep these budgets separate.

**Data and split units:** Augment Lyra-SDG’s 59031 static and 7378 dynamic source scenes with teacher targets for approximately 53000000 generated frames. Static sources have 6×121 views; dynamic sources have original/reversed groups of 6×121, with separately initialized track IDs. Three evaluations contain 25 scenes each. SDG static/dynamic scenes are stated to be excluded from training; ADE20K conditions generation on 25 validation images. SAM-ensemble propagation is followed by human review, refinement and ADE20K labeling. Generated completed views are the evaluation object, distinct from captured 3D ground truth. Exact source-ID lists and foundation-model cross-source deduplication are unspecified.

**Metrics:** Static evaluation samples frames 0/20/40/60/80/100/120 from 6 trajectories; dynamic evaluation uses 0/40/80/120 from 6 trajectories. PSNR/LPIPS measure RGB. mIoU/mAcc use ADE20K classes present in each reference scene; instance predictions and references are clipped to annotated thing regions. Tube IoU sums intersections/unions across observations. At thresholds 0.25–0.75 in 0.05 increments, Hungarian assignment maximizes the count of qualifying one-to-one matches; pool TP/FP/FN across scenes. TrackPR is precision×recall and mTrackPR averages 11 thresholds, with zero-denominator ratios set to 0. This metric differs from ranked AP and IDF1.

**Results and ablations:** Static SDG base PSNR/LPIPS is 25.02/0.186, mIoU/mAcc 64.1/79.2 and mTrackPR/TrackPR25 21.5/29.3. LucidLyra+ retains RGB and gives 67.9/81.7 and 22.0/31.1. ADE20K-conditioned base gives 24.72/0.199, 49.8/65.6 and 18.5/29.7; + gives 53.7/71.6 and 18.5/28.5, retaining the TrackPR25 decrease. Dynamic base gives 21.88/0.252, 53.2/69.3 and 11.7/19.7; + gives 62.6/79.3 and 12.3/20.4. Lyra RGB is 22.16/0.248. Removing C-RADIO gives mIoU 56.9 and mTrackPR 14.9. On a single A100 80GB, video latents to final RGB/semantics/instances takes 2.1 minutes, or 2.3 minutes for +.

**Conditions and limitations:** Useful for joint evaluation of generated geometry, semantics and grouping. LucidLyra+ anchors semantics with input-image RADSeg+, changing semantic readout and derived clustering while retaining geometry/appearance. The 128-D projector gives ImageNet top-1 76.61 versus native 1152-D 83.50; 256-D training exceeds the tested 80GB budget. Shared-first-frame masks determine supervised instance coverage; test later-disoccluded objects separately. Dynamic GS states decode independently at queried times, with cosine-threshold 0.2 prototype matching; fixed topology and post-occlusion identity need independent checks. The 2.1-minute budget includes postprocessing and excludes upstream video generation, while baselines start from existing Lyra GS. Simulation collision proxies, OmniPaint edit completion and Pixal3D/PARTICULATE asset conversion use external modules with separate physical/topological contracts. Resource comparisons track the decoder, teacher preprocessing and downstream simulation, editing and asset-conversion modules as separate components.


## AutoRegressive Generation with B-rep Holistic Token Sequence Representation

Jiahao Li; Yunpeng Bai; Yongkang Dai; Hao Guo; Hongping Gan; Yilei Shi

CVPR2026 CVF open-access conference body,10 pages,24363–24372;6 actual first-page authors verified. First arxiv submission2026-01-23;latest metadata v2=2026-03-30. Exact formal dates and arxiv/IEEE byte equivalence remain unverified.

[Paper](https://arxiv.org/abs/2601.16771) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_AutoRegressive_Generation_with_B-rep_Holistic_Token_Sequence_Representation_CVPR_2026_paper.pdf) · [Code](https://github.com/123qiang06/BrepARG)

**Method:** A shared VQ-VAE maps 32×32 UV face samples and broadcast grids of 32 edge samples to 4 geometry tokens per primitive. Six bbox coordinates yield 6 independently scalar-quantized position tokens; face-index tokens encode the two faces adjacent to each edge. Face blocks contain 6+4+1 tokens and edge blocks 2+6+4. Enumerate all faces before edges with START/SEP/END markers. DFS starts at a highest-degree face and prioritizes lower-degree neighbors; MAX-IDX-A orders edges by their maximum adjacent face index. Random cyclic face-index shifts augment renumbering.

**Experimental protocol:** Use 2048 bbox quantization levels and DeepCAD/ABC VQ codebooks of 4096/8192; 32×32×3 inputs compress to 2×2×64. The AR model has 8 layers, 8 heads, width256 and FFN1024. VQ-VAE AdamW uses lr1e-4, weight decay1e-6 and batch2048/8192; DeepCAD takes approximately12 hours on4 H20 GPUs. AR AdamW uses lr1e-3, weight decay1e-2, batch128 and500 epochs, taking approximately17 hours on the same4 H20 GPUs. After sequence generation, edge-endpoint candidates, local loops and global union-find clustering recover vertices; OpenCascade sewing assembles solids. Account separately for both training stages, token generation and geometric postprocessing.

**Data and split units:** Filter DeepCAD and Furniture models above50 faces or30 edges per face, retaining80509/1065 B-reps. ABC additionally excludes models below10 faces, retaining105798. Counts refer to CAD models, distinct from faces, edges and sampled points. DeepCAD supports generation, ablation and timing; Furniture uses category-prefix generation and ABC generation. Each evaluation uses3000 generated B-reps,1000 references and2000 uniformly sampled points per model, averaging10 independent runs. Exact train/validation/test IDs, complete split ratios and cross-source design-family deduplication are unspecified in the body. Furniture category examples are qualitative.

**Metrics:** COV measures reference coverage under Chamfer nearest-neighbor matching; MMD averages reference-to-nearest-generated distances and JSD compares point-cloud histograms. Tables display MMD/JSD multiplied by100; COV/Novel/Unique/Valid are percentages. Novelty checks a training-set hash table; uniqueness deduplicates the generated set. A CAD kernel checks watertightness, topology consistency and non-degeneracy for validity. Evaluate hash novelty and design-family generalization separately, with distinct endpoints for solid validity, geometry, dimensions and industrial constraints.

**Results and ablations:** At top-p0.9, DeepCAD COV/MMD/JSD is75.45/0.89/1.02, with Novel99.82, Unique99.80 and Valid87.60; DTGBrepGen Valid is79.80. At top-p0.8, ABC gives70.10/1.405/1.337 and Valid67.54. With edge ordering fixed, RAND/DFS face ordering gives Valid67.92/87.60 and MMD0.9473/0.8869. With face ordering fixed, RAND/MAX-IDX-A edges give Valid85.43/87.60. Moving top-p0.95→0.6 changes COV76.10→63.50 and Valid82.85→90.25, retaining coverage/validity tradeoffs. DeepCAD training totals approximately1.2 days on4 H20 GPUs; generation takes1.5 seconds on1 RTX4090. Table2 BrepGen reports7.5 days/8.4 seconds.

**Conditions and limitations:** Useful for comparing native CAD geometry/position/adjacency tokens and the separate effects of ordering, quantization and kernel recovery. Seam splitting ensures edges connect distinct faces; vertices emerge through postprocessing. Report token generation, solid reconstruction and STEP/STL export separately. The current author generate_brep.py loops until the requested successful-save count and records total_attempts; file failures/timeouts have their own outcomes. Compare this export utility and the paper’s3000-generated-entity validity denominator under their respective definitions. model.py defaults to FFN512, while generation explicitly supplies1024 and can inherit checkpoint settings; identify actual experiment settings from the generator and checkpoint. Preserve model, generator, checkpoint-configuration and CAD-kernel versions together with the complete attempt/save ledger.


## HiFi-BRep: High-Fidelity Latent Representation for Robust B-Rep Generation

Junhao Hou; Chenqi Luo; Pufan Wang; Jiaying Lu; Yusheng Liu; Feiwei Qin; Meie Fang; Kun Zhou

Author version arxiv2608.16485v2, 2026-08-18; the official CVF index establishes CVPR2026 membership. Scientific fields describe this author version; the exact formal publication date is unspecified.

[Paper](https://arxiv.org/abs/2608.16485) · [PDF](https://arxiv.org/pdf/2608.16485v2) · [Code](https://github.com/1nnoh/HiFi-BRep)

**Method:** Represent B-reps with Bezier face/edge parameters and an edge-face incidence matrix. Topo-Mask restricts dual-stream cross-attention to adjacent elements, then48 learnable queries pool a fixed-length latent. The decoder predicts face/edge counts for hard padding masks before jointly predicting geometry and adjacency. Row-wise softmax targets place equal mass on the two incident faces; inference selects top-2 per edge. Train the VAE first and latent DiT second, then decode once; single-stage refers to geometry/topology decoding.

**Experimental protocol:** The paper uses width768,6 encoder and6 decoder blocks,304.7M/193.4M VAE/DiT parameters and an18-layer DiT. Train on2 RTX4090 GPUs for3000/1000 epochs. Appendix A defaults to12 heads, BF16 training and float32 inference. AdamW uses lr1e-4,wd1e-2,betas0.9/0.99,10% warm-up and a0.01→1→0.01 base-rate ratio. DDPM uses1000 steps,beta1e-4→2e-2 and squaredcos_cap_v2; Appendix prediction_type=sample and DDIM400 steps retain a separate configuration check against the main-text epsilon notation. KL/length/geometry/adjacency weights are5e-5/1/25/5.

**Data and split units:** After deduplication and face/edge-budget filtering, DeepCAD/ABC training sets contain83611/186148 shapes. Exact IDs, complete split ratios and main-table generation/reference counts and point-sampling budgets are incompletely specified in the selected setup. A separate appendix novelty retrieval uses500 generated B-reps and the nearest2 training shapes under CD/LFD, distinct from main-table sample counts. Conditional Furniture/CADNet40 training uses1440/7394 shapes,10 classes and2048 point inputs, with approximately30% local point removal. VAE fine-tuning and DiT training each use300 epochs. Conditional illustrations, unconditional generation and VAE reconstruction are separate populations.

**Metrics:** COV/MMD-CD/JSD assess distributions; main tables multiply MMD-CD/JSD by100. Separate Novel/Unique, STEP compilability and strict kernel validity. Compilability means STEP export; validity additionally requires watertight/manifold consistency. Their difference is in percentage points, distinct from a conditional pass rate. Top-2 adjacency encodes two faces per edge; loops, endpoint consolidation, trimming and kernel stitching retain separate checks. Table2 measures reconstruction count/adjacency accuracy and validity; Table1 measures generation.

**Results and ablations:** DeepCAD generation gives COV70.40/MMD-CD1.05/JSD1.72,compilability90.38 and validity72.20; DTGBrepGen gives73.50/1.06/0.98 and92.48/43.20. ABC gives57.93/1.45/1.81 and35.61/32.66 versus DTG70.63/1.30/1.55 and50.55/24.88, retaining distribution/validity tradeoffs. Reconstruction full/Topo-Mask removal/two-peak removal/geometry→adjacency cascade validity is95.2/89.5/87.2/69.3. Across1000 non-parallel generations,total/post time is3.83/0.53 seconds versus BRepGen8.09/0.32. Match hardware and complete evaluation implementations by configuration.

**Conditions and limitations:** Useful for evaluating learned adjacency, STEP export and strict solid validity separately. Training uses GT-count masks while inference uses predicted counts; retain count errors and full-population kernel success. Group closed fixed-budget solids separately from open boundaries and large assemblies. The CAD kernel handles exact intersections/trimming; Table2 reconstruction95.2% and generation72.20% use different populations. Current author demo configuration uses48×32 latents,8 decoder heads,use_softplus=false and sample/400-step sampling; retain the paper’s12-head default and bbox-softplus description by version. Compare the author demo and paper configurations by version, including their decoder heads, latent dimensions and bbox parameterization.


## BrickNet: Graph-Backed Generative Brick Assembly

Peter Kulits; Cordelia Schmid

Author version arxiv2604.22984v1, 2026-04-24; the official CVF index establishes CVPR2026 membership. Scientific fields describe this author version; the exact formal publication date is unspecified.

[Paper](https://arxiv.org/abs/2604.22984) · [PDF](https://arxiv.org/pdf/2604.22984v1) · [Code](https://github.com/kulits/BrickNet) · [Dataset](https://kulits.github.io/BrickNet/)

**Method:** Annotate LDraw parts with five connector families: stud,hinge,axle,ball and fixed. An edge specifies connector positions,flip,rotation/slide parameters and a local SE(3) transform. Sample a spanning tree; each action adds a part and connects it to the existing structure, reconstructing global6DoF poses through a build program. Quantize rotations to1 degree and slides to1 LDU;1 LDU is approximately0.4 mm. Connectivity parameters reduce the precision burden of accumulating absolute poses, with collision checks separate.

**Experimental protocol:** Fine-tune Qwen3 instruct0.6B/1.7B/4B/8B/14B using next-token cross-entropy and4096-token contexts. Training paths have at most100 parts, sampled proportional to the square root of source part count, with collisions filtered at path sampling. Optimizer,batch,steps,GPUs and total training time are unspecified in the read body. Unconditional evaluation draws2^16=65536 sequences/model,100 parts each,temperature1 and suppressed EOS. Separate ancestral sampling from nucleus sampling with top-k20/top-p0.95. Caption SFT is followed by512 test prompts; unparsable sequences are regenerated, requiring separate retry accounting.

**Data and split units:** Human-designed internet LDraw structures provide320808 samples,9743 part variants and40549969 placed instances. BrickNet-PT includes SFT training samples, so these sets overlap. SFT contains67185 samples,6457 part types and1774387 instances,each4–100 parts with zero whole-structure collisions;8-view renders receive Gemini2.5 captions. Hold out512 evaluation samples from single-object source files. Source/design-family cross-split duplicate lists are unspecified. Samples,source files,part types and instances are separate units. Dataset access uses the author request form; source,LDraw parts and dataset licenses apply separately.

**Metrics:** Report connectivity and collision as mean successful placement-prefix lengths and survival curves, distinct from complete100-action success. Caption Pinv is the invalid-placement fraction. VQAScore with Qwen2.5-VL7B,PE and SigLIP2 measure rendered image/text similarity. SFT similarity uses parseable/regenerated samples, requiring separate retry rates and raw success. Compare perplexity within a fixed representation; graph and pose PPL retain separate scales.

**Results and ablations:** For8B nucleus sampling,graph/pose connectivity is97.0/44.9 actions and collision validity18.7/20.1;14B gives96.9/49.9 and19.1/22.4, preserving the connectivity/collision tradeoff. On512 caption prompts,8B Pinv/VQAScore/PE/SigLIP2 is0.233/0.608/0.284/0.647;14B is0.231/0.602/0.283/0.625 and BrickGPT0.063/0.050/0.157/0.052. Keep part-vocabulary and task-complexity differences explicit.14B PT/PT+SFT/SFT-only PPL is1.300/1.266/1.298; interpret PPL and perceptual endpoints separately.

**Conditions and limitations:** Useful for studying connectivity priors, language sequences and collision constraints. The paper insets meshes by0.25 LDU(0.1 mm) before triangle collision checks. The author2026-10-01 release changes to convex decomposition/Bullet penetration with1 LDU overlap allowance and directs original-number comparisons to v0.1.0. Retain both geometric operators and versions; the current API differs from the paper checker. The authors provide a generation script and a data-request route. Report512-prompt retry policy,parse success and actual generation cost together. Unrestricted part libraries,finite inventory,physical forces and closed-loop assembly need separate experiments.


## Sculpt4D: Generating 4D Shapes via Sparse-Attention Diffusion Transformers

Minghao Yin; Wenbo Hu; Jiale Xu; Ying Shan; Kai Han

Author arxiv2604.21592v1 HTML, 2026-04-23; title and authors match the body front matter. Conference identity follows the author-project record; the exact formal publication date is unspecified.

[Paper](https://arxiv.org/html/2604.21592v1) · [Code](https://github.com/TencentARC/Sculpt4D)

**Method:** Extend the Hunyuan3D 2.1 vector-set VAE and 3D DiT to video-conditioned 4D meshes. Training samples preserve rest-mesh face indices and barycentric coordinates, propagate through original shared-topology meshes, then project onto per-frame watertight surfaces. Reuse first-frame FPS query indices across time. Share epsilon in VAE reparameterization so latent changes follow per-frame mu/sigma. Each 4D block applies spatial self-attention, image cross-attention and temporal attention. All frames attend to a first-frame anchor; other frame pairs use distance-dependent strides [1,1,2,4,8,16] and permit block pairs with u mod s = v mod s, preserving v = u correspondence. Sparsify connections while retaining the complete token sequence.

**Experimental protocol:** The paper uses 21 4D-DiT layers, hidden width 2048, 16 heads, 4096 spatial tokens with 64 channels per frame and blocks of 128 tokens. The last 6 layers use 8-expert MoE with top-2 routing. DINOv2 takes 518×518 inputs. Train for 24K iterations, batch 32, 16 frames per sequence and 4096 FPS loss queries, for approximately 3 days on 8 GPUs with 96GB each. Separate static-model pretraining from adaptation training. The selected setup incompletely specifies optimizer, learning rate and full sampling settings. Current inference source defaults to 50 steps, CFG 5.0, bf16 and shared initial noise alpha 1.0. Keep README defaults of 8 frames/20000 steps separate from the paper’s 16 frames/24K iterations.

**Data and split units:** Train on 13k 4D animated objects filtered from Objaverse; hold out 50 4D models. Render 24 views at 512×512 per temporal frame. Sample 124928 uniform and 124928 sharp-feature points on the rest pose, then propagate and project them. A sequence-wide bounding box sets a common center and scale, with paper coordinates in [-1,1]^3. Count objects, animations, frames, views and points separately. Exact asset IDs, animation-family deduplication across splits and full split ratios are incompletely specified. DAVIS supports qualitative real-video generalization. A separate texture pipeline uses global registration/local ARAP and first-frame texture propagation. Check Objaverse and source-asset licenses per asset.

**Metrics:** Evaluate geometry using CD, F-Score and voxel IoU after ShapeGen4D-protocol pose registration. Gaussian outputs from L4GM/GVFD have missing IoU entries, so compare their shared endpoints. Match F-Score thresholds, point counts and asset aggregation. Preserve Table1 main comparisons and Table2 ablations as distinct series. PFLOPs measure computation; distinguish temporal-attention layers from the complete network. Video LPIPS/CLIP/FVD and sequence latency are separate endpoints. Budget texture ARAP post-processing separately from geometry-only generation.

**Results and ablations:** Main-table CD/IoU/F-Score is 0.1052/0.3381/0.3137, versus Hunyuan3D 0.1220/0.3125/0.2820 and V2M4 0.1268/0.3071/0.2909. The separate ablation gives full attention 0.0958/0.3466/0.3402 at 425.7 PFLOPs and sparse attention 0.0972/0.3451/0.3383 at 186.3 PFLOPs, preserving quality/computation tradeoffs. Removing consistent sampling or shared noise gives CD 0.1128/0.1051. At 16 frames, sparse/full ratios are 43.8% for the whole network and 35.2% for temporal attention; whole-network ratios at 8/32 frames are 68.6%/26.8%. Appendix LPIPS/CLIP/FVD/time is sparse 0.098/0.916/483.1/7 minutes versus full 0.094/0.919/477.8/16 minutes; align inference hardware and timing scope separately.

**Conditions and limitations:** Useful for video-conditioned geometric generation, latent consistency and sparse-attention studies. Input videos already observe motion; evaluate matching visible dynamics separately from generating new force-conditioned trajectories. Rest-pose training mappings assume shared original topology; generated per-frame SDF meshes and texture alignment have their own topology conditions. Extending 16-frame training to 64 frames changes appendix CD 0.102→0.114 and F-Score 0.315→0.310. The paper’s 56% computation saving refers to the 16-frame whole-network FLOPs ratio. Report wall time, memory, VAE encoding/decoding and texture post-processing separately. The authors provide actual inference code; Minghao Yin is a distinct complete name.


## NeuROK: Generative 4D Neural Object Kinematics

Chen Geng; Guangzhao He; Yue Gao; Yunzhi Zhang; Shangzhe Wu; Jiajun Wu

Author arxiv2605.30347v1 HTML, 2026-05-28; title and authors match the body front matter. Conference identity follows the author-project record; the exact formal publication date is unspecified.

[Paper](https://arxiv.org/html/2605.30347v1)

**Method:** Given a static mesh and conditions such as forces or initial velocities, learn an instance-specific kinematic state space and solve Euler–Lagrange dynamics in latent coordinates. Jointly train a conditional-VAE prior encoder, deformation posterior encoder and decoder with deformation L2 reconstruction plus KL, using lambda 0.01. Predict the prior mean from K tokens with identity covariance. Query-point/latent attention predicts deformations, and neighboring sampled deformations drive mesh vertices. Active Subspace reduction retains directions sensitive to the output deformation norm. Decoder Jacobians define the pullback metric G = JᵀJ; dynamics retain Christoffel velocity terms and potential gradients.

**Experimental protocol:** Sample two shared-topology meshes from each training object sequence: the first is the condition and their deformation supplies supervision. Use dual-quaternion deformation parameters. Optimize initial latent position and velocity against position/velocity boundary conditions, then integrate numerically. Lambda 0.01 is explicit; the selected main HTML leaves token count, hidden width, latent/reduced dimensions, optimizer, batch, steps, GPUs and total training time unspecified. Generation evaluation uses 8 objects and 105 users. User preferences, individual-trajectory visual quality and inverse-kinematics reconstruction have distinct populations.

**Data and split units:** Curate training examples from existing 4D object resources, PartNet-Mobility-related instances and physical simulation. The main text delegates complete scale, source composition and split details to separate material; leave scale, split IDs and object/animation/frame counts unspecified. Inverse kinematics uses the PartNet-Mobility test dataset with an object and a target pose of that same object. Generation comparisons use 8 objects and 105 study participants. A variant trained only on PartNet-Mobility categories illustrates unseen-category generalization separately from the jointly trained model. Real scans require object segmentation/post-processing; count example scenes and independent test objects separately. Verify access and licenses against original resources.

**Metrics:** Inverse-kinematics Table1 reports Chamfer(L1), Chamfer(L2) and IoU after optimizing latent coordinates against a target pose. Evaluate these separately from open-condition trajectory generation. Table2 action-alignment/realism percentages are choice shares among five methods. VBench AQ/DD/IQ and WorldScore CLIP/MM assess visuals and motion. Increasing MM reflects motion magnitude; measure physical error and energy residuals independently. Fig8 analyzes approximately conserved energy in illustrated trajectories. Record duration, numerical step size, contact/collision conditions and external work with each trajectory.

**Results and ablations:** Inverse-kinematics L1/L2/IoU is 0.028/0.028/0.764, versus KPD 0.067/0.067/0.570. Removing model reduction, data augmentation or dual quaternions gives IoU 0.711/0.724/0.728. The 8-object/105-user generation study reports alignment 81.43% and realism 83.33%; AQ 0.483, DD 0.750, IQ 51.100, CLIP 0.761 and MM 2.343. AnimateAnyMesh gives preference shares 5.83%/6.67%, AQ 0.450/DD 0.625/IQ 48.370/CLIP 0.730/MM 0.889. Preserve each preference denominator and separate inverse-kinematics ablations from generation visual results.

**Conditions and limitations:** Useful for comparing learned deformation priors, reduced coordinates and conditional-dynamics interfaces. The target is a plausible trajectory compatible with one admissible physical configuration. Materials, joints, damping and exact real trajectories remain ambiguous from a single static shape. Dynamic geometric training sequences and simulation sources are separate from the absence of physical/action labels. Mesh sequences retain fixed topology F. Evaluate contact, collisions, material identification and real-task success independently. Interpret energy conservation under the chosen potential and numerical-solver conditions, accounting for external work or dissipation in driven experiments. The author project supplies the paper and interaction descriptions; website-template source and research-model implementation are separate resources.


## 3D-Fixer: Coarse-to-Fine In-place Completion for 3D Scenes from a Single Image

Ze-Xin Yin; Liu Liu; Xinjie Wang; Wei Sui; Zhizhong Su; Jian Yang; Jin Xie

Author arxiv2604.04406v2, 2026-11-26, 17 pages; authors follow the actual first-page byline. Also checked the 11-page CVF accepted body at pages12753–12763; preserve metrics separately from the author revision.

[Paper](https://arxiv.org/abs/2604.04406) · [PDF](https://arxiv.org/pdf/2604.04406v2) · [Code](https://github.com/HorizonRobotics/3D-Fixer)

**Method:** Use monocular geometry and instance masks to extract fragmented point clouds in scene coordinates, then complete each object in place. A trainable scene-conditioning branch adapts TRELLIS priors using partial geometry, depth-ratio embeddings and global MoGe features. GAFP projects image features onto voxels to ground appearance. The coarse stage predicts a full boundary inside a cube with side length 4 times the maximum visible-AABB side. The fine stage generates geometry within the predicted boundary; a third texturer adds appearance. ORFA aligns layer features from an occluded-input student with a frozen clean-view teacher using the same noise level and noised latent.

**Experimental protocol:** Each module has 12 layers. A VAE compresses visible 64³ voxels into a 16³ grid with 8 channels; SLAT stores 8-dimensional features on sparse 64³ coordinates. Mix estimated depth from MoGe v2/VGGT/DepthAnything v2/Depth Pro with GT using uniform alpha in [0,1], setting alpha to 1 at inference. Integrated v2 implementation details report 32 RTX5090 GPUs and batch 128: rotated-object prior adaptation uses 150K/450K steps for the first/second stages, plus 80K mesh/GS decoder adaptation with lr 1e-5. Coarse/Fine modules each receive 100K object-pretraining steps and 80K scene steps; texture receives 90K scene steps, using AdamW lr 5e-5 and alignment weights 0.1/0.5/0.5. Count the repeated training sentence once. Inference uses CFG 5 and 25 sampling steps. Track stage wall times and original TRELLIS pretraining separately.

**Data and split units:** ARSG-110K builds scenes from Objaverse, 3D-FUTURE, HSSD and ABO assets: 180K+ assets, 1K+ HDR maps, 5K+ materials and 110K+ scenes with 5–20 assets/30 camera views each, yielding 3M+ images. Each view includes camera intrinsics/extrinsics, instance masks, meshes and scene-space poses. Count scenes, placed instances, unique assets and rendered images separately. A new test set uses Toys4K assets in 100 scenes. Other tests use MIDI, Gen3DSR and a 15-scene/view ScanNet subset with approximate MetaScenes GT. Verify asset IDs, asset-family deduplication and source licenses; audit 3D-FUTURE reuse separately from scene-level splitting.

**Metrics:** Separate scene/object CD and FS from bbox IoU; the FS threshold is 0.1. The current MIDI evaluator computes bbox IoU in original coordinates, then independently normalizes predicted and GT objects per axis to [-0.95,0.95] for object CD/FS. CD sums the two mean squared nearest-neighbor distances. Scene metrics aggregate original scene coordinates. Shape-normalization contracts and layout errors are distinct endpoints. The code samples 20480 points per object. Missing outputs, small masks and failed files affect actual denominators; distinguish pooled-object and mean-scene aggregation. Timing accepts only values between 5 and 100 seconds, so report complete costs and failure rates separately.

**Results and ablations:** The read v2 MIDI CD-S/FS-S/CD-O/FS-O/bbox IoU is 0.042/78.67/0.060/67.46/0.492, versus MIDI 0.080/50.19/0.103/53.58/0.518, preserving geometry/bbox-IoU tradeoffs. Model network timing is 30 seconds on RTX5090. The actual CVF version reports 0.069/78.67/0.032/94.39/0.492. The November author notice describes object-normalization correction; also preserve the observed scene-CD difference by version. On the 100-scene test, model CD-S/FS-S is 0.159/68.82, CD-O/FS-O is 0.197/57.85 and IoU is 0.519; MIDI has lower CD-O 0.179. In the 12-layer ablation with alignment loss disabled, C2F changes scene CD 0.276→0.266, object CD 0.271→0.329 and FS 52.28→50.28. Adding alignment to C2F improves object CD to 0.283. Interpret each endpoint separately.

**Conditions and limitations:** Useful for studying visible-geometry anchors, occluded-boundary completion and shape/layout separation. In-place generation depends on upstream depth, masks and scale. The 4-times-visible-bound cube defines a generation range; track hidden-extent overflow and cropping errors. Quantitative comparisons on the new test set retain the 5 most visible instances per scene; qualitative images use all instance masks, defining separate populations. Original-coordinate bbox IoU and independent per-axis-normalized object CD/FS answer layout and local-shape questions. Measure aspect ratio, position, absolute scale, collisions and support independently. Compare CVF accepted and Nov26 author-revised values by version.


## Omni-3DEdit: Generalized Versatile 3D Editing in One-Pass

Liyi Chen; Pengfei Wang; Guowen Zhang; Zhiyuan Ma; Lei Zhang

Author arxiv2603.17841v1, 2026-03-18, 18 pages; authors follow the actual first-page byline.

[Paper](https://arxiv.org/abs/2603.17841) · [PDF](https://arxiv.org/pdf/2603.17841v1) · [Code](https://github.com/mt-cly/Omni3DEdit)

**Method:** Given source multi-view images and an editing instruction, estimate relative camera poses with VGGT and edit a reference view with Qwen-Image. SEVA-based OmniNet generates the edited views. Concatenate source, reference and noisy-target latents in sequence space, using role indicators -1/1/0 and Plücker camera embeddings. Geometry LoRA encodes source geometric context; guidance LoRA encodes reference-edit signals. They exchange information through shared multi-view attention. Compute reconstruction targets only for target latents. AnySplat can reconstruct 3DGS from edited views; assess multi-view generation and downstream 3D reconstruction separately.

**Experimental protocol:** Normalize same-scene camera coordinates to [-2,2]. The paper uses N=10 source views, LoRA rank 8, 576×576 images, 4000 iterations, batch 32, 16 NVIDIA H20 GPUs and 50 multi-view denoising steps. AdamW uses constant lr 1e-4, Eps-weighted MSE and SNR shift 2.4. Integrated settings add wd 0.01, eps 1e-8, betas 0.9/0.999, UCG 0.2 and CFG 1.2. Current remove.yaml is a separate release configuration with base_lr 1e-5, max_steps 100000, CFG 3.0, 50 steps and demo JSON data. Align task/checkpoint versions. A single pass means one editing pipeline with multiple denoising calls. Time 2D reference editing, pose estimation, AnySplat and optional post-optimization separately.

**Data and split units:** Sample 20 views per scene from CO3Dv2, DL3DV and WildRGB-D to construct paired edited images. Addition counts are 15K/7K/6K, removal 15K/6K/6K and appearance 13K/5K/5K, summing to approximately 78K paired images. Count scene groups, independent assets, deduplication and split IDs separately. Addition training reverses removal pairs, so preserve shared-source families across tasks. Removal/appearance use per-view editing, SEVA consistency refinement after 20% light noise, and VLM quality filtering. The 360-USID removal test has 7 scenes: 3 indoor/4 outdoor. Addition samples 1 scene per CO3Dv2 validation object; complex editing uses separate manually curated cases.

**Metrics:** Removal PSNR/LPIPS is measured inside object masks. Distinguish model input conditions from evaluation masks and center crops. Addition evaluates reference-conditioned novel-view synthesis. CLIP text-image/directional scores and Gemini evaluate complex editing; Gemini assigns 1–5 scores combining instruction faithfulness, view consistency and visual quality. Quality filtering and Gemini evaluation share a model family, motivating independent geometry/human endpoints. The selected text presents appearance editing qualitatively. Measure view quality, unedited-region changes, reconstructed 3DGS geometry, layout and collisions separately.

**Results and ablations:** Removal average PSNR/LPIPS is 17.722/0.395 versus Aurafusion360 17.661/0.388, retaining the PSNR/LPIPS tradeoff. Addition gives PSNR 20.67, LPIPS 0.278 and CLIP-T 0.277 versus MVInpainter 19.20/0.344/0.271. Complex editing gives CLIP-T/I 0.286, CLIP-Dir 0.170, Gemini 4.0 and approximately 2 minutes, versus Nano-banana 0.281/0.165/3.8. Keep these results separate from competitors’ iterative 3D-optimization budgets. Ablation SSIM/PSNR/LPIPS is full 0.925/17.72/0.395, indicator removal 0.917/15.20/0.545 and pose removal 0.903/14.54/0.565. Compare role/camera contributions within the same task.

**Conditions and limitations:** Useful for studying view-role separation, reference-signal propagation and generative 3D-editing pipelines. The core network outputs edited images; AnySplat supplies explicit 3D reconstruction. Evaluate geometry preservation, topology changes and physical feasibility after reconstruction. Training addition reverses removal pairs. When a test reference already depicts the target object, group NVS scores separately from free text-conditioned object creation. Current code has distinct add/remove/appearance checkpoints; assess unified and task-specific versions separately. Report pose-estimation errors, reference-editor quality, crops and actual deployment budgets together.


## TouchDream: 3D Object Completion through Imagined Touch

Yuanbo Wang; Xining Wang; Zhaoxuan Zhang; Changlong Wang; Qianchen Xia; Xiaopeng Wei; Xin Yang

CVPR2026 actual CVF body,10 pages at8901–8910; authors follow its first-page byline.

[Paper](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)

**Method:** TouchDream starts with a partial point cloud and the pretrained LSTNet from SymmCompletion to obtain a coarse complete shape. It samples 50 candidate directions on a surrounding sphere and intersects rays with the convex hull to obtain valid touch poses. During training, tactile images rendered from GT meshes are encoded into one-dimensional latents and decoded into fixed-connectivity triangular charts with 25 vertices, with learned rotations/translations aligning charts to the surface. At inference, conditional diffusion predicts clean tactile latents from coarse geometry and poses; decoded charts are merged and sampled into 256 touch points. Cross/self-attention and point-shuffle upsampling refine the point cloud. Imagined touch supplies a learned surface prior; GT tactile images provide training supervision.

**Experimental protocol:** Training uses at most 7 tactile-image/point-cloud pairs per object. The tactile latent stage runs 500 epochs with Adam lr1e-5; latent diffusion runs 500 epochs with Adam lr2e-4; refinement runs 420 epochs with AdamW lr2e-4. Training uses 1 RTX4090 and batch16. Objects are downscaled by 3.1 for tactile collection and restored afterward. Valid touch counts depend on geometry, separate from the 50 candidate directions. The selected body reports 6.7 hours for the complete evaluation of 1200 PCN shapes. This is an aggregate evaluation budget; per-object measured latency, diffusion steps and stage-specific times require separate reporting.

**Data and split units:** The full PCN benchmark contains 30,974 models in 8 categories. ShapeNet55 has approximately 55,000 models in 55 categories; the ShapeNet34 protocol separates 34 seen and 21 unseen categories. KITTI transfer evaluates a model trained on ShapeNetCar using real sparse LiDAR. Keep models, categories, tactile training pairs per object, candidate poses, valid charts and sampled points as separate units. GT meshes render tactile supervision during training; inference uses generated tactile conditions. Match coarse LSTNet completion, input sparsity, category splits and initial shapes. Exact split IDs, asset-family deduplication, licenses and KITTI sample counts require source-specific verification.

**Metrics:** PCN reports L1 Chamfer Distance×10³ and F1@1%; ShapeNet reports L2 Chamfer Distance×10³. Preserve each distance definition. KITTI reports FD and MMD together: FD measures input fidelity and MMD adds a completion endpoint. GT skeleton and GT touch use additional geometry information; generated touch uses the coarse-shape prior. Group these conditions by training and inference information. Pose perturbation ablations retain rotation/translation magnitudes, augmentation settings and CD so robustness gains remain tied to the tested input condition.

**Results and ablations:** PCN average CD/F1 is 6.05/0.87 versus SymmCompletion 6.28/0.85 and PointSea 6.35/0.86. Boat CD5.53 versus SymmCompletion5.49 and car7.16 versus PCDreamer6.89 retain category tradeoffs. ShapeNet55/34-seen/21-unseen CD is 0.65/0.59/0.66 versus SymmCompletion 0.69/0.60/0.97. KITTI FD/MMD is 1.43/0.71 versus SymmCompletion2.54/1.72 and PoinTr0.0/8.21, exposing input-fidelity/completion tradeoffs. Table4 generated-touch/GT-skeleton/GT-touch CD is 6.05/6.04/5.93; Table5 symmetry/touch/combined is 6.28/6.05/6.02. At maximum rotation/translation perturbations 0.02/0.01, augmentation changes CD6.183→6.087; the clean-input result is 6.053→6.060.

**Conditions and limitations:** Useful for comparing local surface priors, global symmetry priors and their combination. Coarse completion determines candidate touch locations and conditions, motivating joint evaluation of initialization errors, concavities, valid touch counts, surface accuracy and cost. Present GT-skeleton/GT-touch reference conditions separately from generated touch. The aggregate 6.7 hours/1200 shapes converts to approximately 20.1 seconds/shape amortized; measure single-forward latency separately. Preserve the evaluation-device wording separately from the training paragraph’s RTX4090. The actual CVF body has 10 pages at8901–8910. Catalogue dates use conference year2026; first-submission and formal publication month/day fields remain empty.


## ShapeGen4D: Towards High Quality 4D Shape Generation from Videos

Jiraphon Yenphraphai; Ashkan Mirzaei; Jianqi Chen; Jiaxu Zou; Sergey Tulyakov; Raymond A. Yeh; Peter Wonka; Chaoyang Wang

Author arxiv2510.06208v1,2025-10-07,17 pages; scientific fields follow this version.

[Paper](https://arxiv.org/abs/2510.06208) · [PDF](https://arxiv.org/pdf/2510.06208v1)

**Method:** ShapeGen4D builds on Step1X-3D/3DShape2VecSet 3D latent VAE and pretrained 3D DiT. First-frame FPS queries follow the original animated mesh deformation into later frames, aligning latents with persistent physical surface regions. Surface points and normals provide encoding supervision; TSDF decoding and marching cubes produce meshes frame by frame. Frozen single-frame DiT blocks gain zero-initialized spatiotemporal attention over all shape/image hidden states and frame-index 1D RoPE, training only the added layers. Training and inference replicate the same Gaussian diffusion noise across frames and shift denoising-time allocation. Textured output additionally uses global pose registration, pairwise mesh registration and first-frame texture propagation.

**Experimental protocol:** Training uses 14k Objaverse animated assets with root rigid motion removed. Queries follow the original animated mesh; watertight meshes supply geometric encoding supervision. Sequence-wide unit-bbox normalization, fixed-view random-azimuth rendering and RGBA foreground rescaling define the input preparation. Training uses16 frames,1024 latents/frame and approximately32k surface points/frame, batch64 across16 A100 GPUs, lr5e-5 and25k iterations over approximately2 days. Separate this incremental training budget from base3D-model pretraining, mesh extraction and registration/texturing. Main results use16 frames; architectural ablations use8 frames.

**Data and split units:** Training units are14k animated assets, frames, surface points and latent queries. Geometry evaluation uses53 held-out Objaverse animated samples; rendering evaluation uses20 Consistent4D videos spanning synthetic and real inputs. Exact train/validation IDs, source-family deduplication, licenses and overlap between evaluation populations require source-level verification. Watertight surfaces supervise VAE geometry, while original animated meshes track cross-frame queries. Match16 frames, cameras, input videos, base models, registration and texturing for comparisons.

**Metrics:** Geometry tables report CD, IoU and F-score after GT registration. First-frame azimuth/scale/translation search with truncated CD and ICP estimates a global similarity transform, applies it across frames and adds per-frame translations. Measure raw pose error separately from these registered endpoints. IoU uses a128³ occupancy grid. Gaussian baselines converted to surface points report CD/F and leave IoU empty. Rendering uses LPIPS, CLIP, FVD and DreamSim; input/target-view alignment affects comparisons. Interpret16-frame main tables and8-frame ablations separately.

**Results and ablations:** The16-frame CD/IoU/F result is0.1220/0.3276/0.2934 versus independent Step1X0.1356/0.3033/0.2617, shared-noise Step1X0.1368/0.3149/0.2817 and V2M4 0.1233/0.3023/0.2814. L4GM CD/F is0.1576/0.1932. Rendering on20 videos gives LPIPS/CLIP/FVD/DreamSim0.1359/0.9009/796/0.0966 versus L4GM0.0988/0.9397/302/0.0487, preserving geometry/rendering tradeoffs. The8-frame full ablation is0.1096/0.3346/0.3190; removing aligned queries gives0.1348/0.3230/0.3002, shared noise0.1186/0.3137/0.2962, image states0.1196/0.3332/0.3084 and time shift0.1374/0.3087/0.2861;1D temporal attention gives0.2118/0.1503/0.1462.

**Conditions and limitations:** Useful for video-conditioned4D meshes, surface correspondence and temporal-attention design. Stratify motion amplitude, global rotation, occlusion, topology changes and local jitter. Accept geometry generation separately from registered topology used for texture propagation. With base model and training data fixed, aligned queries, shared noise and all-token attention ablations isolate their contributions. The read version is arxiv v1 dated2025-10-07; the author project confirms ICLR2026 identity. Keep conference year and first-preprint month separate, retaining the author-version provenance of scientific values.


## Helix4D: Complex 4D Mesh Generation

Jiraphon Yenphraphai; Jianqi Chen; Jian Wang; Gordon Qian; Sergey Tulyakov; Rameen Abdal; Raymond A. Yeh; Peter Wonka; Chaoyang Wang

arxiv2605.26109v1 HTML, 2026-05-25; authors follow the HTML body byline.

[Paper](https://arxiv.org/abs/2605.26109) · [HTML](https://arxiv.org/html/2605.26109v1)

**Method:** Helix4D extends Trellis2 O-Voxel, Sparse Compression VAE and three flow stages for sparse structure, geometry and material to video-conditioned mesh sequences. O-Voxel stores local geometry, connectivity and material, supporting open surfaces, thin structures and interiors. Tokens exchange information through local temporal windows and a global first-frame anchor. Training uses a GT first-frame latent with flow loss on later frames; sampling uses a clean first frame generated by frozen Trellis2. Parameter-free4D RoPE reallocates low-frequency spatial bands to time with spatial/time shares0.75/0.25, preserving attention width. Compare this design separately from temporal phases stacked onto spatial RoPE.

**Experimental protocol:** Training curates approximately55k animated objects from TexVerse-1K, samples16 frames/animation and converts each to1024³ O-Voxel. Union-of-frame bounding boxes normalize the sequence to[-0.5,0.5]. Each animation has16 random-camera views at1024×1024. Each of three stages jointly generates16 frames and fine-tunes self-attention only, using batch32 on32 A100 GPUs for20K iterations with AdamW lr2e-5. The body reports window size5 plus the first-frame anchor; verify exact window boundaries against implementation. Budget base Trellis2 training and first-frame generation separately. Sampling NFE, stage-specific seconds and training wall time are unspecified in the selected text.

**Data and split units:** Helix4DBench contains52 videos: public Trellis2 example still images animated into16 frames by Wan2.2 with rembg background removal, covering morphing, emerging objects, shattering, transparency and volumetric phenomena. It provides video references; GT geometry comes separately from ActionBench and32 held-out TexVerse objects. Distinguish training objects, rendered cameras, generated videos, frames and geometry-test assets. The integrated appendix lists TexVerse test asset paths. Source-specific asset-family deduplication, video-generator family dependence and licenses require version-specific verification.

**Metrics:** Helix4DBench reports CLIP, normal-render CLIP-N, ULIP-2, Uni3D, DreamSim, FVD and pairwise human preference. These measure image/semantic alignment and video distributions; evaluate geometry error separately where GT exists. ULIP-2/Uni3D use10K surface points and rendering azimuths are0/90/180/270 degrees. CD-3D uses per-frame ICP; CD-4D fixes the first-frame ICP transform across later frames. Mesh4D comparisons uniformly sample6 frames from16. Group texture-dependent endpoints by available baseline outputs.

**Results and ablations:** Helix4DBench CLIP/CLIP-N/ULIP-2/Uni3D/DreamSim/FVD is0.8723/0.7569/0.4600/0.4063/0.2593/950; pairwise preference against ShapeGen4D is67.9%. ActionBench CD-3D/CD-4D is0.051/0.093 versus ActionMesh0.053/0.081, retaining per-frame shape versus fixed-transform sequence tradeoffs. TexVerse gives0.045/0.097 versus ActionMesh0.056/0.111. Second-stage full/removed-first-frame/removed4D-rotary/removed-proposed-attention CD-3D is0.0464/0.0488/0.0478/0.0467. The separate attention-pattern table gives full-attention/ours CD-4D0.1009/0.0970 and normalized wall time2.3/1.0; spatial attention takes0.4 with CD-4D0.1011.

**Conditions and limitations:** Useful for topology-changing mesh sequences, open/interior surfaces and dynamic materials. Match first-frame asset sources and state output contracts for per-frame connectivity, vertex correspondence and texture generation when comparing fixed-mesh deformation. Possible holes, transparent-material color shifts and high-frequency temporal jitter motivate separate closure, material and correspondence endpoints. The author homepage confirms NeurIPS2026 acceptance; scientific fields follow the2026-05-25 arxiv v1 HTML body. Verify formal proceedings month/day and formal-body equivalence separately.


## Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation

Tianhang Cheng; Shenlong Wang

arxiv2612.01125v1 HTML, 2026-12-01; authors follow the HTML body byline.

[Paper](https://arxiv.org/abs/2612.01125) · [HTML](https://arxiv.org/html/2612.01125v1) · [Code](https://github.com/Tianhang-Cheng/Anchor4D/blob/e1667e249da7a30fae88633e8bf9bf4b2d92da87/pipeline.py)

**Method:** Anchor4D adds mesh edge-length shortest-path distance to attention logits and selects surface anchors with component-aware FPS. Connected components use negative geodesic distance with a learned bandwidth; cross-component pairs use Euclidean distance with a learned penalty. The motion VAE encoder/decoder share a reference mesh, compressing motion into512 anchors×32 channels and blending local affine motions into per-vertex trajectories. A video-conditioned flow transformer reads frozen Wan2.2 features, camera projections and AllTracker correlations with4 Euler steps. The first step uses video; later steps use tracker feedback projected from current trajectories. Output preserves the input topology and vertex correspondence.

**Experimental protocol:** VAE training uses a preceding reference plus16 target frames,8 encoder layers and8 decoder layers with bias in the last4;140K steps on4 GPUs, AdamW wd0.01 and lr5e-5 followed by2e-5. Generator windows contain16 frames(reference+15 targets),512 tokens,24 layers and142M parameters; training uses106K steps/batch512/lr1e-4 with the last4K tracker stage/batch128. Inference uses4 Euler steps and one sample/clip. Chained windows use the last predicted mesh and recompute anchors. Timing uses1 RTX PRO6000 Blackwell96GB and includes mesh preprocessing, all windows and video features, excluding model loading. Budget upstream video completion and first-frame reconstruction separately.

**Data and split units:** VAE training has204,228 clips; generator training has1,166,478 16-frame windows. Asset-ID hashing defines splits, excluding evaluation assets/cross-source copies, Articraft families, DeformingThings4D characters and Anchor4D-Syn families/shared objects. These are author-reported controls; independent deduplication audit is separate. Reconstruction uses464 clips and video-to-4D uses500 clips from8 paper-listed sources;92 clips form the expensive-optimization subset.4DCodeBench and ARCTIC are training-external sources. Default inputs include the GT-preprocessed frame-0 mesh and64-frame clips,48 for ARCTIC. ARCTIC additionally provides VACE-completed video, GT amodal masks and a part-split template.

**Metrics:** The VAE reports EPE, Last, EPE-Max, Normal, Edge, CD-L1 and novel-view IoU; generation adds EPE-2D and Accel. Position errors use10^-2 of the GT frame-0 bounding-box longest edge, Normal uses degrees, EPE-2D pixels and IoU percent, with equal clip weights. Group fixed frame-0 mesh, oracle GT reset every16 frames and image-to-3D initialization protocols separately. Gaussian methods leave correspondence-based EPE undefined. Preserve version provenance for current released/reproduced checkpoints and paper HTML tables.

**Results and ablations:** The paper HTML500-clip main table gives EPE/CD/IoU/time5.00/2.19/76.4/4.4 seconds versus fine-tuned R-DMesh8.39/3.92/70.0/9.1 seconds. VAE mean EPE is0.405 versus0.452 and CD-L1 is0.285 versus0.342; Last0.659 versus0.594 and Deform EPE0.519 versus AAM0.472 retain endpoint tradeoffs. Geodesic/Euclidean/no-bias VAE EPE is0.405/0.803/0.860 and generation EPE5.00/5.61/5.59. Component-aware sampling reduces clips lacking anchor coverage from174 to16 among464 clips, with VAE EPE0.439→0.405. Removing the tracker changes EPE5.00→5.45 and EPE-2D9.3→10.7, while Edge4.58→4.30. Current released repository EPE/CD/IoU5.01/2.20/76.3 and VAE Last/CD0.661/0.286 are separate from paper rows.

**Conditions and limitations:** Useful for fixed-topology mesh motion, local cross-talk, correspondence and compression. Measure CTE for surface-neighbor, spatially close and cross-component point pairs, alongside mean/worst vertex errors, edge changes and long-sequence drift. Fixed topology preserves existing connectivity and UV along trajectories; emerging/splitting topology is a separate task. Initial reconstruction fusion, video completion and camera errors propagate downstream. The current repository reproduction schedule flow110K+corr5K differs from paper106K/last4K. Author reproduction results and this static reading remain separate.

## MatSpray: author implementation configuration

[MatSpray: Fusing 2D Material World Knowledge on 3D Geometry](https://github.com/cgtuebingen/MatSpray)

The author training loop randomly selects a view from the training-camera stack and raises the spherical-harmonic degree every 1000 iterations. Deferred rendering uses a sample_num fallback of 32, a samples_per_batch cap of 8 and max_pixels_per_pass=32768. Match sample count, pixel chunking and active configuration for runtime/memory comparisons. The author instructions use SVD DiffusionRenderer for basecolor, normal, metallic and roughness supervision,with a 20-frame, 20-step, 512×512 example; report preprocessing and subsequent 3D material-optimization budgets separately. Root LICENSE.md provides Gaussian-Splatting research/evaluation terms with license and attribution retention for source redistribution; external renderers, SDKs and models retain their own terms.

## Author versions and implementation configuration

### DuetCrafter

Version record: [v1](https://arxiv.org/abs/2612.06105v1), first submitted on 2026-12-03, lists Zihao Zhang fourth; [v2](https://arxiv.org/abs/2612.06105v2), revised on 2026-12-07, lists Zihao Wang fourth. Both versions have 17 pages and retain the full title and the order of the other five byline names. The current catalogue and read-version fields follow the v2 firstpage, with the v1 byline retained in version history; mechanisms, data units and results retain their source-version provenance.

Full v1 byline: Jiarui Liu; Weiyu Li; Xiao Chen; Zihao Zhang; Jiazheng Liu; Ping Tan

Full v2 byline: Jiarui Liu; Weiyu Li; Xiao Chen; Zihao Wang; Jiazheng Liu; Ping Tan

### GIFSplat

[Code](https://github.com/terencepp/GIFSplat/tree/86009c8095cf20391dc3292f56671665fc391899)

At author commit 86009c8095cf20391dc3292f56671665fc391899, GIFSplatCfg defaults to enabled=False, policy=nearest_pair_midpoint, num_views=2 and seed=0. The encoder requires refinement.enabled=True, voxelize=False and gs_prune=False for the prior branch; it seeds the prior generator and samples prior cameras according to num_views. Match camera policy, prior-view count, random seed and refinement configuration when comparing prior branches, and report this budget separately from input-observation views. Author-owned files retain CC-BY-NC-4.0, AnySplat-derived files retain MIT attribution, and imported DPT, VGGT, DiFiX and models retain their own terms.

## First submission and observation-feature configuration

### OMGTex

The [arXiv v1 submission record](https://arxiv.org/abs/2605.25778) gives first submission on 2026-05-25; the CVPR proceedings month is 2026-06. The full title and four byline names match the reviewed CVF firstpage; first submission, proceedings month and read version are recorded separately. Material reconstruction, editing and training-target analyses continue to refer to the formal CVF paper, with the 25-step author infer.py example treated as an implementation configuration for comparison.

### GIFSplat

[Code](https://github.com/terencepp/GIFSplat/blob/86009c8095cf20391dc3292f56671665fc391899/src/model/encoder/heads/observation_features.py)

At commit 86009c8095cf20391dc3292f56671665fc391899, ObservationFeatures uses a ResNet18 pyramid with three returned stages of 64, 64 and 128 channels. pretrained=True selects ResNet18_Weights.DEFAULT; inputs are cast to float and normalized with mean=[0.485,0.456,0.406] and std=[0.229,0.224,0.225]. Parameters are frozen, train() keeps evaluation mode, and forward uses no_grad. Match weights, normalization and feature stages when comparing observation residuals, with the shared encoder interface for input/current-render features treated as a controlled condition.

## GIFSplat: state updates, diagnostics and gradient paths

[Code](https://github.com/terencepp/GIFSplat/blob/86009c8095cf20391dc3292f56671665fc391899/src/model/encoder/anysplat.py)

At commit 86009c8095cf20391dc3292f56671665fc391899, the encoder splits latent blocks into 3 position, 3 log-scale, 4 raw-quaternion and 1 opacity-logit entries plus SH coefficients. Position and scale decode relative to the fixed initializer; quaternions are normalized with an initializer-rotation fallback near zero norm, and the valid mask defines the update population. Source delta_mean_norm converts position increments with scene scale, delta_scale_norm measures log-scale increments, and delta_opacity_norm measures logit increments. For physical-scale and transparency comparisons, measure decoded scale changes and sigmoid-alpha differences separately, with angular distance for rotation.

Observed features are cached once; per-step rendering/residual evidence uses detached Gaussians and no_grad, while head and output Gaussian states are passed separately. detach_prev_iter applies to latent, and recurrent state continues through next_state. Report fixed-evidence computation, latent truncation, state propagation and actual external loss-render calls separately for training-budget comparisons. The paper lists position/scale/color/opacity residuals, while the selected implementation also exposes quaternion channels; organize ablations by paper/run/source version and rotation settings, preserving the source conditions of the original PSNR/SSIM/LPIPS results.

## ELITE: author implementation and adaptation configuration

[ELITE: Efficient Gaussian Head Avatar from a Monocular Video via Learned Initialization and Test-time Generative Adaptation](https://github.com/kaist-ami/ELITE)

The author personalize.sh runs real-frame adaptation, 100 random-expression renders, DIFIX enhancement and joint real+synthetic adaptation. Observed personalize.py defaults are num_real_frames=64 and n_steps=21/51 for stage1/2; the shell sets eval_last_n_frames=64. Report these CLI parameters separately from the paper protocol of 3 real supervision frames and 600 held-out frames, accounting for trainer inner loops, batch and actual identity/frame splits when comparing optimization budgets. The script selects 802×550 when the first image height>600 and 512×512 otherwise. Root license declares Apache-2.0; FLAME, VHAP and models retain their own terms.

## ELITE: pinned frame splits and update budgets

[Code](https://github.com/kaist-ami/ELITE/blob/58a7a71dc3e922f589f87882de46154594da0bc3/src/dataloader/finetune_dataloader.py)

At commit 58a7a71dc3e922f589f87882de46154594da0bc3, the n_steps argument is passed to train_model(epochs), which traverses the training dataset with a range starting at 0; stage1/2 defaults are 21/51 passes. Record optimizer updates as passes multiplied by the actual train_data_loader batch count. Report prior-YAML num_id=334 and batch_size=32 separately from the personalization loader CLI train_batch_size default 8; stage2 num_synth_frames defaults to 64.

The selected loader uses fids[start_frame:-K] for training candidates and fids[-K-1:-1] for evaluation. With K>0, enough frames and endpoint-inclusive real-frame linspace sampling of at least two samples, the last training candidate and first evaluation index are both T-K-1. List identity, real/synthetic frame IDs and their intersection for the fixed release, then compare boundary treatment and metrics; record the actual paper 3-real/600-evaluation run version and configuration separately. This boundary analysis concerns the selected source slices; original paper results retain their source provenance.

## ELITE: initialization provenance, adaptation scope and metric handling

[Author release](https://github.com/kaist-ami/ELITE/tree/58a7a71dc3e922f589f87882de46154594da0bc3)

The pinned author README declares a tested environment of Ubuntu24.04, RTX A6000 (48GB), CUDA11.8, Python3.10 and gcc11/g++11; requirements list PyTorch2.0.1, torchvision0.15.2 and schedulefree1.2.7. Record author environment declarations, actual installed versions and measured hardware separately for reproduction comparisons; external FLAME, VHAP, rasterizer and model resources retain their own entry points and terms.

The personalization trainer freezes encoder parameters and uses AdamWScheduleFree to optimize the decoder at actual prior-configuration lr multiplied by 0.05. Both adaptation stages receive ELITE_CKPT in the shell; the first-stage output st1_final separately feeds random-expression rendering. Compare adaptation routes with both stage-initialization checkpoints and the provenance of generated supervision identified.

For validation, this trainer passes predicted RGB multiplied by predicted alpha and target RGB multiplied by target mask to PSNR; SSIM receives the raw predicted and target RGB. The outer loop averages returned validation-batch metrics with equal batch weights. Align mask handling, batch partitioning and metric-function internal reductions when comparing results, listing paper-reported values and pinned implementation calls with their respective protocols.

## CRAG: part, object and point metric reductions

[Code](https://github.com/ai4ce/CRAG/blob/dab3f2ed832cecc48aad236f3bb933cf93dd3b6c/source/utils/evaluation.py)

At commit dab3f2ed832cecc48aad236f3bb933cf93dd3b6c, evaluation.py calls bidirectional Chamfer per part with point_reduction=mean, batch_reduction=None and the true part point counts as both length arguments. Part outputs are compared strictly below the default thre=0.01, then part indicators are averaged equally within each object; shape Chamfer separately combines all transformed part points of an object and supplies its point count. The function returns per-object PA and shape-Chamfer vectors. Compare PA with the Chamfer norm, coordinate normalization, threshold, part-size distribution and object/part/point reduction levels specified, recording dataset aggregation at the caller separately.

## MatLat: flow targets and timestep grouping

[Code](https://github.com/KAIST-Visual-AI-Group/MatLat/blob/a0ce5d359bb58cad503099d109955b1c88dbab05/mcgen/matdiff/training/flow.py)

At commit a0ce5d359bb58cad503099d109955b1c88dbab05, the flow helper converts predictions to x_sigma−sigma×v_pred in the precondition_outputs branch, targeting clean model_input; the velocity branch targets noise−model_input. Weighted MSE computes weighted elementwise squared differences in float32, averages nonbatch dimensions per sample, then averages samples. Compare losses with sigma provenance, output representation and weighting configuration specified.

The training entry samples u_group over geometry.groups and expands time indices to the branch/view layout with geometry.repeat_groups; noise uses torch.randn_like(model_input). Compare multiview consistency with timestep grouping and noise-tensor construction recorded separately, retaining the version provenance of actual configurations and group mapping.

## MajutsuCity: building, contour and GeoJSON counting units

[Code](https://github.com/LongHZ140516/MajutsuCity/blob/8cd8c9847f901f087f16e7993c869e1077bad5f5/utils/buildings_extract.py)

At commit 8cd8c9847f901f087f16e7993c869e1077bad5f5, buildings_extract.py labels connected components with connectivity=2, retains external contours and fits rotated rectangles with minAreaRect, while storing each component mean of height_map in ObjectInfo.height. The returned object_num counts components before filtering, while objects_info contains objects passing contour filtering; report both counting levels when comparing building counts.

GeoJSON export uses IMAGE_PIXEL coordinates and decimals=2 by default. Each object passing size and center-validity checks produces two features, a Polygon rectangle and a Point centroid, with properties id, label, cx, cy, w, h, angle and feat_type. Compare layout geometry with retained-object counts, feature counts and area differences between rotated rectangles and original contours, specifying pixel-to-physical scale mapping and downstream height-field provenance.

## NI-Tex: batch supervision branches and multiview noise levels

[Code](https://github.com/SII-Hui/NI-Tex/blob/20b699911a8afbf22fa44a9f2ca52d3f7a3a9e83/hunyuanpaintpbr/unet/model.py)

At commit 20b699911a8afbf22fa44a9f2ca52d3f7a3a9e83, the training entry sets mr_training from a Boolean itemwise search for image_prompt in ref_image_paths[0] and uses one branch for the whole batch. Under v_prediction, mr_training=True sums albedo MSE and MR MSE; False uses 2×albedo MSE, with compute_loss calling F.mse_loss. Compare material supervision with the path-container/dataloader mapping, batch source composition and branch weights specified.

Training samples one timestep for each of B samples and repeats it over PBR and generated-view dimensions; noise uses torch.randn_like on gen_latents flattened as B×PBR×view. Compare multiview PBR consistency with timestep sharing, noise-tensor construction and the actual training-configuration version recorded separately.

## BrepGaussian: edge-support intervals and endpoint tolerances

[Code](https://github.com/yjx2851/BrepGaussian/blob/7e8619d9cd4f435b932d334f511560adf4a1aba7/BRep/surface_fitting_pipeline.py)

At commit 7e8619d9cd4f435b932d334f511560adf4a1aba7, the intersection-clipping helper selects edge support with distance_thresh=0.02. For lines, points strictly below the perpendicular-distance threshold are projected to obtain t_min/t_max, forming one segment interval; for circles, both plane distance and radial residual must fall strictly below the threshold, retaining the support count and circle record. Compare boundary quality with edge-point density, coordinate normalization, interval span and circular-arc coverage reported together.

The endpoint-snapping helper defaults to dist_tol=0.01 and endpoint_tol=0.02. When the closest-point gap of two lines is at most dist_tol and their parameters lie in the expanded intervals, their midpoint becomes a candidate node. Nodes merge incrementally within the radius while updating cluster means, then endpoints snap to the nearest cluster center within tolerance. The run_pipeline caller uses 0.5×line_radius when that local variable exists, otherwise0.005, and takes the maximum with0.003 to set dist_tol, with endpoint_tol=0.02. Compare topological connections with caller values, coordinate scale and candidate order fixed, reporting geometric residuals, node merging and closure separately.

## CADWorld: metric aggregation, reward and diagnostics

[Code](https://github.com/Zdong104/CADWORLD/tree/5e9529ff984b5426a5c194b94a09dc84cbe7fa7a/blob/5e9529ff984b5426a5c194b94a09dc84cbe7fa7a/adapters/cadworld/src/cadworld/task-template/tests/verifier.py)

At commit 5e9529ff984b5426a5c194b94a09dc84cbe7fa7a, the Harbor verifier uses default conj=and for a list of metrics: a missing result file or an exact metric score of0 returns0; other cases take the arithmetic mean of metric scores. With conj=or, an exact score of1 returns1; other cases take the maximum. Compare task-success rates with each metric range, conj, aggregate reward and the paper success rule specified, checking continuous and binary scoring conventions individually.

The caller scores an agent FAIL termination and evaluation exceptions as0, saves reward first, then runs staged diagnostics in a subprocess with a timeout. Compare failure types with the final engineering artifact, metric details, reward and diagnostic fields retained together, reporting task outcomes and diagnostic coverage separately.

## GeoStyle: Poisson response and local-edit measurements

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html)

Equation3 yields a linear-sensitivity comparison for local editing. Fix the mesh, area weights W and anchor conditions; after eliminating fixed vertices, let G be the discrete gradient for free vertices. For an invertible constrained system H=GᵀWG, a Jacobian increment ΔJ produces the free-vertex response ΔX=H⁻¹GᵀWΔJ. In-region Jacobian updates reach vertices through this recovery operator, with spatial influence jointly determined by connectivity, weights and constraints.

Compare part editing with this system fixed, reporting in-region deformation, outside-region vertex-displacement RMS and maximum, anchors for each connected component, face flips and self-intersections. Record gradient-selection support and output geometric response separately. This derived comparison guides measurement design; record the author implementation anchor configuration for the version used.

## BiMotion: fitting rank conditions and time calibration

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html)

The regularized fit in Equations3–4 yields an explicit condition: for μ>0, H=BᵀB+μLᵀL is positive definite when ker(B)∩ker(L)={0}. Compare short-sequence fitting with sample times, clamped knots, control count, μ, Cholesky residual and reprojection error specified, checking the sampling-matrix rank condition in the actual setting.

For the same16 decoded controls P, output resampling changes B in C=BP; refitting P is a separate operation. Map the chosen spline interval to τ∈[0,1] and define elapsed physical time s=Dτ. Velocity is C′(τ)/D and acceleration is C″(τ)/D². Compare trajectory, velocity, acceleration and contact measures at a common duration D and frame-sampling rate, recording retiming to a new duration separately from denser sampling of the original trajectory. This is a duration-calibrated comparison derivation.

## Gen3R: paper objectives and pinned training branches

[Code](https://github.com/JaceyHuang/Gen3R/blob/1df25b63a8de618a0568924dc2e6dfb43e925039/train_geo_adapter_pl.py)

Paper Equation6 writes token reconstruction as a squared error. At commit 1df25b63a8de618a0568924dc2e6dfb43e925039, the training entry applies SmoothL1 with beta=0.15 to image tokens; camera tokens are spatially averaged before SmoothL1 with beta=0.1. Camera/depth/point helpers enter with weights10/2/1, alongside image/camera cosine-similarity terms. Compare adapter objectives with token reductions, helper definitions and outer recon/similarity weights fixed.

The align_kl_loss_weight>0 branch computes posterior.kl(wan_posterior), forms the adaptive-helper weight×0.1 inside no_grad, then multiplies by align_kl_loss_weight and the KL term. The other branch calls posterior.kl() with the original helper weight. Compare KL ablations with target posterior, branch switches, weight construction and checkpoint/experiment configuration specified, reporting paper settings and corresponding release versions as separate profiles.

## VRSketch2Shape: normalization coordinates and F thresholds

[Code](https://github.com/chenyizi086/VRSketch2Shape/blob/bd6af992427a0c3d0dabad58b2b65aa9fab5cbde/infer.py)

At commit bd6af992427a0c3d0dabad58b2b65aa9fab5cbde, infer.py centers the predicted and reference sampled clouds separately and divides each by its own maximum axis half-extent; F-score uses the strict nearest-Euclidean-distance test d<0.04. For a scale analysis, choose a common center c, maximum full box extent M>0 and diagonal D, and define comparison coordinates x_d=(x-c)/D and x_b=2(x-c)/M. Then x_b=2(D/M)x_d: a threshold0.02 in x_d maps to0.04(D/M) in x_b, with1≤D/M≤√3. This is a conditional comparison derivation using a unit diagonal; the paper describes translation/scale alignment of predicted and reference box diagonals.

Use the same sampled points in two controls: a common GT transform and independently normalized clouds. Record centers, M, D, sample counts, distance power, strict/inclusive thresholds and F-score smoothing constants. Independent transforms absorb each cloud’s global translation and isotropic scale; a common GT transform retains these errors. The pinned index-position encoding uses base1000 and paper Equation4 uses base10000; include this setting, checkpoint and evaluation-dependency versions in the comparison conditions.

## ShapeR: distance moments, scale and thresholds

[Code](https://github.com/facebookresearch/ShapeR/blob/d4402f55dc698104c69aaa7b5dc5e2c8e03bacd6/evaluation/eval.py)

At commit d4402f55dc698104c69aaa7b5dc5e2c8e03bacd6, evaluation/eval.py multiplies both meshes by s=2max(bounds), averages nearest Euclidean distances within each direction and then gives the two directions equal weight; displayed CD receives a further factor100. F-score uses d≤τ, with τ=1/144+10(2−1/144)/999=3869/143856≈0.026894950506. In coordinates before that scaling, its effective threshold is τ/s. If a comparison protocol defines “1%” as0.01 times an input-coordinate reference length L, threshold agreement requires max(bounds)·L=τ/0.02, together with the actual meanings of bounds and L.

For a nearest-distance population r assigning half the total weight to each direction, define CD1=E[r] and CD2=E[r²]. Then CD2=CD1²+Var(r); a common scale s multiplies these quantities by s and s², respectively. This moment identity states the distance-distribution conditions needed for a power comparison, while the display factor100 is a separate table-presentation setting. With meshes, sampled points and directional weights fixed, record the distance mean/second moment, normalization scale, threshold inclusion and F-score denominator smoothing1e-5, then map these to the paper’s normalized-space Chamfer ℓ2 and F1@1% conventions.

## Gen3R: pinned source license and components

[Code license](https://github.com/JaceyHuang/Gen3R/blob/1df25b63a8de618a0568924dc2e6dfb43e925039/LICENSE)

At author commit1df25b63a8de618a0568924dc2e6dfb43e925039, the root LICENSE is MIT, with copyright2025 Jiaxin Huang. The geometry adapter and Wan Transformer files retain Alibaba Wan copyright, and train_dit.py retains a HuggingFace Apache2.0 notice; preserve notices according to each file’s provenance. Resource entry points cover the selected adapter, Transformer, pipeline and training entries; configure VGGT/Wan, full loss helpers, training scripts, data loading and checkpoints by their component/version scopes.

## MeshMosaic: root license and component entries

[Code license](https://github.com/Xrvitd/MeshMosaic/blob/389367bdbe936fd938bfef15e0c2432ce25a6d20/LICENSE)

At author commit389367bdbe936fd938bfef15e0c2432ce25a6d20, the root LICENSE contains GNU AGPL version3 text; section13 describes remote network interaction by modified versions and corresponding source. Two lit_gpt model files separately identify MIT-origin RoPE provenance; PartField/LICENSE and miche/LICENSE are independent component entry points. Record selected model/sampling entries, training/preprocessing release scope, and PartField/checkpoint access conditions separately, preserving the project root license and component notices.

## None-to-All: pinned source and renderer version

[Code license](https://github.com/ranrhuang/NAS3R/blob/6cf00624e780db977f50ca25a258ae9f24067518/LICENSE)

At author commit6cf00624e780db977f50ca25a258ae9f24067518, the root LICENSE is MIT, with copyright2026 Ranran Huang. The selected scope comprises the encoder, Gaussian decoder, model wrapper and YAML; the pinned tree points the diff-gaussian-rasterization submodule to6d189ef451e4b7cda2f42b1c4de1c82f7623087f. Manage the renderer, VGGT/MASt3R, experiment configurations and pretrained models through their respective component entry points, preserving random/pretrained initialization and known/unknown-intrinsics setting distinctions.

## LaviGen: pinned source license and component entries

[Code license](https://github.com/fenghora/LaviGen/blob/b96c0890fbb118e1d561a47cd98c682c08fde619/LICENSE)

At author commit b96c0890fbb118e1d561a47cd98c682c08fde619, the root LICENSE contains the full Apache License version2.0 text (January2004); retain the license copy, file provenance and accompanying notices. The selected scope includes the layout Transformer, pipeline, two-stage training systems and Stage2 YAML; the Transformer header identifies adaptation from HuggingFace diffusers QwenImage. Configure TRELLIS, Qwen2.5-VL, Self-Forcing and LayoutVLM through their component/checkpoint entry points, distinguishing the Stage1 base model, Stage2 starting point and teacher/fake-score versions.

## ActionBench: paired samples and tracked-point units

The author-linked [ActionBench card](https://huggingface.co/datasets/facebook/actionbench) defines128 paired video/animated-point-cloud evaluation samples:16 RGBA frames with alpha and100000 tracked surface points per frame, each with6 xyz/normal channels. It uses normalized[-1,1]^3 coordinates and Blender cameras, X_cam=X@R^T+T looking along-Z, with predictions/references organized by object uid. Access follows the [FAIR Noncommercial Research License](https://huggingface.co/datasets/facebook/actionbench/blob/main/LICENSE.txt) and its incorporated acceptable-use policy;2025-08-18 dates the v1 license text.

## Photo3D-MV: paper and release object counts

The author-linked [Photo3D-MV release card](https://huggingface.co/datasets/LaPetitRose/Photo3D-MV) lists10268 objects,52 tar parts and an approximate256GB README size; the platform separately displays274GB total file size. Preserve both display fields alongside the paper/project’s10K objects,373categories and four views per object. Per-ID directories contain realistic.png, rgb_grid.png, slat.npz, mesh.obj, meta.json and normal/position files; TRELLIS.1 decodes slat. Compare matched object IDs, cameras, geometry and re-edited-image versions, retaining separate source terms for generators/APIs, input assets and models.

## LATTICE: stage resources and submission-date fields

The [author project](https://lattice3d.github.io/) organizes coarse structure and detailed geometry as two stages, using a generator such as Hunyuan3D-2 for the former and LATTICE for the latter. Its model browser showcases Hunyuan3D2.5-generated assets; the paper’s LATTICE-Bench(R) reconstruction evaluation retains its own object membership and protocol. Compare coarse inputs, VoxSet/query settings, detail decoding and full-pipeline costs separately. The [arXiv v1 submission history](https://arxiv.org/abs/2512.03052v1) reports2025-11-24 03:22:19 UTC as the submission timestamp; first-public and formal CVPR read-version dates have separate fields.

## NaTex: common-image geometry and albedo display conditions

The [author project](https://natex-ldm.github.io/) uses a common input image and geometry for its occlusion, alignment and coherence illustrations. Its performance display groups commercial systems using their own geometry separately from other methods sharing Hunyuan3D2.5 geometry, with albedo-only rendering throughout. Compare textures under a common mesh, input image and rendering setup, then report own-geometry systems with their full input conditions. Material, five-step refinement and segmentation/part-texturing cases retain their input/task labels; interpret quantitative results under the MaterialMVP evaluation protocol.

## ArtLLM: source license, model card and module entries

The author [source-root license](https://github.com/AuthorityWang/ArtLLM/blob/main/LICENSE) contains the full MIT text with copyright2026 Penghao Wang; the author-linked [model card](https://huggingface.co/AuWang/ArtLLM) separately labels MIT. Organize resources into layout/articulation prediction, XPart part geometry and URDF conversion, recording input meshes, token templates and axis-codebook versions. SpatialLM, XPart, pretrained models and source data retain their component-specific terms; README environment instructions are author configuration records.

## Seed3D2.0: technical-report and service-release records

The [author technical-report page](https://seed.bytedance.com/en/public_papers/seed3d-2-0-advancing-high-fidelity-simulation-ready-3d-content-generation) dates the arXiv publication record2026-04-22; the [service-release announcement](https://seed.bytedance.com/en/blog/seed3d-2-0-released-higher-precision-and-greater-usability) is dated2026-04-23. Its announced access path is Volcano Ark Experience Center login, then Vision Model,3D Generation and Doubao-Seed3D-2.0. Record paper versions, release announcements and service access separately. Service access, pricing and output-asset conditions follow their applicable terms; evaluation comparisons also record service versions, inputs, rendering and budgets.

## SAM3D-Part: interactive source and component terms

The [author Code](https://github.com/Jiahao620/sam3d-part) provides click selection, occupancy/pose prediction, coarse SLat geometry and optional TRELLIS.2 refinement. Record the demo Stage1 configuration of25steps and SLat configuration of12steps, with refinement time and memory measured separately. The [root license](https://github.com/Jiahao620/sam3d-part/blob/main/LICENSE) scopes MIT to original author files; the [component notice](https://github.com/Jiahao620/sam3d-part/blob/main/NOTICE.md) maps SAM-derived components, the TRELLIS series and Hunyuan ShapeVAE to their respective terms. Comparisons record paper versions, demo versions and enabled refinement branches.

## Hunyuan3D-Buffalo: paper and project resource announcement

The [author project](https://tencent-hunyuan.github.io/Hunyuan3D-Buffalo1.0/) organizes understanding, text generation, instruction editing and part extraction into four interfaces. The [author release record](https://github.com/Tencent-Hunyuan/Hunyuan3D-Buffalo1.0) dates the paper/project-page announcement2026-08-05; the catalogue records this resource announcement separately from first submission and the readv3date. Generation/editing comparisons record instructions, source meshes, evaluation samples and inference budgets, and use the author resource entries corresponding to each version.

## CADWorld: run groups and trajectory units

The [author project](https://cad-world.github.io/) separates the 2026-09 paper and 2026-10 extended runs; its summary reports 14 agents and a best success rate of 41.5%. The read paper retains its 7-agent setting and GPT success rate of 17.5%. Group comparisons by model, harness, tasks, permissions, environment and budget. Fixed-source trajectory recording maps one predict call to one ATIF step, counting each executed-list item in action_count. Retained responses, actions, observations and provider usage connect model calls, execution actions and token budgets.

## DuetCrafter: part-tool and assembly resource versions

[DuetCrafter v2](https://arxiv.org/abs/2612.06105v2) connects part generation and assembly through shared whole-to-part views. Resource comparisons record versions and enabled conditions for neural generators, procedural tools, contact-region rigid alignment and ARAP deformation. Pair the source image, part collection, contact regions and final mesh to inspect part replacement, local editing and assembly outcomes. Preserve authorship with each paper/method version and track resource releases through separate author records.

## PixWorld: camera and export resource contracts

The [author inference guide](https://github.com/SensenGao/PixWorld/blob/main/infer/README.md) pairs checkpoints with adjacent configs and specifies camera inputs for text, image and reconstruction modes. Its 16 cameras use real-first quaternions, width-normalized fx/cx and height-normalized fy/cy; the first pose is aligned to identity and translations are rescaled. PLY exports retain unactivated parameters: viewers apply exp to scale and sigmoid to opacity, with a default top-opacity cap of 2M points. Quality/resource comparisons retain the full Gaussian field, exported point count and the 81-frame display-video configuration resampled from 16 cameras.

## LucidLyra: downstream resource interfaces

The [author project](https://research.nvidia.com/labs/sil/projects/lucidlyra/) connects semantic, instance and geometry outputs to three resource workflows. Simulation uses extracted meshes for collision geometry and Gaussian rendering for appearance. Editing uses OmniPaint and a subsequent LucidLyra decoding pass to complete exposed backgrounds. Asset extraction uses 6 segmented views for Pixal3D, followed by PARTICULATE for moving parts and articulation. Comparisons record teacher preprocessing, decoder, collision meshes, completion models and asset-tool versions separately, evaluating geometry and identity preservation at each interface.

## Anchor4D: window and vertex interfaces

The [fixed-version pipeline](https://github.com/Tianhang-Cheng/Anchor4D/blob/e1667e249da7a30fae88633e8bf9bf4b2d92da87/pipeline.py) advances through 16-frame windows at a 15-frame stride, aligning the tail window to T-16. Each window references an existing predicted mesh, and tail predictions overwrite their covered interval. Long-sequence checks retain window starts, seeds and overlaps. Use the imported mesh and vertex indices as the topology baseline, retaining weld options and original-to-canonical vertex mappings; intentionally separated benchmark vertices use the author no-weld condition. Cameras use OpenGL axes, horizontal FOV and square RGBA frames. Record video generation, mesh import and animation decoding resources and errors separately.

## SphericalDreamer: staged resources and component terms

The [author implementation](https://github.com/AntoineSchnepf/SphericalDreamer) exposes panorama generation, layered depth, pair alignment, harmonic blending, world-geometry adjustment and rendering stages; num_dreams controls scene expansion. Resource comparisons record the LayerPano3D environment, 360monodepth, Gaussian rasterizer, checkpoints and Open3D/Blender rendering configurations separately. The [root declaration](https://github.com/AntoineSchnepf/SphericalDreamer/blob/master/LICENSE) specifies CC BY 4.0 with copyright2026 Antoine Schnepf and Karim Kassab. Preserve attribution, source and modification notices with resource versions; third-party components follow their respective terms.

## HIVE-3D: code, model and component terms

The [author model card](https://github.com/xbdff/HIVE-3D-Code/blob/main/MODEL_CARD.md) assigns CC BY-NC 4.0 to the denoiser, latent projector and accompanying configs; the [source-root terms](https://github.com/xbdff/HIVE-3D-Code/blob/main/LICENSE) apply PolyForm Noncommercial 1.0.0 to original contributions. The [component notice](https://github.com/xbdff/HIVE-3D-Code/blob/main/THIRD_PARTY_NOTICES.md) maps TRELLIS, HYPIR, Gaussian Splatting and helpers by path. Resource comparisons fix the TRELLIS environment, HIVE additions, flat-root inputs and HYPIR switch, recording code, checkpoint and example-asset terms separately.

## CG-MLLM: checkpoint and release versions

The [author release record](https://github.com/dreaming-huang/CG-MLLM) separates v0.1 multi-task and specialized 4B image-to-3D checkpoints using Qwen3-VL-2B and Qwen3-VL-4B respectively. Example inputs use transparent backgrounds with border_ratio 0.45 and white backgrounds with border_ratio 0.15. Fix checkpoint, backbone, background and border preprocessing for comparisons. Record BAGEL image VAE, Hunyuan ShapeVAE and PointBERT task interfaces and component terms separately, preserving training-code, inference and specialized-checkpoint release dates independently.

## SceneTok: compression, prior and dependency resources

The [author implementation](https://github.com/mohammadasim98/scenetok) separates SceneTok compression/decoding, the SceneGen scene prior and their checkpoints. Fix the VA-VAE, VideoDCAE or Wan VAE version, recording input views, anchor poses, scene tokens and rendered views with their respective budgets. The [root license](https://github.com/mohammadasim98/scenetok/blob/master/LICENSE) is MIT with copyright2026 Mohammad Asim. Track the FVD submodule, pretrained models and data through their own versioned sources and terms. Preserve repository, SceneTok and SceneGen resource-release dates separately.

## 3DEditFormer: metric output and cache protocol

The [image-metric script](https://github.com/LVLab-SMU/3DEditFormer/blob/main/calculate_metric_2d.py) rebuilds object records in its PSNR-writing branch; the [surface-metric script](https://github.com/LVLab-SMU/3DEditFormer/blob/main/calculate_metric_3d.py) reads the same eval_metric.json and adds geometry fields. Use separate output directories for each checkpoint/input-mesh version, running image metrics before surface metrics. Preserve JSON snapshots, sample IDs and valid-view counts, fixing wo_mixamo filtering and Full/mask-available subsets. This links edited outputs, metric caches and evaluation populations.

## DreamCS: geometric-reward and evaluation resources

Resource comparisons for [DreamCS](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html) separate mesh/text encoding, RewardCS scoring, DMTet/mesh adaptation, SDS optimization and evaluation. Fix pretrained sources, meshing versions, reward-call frequency and optimization budgets for each group; group original assets, prompts and SDS trajectories when checking train/test overlap. GA is trained with another RewardCS configuration, so present it alongside separate MiniCPM-o, human-rating and Janus endpoints. Retain each endpoint’s prompt population and judge units to trace changes introduced by geometric rewards.

## Stroke3D: projection evaluation and release-data contracts

The [author module guide](https://github.com/Whalesong-zrs/Stroke3D/blob/master/SkDiff/README.md) separates skeleton inference from historical training components. The [Chamfer implementation](https://github.com/Whalesong-zrs/Stroke3D/blob/master/SkDiff/scripts/eval_chamfer.py) independently minimizes J2J, J2B and B2B over three projection candidates; its saved pred_path follows J2J. Report single-projection and per-metric best-of-three results with their selected candidates, fixing the output-UUID/test-manifest mapping. The [SKA-DPO format](https://github.com/Whalesong-zrs/Stroke3D/blob/master/SKDream_DPO/docs/DATA_FORMAT.md) contains four winner, four loser and four skeleton-condition images per ID, plus a caption and camera bundle. Historical releases treat pair_scores as optional; retain margins and sampling attempts with available records. Label the TextuRig release’s6633 captioned GLB/skeleton pairs separately from the paper’s approximately6800 training samples. The [component notice](https://github.com/Whalesong-zrs/Stroke3D/blob/master/SKDream_DPO/THIRD_PARTY.md) tracks upstream model, reconstruction and rendering sources and terms.

## ScenDi: generation stages and resource versions

The [ScenDi author project](https://xdimlab.github.io/ScenDi_website/) organizes voxel inputs, Gaussian fields, camera-rendered sequences and video refinement as separate interfaces. Fix the depth estimator, voxel/VQ-VAE, scene diffusion, pretrained video backbone and camera trajectories; retain both coarse fields and refined videos. Split data by original trajectories and overlapping spatial blocks, evaluating native geometry, refined pixels, distant regions and revisit consistency separately. Record the observed-image support of I2V references. The project website uses CC BY-SA4.0; research implementations, pretrained models and data retain their corresponding versions and terms.

## 3DrawAgent: experience libraries and branch budgets

The [experience-learning entry](https://github.com/Qi-CVLab/3DrawAgent/blob/main/train.py) connects candidate generation, scoring, contrastive extraction and external experience JSON. Branch defaults are1 epoch,5 candidates per prompt, at most2 new experiences per update and a100-item library. The [inference entry](https://github.com/Qi-CVLab/3DrawAgent/blob/main/infer.py) requests1 candidate per prompt with an optional library; report invalid outputs as format failures. Both entries default to max_tokens=6000; the paper’s output limit is32768. Preserve command overrides, API model versions, library snapshots and all attempts, separating experience-construction budgets from first-output validity, quality and cost. The [root license](https://github.com/Qi-CVLab/3DrawAgent/blob/main/LICENSE) is Apache-2.0; track diffvg and API models through their respective sources and terms.

## LumiTex: channel and rendering-asset versions

The [author pipeline guide](https://github.com/LumiTexPBR/LumiTex/blob/main/data_pipeline/README.md) groups assets by UID and describes6 camera angles,2 HDR environments and288 PNGs per object, including RGBA, Normal, Depth, CCM and material passes. Material packing is R=1.0, G=roughness and B=metallic. Record this release configuration separately from the paper’s30-view,3-environment training setup. Track source assets, passes, illumination and train/test membership by UID to check channel interpretation and duplicates. The [author repository](https://github.com/LumiTexPBR/LumiTex) declares Apache-2.0 and separates FLUX and Hunyuan-renderer conditions; fix the corresponding basecolor, MR, LVSM and checkpoint configurations for comparisons.

## FlashWorld: offload, quantization and export configurations

The [author resource guide](https://github.com/imlixinyang/FlashWorld) recommends the CLI with uncompressed Gaussian parameters for baseline comparisons. Its A800 configuration table gives8.5 seconds/51GB by default,16.6 seconds/30GB with offload_t5,20 seconds/24GB with added transformer offloading, and10 minutes/9GB with T5 plus VAE offloading. Record inputs, output resolution and hardware for each configuration. The [quantization module](https://github.com/imlixinyang/FlashWorld/blob/main/quant.py) provides E4M3FN per-tensor scaling, replaces Linear layers whose names contain blocks and selects native FP8 or dequantized linear paths by GPU capability. Record module activation, dtype, offload combinations and export formats, retaining original Gaussian fields and rendered outputs.

## BrepARG: matched vocabularies and validity denominators

The [author configuration](https://github.com/123qiang06/BrepARG/blob/main/config.json) sets DeepCAD/ABC VQ codebooks to4096/8192, bbox quantization to2048 and the face-index budget to50. The [repository guide](https://github.com/123qiang06/BrepARG) lists corresponding AR vocabularies of6198/7222. Preserve AR, VQ and dataset variants as a matched set. Let A denote all attempts, G successful generations and W watertight models; report G/A, W/G and W/A together. The author’s Valid formula connects these populations. Record stopping rules, requested attempts, successful saves, timeouts and STEP-write failures, fixing CAD-kernel and serialization versions for comparisons.

## HiFi-BRep: release evaluation and data populations

The [release-evaluation guide](https://github.com/1nnoh/HiFi-BRep/blob/main/docs/EVALUATION.md) requests4096 samples per variant with batch32, base seed42 plus batch index, FP32 and400-step DDIM at eta=0.2. Valid uses all requested samples, including reconstruction failures and out-of-range face counts. The released DeepCAD score combines equal-sized4-30 and7-30 groups; the ABC release checkpoint is separately trained and reported by version. Enable STEP serialization for every sample to report Compilability, preserving run_config, per-sample records and summary. The [data guide](https://github.com/1nnoh/HiFi-BRep/blob/main/docs/DATA.md) lists ABC train/validation/test counts186148/10341/10343 and DeepCAD counts83612/6709/0; retain the paper’s DeepCAD training count83611 separately. Select training data by manifest paths and record checkpoint states, batching and protocol fingerprints for population comparisons.

## BrickNet: models, paths and collider versions

The [author data guide](https://github.com/kulits/BrickNet/blob/master/DATA.md) lists253623/67185/512 graph models and32572697/5912934/45516 sampled paths for pt/sft/val. Count models, paths and captions separately. SFT has5 captions per model and val has1; join captions to paths through source model IDs. The guide declares model-disjoint splits; preserve original model IDs and design-family mappings for split comparisons. PT uses8092423 deduplicated sequences packed into6400 tokens; SFT uses2816-token packing with loss on path tokens. Configure the DATA guide’s0.25 LDU inset meshes separately from the1 LDU overlap allowance in the [2026-10-01 convex-collider release](https://github.com/kulits/BrickNet). The [root license](https://github.com/kulits/BrickNet/blob/master/LICENSE) is MIT, copyright2026 Peter Kulits; manage LDraw assets, collision meshes, data and models through their respective sources and terms.

## Sculpt4D: frame windows, splits and usage terms

The [8-frame configuration](https://github.com/TencentARC/Sculpt4D/blob/main/configs/4d_config_8.yaml) and [16-frame configuration](https://github.com/TencentARC/Sculpt4D/blob/main/configs/4d_config_16.yaml) both specify20000 training steps; retain the paper’s24000-step protocol by version. Each configuration lists40960 uniform points and40960 sharp-edge points. Both train_data_list and val_data_list use the template value merged_dataset. Supply explicit object-ID lists for each split and preserve source-object, animation and design-family mappings. The [author guide](https://github.com/TencentARC/Sculpt4D) separates32-frame preprocessing and24 views per frame from the model’s8/16-frame input windows. Fix filename ordering, frame windows, checkpoints and noise-injection locations for comparisons. The [Tencent license](https://github.com/TencentARC/Sculpt4D/blob/main/LICENSE.txt) restricts publicly provided inference code, parameters and weights to academic purposes and requires copyright and permission notices. Review training components and upstream models under their respective terms.

## NeuROK: physical conditions and interaction budgets

The [author project](https://chen-geng.com/neurok/) separates static shape, initial physical conditions, latent trajectories and framewise deformations. Preserve initial position/velocity, external forces and boundary conditions, potential energy, integration step size and trajectory duration, connecting latent coordinates to meshes through a fixed decoder. Real-scan examples include object segmentation and post-processing; account for scan preprocessing and latent-dynamics costs separately. Report motion magnitude, user action-alignment preferences, contact/collision behavior and energy residuals as distinct endpoints, comparing trajectories under matched external-work and dissipation conditions.

## 3D-Fixer: test populations, distances and component terms

The [ARSG test evaluator](https://github.com/HorizonRobotics/3D-Fixer/blob/eedc1614aabef368881a711ee83201a4b0ecb690/eval_metrics_ours_testset.py) selects up to five instances by first-frame mask pixel ratio, filters IDs0/1/2, and uniformly samples 20,480 points from each prediction and GT mesh. Object bounding-box IoU is computed before normalization; object Chamfer distance averages the two directed Euclidean nearest-neighbor means, and F-score uses a strict distance threshold of<0.1. Both point clouds receive the GT translation, reciprocal scale, negative GT z rotation, and 0.95/0.5 scaling; scene Chamfer and F-score at the same threshold use the concatenated point clouds for successfully processed objects. The script defaults to seed1 and seeds Python, NumPy, PyTorch and CUDA; it does not set a separate Open3D mesh-sampling seed. Its JSON stores successful scene/object scores and means. Missing prediction meshes or GT assets are skipped, while exceptions are printed to stdout; the file has no skip/error ledger or valid-denominator fields. Record valid object/scene counts and skipped counts alongside comparisons. The [data guide](https://github.com/HorizonRobotics/3D-Fixer/blob/eedc1614aabef368881a711ee83201a4b0ecb690/DATASET.md) separates object encoding, scene placement, rendering and depth-estimation stages; audit cross-scene splits through original asset IDs. The [third-party component notice](https://github.com/HorizonRobotics/3D-Fixer/blob/eedc1614aabef368881a711ee83201a4b0ecb690/THIRD_PARTY_NOTICES.md) assigns Apache-2.0 to original source and lists separate terms for TRELLIS, Gen3DSR, MIDI, MoGe and other components. Preserve [NOTICE](https://github.com/HorizonRobotics/3D-Fixer/blob/eedc1614aabef368881a711ee83201a4b0ecb690/NOTICE.md) when distributing selected original files.

## Omni-3DEdit: view sampling and camera inputs

The [training loader](https://github.com/mt-cly/Omni3DEdit/blob/main/seva/seva_dataset_edit.py) filters JSON filenames by dataset/task fields and reads per-pair success flags. T=21 represents10 source,1 conditioning and10 target slots; record unique image IDs and repeated draws. The training length10000000 defines an exposure-index range; count actual scenes through the filtered file manifest. The [test loader](https://github.com/mt-cly/Omni3DEdit/blob/main/seva/seva_test_dataset_edit.py) fixes the first successful pair as anchor, groups the remainder in9-pair chunks and cyclically pads the tail to10 pairs. Aggregate by unique scenes/views and record repeat weights. The add branch estimates cameras from edited target images; remove/color use original source images. Match camera-input information and reference-edit conditions for comparisons. The appearance configuration includes color_change; check task naming separately in training and test branches. Preserve configuration, task-checkpoint, pose-estimation and AnySplat-reconstruction versions and budgets.

## TouchDream: valid touch and stage budgets

[TouchDream](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf) filters valid tactile poses from50 candidate directions, decodes local charts with25 vertices and samples the fused charts into256 tactile points. Count valid poses, charts and output points separately to compare initialization errors, surface coverage and generation cost. Training uses up to7 tactile-supervision pairs per object. Report generated-touch, GT-skeleton and GT-touch inputs and geometry scores separately. The training paragraph names RTX 4090, while the efficiency paragraph names NVIDIA GTX 4090; retain each paragraph’s device wording. The aggregate6.7-hour budget over1200 PCN shapes corresponds to about20.1 seconds per shape amortized. End-to-end evaluation should separately time coarse completion, valid-pose filtering, per-pose denoising, chart decoding and refinement.

## ShapeGen4D: registration, topology conversion and texture budgets

The complete [ShapeGen4D](https://arxiv.org/abs/2510.06208) asset pipeline includes geometry generation, framewise pose registration, topology conversion and texture propagation. Appendix A parameterizes cameras by yaw, pitch, radius and lookat coordinates. It selects candidate views with DreamSim, initializes camera poses using VGGT point clouds and a global similarity transform, refines them with PSO and foreground-mask gradients, then applies inverse camera motion to geometry. Texturing first aligns adjacent meshes globally with CD and rendering losses, followed by preconditioned optimization and ARAP-constrained local deformation. Consecutive mesh replacement produces consistent topology for first-frame UV/texture reuse. Preserve raw generated meshes, pose-registered meshes, converted topology and final textured assets separately, reporting geometry error, local deformation, texture consistency and processing time by stage.

## Helix4D: geometry and video evaluation contracts

[Helix4D](https://arxiv.org/abs/2605.26109) separates image/semantic evaluation on52 videos from GT geometry evaluation on ActionBench and32 TexVerse objects. CD-3D uses per-frame ICP; CD-4D applies the first-frame ICP transform throughout the sequence. The ActionBench values0.051/0.093 versus ActionMesh0.053/0.081 expose shape-fit and sequence-motion errors separately. Preserve alignment policies, raw pose errors and cross-frame correspondences together. ULIP-2/Uni3D use10000 surface points, applying a uniform gray material to the relevant baselines. ShapeGen4D supplies geometry in this comparison; aggregate texture-dependent metrics over available outputs. Mesh4D comparisons uniformly select6 of16 frames; fix the sampling indices and report videos, frames, geometry objects and user choices with their respective populations.

## CRAG: resume configurations and per-object evaluation

The [author release guide](https://github.com/ai4ce/CRAG) configures Stage1 weight initialization separately from Stage2 checkpoint resumption. Fix categories and data_root together for Breaking Bad Stage2, preserving resolved inherited configurations, object IDs and checkpoints. The pinned test_step logs PA, shape Chamfer and rotation/translation RMSE per object and category with sync_dist, epoch aggregation and batch_size=1. Preserve per-object vectors, category counts, sampler partitions and duplicate IDs, distinguishing object-weighted from category-weighted summaries. Report marching-cubes failures separately from valid-geometry means. The [submodule declaration](https://github.com/ai4ce/CRAG/blob/main/.gitmodules) specifies a separate author repository for TripoSG; track CRAG, TripoSG, data and checkpoint versions and terms individually.

## HiCAD: inference caches and geometry-evaluation contracts

The [HiCAD inference entry](https://github.com/zqwlearning/HiCAD-Code/blob/839b9b2992ed9b9aa4a5b49009ecaabc0f6245e9/infer_HiCAD.py) generates1 candidate per input by default with temperature=0.1, top-p=0.9, a4096-token output budget, a32768-token context limit and seed=0. Count the10 GSPO training rollouts separately. The script saves raw responses before extracting CadQuery text outside think blocks and outer code fences. Report text extraction, CAD execution, GED/IoU and task-constraint satisfaction as separate stages, recording exceptions and valid candidate counts per input. Existing prediction files trigger cache skips. Use separate output directories when changing checkpoints, inputs or decoding settings; preserve model, input and preprocessing content hashes alongside run_config and verify each cached result’s provenance.

## GeoStyle: fitted-encoder reuse and deformation budgets

The [GeoStyle running guide](https://github.com/changwoonchoi/GeoStyle/blob/master/docs/codebase.md) couples approximate-VAE fitting to mesh deformation: an empty approx_encoder_path triggers encoder-matrix fitting before optimization, while img2latent_aug.pt supplies an existing fit. Report end-to-end and deformation-stage time separately, itemizing encoder fitting, LoRA preparation, PartField segmentation and mesh optimization. Preserve content hashes for input meshes, reference images, segmentation maps and fitted matrices. The [installation guide](https://github.com/changwoonchoi/GeoStyle/blob/master/docs/installation.md) specifies Ubuntu 20.04, CUDA 11.8, Python 3.9, PyTorch 2.3.0 and igl 2.2.1. Associate environment versions and component inventories with geometry solvers, rendering and diffusion models; match reused fitted matrices to their originating inputs and configurations.

## HandDreamer: configurations, resumption and mesh export

The [HandDreamer release guide](https://github.com/SamsungLabs/HandDreamer) requires guidance.trainer_max_steps and trainer.max_steps together, both defaulting to24000. Time initialization, optimization and mesh export separately. The pinned launcher passes additional CLI arguments to the configuration loader, seeds with cfg.seed plus process rank, restores epoch and global_step from a checkpoint before export, then calls predict. The author export example pairs saved parsed.yaml with last.ckpt and selects mesh-exporter, mc-cpu and resolution256. Preserve this configuration/checkpoint pair, isosurface parameters, valid-mesh counts, vertex counts and subsequent rigging steps when comparing geometry quality. Obtain MANO models under their separate license terms.

## Extend3D: stage budgets and mesh postprocessing

The [Extend3D example entry](https://github.com/SNU-VGILab/Extend3D/blob/main/example.py) defaults to width=2, length=2 and div=4. SS uses iterations=3, steps=25, t_noise=0.6 and t_start=0.8; SLAT uses steps=25, with batch_size=1 for both stages. Record these entry budgets alongside active-patch counts, per-step Adam iterations, peak memory and stage timings when comparing area extension and overlap density. The example separately saves Gaussian PLY, rendered video and GLB; GLB uses simplify=0.9 and texture_size=1024. Preserve optimized original meshes and simplified exported meshes for geometry evaluation. Report preprocessing, SS, SLAT, rendering and export time separately, pairing each run with input, pretrained-model and parameter content hashes.

## BiMotion: statistic versions and output-frame protocols

The [BiMotion mesh entry](https://github.com/wangmiaowei/BiMotion/blob/main/demo_evaluate_mesh.py) normalizes the longest bounding-box edge to1.8, restoring coordinates with saved center and scale. Version the VAE, DiT and motion/static means and standard deviations together. Script defaults are seed=3407 and sampling length20; the README example explicitly uses seed=0. The current mesh sampling call uses guidance_scale=3.0. The16 cubic-spline controls are sampled at T times in[0,1], with the input initial frame prepended before saving. Count input frames, spline samples and actual valid files separately, checking duplicate endpoints and fixing physical duration and frame rate. Preserve copyright and permission notices under the [MIT text](https://github.com/wangmiaowei/BiMotion/blob/main/LICENSE), recording source-asset and model terms separately.

## SAGE: physics protocols and run versions

The [current SAGE physics-protocol document](https://github.com/NVlabs/sage/blob/main/.agents/skills/sage-physics-critic/SKILL.md) separates physics parameters, settling and stability criteria. isaac:realistic documents friction0.5,3 seconds of settling with pose writeback, then a5-second test with1cm displacement and5-degree rotation thresholds. Preserve the paper’s120-step,0.2m and8-degree setting separately. Record pre/post-settling scenes, free-body denominators, welded wall objects, collision geometry, timestep and final/peak measurements, reporting object counts and per-scene means. For multiple critics, preserve all/any composition and pose-writeback provenance, checking the Isaac protocol used by candidate-screening and augmentation paths. The [client guide](https://github.com/NVlabs/sage/blob/main/client/README.md) incorporates model choices and task/layout/model/token records; pair these with prompts, asset versions and end-to-end budgets.

## MeshRipple: cache layers and decoding budgets

The [pinned MeshRipple source](https://github.com/MayMhappy/MeshRipple/tree/2ada1e283638c6be36d97727200995beb668c308) separates initial-sequence processing from single-token updates, dispatching the latter at3- and9-token boundaries to different-scale mathematical branches. Time point encoding, prefill, compilation/warmup, steady decoding and export separately, inspecting KV allocation and reset per layer. This snapshot’s NSA context block returns0 from cache initialization; record other layers according to their implementations. Model cache_size stores the sum of initializer return values. Measure GPU peak memory separately for layer states, the global Boolean attention mask, retained logit vectors and compilation caches, reporting valid generated-face counts, context windows, quantization and root-intervention settings together.

## NI-Tex: staged view and texture budgets

The [pinned NI-Tex inference entry](https://github.com/SII-Hui/NI-Tex/blob/20b699911a8afbf22fa44a9f2ca52d3f7a3a9e83/inference.py) calls geometry-view selection/rendering, diffusion and UV baking sequentially. Entry settings allow10 views,2048 rendering resolution and4096 texture resolution, with seed=42, orth_scale=1.35 and super-resolution enhancement enabled by default. Time model loading, diffusion, enhancement, baking and OBJ/GLB conversion separately; record this entry budget alongside the paper’s IQA iterative-view budget. Align normals, positions, albedo, MR and weights by camera ID across stages. Preserve bake_weight.txt, both UV-wrapping outputs and checkpoint-key inventories, measuring baking coverage and error by actual available views and channels and reporting enhancement switches with final texture evaluation.

## MajutsuCity: stage scheduling and per-asset acceptance

The [pinned MajutsuCity controller](https://github.com/LongHZ140516/MajutsuCity/blob/8cd8c9847f901f087f16e7993c869e1077bad5f5/scripts/run_city_asset_pipeline.py) in phase mode waits successively for parallel Qwen-image, Shape and Paint workers, distributing tasks by style and building ID. Another execution branch processes styles sequentially. Preserve execution-order, worker/GPU mappings, planned asset counts, model-load counts and stage timings for throughput comparisons. Record reuse, retries, failures and valid geometry per building. pipeline_manifest.json statuses describe process stages; count these separately from per-asset mesh, material and VLM acceptance results. Add content hashes for prompts, input images, point clouds, models and outputs so resumed, overwritten and skipped-result costs have comparable provenance.

## Easy3E: input correspondence and source terms

The [Easy3E example entry](https://github.com/linchanyi/Easy3E/blob/main/inference.sh) uses original view ID“012” and passes cfg_src=5.0 and cfg_tar=5.0 to geometry editing; retain the paper’s target-CFG range with its experimental settings. Cases pair same-named condition images and3D masks. Fix original cameras, model coordinates, masks, edited images and preprocessing versions, measuring edit attainment, retained-region deformation and texture quality separately. Itemize Blender preprocessing, geometry solving, SLAT repainting and the paper’s texture-refinement stage. Preserve copyright and permission notices under the [MIT text](https://github.com/linchanyi/Easy3E/blob/main/LICENSE), applying separate TRELLIS, model and source-asset terms.

## Lyra: component versions and budget provenance

Use separate paper IDs and model versions for original Lyra and Lyra2. For the original method, version and time frozen GEN3C video generation, RGB decoding,3D Gaussian decoding, pruning and rendering separately. Put source IDs, camera trajectories, static/dynamic tasks and reverse-video augmentation in one experiment manifest. Aggregate observations by shared source, pairing pre/post-pruning primitive counts with decoder peak memory and rendering budgets. Preserve the license, modification notices and applicable attributions under the [source Apache-2.0 text](https://github.com/nv-tlabs/lyra/blob/main/LICENSE). Map each model version, GEN3C and third-party component to its own terms and content hashes for reconstruction comparisons at matched generated observations and compute budgets.

## MatLat: cameras, UVs and material export

The [pinned MatLat texturing pipeline](https://github.com/KAIST-Visual-AI-Group/MatLat/blob/a0ce5d359bb58cad503099d109955b1c88dbab05/mcgen/utils/texturing/pipeline.py) defaults to6 orthographic cameras and4096 UV resolution, internally offsetting azimuth by−90 degrees. Projection calls pass a viewing-cosine threshold0.2, depth-gradient threshold0.1 and blending exponent3. Preserve mesh normalization, orientation, UVs, cameras and visibility masks, reporting coverage and seam error at matched coordinate scales. Record view upsampling, UV-network filling and view-inpaint switches and timings separately. Optional normal inputs traverse geometry-tangent, world and UV-tangent spaces; the first output ORM channel is set to1. Count these export operations separately from five-channel material generation,20-view evaluation and the c-PSNR protocol.

## AR3D-R1: group order and rendering budgets

The [single-stage trainer](https://github.com/Ivan-Tang-3D/3DGen-R1/blob/204b808ce041feaa80f497096aaa10365a76b390/src/gen3d-r1/src/open_r1/trainer/grpo_3d_trainer.py) forms contiguous groups from G descriptions per prompt and H objects per description, with H defaulting to1. Rewards are grouped by G×H and normalized using local means and std plus0.0001; cross-process gather supports subsequent metric aggregation. Preserve prompt/description/candidate/view IDs and rank partitions, reporting singleton groups, zero variance, empty views and judge exceptions separately. The generation function renders60 RGB frames and60 normal frames before selecting6 RGB reward views by default. Time decoding, SLAT generation, both rendering streams, each judge and backpropagation separately, reporting budgets per valid object. Record the paper’s two-stage Hi-GRPO high/low groups, λ feedback and update configurations independently.

## FreeScale: evaluation references and enhancement budgets

The [pinned FreeScale evaluation entry](https://github.com/mvp-ai-lab/FreeScale/blob/a7c466d5aa93c957cf391494a75e4733e2cec371/gaussian_splatting/conerf/evaluators/active_evaluator.py) computes query-to-training-camera WIoU correspondences, choosing reference images from training cameras. DIFIX uses1 step, timestep=199 and guidance_scale=0.0, with color_correct=False by default. The selected function computes per-view PSNR, SSIM and LPIPS in its val branch, then averages views. Its test branch returns(0,0,0) while saving enhanced images; record image-generation status and the actual scoring route separately. Preserve split, query/reference IDs, input renders, enhanced outputs and per-view metrics. Record evaluation-query pose use separately from augmentation-candidate generation. Time reference matching, DIFIX enhancement, training and metric computation separately, aggregating by scene and preserving independent iteration records to examine coverage/quality changes.

## BrepGaussian: feature training and component terms

The [pinned BrepGaussian second-stage entry](https://github.com/yjx2851/BrepGaussian/blob/7e8619d9cd4f435b932d334f511560adf4a1aba7/GS/train_stage2.py) loads Gaussian state from a first-stage checkpoint; its restore path randomly initializes extra_features and creates Adam for that parameter group. Caller settings use64 anchors per mask,8 negative candidates and triplet margin=0.3, with15000 second-stage iterations and default first-stage checkpoint index30000. Preserve parameter groups, gradient settings, mask versions, loss schedules and checkpoint provenance when comparing fixed-geometry conditions, accepting stage initialization and stage resumption separately. The included [rasterizer license text](https://github.com/yjx2851/BrepGaussian/blob/7e8619d9cd4f435b932d334f511560adf4a1aba7/GS/submodules/diff-surfel-segment-rasterization/LICENSE.md) specifies research/evaluation use, separately authorized commercial use and retention of license/attribution notices on redistribution. Record terms for BRep fitting, other components and input assets separately.

## IterCAD: sampling budgets, metric populations and resume

The [IterCAD evaluation guide](https://github.com/KnowledgeXLab/IterCAD/blob/main/eval/README.md) separates repeated sampling, pass_k=2, from feedback depth, max_turns=5. It defaults to4 workers and recommends at most8. Preserve task IDs, terminal states, CD and turns for every attempt, together with the best-candidate selection rule. The guide defines success by terminal status and aggregates mean/median CD over successful samples;retain total-task, success and finite-CD counts alongside the full-population CD-TR denominator. Resume reuses run_id, gen_model and output_dir, skipping completed uid records;preserve configuration, model and data versions alongside them. The [full license](https://github.com/KnowledgeXLab/IterCAD/blob/main/LICENSE) is Apache-2.0, bearing2026 IterCAD Authors attribution. Retain license, modification and attribution notices on redistribution, and check bundled ms-swift terms separately.

## LabBuilder: batch inclusion and budgets

The [archived LabBuilder batch entry](https://github.com/che-0212/LabBuilder/blob/122fe2f445d55ac46e2e33bfd769320849d2d985/scripts/batch_optimize_layouts_parallel.py) matches protocols before submitting layout-optimization tasks;summary total_layouts counts submitted tasks. Report discovered layouts, protocol matches, submissions and accepted outputs, retaining layouts with missing protocols. The wrapper marks success after normal subprocess exit and target-file existence;preserve geometric, navigation and constraint scores separately. The selected CLI defaults to5 iterations with skip_semantic enabled and150 workers, requiring at least100. Record actual concurrency, model, temperature and semantic-scoring settings. Report batch wall time, amortized time per submitted task and individual-layout latency separately to compare budgets under complete scoring conditions.

## WonderZoom: persistence and training restoration

The [archived WonderZoom model entry](https://github.com/jin-cao-tma/WonderZoom/blob/c23184a6504f078d85a80b0788f773af44620306/scene/gaussian_model.py) exposes training capture/restore and scene save/load state interfaces. Capture carries optimizer state;scene saving carries scale bounds, visibility masks and labels, first merging current and previous point sets. The merge makes these points trainable and rebuilds the optimizer when an existing optimizer and remembered training arguments are available;load reconstructs trainable Parameters. When comparing persistence, align primitive IDs and check coordinates, colors, native scale, scale bounds and masks before and after saving. Preserve training groups and restoration configuration;validate reloaded-image consistency separately from continued-training trajectories, identifying the actual call site.

## Nestwork: cache, splits and preprocessing conditions

The [archived Nestwork preprocessing entry](https://github.com/shuhanmomo/Nestwork/blob/32878735a20217df5688fb6953963c9f2fe75e8a/preprocess/front_graph/preprocess.py) separates raw scenes, filtered house units, room/furniture nodes and output ID lists. Unit-cache reuse follows file existence and the recompute switch;preserve input inventories, filtering configuration, furniture caps, orientation catalogs and cache fingerprints when comparing data versions. Finite ID lists use successive random.sample calls, with unique units within each call;attach mutually exclusive training, validation and test IDs and source-house mappings separately. The CLI defaults to the all list and seed=0, applying orientation processing after unit-cache loading. Record the seed, output stages, orientation corrections and final ID sets to align paper splits, sampled subsets and cache-reuse conditions.

## HilbertGen-3D: condition provenance and sample identities

The [pinned HilbertGen-3D sampling entry](https://github.com/shixuanli01/HMC-DiT3D/blob/5d40078e9f1e39f7b2ce4a719326efbc888574d2/src/hmc_dit3d/train/sample.py) draws bank conditions with replacement, recording bank indices, model IDs, source paths and checkpoint steps. It reloads attached references from those source paths using the first sample_size points. When comparing generated distributions, preserve training provenance for the condition bank and separate split, point-selection and ID inventories for evaluation references. The VAE branch stores evaluation identities under reference_model_ids;sidecar-manifest writing is gated by a model_ids list matching batch length, while the full payload carries condition-source and checkpoint metadata. Check branch-specific payload fields, row identities, repeated-condition frequency and file fingerprints, then map them to the actual configurations behind the paper bank/VAE tables.

## LaviGen: training groups and export versions

The [pinned LaviGen Stage2 entry](https://github.com/fenghora/LaviGen/blob/b96c0890fbb118e1d561a47cd98c682c08fde619/trainer/system_qwenvoxel_layout_dualTeacher.py) places the student Transformer/connector and fake-score model in2 AdamW parameter groups, switching training branches through global_step and the update ratio. The selected configuration uses ratio5, student learning rate2e-6, critic learning rate5e-7 and EMA weight0.99 starting at step200. Export temporarily substitutes Transformer EMA parameters, saves the custom adapter separately, then restores training parameters. Preserve checkpoint fingerprints for the base, object teacher, scene teacher and fake-score models when comparing distillation versions;distinguish training restoration, EMA inference exports and active loss paths, matching training steps and execution frameworks.

## Gen3R: validation subsets and restoration settings

The [pinned Gen3R adapter training entry](https://github.com/JaceyHuang/Gen3R/blob/1df25b63a8de618a0568924dc2e6dfb43e925039/train_geo_adapter_pl.py) separates pretrained-adapter initialization from Lightning-checkpoint resume. Its optimizer uses adapter parameters and checkpoint state_dict saving retains the model prefix;record VGGT/Wan versions and run configuration alongside them. Validation replaces train with test in the training-directory string, then selects a list prefix according to distributed world size. Training can randomize frame intervals;validation uses a fixed interval starting at frame0. Preserve actual validation video/frame IDs, world size, sampling rules and loss weights for KL/reconstruction comparisons, aggregating training-validation subsets separately from the paper evaluation population.

## MeshMosaic: assembly variants and repair status

The [pinned MeshMosaic inference entry](https://github.com/Xrvitd/MeshMosaic/blob/389367bdbe936fd938bfef15e0c2432ce25a6d20/sampleGPCBD.py) exports patches, cumulative assemblies and repaired meshes separately. A later-patch load exception enters a skip branch;repair exceptions fall back to exporting the original assembly. Preserve expected/successful patch IDs, repair status and output variant before evaluating seams or topology on matched vertices and regions. The selected CLI defaults to4 repeats,16384 conditioning points and temperature=0.5;seed=-1 selects the random path. Record per-patch sampling budgets, termination states and repetition IDs, separating generation, assembly and repair time.

## NAS3R: camera optimization and score identities

The [pinned NAS3R test entry](https://github.com/ranrhuang/NAS3R/blob/6cf00624e780db977f50ca25a258ae9f24067518/src/model/model_wrapper.py) selects predicted or supplied camera parameters through estimating_pose and estimating_focal branches. Enabling align_pose optimizes target extrinsics against target-RGB MSE/LPIPS before rendering evaluation images, while camera-error records retain initial predicted extrinsics. Report original-predicted-camera, target-camera and image-optimized-camera rendering separately, preserving alignment steps, learning rate and before/after poses. Per-scene scores retain the first entry;preserve complete scene/context/target IDs and repetition counts, then verify the populations and aggregation used by image metrics and pose AUC.
