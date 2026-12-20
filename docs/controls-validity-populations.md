# Editable controls and complete evaluation populations

## Primitive state, geometric fit and validity

[DoSs](https://proceedings.mlr.press/v306/liu26eo.html) exposes interpretable primitive parameters. The state contains 128x15 float32 values, or 7680 bytes/7.5 KiB, before temporary tensors and network weights. More decoded points change sampling resolution without expanding the primitive vocabulary. Report primitive fitting, denoising, overlap filtering and point sampling separately; a 0.6-second denoising result does not measure the whole pipeline.

## Executable CAD with a full denominator

[IterCAD](https://aclanthology.org/2026.emnlp-main.1466/) combines code execution with geometry. Its mean/median CD covers valid cases, while CD-TR divides recalled cases by all evaluation records. AUC-TR averages recall over 401 thresholds with x=-log10(tau) in [1,5], using trapezoids and division by 4. Missing, non-finite and negative final_cd records remain failures in the denominator. Keep the main-table x10^3 CD display scale separate from the unscaled values used to build the curve.

## A denominator example

Consider two evaluation cases: one valid result with CD=0.001 and one failed result. Their full-population recall is 0.5 at tolerances at least 0.001 and 0 below that. Using the stated 401-point trapezoidal rule gives AUC-TR 0.250625; dropping the failure would give 0.50125. These values are a constructed arithmetic example, not a re-evaluation of IterCAD. The example makes explicit how selective validity changes a reported metric.

## Detail and occupancy are separate outcomes

[HIVE-3D](https://proceedings.mlr.press/v306/zang26c.html) improves detail by refining local components and registering them into a coarse scene. Relative to TRELLIS, CD improves from 0.0038 to 0.0035 and F-score from 81.29 to 84.34, while IoU changes from 0.8603 to 0.7449 and runtime from 6.3 to 36.5 seconds. Validate volumetric occupancy, collision/support and component placement alongside rendered detail. Depth 1 to 3 also changes LPIPS from 0.38 to 0.41 despite better PSNR.

## Controls and task semantics

DoSs parameter edits guarantee the specified parameter values only where the projection and decoder are well-defined. IterCAD executable code and low CD leave mechanical intent and maintainability as separate targets. HIVE-3D component refinement requires scale/pose alignment. Match control success, geometric error, invalid-output rate and complete system cost to the intended downstream task.

## Submission, conference and publication dates

The archived PMLR pages for DoSs and HIVE-3D give conference dates 6-11 July 2026 in BibTeX and publication date 29 September 2026 in citation metadata. Retain both fields. IterCAD's proceedings are dated October 2026; the PDF's 24-29 October interval is the conference event. Neither a conference interval nor a volume publication date supplies an unknown first-preprint date.

## Layered validation of semantic layouts and downstream assets

[PrITTI](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html)

Ground rasters for 5 classes and object branches for 11 cuboid/ellipsoid classes form a joint LVAE. Objects encode3 center coordinates and 6 Cholesky extent parameters, plus category/existence features. A Transformer followed by center-based scatter-mean maps them into a 2D grid, concatenated with CNN ground latents. DETR queries and Hungarian matching reconstruct objects. A frozen LVAE supplies DiT training latents with vegetation-density conditioning through adaLN-Zero. RePaint fixes ground channels/spatial regions;50% overlapping windows extend scenes. Photorealistic views use a separate semantic-map-conditioned ControlNet.

DiT-B P/R .712/.491 and FID73.952/.58s compare with XCube level2 at .482/.230 and 94.822/3.50s. DiT-L gives FID71.028/1.78s, versus XL71.735/2.11s; XL recall .616 exceeds L .545 while FID moves oppositely. Native 2.52MB comprises2.50 ground/.02 primitives. Voxel mIoU70.27 trails XCube79.47 and SemCity-1M93.81. Split latents give AP62.12 versus 53.78 and MSE .0075 versus .0355. Separate ground training lowers MSE to .0059, while joint object AP62.12 exceeds60.28.

Useful for coarse3D semantic layouts and primitive-parameter editing; photorealistic appearance requires another generator. The encoder writes h=H/2^d, while settings call d=8 the downsampling factor. With H=256, the two scale interpretations yield1 or32; exact latent grids/compression budgets require a fixed implementation convention. Retain this local notation boundary. Training references, balanced conditions and one semantic BEV view do not establish unseen-city generalization, road connectivity or driving safety. Editable primitives and physically usable scenes have separate endpoints.

[GenNOCS/GenOmni](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html)

An LLM expands category geometry prompts; SD3.5-medium generates images that are manually filtered. DepthFM supplies depth, and a depth-conditioned SD3.5 ControlNet generates 10 texture variants per parent before Hunyuan3D-v2.0 produces meshes. BlenderProc supports fully synthetic and real-background/shadow mixed rendering with RGBD, masks, NOCS and 6D labels. SAPIEN uses V-HACD collision decomposition, category-based scales/densities and pile/packed scenes for grasp supervision. Attribute gains separately to assets, rendering domains and policy training.

Depth conditioning gives NOCS orientation consistency 97% versus text 57%, with 96% across 153 Omni classes. Around100K mixed/shadow images yield Avg 34.75 versus fully synthetic 33.10 and no-shadow30.83; full-training/refinement 58.49 uses another protocol. Native simulation gives grasp .8679/IoU .475 versus CenterGrasp .7896/.314. Randomized training/testing gives .8784, whereas native training→random testing .8264 slightly trails CenterGrasp .8271. All three real laptop grasp rates are 0 despite100% detection for two custom models. NOCS-model bottle grasp 46% trails the baseline50%; retain category tradeoffs.

Useful for category-conditioned aligned assets and task-data generation; pretrained models, manual filtering and real backgrounds are input conditions. The 1000 outputs share100 depth parents, so output counts do not imply independent shape samples. Keep full-data,100K ablations, simulation texture crossings and real percentages separate:87.8% is simulated. Alignment criteria, parent splits and real grasp denominators constrain generalization comparisons. 


## Matched comparisons of conditions, capacity and full budgets

[TIGON](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html)

Two DiTs share the UniLat3D 16³ latent, exchange features through zero-initialized linear bridges at every layer and average their velocities at each step. Images provide local appearance and text supplies semantics for unseen regions. Independent 0.5 condition dropout produces four training regimes at 25% each: unconditional, text, image and joint. Separate pretraining precedes joint fine-tuning of all parameters. Simple fusion also requires compatible latent and sampling-time conventions; control information and network capacity separately.

On Toys4K, joint-input 3DGS FD is 61.59 versus 66.78 for bridge-free SimFusion; joint fine-tuning alone gives 66.04. Adaptive weighting yields 60.90 versus default averaging at 61.59 and attention fusion at 62.00, with extra parameters and variation kept separate. Image-only 3DGS FD is 84.62 versus UniLat3D at 85.30; joint mesh FD is 80.77 versus image-only UniLat3D at 109.68. On UniLat1K, joint 3DGS FD is 130.08 versus SimFusion at 136.97. The low-information-view diagnostic SimFusion value 82.40 in Table1 and three-view aggregate 66.78 in Table2 have distinct settings. Prose gives 145.06 where Table1 lists text-only 154.88; retain the table values.

Useful for native 3D generation from low-information reference images plus semantic descriptions. Matched joint-input ablations help separate bridges from added information; count both pretraining and inference branches. Examples with clear conflicting image/text conditions favor the image, a different endpoint from reliable forced text control. Publish view aggregation, asset-family separation, actual model versions and budgets with comparisons. Keep mesh and 3DGS evaluations representation-specific.

[O-Voxel / SC-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html)

Flexible Dual Grid activates dual quad faces from mesh–grid-edge intersections and Hermite normals, positions vertices with plane/boundary/regularization QEF terms and triangulates with splitting weights. Each active voxel stores a vertex, 3 directional intersection flags and a split weight; 6 material channels contain RGB, metallic, roughness and alpha. Sparse space–channel residual shortcuts, ConvNeXt-style blocks and early pruning form SC-VAE with 16-fold spatial downsampling. Direct position/connectivity/material/occupancy supervision precedes mask/depth/normal/PBR rendering losses. Count separate shape/material VAEs and structure→geometry→material flows.

At 1024 on Toys4K, reconstruction MD is 0.0042/F1 0.971 with 0.301-second decoding. At 512 on Sketchfab, all-surface F1 0.613 trails SparseFlex1024 at 0.684, preserving resolution conditions. Generation CLIP is 0.894 versus TRELLIS 0.876, ULIP2 0.477 versus Hunyuan 0.474, with 66.5% preference. At 256³, the 16-fold/503-token ablation has MD1.032 versus 1.747 without residual shortcuts; 32-fold/118-token values are 1.405 versus 7.394. Material reconstruction PSNR/LPIPS is 38.89/0.033 and shaded rendering 38.69/0.026, without a matched external material baseline. The pinned 1536 cascade can reduce resolution in 128-unit increments under its 49152-token budget; record actual output. Reduction stops at the 1024 floor even if tokens still exceed the target; save actual token counts with outputs. Reduction stops at the 1024 floor even if tokens still exceed the target; save actual token counts with outputs.

Useful for compact native mesh/PBR modeling and image-conditioned generation. Edge intersections and finite grid resolution bound representable detail; open/non-manifold support does not establish arbitrary subvoxel-layer fidelity. Early-pruning errors can discard later structure. Cut-through rendering supervises interiors during training, while inference still needs separate internal/external evaluation. Three generation models, recursive upsampling and budget-driven resolution reduction determine full costs. Synthetic conditions and aggregate preferences require separate asset-family isolation and physical tests of transparent materials.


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


## 3DEditFormer / 3DEditVerse

[Towards Scalable and Consistent 3D Editing](https://proceedings.mlr.press/v306/xia26h.html)

Freeze TRELLIS and add two source cross-attention branches per layer. Empty-image features near t≈0 encode structure;target-image features near t≈1 encode semantic transitions. A timestep MLP gates their fusion during asset editing.

Formal Table2 Full uses1500test pairs;w/o Char-Anim is a separate subset supporting mask-dependent inputs. Sample100000points per mesh and render10fixed views;F1 threshold0.01. The author metric function reports CD as the mean of two directed Euclidean nearest distances×1000,F1 in percent,and NC as the mean absolute normal dot product. Match export coordinates and normalization.

Full CD/NC/F1:13.84/0.830/64.30;PSNR24.40,SSIM0.918,LPIPS0.068,DINO-I0.963. On w/o Char-Anim,the method gives7.04/0.904/86.05 versus VoxHammer9.84/0.885/77.22;SSIM is0.938 versus0.942. Cumulatively adding structural,semantic and gating components changes CD16.230→14.586→14.084→13.843.

Useful for native3D editing specified by target images. Match Full or mask-available subsets and measure edit attainment,retained surfaces,detail loss and high-resolution export separately.70-view localization belongs to data construction;added-branch training and inference preprocessing have their own budgets. Author Code includes the surface-metric implementation.

## Hunyuan3D-Buffalo 1.0

[Hunyuan3D-Buffalo 1.0: A Unified Multimodal Model for Scalable 3D Generation, Understanding, and Editing](https://arxiv.org/abs/2608.02711)

Hunyuan3D-VLM encodes geometric XYZ/normals and RGB semantics with VecSet and a Q-Former into512 3D tokens.An MLP connector maps VLM hidden states into a DiT initialized from Hunyuan3D-2.1.Flow matching generates native geometry;editing and semantic-part extraction concatenate the source-object representation with noisy latents in self-attention.Understanding,generation and source-conditioned editing share interfaces;continued pretraining branches into three task-specific paths.

UniPart-Bench separates box IoU from SBERT/SimCSE/BLEU-1/ROUGE-L/METEOR.Text generation uses the same100prompts in anonymous,randomized four-way comparisons with ties allowed;data-scale ablation uses three-way selection.Edit3D-Bench reports Add/Remove CD/F1;retain the official normalization,F1 threshold and test-sample count as protocol fields requiring separate verification.Asset-level train/evaluation leakage controls and matched baseline budgets require a separate audit.

Four-way text-alignment/geometry/overall preference is55.2%/57.1%/56.6%,with25%random-choice baseline.In the three-way3million/15million/50million data ablation,overall preference is8.4%/28.6%/57.5%,with33.3%random baseline.CLIP→3D-VLM conditioning changes average CD0.0158→0.0091 andF1 0.6336→0.6515;Add F1 changes0.5657→0.5610.The1000additional chicken text-to-3D samples support a qualitative editing example inFig.10;part-generation results are qualitative too.

Useful for separating understanding features,source-object conditioning and generative data scale.Match source assets,edit regions,caption tiers and total training budgets;evaluate Add/Remove,retained regions inside/outside the box,boundaries and textures separately.Record checkpoints for shared omni training and final task branches.Nano3D-v2 data-production box-exterior replacement/texture inpainting and the final model’s end-to-end geometry editing have separate output contracts.Participant/vote counts,exact splits and budgets remain blank in the selected reading;extend comparisons with the same protocol.

## 3D-Fixer

[3D-Fixer: Coarse-to-Fine In-place Completion for 3D Scenes from a Single Image](https://arxiv.org/abs/2604.04406)

Use monocular geometry and instance masks to extract fragmented point clouds in scene coordinates, then complete each object in place. A trainable scene-conditioning branch adapts TRELLIS priors using partial geometry, depth-ratio embeddings and global MoGe features. GAFP projects image features onto voxels to ground appearance. The coarse stage predicts a full boundary inside a cube with side length 4 times the maximum visible-AABB side. The fine stage generates geometry within the predicted boundary; a third texturer adds appearance. ORFA aligns layer features from an occluded-input student with a frozen clean-view teacher using the same noise level and noised latent.

Separate scene/object CD and FS from bbox IoU; the FS threshold is 0.1. The current MIDI evaluator computes bbox IoU in original coordinates, then independently normalizes predicted and GT objects per axis to [-0.95,0.95] for object CD/FS. CD sums the two mean squared nearest-neighbor distances. Scene metrics aggregate original scene coordinates. Shape-normalization contracts and layout errors are distinct endpoints. The code samples 20480 points per object. Missing outputs, small masks and failed files affect actual denominators; distinguish pooled-object and mean-scene aggregation. Timing accepts only values between 5 and 100 seconds, so report complete costs and failure rates separately.

The read v2 MIDI CD-S/FS-S/CD-O/FS-O/bbox IoU is 0.042/78.67/0.060/67.46/0.492, versus MIDI 0.080/50.19/0.103/53.58/0.518, preserving geometry/bbox-IoU tradeoffs. Model network timing is 30 seconds on RTX5090. The actual CVF version reports 0.069/78.67/0.032/94.39/0.492. The November author notice describes object-normalization correction; also preserve the observed scene-CD difference by version. On the 100-scene test, model CD-S/FS-S is 0.159/68.82, CD-O/FS-O is 0.197/57.85 and IoU is 0.519; MIDI has lower CD-O 0.179. In the 12-layer ablation with alignment loss disabled, C2F changes scene CD 0.276→0.266, object CD 0.271→0.329 and FS 52.28→50.28. Adding alignment to C2F improves object CD to 0.283. Interpret each endpoint separately.

Useful for studying visible-geometry anchors, occluded-boundary completion and shape/layout separation. In-place generation depends on upstream depth, masks and scale. The 4-times-visible-bound cube defines a generation range; track hidden-extent overflow and cropping errors. Quantitative comparisons on the new test set retain the 5 most visible instances per scene; qualitative images use all instance masks, defining separate populations. Original-coordinate bbox IoU and independent per-axis-normalized object CD/FS answer layout and local-shape questions. Measure aspect ratio, position, absolute scale, collisions and support independently. Compare CVF accepted and Nov26 author-revised values by version.

## Omni-3DEdit

[Omni-3DEdit: Generalized Versatile 3D Editing in One-Pass](https://arxiv.org/abs/2603.17841)

Given source multi-view images and an editing instruction, estimate relative camera poses with VGGT and edit a reference view with Qwen-Image. SEVA-based OmniNet generates the edited views. Concatenate source, reference and noisy-target latents in sequence space, using role indicators -1/1/0 and Plücker camera embeddings. Geometry LoRA encodes source geometric context; guidance LoRA encodes reference-edit signals. They exchange information through shared multi-view attention. Compute reconstruction targets only for target latents. AnySplat can reconstruct 3DGS from edited views; assess multi-view generation and downstream 3D reconstruction separately.

Removal PSNR/LPIPS is measured inside object masks. Distinguish model input conditions from evaluation masks and center crops. Addition evaluates reference-conditioned novel-view synthesis. CLIP text-image/directional scores and Gemini evaluate complex editing; Gemini assigns 1–5 scores combining instruction faithfulness, view consistency and visual quality. Quality filtering and Gemini evaluation share a model family, motivating independent geometry/human endpoints. The selected text presents appearance editing qualitatively. Measure view quality, unedited-region changes, reconstructed 3DGS geometry, layout and collisions separately.

Removal average PSNR/LPIPS is 17.722/0.395 versus Aurafusion360 17.661/0.388, retaining the PSNR/LPIPS tradeoff. Addition gives PSNR 20.67, LPIPS 0.278 and CLIP-T 0.277 versus MVInpainter 19.20/0.344/0.271. Complex editing gives CLIP-T/I 0.286, CLIP-Dir 0.170, Gemini 4.0 and approximately 2 minutes, versus Nano-banana 0.281/0.165/3.8. Keep these results separate from competitors’ iterative 3D-optimization budgets. Ablation SSIM/PSNR/LPIPS is full 0.925/17.72/0.395, indicator removal 0.917/15.20/0.545 and pose removal 0.903/14.54/0.565. Compare role/camera contributions within the same task.

Useful for studying view-role separation, reference-signal propagation and generative 3D-editing pipelines. The core network outputs edited images; AnySplat supplies explicit 3D reconstruction. Evaluate geometry preservation, topology changes and physical feasibility after reconstruction. Training addition reverses removal pairs. When a test reference already depicts the target object, group NVS scores separately from free text-conditioned object creation. Current code has distinct add/remove/appearance checkpoints; assess unified and task-specific versions separately. Report pose-estimation errors, reference-editor quality, crops and actual deployment budgets together.

## TouchDream

[TouchDream: 3D Object Completion through Imagined Touch](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_TouchDream_3D_Object_Completion_through_Imagined_Touch_CVPR_2026_paper.pdf)

TouchDream starts with a partial point cloud and the pretrained LSTNet from SymmCompletion to obtain a coarse complete shape. It samples 50 candidate directions on a surrounding sphere and intersects rays with the convex hull to obtain valid touch poses. During training, tactile images rendered from GT meshes are encoded into one-dimensional latents and decoded into fixed-connectivity triangular charts with 25 vertices, with learned rotations/translations aligning charts to the surface. At inference, conditional diffusion predicts clean tactile latents from coarse geometry and poses; decoded charts are merged and sampled into 256 touch points. Cross/self-attention and point-shuffle upsampling refine the point cloud. Imagined touch supplies a learned surface prior; GT tactile images provide training supervision.

PCN reports L1 Chamfer Distance×10³ and F1@1%; ShapeNet reports L2 Chamfer Distance×10³. Preserve each distance definition. KITTI reports FD and MMD together: FD measures input fidelity and MMD adds a completion endpoint. GT skeleton and GT touch use additional geometry information; generated touch uses the coarse-shape prior. Group these conditions by training and inference information. Pose perturbation ablations retain rotation/translation magnitudes, augmentation settings and CD so robustness gains remain tied to the tested input condition.

PCN average CD/F1 is 6.05/0.87 versus SymmCompletion 6.28/0.85 and PointSea 6.35/0.86. Boat CD5.53 versus SymmCompletion5.49 and car7.16 versus PCDreamer6.89 retain category tradeoffs. ShapeNet55/34-seen/21-unseen CD is 0.65/0.59/0.66 versus SymmCompletion 0.69/0.60/0.97. KITTI FD/MMD is 1.43/0.71 versus SymmCompletion2.54/1.72 and PoinTr0.0/8.21, exposing input-fidelity/completion tradeoffs. Table4 generated-touch/GT-skeleton/GT-touch CD is 6.05/6.04/5.93; Table5 symmetry/touch/combined is 6.28/6.05/6.02. At maximum rotation/translation perturbations 0.02/0.01, augmentation changes CD6.183→6.087; the clean-input result is 6.053→6.060.

Useful for comparing local surface priors, global symmetry priors and their combination. Coarse completion determines candidate touch locations and conditions, motivating joint evaluation of initialization errors, concavities, valid touch counts, surface accuracy and cost. Present GT-skeleton/GT-touch reference conditions separately from generated touch. The aggregate 6.7 hours/1200 shapes converts to approximately 20.1 seconds/shape amortized; measure single-forward latency separately. Preserve the evaluation-device wording separately from the training paragraph’s RTX4090. The actual CVF body has 10 pages at8901–8910. Catalogue dates use conference year2026; first-submission and formal publication month/day fields remain empty.

## ShapeGen4D

[ShapeGen4D: Towards High Quality 4D Shape Generation from Videos](https://arxiv.org/abs/2510.06208)

ShapeGen4D builds on Step1X-3D/3DShape2VecSet 3D latent VAE and pretrained 3D DiT. First-frame FPS queries follow the original animated mesh deformation into later frames, aligning latents with persistent physical surface regions. Surface points and normals provide encoding supervision; TSDF decoding and marching cubes produce meshes frame by frame. Frozen single-frame DiT blocks gain zero-initialized spatiotemporal attention over all shape/image hidden states and frame-index 1D RoPE, training only the added layers. Training and inference replicate the same Gaussian diffusion noise across frames and shift denoising-time allocation. Textured output additionally uses global pose registration, pairwise mesh registration and first-frame texture propagation.

Geometry tables report CD, IoU and F-score after GT registration. First-frame azimuth/scale/translation search with truncated CD and ICP estimates a global similarity transform, applies it across frames and adds per-frame translations. Measure raw pose error separately from these registered endpoints. IoU uses a128³ occupancy grid. Gaussian baselines converted to surface points report CD/F and leave IoU empty. Rendering uses LPIPS, CLIP, FVD and DreamSim; input/target-view alignment affects comparisons. Interpret16-frame main tables and8-frame ablations separately.

The16-frame CD/IoU/F result is0.1220/0.3276/0.2934 versus independent Step1X0.1356/0.3033/0.2617, shared-noise Step1X0.1368/0.3149/0.2817 and V2M4 0.1233/0.3023/0.2814. L4GM CD/F is0.1576/0.1932. Rendering on20 videos gives LPIPS/CLIP/FVD/DreamSim0.1359/0.9009/796/0.0966 versus L4GM0.0988/0.9397/302/0.0487, preserving geometry/rendering tradeoffs. The8-frame full ablation is0.1096/0.3346/0.3190; removing aligned queries gives0.1348/0.3230/0.3002, shared noise0.1186/0.3137/0.2962, image states0.1196/0.3332/0.3084 and time shift0.1374/0.3087/0.2861;1D temporal attention gives0.2118/0.1503/0.1462.

Useful for video-conditioned4D meshes, surface correspondence and temporal-attention design. Stratify motion amplitude, global rotation, occlusion, topology changes and local jitter. Accept geometry generation separately from registered topology used for texture propagation. With base model and training data fixed, aligned queries, shared noise and all-token attention ablations isolate their contributions. The read version is arxiv v1 dated2025-10-07; the author project confirms ICLR2026 identity. Keep conference year and first-preprint month separate, retaining the author-version provenance of scientific values.

## Helix4D

[Helix4D: Complex 4D Mesh Generation](https://arxiv.org/abs/2605.26109)

Helix4D extends Trellis2 O-Voxel, Sparse Compression VAE and three flow stages for sparse structure, geometry and material to video-conditioned mesh sequences. O-Voxel stores local geometry, connectivity and material, supporting open surfaces, thin structures and interiors. Tokens exchange information through local temporal windows and a global first-frame anchor. Training uses a GT first-frame latent with flow loss on later frames; sampling uses a clean first frame generated by frozen Trellis2. Parameter-free4D RoPE reallocates low-frequency spatial bands to time with spatial/time shares0.75/0.25, preserving attention width. Compare this design separately from temporal phases stacked onto spatial RoPE.

Helix4DBench reports CLIP, normal-render CLIP-N, ULIP-2, Uni3D, DreamSim, FVD and pairwise human preference. These measure image/semantic alignment and video distributions; evaluate geometry error separately where GT exists. ULIP-2/Uni3D use10K surface points and rendering azimuths are0/90/180/270 degrees. CD-3D uses per-frame ICP; CD-4D fixes the first-frame ICP transform across later frames. Mesh4D comparisons uniformly sample6 frames from16. Group texture-dependent endpoints by available baseline outputs.

Helix4DBench CLIP/CLIP-N/ULIP-2/Uni3D/DreamSim/FVD is0.8723/0.7569/0.4600/0.4063/0.2593/950; pairwise preference against ShapeGen4D is67.9%. ActionBench CD-3D/CD-4D is0.051/0.093 versus ActionMesh0.053/0.081, retaining per-frame shape versus fixed-transform sequence tradeoffs. TexVerse gives0.045/0.097 versus ActionMesh0.056/0.111. Second-stage full/removed-first-frame/removed4D-rotary/removed-proposed-attention CD-3D is0.0464/0.0488/0.0478/0.0467. The separate attention-pattern table gives full-attention/ours CD-4D0.1009/0.0970 and normalized wall time2.3/1.0; spatial attention takes0.4 with CD-4D0.1011.

Useful for topology-changing mesh sequences, open/interior surfaces and dynamic materials. Match first-frame asset sources and state output contracts for per-frame connectivity, vertex correspondence and texture generation when comparing fixed-mesh deformation. Possible holes, transparent-material color shifts and high-frequency temporal jitter motivate separate closure, material and correspondence endpoints. The author homepage confirms NeurIPS2026 acceptance; scientific fields follow the2026-05-25 arxiv v1 HTML body. Verify formal proceedings month/day and formal-body equivalence separately.

## Anchor4D

[Anchor4D: Geodesic-Aware Attention for Video-Driven Mesh Animation](https://arxiv.org/abs/2612.01125)

Anchor4D adds mesh edge-length shortest-path distance to attention logits and selects surface anchors with component-aware FPS. Connected components use negative geodesic distance with a learned bandwidth; cross-component pairs use Euclidean distance with a learned penalty. The motion VAE encoder/decoder share a reference mesh, compressing motion into512 anchors×32 channels and blending local affine motions into per-vertex trajectories. A video-conditioned flow transformer reads frozen Wan2.2 features, camera projections and AllTracker correlations with4 Euler steps. The first step uses video; later steps use tracker feedback projected from current trajectories. Output preserves the input topology and vertex correspondence.

The VAE reports EPE, Last, EPE-Max, Normal, Edge, CD-L1 and novel-view IoU; generation adds EPE-2D and Accel. Position errors use10^-2 of the GT frame-0 bounding-box longest edge, Normal uses degrees, EPE-2D pixels and IoU percent, with equal clip weights. Group fixed frame-0 mesh, oracle GT reset every16 frames and image-to-3D initialization protocols separately. Gaussian methods leave correspondence-based EPE undefined. Preserve version provenance for current released/reproduced checkpoints and paper HTML tables.

The paper HTML500-clip main table gives EPE/CD/IoU/time5.00/2.19/76.4/4.4 seconds versus fine-tuned R-DMesh8.39/3.92/70.0/9.1 seconds. VAE mean EPE is0.405 versus0.452 and CD-L1 is0.285 versus0.342; Last0.659 versus0.594 and Deform EPE0.519 versus AAM0.472 retain endpoint tradeoffs. Geodesic/Euclidean/no-bias VAE EPE is0.405/0.803/0.860 and generation EPE5.00/5.61/5.59. Component-aware sampling reduces clips lacking anchor coverage from174 to16 among464 clips, with VAE EPE0.439→0.405. Removing the tracker changes EPE5.00→5.45 and EPE-2D9.3→10.7, while Edge4.58→4.30. Current released repository EPE/CD/IoU5.01/2.20/76.3 and VAE Last/CD0.661/0.286 are separate from paper rows.

Useful for fixed-topology mesh motion, local cross-talk, correspondence and compression. Measure CTE for surface-neighbor, spatially close and cross-component point pairs, alongside mean/worst vertex errors, edge changes and long-sequence drift. Fixed topology preserves existing connectivity and UV along trajectories; emerging/splitting topology is a separate task. Initial reconstruction fusion, video completion and camera errors propagate downstream. The current repository reproduction schedule flow110K+corr5K differs from paper106K/last4K. Author reproduction results and this static reading remain separate.

## Author implementation configurations and versions

### GIFSplat

[GIFSplat: Generative Prior-Guided Iterative Feed-Forward 3D Gaussian Splatting from Sparse Views](https://github.com/terencepp/GIFSplat)

The author implementation initializes from AnySplat and reads observation/prior feature residuals. Observed RefinementHeadCfg defaults are enabled=False,num_refine=3,num_blocks=6,state_channels=256,num_heads=4,window_size=128,grid_resolution=384 and loss_weights=[0.4,0.3,0.3]; experiment configuration determines active branches. Match configuration, checkpoint, views and refinement rounds when comparing observation-only and DiFiX-cue branches. Author-owned source declares CC-BY-NC-4.0; AnySplat-derived and other components retain their own terms, with model/data conditions checked separately.

### OMGTex

[OMGTex: One-stage Multi-style Facial Texture Reconstruction without Geometry Guidance](https://github.com/XZT24/OMGTex)

The author infer.py example uses FLUX.1-dev,single-condition LoRA,512×512 output,cond_size=512,max_sequence_length=512,25 steps,guidance_scale=3.5 and gradient_guided_refine=False. Specify this switch and the actual checkpoint when comparing base diffusion output,gradient-guided texture alignment and subsequent texture optimization. The repository describes two checkpoint variants; report fidelity and style generalization by selected version. Author-owned source has a root MIT license; EasyControl and FLUX model conditions are separate.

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
