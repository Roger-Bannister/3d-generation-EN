# Compact states, visibility and computation

## Compare output contracts

[O-Voxel / SC-VAE](https://arxiv.org/abs/2512.14692v1) generates a native geometry-and-material asset through occupancy, geometry and material stages. [RnG](https://arxiv.org/abs/2603.01194v1) completes unobserved object regions by querying RGB and geometry from a source-view cache, then accumulating point maps. [C3G](https://cvlab-kaist.github.io/C3G) focuses on multi-view reconstruction and semantic lifting. Use the first two as asset-generation or conditional-completion mechanisms; keep reconstruction and semantic lifting as a separate neighboring comparison axis.

## Compression units and finite resolution

SC-VAE downsamples spatial coordinates by a factor of 16 while encoding only active sparse locations. This factor does not directly specify a universal active-token compression ratio. At 1024^3, the table reports about 9.6K tokens and 306K latent dimensions; retain both quantities. Its all-surface MD and visible-surface CD are displayed after multiplication by 10^6. The Toys4K MD value 0.0042 belongs to that scaled column. Internal geometry and visible-surface geometry require different sampling and error definitions.

## Cacheable information flow

RnG's source KV state can be reused because source queries exclude target keys. An implementation test should vary the target pose while checking source-state invariance. Its fixed code uses a boolean attention mask; multiplying logits by zero would leave finite softmax weights. For two zero logits, literal zero multiplication yields weights 0.5/0.5, whereas excluding one key gives 1/0. This scalar example explains the operator distinction and supplies no model-level error rate. Full-attention PSNR 24.861 versus masked 24.856 belongs to a reduced 15K-step ablation.

## Feed-forward output and optimized output

C3G's 2048-query architecture has a fixed feed-forward Gaussian budget. At 36 input views, test-time optimization raises PSNR from 23.812 to 30.250 dB and increases the resulting Gaussian count from 2K to 26K. Hold the final count fixed or report the full quality-storage-compute curve before attributing improvement to the original compact representation. Its 4096-query ablation is worse than 2048, showing that extra capacity also changes optimization behavior.

## Compare matching time and memory boundaries

RnG's 85 ms measures one target query and 7.10 G is peak working memory. SC-VAE's 0.301 seconds measures only decoding; the 1024^3 generation example takes approximately 20 seconds. C3G's 785.35 FPS measures rendering and 4.1 MB is representation storage. A shared protocol should measure source preprocessing, state construction, repeated-view queries, extraction/fusion and export separately, then report both state storage and peak working memory. Hardware is part of each result: A800 for RnG and A100 for SC-VAE's reported runtime; do not substitute rendering throughput for end-to-end generation speed.

## Observation coverage and scientific conditions

RnG uses center-facing object cameras and scale alignment on GSO. C3G's two-view semantic comparison differs from per-scene optimization with all scene images. SC-VAE's 90 detailed Sketchfab assets and 100 synthetic generation prompts probe different distributions. Control object identity, input-view coverage and evaluation population before comparing surface reconstruction, semantic segmentation or generated plausibility. On ScanNet target views, C3G improves LSeg mIoU to 0.513 from 0.503 while accuracy falls to 0.783 from 0.793; metric-specific outcomes retain useful distinctions.

## From SLAT to native PBR: representation and costs

[TRELLIS / SLAT](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html)

A default 64³ sparse grid has roughly 20K active voxels. Project and average DINOv2 features from 150 views per asset into 8-dimensional local latents. Gaussian rendering first trains the encoder; freeze it and separately train RF and FlexiCubes mesh decoders, upsampling meshes to 256³. Two independent rectified-flow models generate structure and then local SLATs. Count shared latents and specialized output heads separately. Fixed structure enables detail variation; Repaint-style local edits resample only selected regions.

AE Gaussian PSNR/LPIPS is 32.74/0.025 and mesh CD/F-score is 0.0083/0.9999; RF appearance PSNR32.19 is separate. Toys4K image generation gives Inception FD9.35 versus InstantMesh20.22 and PointNet++ FD2.03 versus 9.63. These image results use Large; the XL image columns are blank. At64³×8, PSNR32.74 exceeds31.85 for 32³×64. Text Large→XL DINO FD improves238.60→237.48 modestly. Text67.1%/image94.5% human preferences are separate from FD populations.

Useful for native multi-format asset generation and local latent editing. Shared SLATs still require specialized decoders and separate structure/local sampling stages. Gaussian translucency differs from full physical PBR or transparent mesh materials. Test frozen latents/coarse structures and invariance of complete decoder surfaces separately; edits are primarily qualitative. Match features, renderers, training/semantic coverage and AI preference conditions for FD/KD comparisons. Mesh decoding uses rendering supervision and finite 256³ output, requiring separate topology evaluation.


## Comparing mass conditions, representation budgets and native blocks

[HilbertGen-3D](https://neurips.cc/virtual/2026/poster/152101)

HilbertGen-3D serializes normalized voxel masses along a Hilbert curve and encodes windowed multiscale sequences with a Transformer. An MLP embeds generalized dimensions at q=1/2/3 as global conditions. Geometry patches and HMC sequences fuse through 128 Perceiver bottleneck latents, with global descriptors modulating AdaLN and a DiT-3D denoiser predicting point-cloud noise. Training extracts conditions from clean shapes; generation separately uses a train-bank sample or a standalone condition VAE, followed by the same encoder. Hilbert sequences provide spatial ordering; generalized dimensions summarize mass scaling.

Chair VAE CD/EMD1-NNA is50.25/48.42 versus TopoDiT48.87/46.53; COV is54.32/54.83 versus TopoDiT56.67/57.12, while bank COV is57.62/57.98. Car VAE1-NNA is51.14/49.81 and bank COV56.82/57.86. Condition sources trade distribution matching against coverage. In Airplane ablation, removing the global embedding gives EMD1-NNA53.58, closer to50 than the full53.66. Removing the bottleneck gives CD1-NNA60.00 versus full55.57, and COV55.92/55.83 versus60.98/59.27.

Calibrate mass statistics/spatial sequences across orientation, sampling density and normalization; finite-scale descriptors do not establish topological equivalence. The bank is a nonparametric condition library, the VAE a learned prior, and reference conditioning a separate input task; compare them with explicit provenance/splits. Main experiments have limited category scope and long DDPM sampling. Bottleneck latent count excludes HMC extraction, encoding and complete sampling costs. Point-cloud distribution metrics remain separate from editable meshes, materials, physics and downstream tasks.

[Dream-Cubed](https://neurips.cc/virtual/2026/poster/139806)

Dream-Cubed generates native32³ Minecraft categorical block IDs. A shared approximately280M-parameter, 25-layer, width768, 8-head DiT injects biome/time through AdaLN. It compares MD4 masked categorical diffusion with v-prediction DDPM on fixed16-dimensional block-name embeddings. MD4 updates masked positions while preserving unmasked blocks, enabling hard user-block conditions. The paper extends worlds by sequential window generation with fixed overlap blocks. Native blocks carry geometry, appearance and game semantics without a learned geometry-codec interface.

The main text reports mean FID59.26/59.29 for MD4 patch2/DDPM patch2;Tables5,8 and9 retain these values without reference subtraction. Figure2 shows adjusted means13.36/13.38,and14.28 for MD4 patch4. Keep the main-text patch4 mean FID60.64 and Village patch2/4 values61.65/78.27 under their respective metric conventions. MD4 patch2 wins49.4% against DDPM patch2(158 trials) and67.1% against real chunks(173 trials),with biome adherence included in the judgment. Across512 model-versus-model trials,the lower-FID source wins54.3%;at FID gaps of at least15,it wins66.1%(109 trials). Tables8/9 report MD4 mean FID59.26/79.55/174.53 at1000/100/10 steps,versus DDPM59.29/55.15/65.79;sampling steps change the comparison between model families. Tables10/11 give non-air vocabulary coverage.503/.304 and block-name distribution JS.011/.022 for MD4/DDPM patch2. Each5×5 world takes over1 H100 inference hour;4×4 and user-block examples demonstrate finite-scale extension.

Rendered FID covers appearance; interior, subsurface and reachability properties require actual block-level measurements. CFG strengthens biome prototypes, and repeated preferences from19 experienced users support a limited participant population. Preserve original overview/per-biome count scopes without inferring a unique nonoverlapping total. Window-overlap consistency and long-horizon playable planning are separate endpoints. User conditions also include air to prevent burial. The older game version and vocabulary compression constrain expression; maps, rendering and complete training environments have resource requirements beyond selected code components.


## Comparing shared 3D states and multiscale reconstruction

[DiffusionGS](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html)

DiffusionGS adds noise to multiview RGB images. At each denoising step, clean conditioning views, noisy views and camera rays map to pixel-aligned 3D Gaussians, whose joint renderings predict clean x0 views. Shared Gaussians couple views through one 3D representation; 30 DDIM steps produce the final Gaussians. Mixed training constrains viewpoint position/orientation angles to retain overlap and uses separate object/scene depth decoders. RPPC encodes the closest point on each ray to the world origin together with direction, supplying a geometric parameterization bias.

ABO PSNR/FID is25.89/9.03 versus DMV3D23.69/32.28; GSO gives22.07/11.52. RealEstate10K gives21.63/15.87 versus Flash3D20.29/35.03. GSO cumulative PSNR follows17.63→20.57→20.94→21.73→22.07 for baseline, diffusion, distribution loss, mixed training and RPPC; FID follows118.31→47.86→28.41→17.79→11.52. User scores are5.89 versus DMV3D4.07, with inference5.8 versus31.4 seconds; LGM4.1 and DiffSplat4.3 have shorter reported latency.

A single image permits multiple hidden-surface interpretations; pair pixel metrics with mesh/depth measurements and occlusion strata. Overlap filtering and separate depth ranges define the mixed-training generalization setting. Fix one alpha_bar convention when comparing DDPM expressions: the formal Gaussian distribution gives conditional mean sqrt(alpha_bar)x_0, while the sampling expression uses alpha_bar x_0. For the conditional example alpha_bar=0.25 and x_0=2, the means are1 and0.5 respectively; specify the noise schedule, notation and target conversion. The later author Open-DiffusionGS is a separately reimplemented and retrained version, so interpret its configuration, speed and experiments within that version and evaluate original-paper tables under their original protocols. Selected implementation scope covers diffusion, decoders, renderer and pipelines; check complete training configurations, data conditions and environment settings separately.

[MS3D / Multi-scale Latents](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html)

MS3D reconstructs meshes from posed multiview RGB and normals. Hierarchical structured latents progress from coarse to fine, with Transformers modeling global relations and sparse convolutions injecting local information. Occupancy prediction retains voxels and splits them into8 children. Concatenated interpolated multiscale features feed an MLP continuous-SDF decoder; view-aware local cross-attention injects corresponding SAMv2 image-feature scales. A subsequent lightweight texture autoencoder integrates RGB, geometric positions and normals while completing unseen regions. Hierarchical occupancy, TSDF and multiscale color/normal rendering provide joint supervision.

Main-table GSO PSNR/F-score/CD is20.54/0.979/0.026 versus TRELLIS20.34/0.955/0.035. OmniObject3D gives21.86/0.963/0.033 versus21.09/0.933/0.039. In GT-view module ablations, full-model color PSNR is34.08, DINO gives32.10 and single-scale SAM30.16; full-model normal PSNR/CD is34.71/0.010. The text reports33.52/32.32 for the24-hour multiscale/single-scale supervision comparison; retain that budget provenance. Main-text text-to-3D results are illustrative, while quantitative geometry results belong to specified image/multiview settings.

Camera, texture and normal consistency of generated views determine backend input quality; stratifying these inputs against real posed views isolates frontend errors. Watertight preprocessing and continuous SDFs need dedicated tests for open thin surfaces and complex interiors; occupancy-based refinement also needs small-structure recall checks. Preserve input/budget definitions for the fixed24-hour supervision comparison, full-model ablations and main single-image evaluation. Compositions with external image/text generation frontends require separate budgets, licenses and leakage controls for frontend, reconstruction and texture. The public code field is empty, and reading the paper does not establish a runnable environment.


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

