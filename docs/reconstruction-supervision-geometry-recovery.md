# Reconstruction supervision and structured geometry recovery

## Contents

- [Observed-scene reconstruction as a research resource](#observed-scene-reconstruction-as-a-research-resource)
- [Inputs and supervision](#inputs-and-supervision)
- [Metrics preserve different freedoms](#metrics-preserve-different-freedoms)
- [Controlled comparisons and resource routes](#controlled-comparisons-and-resource-routes)

## Observed-scene reconstruction as a research resource

[NAS3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html) learns cameras and explicit Gaussian geometry from images by rendering held-out target views with predicted camera parameters. Its role here is a neighboring reconstruction and geometry-supervision route: one can study how image consistency trains a transferable representation and how camera uncertainty affects geometry. Its inference reconstructs an observed scene rather than sampling a new scene distribution from a text prompt.

[BrepGaussian](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) recovers an observed CAD object through feature-aware Gaussian reconstruction and analytic primitive fitting. Patch/edge supervision creates a structured point cloud from which surfaces, curves and topology are assembled. It is useful for studying the transition from geometric observations to an editable representation, with explicit input/annotation costs and primitive-family limitations.

## Inputs and supervision

NAS3R context tokens only attend to context, so Gaussian reconstruction is separated from target-view information. Target tokens may attend to both sets to estimate target cameras. Training can therefore use target images for target-pose prediction without passing target features into the context Gaussian branch. At inference only context images are required. A predicted-target-pose NVS score jointly tests camera and representation quality; target-camera rendering isolates a different part of the pipeline.

The random-initialization NAS3R configuration reuses VGGT/MASt3R architecture ideas, while the pretrained configurations load their learned weights. Keep these separate from known-intrinsics-I and supervised depth fine-tuning. RGB/LPIPS reconstruction is the training signal; absence of3D initialization and labels is a narrower condition than absence of every learned perceptual feature.

BrepGaussian's main ABC-NEF protocol uses50 views/object and approximately three minutes/object of manual SAM-mask correction. Its automatic-mask ablation gives F1 0.8621 versus manual0.8941 and vanilla SAM0.8259. These Table6 values differ from the main patch table's0.9040. Keep mask preparation and the exact experiment row with each result. Point-cloud baselines using target geometry also receive different information from baselines using the reconstructed densified points.

| Method | Input and actual task | Supervision/conditioning | Population and resource record |
| --- | --- | --- | --- |
| NAS3R | Context images→Gaussians/cameras/depth and NVS of an observed scene | RGB/LPIPS; random/pretrained3D initialization and known intrinsics separate | RE10K/DL3DV train and cross-domain tests; context/target counts, video IDs and camera assumptions |
| BrepGaussian | Multi-view CAD images→labeled points→fitted B-Rep | Main50 views and manually corrected masks; automatic-mask variant separate | ABC-NEF IDs, per-view masks,20000 target points and observation/annotation budget |

Source licenses, scene/object families, training overlaps and versioned camera/mask files accompany each population. RE10K/ACID/DL3DV/DTU NVS tests, ScanNet++ pose tests and BlendedMVS depth/finetuning tests serve different tasks. ABO/smartphone B-Rep examples are qualitative and do not enlarge the synthetic main-table sample count.

## Metrics preserve different freedoms

NAS3R's random two-view RE10K PSNR is23.130 versus SelfSplat19.152. VGGT initialization yields25.888, and increasing two context views to ten yields27.093 under the corresponding view-count experiment. Initialization and added observations explain different changes. In the data-source ablation, ScanNet++ poseAUC10 is19.2 with RE10K training and19.1 with DL3DV, while combined data gives24.5. Preserve metric-specific outcomes instead of assuming every data substitution improves every task.

BrepGaussian patch matching uses directional mean nearest distance with threshold0.08. Multiple predicted fragments can match one target patch; precision/recall respond differently to oversegmentation and merging. A one-to-one assignment and an object-level valid-B-Rep rate would test additional properties. Report surface/curve CD separately at the table×10^-2 scale and HD at×10^-1.

With the same labels, BrepGaussian curveCD5.01 improves on Point2CAD5.42, while surfaceCD4.90 compares with3.38. Removing edge supervision improves surfaceCD to4.63 but worsens curveCD to5.83. Curve fidelity, surface proximity and coherent topology are complementary endpoints. Explicitly measure closure, valid trims, self-intersections and primitive coverage when evaluating editable assets.

## Controlled comparisons and resource routes

1. Fix the task: recovering an observed object, learning a representation from images, or generating a new asset. Keep useful neighboring methods in the comparison while preserving their actual inputs and outputs.
2. Separate random initialization, pretrained weights, intrinsic metadata and manual annotations. Match context/view count, camera assumptions, mask assistance and primitive families.
3. Evaluate camera error, rendering, depth/surface distance and structured-model validity independently. Preserve matching direction, thresholds, coordinate units and one-to-one versus many-to-one correspondence.
4. Record all per-object fitting and human preparation time. Separate qualitative real observations from quantitative synthetic benchmarks and aggregate uncertainty by scene/object.

The [NAS3R author repository](https://github.com/ranrhuang/NAS3R) provides its MIT encoder/decoder/wrapper implementation. The [BrepGaussian author repository](https://github.com/yjx2851/BrepGaussian) provides Gaussian training and primitive-fitting entry points. Their backbones, rasterizers and source assets have separate configuration and access conditions. These resources connect image supervision and structured recovery to broader work on3D representations and editable generation.

## Observed-instance adaptation and new-asset generation

[ELITE](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html), first submitted 2026-01-15, reconstructs an observed identity as a drivable Gaussian avatar using three real frames plus enhanced images. [TeHOR](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html), first submitted 2026-02-23, jointly reconstructs the observed human/object instance using interaction descriptions extracted from its image. Both use 2D generative models, while their endpoints target instance reconstruction, identity or contact. Compare them with observation-preservation and test-time adaptation modules under those interfaces.

TeHOR aligns human roots before evaluation; mesh contact F1 requires SMPL-X topology and a 5 cm threshold. Dagger Gaussian centers have no identical contact-F1 endpoint. Open3DHOI object CD 16.701/contact 0.412 accompanies Collision 0.047 versus pre-optimization 0.040 and PHOSA 0.044, so report penetration alongside contact gains. Pinned postprocessing uses threshold 0.2 then separately translates whole human/object meshes; the paper describes 5 cm local-vertex adjustment. Harmonize coordinates and postprocessing before comparing versions.

ELITE adds generated supervision beyond 3 real frames; the final 600 frames evaluate self re-enactment. Independent units are identities, not consecutive frames. Final-avatar CSIM 0.7396 and enhancer-image 0.9725 measure different populations. Twenty versus 400 minutes means 20-fold per identity; 0.3 versus 18 seconds means 60-fold per image. Full cost includes FLAME tracking, prior training, enhancement images and both adaptation stages.

## Separate shape, function, camera and alignment endpoints

[Affostruction](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html)

Depth/camera information fuses multiview RGBD DINOv2 features into a shared sparse voxel grid. Averaged features at overlapping coordinates plus3D position encodings condition a TRELLIS structure flow to generate unobserved surfaces; existing SLAT/mesh decoders produce complete objects. A separately trained CLIP-text-conditioned sparse flow predicts affordance logits with frozen structure/text encoders, using BCE+Dice on the target recovered from ε−velocity. Heatmap visibility selects the next observation from40 hemisphere cameras. Complete-shape generation and subsequent functional grounding have separate endpoints.

Toys reconstruction reaches IoU32.67/CD.2427/F.0997 against TRELLIS19.49/.3694/.0496 and RGBD MCC21.11/.3299/.0648, with RGB/RGBD inputs grouped separately. GT-shape aIoU19.1 exceeds Espresso13.6, while AUC72.0 trails79.0 and MAE.217 exceeds.111. Partial scores9.26/.1044 compare with MCC+Espresso4.74/.1354. Active-view aIoU is9.2 versus random6.2 at the second view,12.4 versus11.0 at the fourth and13.3 versus13.2 at the eighth; its advantage shrinks with larger budgets. On A6000, reconstruction4.74s+affordance2.46s=7.20s with16.35GB peak versus MCC pipeline35.37s/4.36GB: faster inference uses more memory.

Useful for object-centric completion and functional prediction with calibrated RGBD. Multi-object demonstrations use SAM3D separation and do not jointly validate multiview active capture. A fixed voxel domain bounds conditioning tokens while per-view DINO encoding/projection grows with observations. Paper view selection renders a heatmap mesh; the release defaults to voxel raycasting with mesh opt-in. Fix finite ray samples versus mesh surfaces before comparing scores. The release README separately reports reconstruction36.27 and partial11.56, distinct from paper32.67/9.26. Occlusion-induced geometry errors propagate to affordances; incorrect initial heatmaps can misdirect later views. Robot grasp success needs independent evaluation.

[CUPID](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html)

A TRELLIS cascaded flow jointly samples occupancy and a UV cube, assigning each3D voxel an input-pixel2D coordinate. Correspondences determine a camera matrix decomposed into K/R/t. The second stage samples DINO features at estimated-pose projections, compresses them through the SLAT encoder and adds shallow convolutional detail, concatenating these with noisy latents to condition shape/appearance flow. Outputs are complete canonical meshes/Gaussians. Probabilistic complete-object generation jointly modeled with camera correspondences is the conditional-generation endpoint. Scenes segment/generate objects independently, then compose them using a MoGe pointmap and Umeyama similarity transforms.

Input PSNR is30.05 versus OpenLRM26.41 on Toys and28.68 versus25.79 on GSO. GSO visible mean CD1.823 improves on OpenLRM3.741 but trails MoGe1.743 and VGGT1.396. Toys mean CD2.534 trails MoGe1.284 while median.236 improves on MoGe.581, exposing tail-error versus typical-sample tradeoffs. Full3D CLIP ViT-B/16 is.9501 versus TRELLIS.9465; ViT-L/14 is.9291 versus.9210, both4-view semantic endpoints. PAC with GT coarse geometry/pose reaches PSNR34.86, while first-stage sampling reaches30.05 versus the same sampled baseline27.47. Preserve GT versus complete-pipeline results.

Useful for masked single-image complete-shape generation and joint camera inference. Mask boundaries, centered synthetic training and baked-in lighting affect real inputs. Scene composition still uses a global MoGe pointmap and per-object similarity alignment. Preserve the distinction between the paper’s occlusion-aware training and the pinned release README’s non-occluded-assets interface restriction. Release pose_solver defaults to dlt, with epnp optional; selected files establish dispatch only, with numerical solver/RQ helpers absent from this selection. 4-view CLIP and aligned visible points provide semantic/visible-surface evidence; hidden-surface truth and material disentanglement need separate protocols.


## Identity reconstruction, view deformation and generative guidance

[OMGTex](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html)

A conditional LoRA on FLUX .1.DEV learns face-image-to-corresponding-UV texture mapping with flow matching. A specialized texture-landmark detector and squared L2 energy against canonical positions provide iterative inference-time gradient correction. CANVAS pairs use AvatarTex3D geometry/NICP registration, projection/completion and StyleGAN optimization, followed by FLUX.Kontext augmentation and artist revision. Editing replaces single/double-stream features and supervises intermediate block groups to separate identity, style and regions. The primary task reconstructs the corresponding face texture.

CANVAS gives PSNR27.22/SSIM .77/LPIPS .26/FID43.55 versus FreeUV24.46/.75/.31/50.89. Removing gradient guidance gives 25.16/.73/.30/50.19 and landmark L2 of 2.98 versus full 1.35. ControlNet gives 25.93/.75/.29/48.64 with L2 of 2.64. FFHQ full 29.75/.82/.18/28.12 trails optimization-based AvatarTex30.03/.85/.16/22.15; LPFF full gives 28.92/.80/.23/36.78. Style/eyebrow/mouth edits are mainly qualitative, without a complete local-preservation success rate.

Useful for canonical UV reconstruction of an observed identity and its style/regional editing. Canonical UV, specialized landmarks and geometry-built training targets are structural priors. Rendered gains alone do not establish new object geometry, PBR decomposition or arbitrary-topology transfer. Main evaluation targets same-identity reconstruction; editing distributions and local preservation have separate tests. Match identity families and rendering geometry when comparing style generalization/occlusion recovery. Retain the reported 7s condition; unknown steps/hardware prevent interpreting one-stage as1 NFE.

[FISHuman](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html)

Dual-stream Wan2.1 LoRA first learns RGB/normal distributions, then replaces1 of every 4 shared DiT blocks with a cross-modal module. Second-stage training disables cross-modal attention with 30% probability. Inputs include the observed image, estimated normals and DWPose; an independent repose model optionally prepares an A-pose. Normal/silhouette differentiable rendering optimizes canonical mesh vertices with split/collapse/flip. A separate view-index MLP predicts offsets from detached coordinates. Laplacian and edge-length-difference ARAP regularize deformation; each deformed view fits one shared UV map. The final output is the front-view deformed mesh.

On 2K2K, CD .817/P2S .778cm, NC .858 and PSNR24.49/SSIM .917/LPIPS .086 compare with PSHuman1.133/1.062, .828 and 23.03/.906/.105. Sizer gives CD1.243/P2S1.161, NC .768 and PSNR20.38 versus PSHuman1.570/1.462, .753 and 19.61. Without CMA, PSNR23.14/SSIM .9064/LPIPS .1015; without 4DR,23.87/.9142/.0970; full 24.49/.9173/.0858. Video/geometry/UV stages take5min/2min/10s separately, beyond one feed-forward pass.

Useful for inverse reconstruction and occlusion completion of a person from one image. Video priors generate guidance; the 3D stage fits that case’s renderings/normals. View-conditioned deformation absorbs guidance differences; physical motion and canonical uniqueness need independent constraints. Report front-view mesh export, external A-pose conversion and standard rigging budgets separately. Arbitrary-pose errors and qualitative animation/garment edits concern different populations. Retain the roughly 7min10s pipeline and training-overlap conditions; this main table does not directly test real-motion reconstruction or new-identity distribution coverage.


## Representation supervision, state queries and complete outputs

[TopoMesh / Topo-VAE](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html)

Topo-Remesh dilates using the maximum distance to planes incident to the nearest surface point, with GPU voxelization/flood-fill/ODC extraction into DMC. Shared-query local voxel–point cross-attention aggregates points inside each cell. A sparse VAE separates occupancy topology from geometry magnitudes/displacements, enabling aligned vertex/connectivity/normal supervision. Training uses GT-occupancy teacher forcing and GT narrow-band pruning; inference predicts topology. Image generation uses two-stage latent flows, replacing the first TRELLIS structure stage with a VecSet model.

TopoBench F1-Sharp is 0.932 versus SparseFlex0.873, while CD1.882 trails1.840 and F1 0.917 trails0.920. Dora F1-Sharp is 0.915 versus 0.844. Table2 uses56006×8 latents versus SparseFlex244691×8 under the stated resolutions. Toys4K generation FID/KID is 42.48/4.63 versus Direct3D-S2 at 45.33/5.47. Single-shape render-loss/mesh-loss CD is 1.731/0.150, a different population from overall AE gains. Separate mean remeshing18.5 seconds from the 14.6-second example.

Useful for native mesh-level supervision, sharp-feature preservation and latent3D generation. DMC correspondence is defined against remeshed targets, so measure original-asset conversion errors separately. Finite voxels can lose subvoxel thin structures. GT topology/pruning and quad splitting into4 training triangles versus 2 inference triangles differ from predicted-topology inference. Report sharp features, full surfaces, holes/connectivity and generation separately. High-resolution sparse voxel counts and two generation stages determine complete costs.

[RnG / KV-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html)

VGGT-initialized24-layer frame/global attention processes DINO source-image and Plucker target-ray tokens. A camera head estimates source poses; two DPT heads predict target RGB and point maps. Source queries see only source keys; target queries see source and target keys. Cache source KV per layer and compute only target branches for later queries. This directionality keeps reconstruction state independent of target selection and supports hidden-surface completion. Printed Eq3 multiplies logits by a mask, whereas the pinned bool SDPA mask actually excludes entries; preserve the distinct literal operations.

GSO PSNR/CD is 26.276/0.0067 versus VGGT+LVSM19.394/0.0260. LVSM with GT cameras achieves higher PSNR27.522 under a different condition. Caching changes single-target latency 213→85ms and memory 8.12→7.10GB, with FLOPs12.26→2.29T. The 15K full-attention PSNR24.861 slightly exceeds masked24.856: directionality and reuse are the main mask benefits. VGGT-initialized15K reaches 24.856 versus scratch20.784; analyze this separately from the main113.5K-object/40K-step scaling effect.

Useful for completion, novel-view RGBD and repeated state queries of static objects from unposed views. Main quantitative endpoints recover the same observed identity under GT alignment; hidden-surface inference and independently sampled new-asset distributions need different evaluations. Center-facing cameras and normalized scale constrain real-scene transfer, while accumulated point maps can retain noise or layering. The pinned implementation hard-codes1029 target tokens, so new resolutions require matching mask/position protocols. The 85ms result measures one target query, not complete mesh fusion.

