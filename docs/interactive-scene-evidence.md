# Evidence for interactive assets and explorable scenes

## Match evidence to the downstream claim

[PhysForge](https://proceedings.mlr.press/v306/yang26cf.html) combines semantic physical planning with continuous joint prediction. [CRAG](https://proceedings.mlr.press/v306/jiang26ab.html) couples fragment alignment with generated complete geometry. [SphericalDreamer](https://proceedings.mlr.press/v306/schnepf26a.html) expands a colored point-cloud scene through panorama fusion. Test physical parameters, part placement, rendered coverage and successful interaction as separate outputs.

## Dataset units and information conditions

| Method | Data/evaluation unit | Input conditions | Metrics and controls |
| --- | --- | --- | --- |
| PhysForge | 150K attribute-annotated objects; continuous joints from separate Mobility data; tests200/1000/1000/340 objects or cases | Image, initial voxels and optional mask; some baselines receive GT part counts | Geometry, physical-property errors and joint errors; preserve five-category/all-category scope and cm/m units |
| CRAG | 15563/3903 PartNeXt training/assembly shapes;4626 generation shapes | Fragments with optional reference image; completion baselines receive oracle pre-alignment | Pose/part accuracy, generated shape quality and decoding failures; retain separate task populations |
| SphericalDreamer | Text-prompt scenes, N panoramas per world and60 camera poses per scene | Generated image/depth priors and scale-aligned evaluation worlds | BRISQUE and projected-pixel coverage under three trajectory types; unique scene counts differ from view counts |

Complete asset-level overlap, access/license conditions and split identities need explicit dataset records before reusing these collections. The selected paper setups leave these fields partly unspecified.

## Semantic attributes and physical performance

PhysDB's150K objects carry human-screened model annotations. Numerical joint supervision is a separate source. PhysForge's PhysXNet scale MAE11.04 cm and PhysDB scale MAE0.37 m belong to different populations and units. Functional-text CLIP and plausible attributes evaluate semantic agreement; downstream tests should add measured joint motion, contact/collision behavior and task success under a fixed simulator/controller budget.

## Coupling and input information

CRAG's matched-image ablation changes PA/CD from62.29/2.69 for assembly-only to65.89/2.40 for joint assembly/generation. This comparison holds image access fixed. The image-only TripoSG generation comparison supplies CRAG with fragments as additional information. Keep the4626 generation-shape denominator separate from3903 assembly shapes; decoding failures and geometric means need their own denominators. A valid mesh and a low CD still leave semantic part correspondence and physical contact to evaluate.

## Coverage and construction cost

SphericalDreamer coverage0.999 counts non-background projected pixels along sampled poses. Assess geometry, walkable surfaces and collision-free paths separately. The harmonic blend minimizes graph displacement variation under fixed boundary displacements; accurate boundary depths and an anchored graph matter, and smoothness alone does not guarantee an injective deformation.

Table10 reports N=3 total39m19s on one A100, including2m36s video rendering. Harmonic blending takes14m41s, or37.3% of that reported total. Preserve these timing boundaries when comparing image-model acceleration or panorama counts. The separate component ablation gives coverage0.9993 for LDP+HB and0.9835 for interpolation, so compare appearance, coverage and solve cost together.

## Development path

Layered panorama lifting expands visible scene coverage; graph alignment connects neighboring local constructions. Joint fragment/shape flows add observed geometric constraints to learned priors. Physical blueprints add attributes and numerical articulation as explicit outputs. Their shared direction is to expose intermediate states that can be checked independently: boundary depth, fragment pose, joint axis and downstream interaction each get a corresponding protocol.

## Local-to-world alignment and de-occlusion conditions

[Pano3DComposer / Alignment-VGGT](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html)

Project panorama masks into perspective crops to reduce local ERP distortion. TRELLIS generates canonical objects by default, optionally Amodal3R for severe occlusion. Alignment-VGGT takes the target crop, generated multi-view renderings and known K/local cameras, predicting rotation/translation/anisotropic scale and composing relative-pose chains into object-to-world transforms. Offline fitting uses bidirectional CD to GT meshes or partial GT-RGBD-point-to-generated CD plus masks for pseudo-geometry supervision. Train with sign-aligned quaternion L1, translation/scale, mask and CD losses. Inpaint backgrounds with LaMa/DiT360 and reconstruct Flash3D-style GS with Depth-Anywhere, then compose assets. C2F rerenders and predicts rigid increments while fixing scale.

Main3D-FRONT: CD-S0.0787/CD-O0.0765/FS-S0.6923/IoU-B0.5679,20s; C2F0.0784/0.0762/0.6930/0.5699,24s. GT pseudo-geometry oracle CD-S0.0119/IoU0.8141 is a separate upper bound. Background inpainting0.02s/GS0.16s; generation about4s/alignment0.36s per object; refinement0.18s per step. Within Table3, CD-S changes from CD-only0.8688 to+PGD0.1266 to+mask0.1120; no-camera0.1850. Keep these ablation runs separate from main-table0.0787.

Pseudo-geometry training requires GT meshes/depth and offline fitting; isolate supervision, generated assets and pretraining overlap. Partial directed CD weakly constrains hidden backsides. C2F monitors estimated-depth residuals, separately from true pose/size correctness.20s depends on object count, generator and background branch. Real-panorama/text results are mainly visual, without complete collision/dynamics/robot-task protocols. Release multi-panorama, Amodal3R/OmniVGGT/DepthAnything3 defaults and upright interfaces differ from the paper’s single-panorama TRELLIS/Alignment-VGGT/Depth-Anywhere profile; compare versions explicitly.

[SceneMaker](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html)

Grounded-SAM supplies masks and MoGe unprojects scene/object points. Fine-tune Flux Kontext with10K de-occlusion triplets; feed completed images to Step1X-3D. Pose flow matching denoises R/T/S from Gaussian noise:6D rotation, separate rotation/translation/size encoders plus geometry make 4 tokens per object. Local self-attention acts within objects and global self-attention across them. Rotation cross-attends canonical crops/normalized points; translation/size attend scene images/points. Freeze3D VAE, DINOv2 and point encoders; train pose MLPs/DiT.

De-occlusion PSNR15.03/SSIM0.7566 versus Flux Kontext13.91/0.7309; object CD0.0409/FS0.7454 versus Amodal3R0.0443/0.7124. MIDI scene CD0.051/FS0.5642/IoU0.671 versus MIDI0.080/0.5019/0.518. Open-data mixing improves open CD0.1538→0.0285 while indoor CD0.0381→0.0470/FS0.6840→0.6312 regress. GT-mesh pose ablation full CD0.0242/IoU0.7555; no-LSA CD0.0293 is worse while IoU0.7733 improves; no-LCA0.0274/0.7882 also trades off metrics. Complete points CD0.0064/IoU0.8550 uses extra information.

De-occlusion/single-image3D completion learn plausible priors; hidden true geometry requires separate observations. Report indoor regressions alongside open-domain gains. Pose normalization, estimated depth and mask errors propagate into layout. Quantitative dense-scene tests are needed beyond2–5 training objects. Separate GT-mesh/complete-point upper bounds from final pipelines, retaining local-attention IoU exceptions. The author release declares Flux Kontext+Step1X-3D upstream components; selected pose YAML uses16 layers/50 steps/sep_both. Preserve this version separately from the24-layer body diagram and experimental generator configuration. Complete end-to-end time/memory/model-call budgets remain unspecified.


## FlashWorld

[FlashWorld: High-quality 3D Scene Generation within Seconds](https://arxiv.org/abs/2510.13678)

A dual-mode DiT initialized from WAN2.2-5B-IT2V predicts multi-view latents in MV mode and decodes1024-channel auxiliary features into depth/quaternion/scale/opacity/SH in3D mode. Camera rays locate pixel-aligned Gaussians;3D denoising renders and re-encodes the current Gaussian state. DMD2 distills a four-step3D student using a frozen MV real-score teacher and an updated fake-score network. A0.1-weight cross-mode consistency term connects a shared-DiT MV student to regularize local floating/duplicated artifacts.

Text endpoints are Q-Align IQA/IAA,CLIP IQA+,CLIP Aesthetic and CLIP Score. WorldScore reports3D/photometric consistency,object control,content alignment,style consistency and subjective quality. Authors replace anchor-only evaluation with randomly sampled frames within intervals and remove camera control. Keep the six-metric arithmetic mean separate from the original official protocol. IQA/VLM scores are perceptual/proxy endpoints;geometric truth,hidden surfaces and physical feasibility require independent tests.

In v1 Table1,T3Bench/DL3DV/WorldScore each contain200 prompts;Q-Align IQA is4.12/3.96/3.76 and CLIP Score27.68/27.63/29.13. Retain T3Bench Director3D CLIP Score27.84 and this method’s CLIP Aesthetic4.49 versus4.70. Table2 WorldScore components are85.87/86.72/49.61/53.96/81.52/54.63,mean68.72;LucidDreamer reports90.37/90.20/43.48/59.41/66.41/48.02,mean66.32. This method’s9 seconds uses1 H20;Table2 baselines use1 H100. Table1 text-task timings are reported on a single H20.

Useful for testing how high-quality MV teachers transfer through render/re-encode constraints into few-step Gaussian students. In Table3,CMC removal/full-model DL3DV Q-Align IQA is4.02/3.96 and CLIP Score27.90/27.63;retain this tradeoff with qualitative floating/duplication observations. Match inputs,trajectories,resolution and seeds to measure floating fractions,hidden surfaces and local geometry. Image-conditioned baselines use author-project videos with ViPE-estimated cameras and support protocol-specific qualitative comparisons. A shared Gaussian state links renderings of the same representation;depth,support,mirror and articulation accuracy require independent measurements. Public source uses Apache-2.0;training source access is through an author form. Source,dependency,data and weight conditions apply separately.

## PixWorld

[PixWorld: Unifying 3D Scene Generation and Reconstruction in Pixel Space](https://arxiv.org/abs/2607.05373)

Partition posed views into clean/noisy subsets and supervise Gaussian renderings with pixel-space flow matching. Each stream has independent QKV/MLP/adaLN projections; concatenated tokens undergo joint attention, with shared text cross-attention and time embeddings. Predicted depths unproject pixel-aligned Gaussian centers, with additional heads predicting their attributes. At least 1 clean view conditions generation; all-clean inputs perform reconstruction. Geometry perception matches frozen π³ multi-view features by cosine distance, stopping reference-branch gradients and backpropagating through rendered views.

NVS uses PSNR/SSIM/LPIPS. VBench endpoints measure I2V subject/background and image/aesthetic quality. Camera evaluation recovers poses with π³ and computes AUC@30/15/5 degrees. Training and pose evaluation share π³, so add an independent estimator and geometric ground truth. The official 7-metric WorldScore mean and FlashWorld v1’s random-frame 6-metric mean retain separate protocols. Match GT input poses and optional text; LVSM is the text-free information group. Report interpolation, extrapolation, first-frame and bidirectional conditions separately.

Table 2 single-image generation gives RealEstate10K PSNR/SSIM/LPIPS18.88/0.702/0.325 and AUC@5=0.614; DL3DV gives 16.50/0.527/0.449 and 0.485. Table 1 4-view reconstruction PSNR is 26.21/23.18, a separate task. Controlled full/geometry-removal ablations give PSNR19.12/17.99, LPIPS0.310/0.332 and AUC@5=0.642/0.562; retain I2V subject0.972/0.973. The official seven-metric WorldScore mean is 71.04 versus FlashWorld70.85 under that protocol; retain individual endpoint tradeoffs.

Useful for separating rendered-image objectives, depth pseudo-labels and 3D feature supervision. In v1 Table 9, the undistilled model uses 8 key frames, 100 NFE and 15 seconds on 1 A100-SXM4-80G; FlashWorld uses 24 frames, 4 NFE and 10 seconds. Keep resolutions and view budgets explicit. The current author release converts a5B Wan model and its launcher disables geometry loss by default; the paper trains1.044B from scratch. Match initialization, loss switches, data and resolution to the actual configuration. Pair pixel errors and shared3D representations with hidden-surface, collision, reflection/articulation and extrapolation-geometry tests. Source, data and weight licenses apply separately.

## Lyra

[Lyra: Generative 3D Scene Reconstruction via Video Diffusion Model Self-Distillation](https://arxiv.org/abs/2509.19296)

Freeze GEN3C video generation and its RGB decoder; train a 3DGS decoder by matching renders to generated multi-view RGB. Patchified latent and Plücker-ray embeddings are added. Two reconstruction blocks each contain 1 Transformer and 7 Mamba2 layers, with width 512 and 14 output channels for position, scale, quaternion, opacity and RGB. Scale-invariant ViPE pseudo-depth regularizes geometry; opacity regularization and pruning retain the highest-opacity 20% of Gaussians. Original body: [author v1 HTML](https://arxiv.org/html/2509.19296v1).

Report PSNR/SSIM/LPIPS separately for real targets and synthetic teacher consistency. Several Table1 baselines use numbers reported in their own papers. BTimer uses the same GEN3C-generated sequences but samples 12 frames; keep its view budget explicit. Separate decoder-forward time from render-only time under 6×121×704×1280 input, and both from complete GEN3C generation. Gaussian counts progress from 654213120 per-pixel primitives to 10222080 after 8×8 spatial compression and 2044416 after retaining 20%.

RealEstate10K PSNR/SSIM/LPIPS is 21.79/0.752/0.219; DL3DV is 20.09/0.583/0.313 and Tanks and Temples is 19.24/0.570/0.336. Lyra OOD full gives 24.77/0.837/0.224, joint-view-fusion removal 17.73/0.632/0.446, and depth removal 24.31/0.811/0.247. Full decoder forward takes 3213 ms versus Transformer-only 20922 ms; pruned/unpruned rendering takes 18/30 ms. Dynamic evaluation on 100 source videos gives 23.07/0.779/0.231 versus BTimer 20.29/0.687/0.315.

Useful for comparing explicit 3D decoding of video priors, cross-view fusion and pseudo-depth. Self-distillation plus real data gives 24.74/0.823/0.236 on this synthetic teacher distribution. Keep BTimer’s 12-frame input and this method’s 726-frame input separate; 18 ms is a rendering stage. Robot demonstrations convert through 3DGUT to USDZ and Isaac Sim 5; collision, contact and task success require independent measurements. Official ICLR 2026 membership and the read 2025-09-23 author-v1 HTML are separate observations. Formal-PDF equivalence is unverified and formal publication dates remain empty. The author repository now contains Lyra-1/2; pinned source, licenses and model conditions remain separate checks.

## LucidLyra

[LucidLyra: Feed-Forward Generative 3D Scene Reconstruction and Joint Understanding via Multi-Task Distillation](https://arxiv.org/abs/2610.40495)

Distill RGB, RADSeg semantics and SAM/SAM2 instances from frozen video-generated multi-view latents into a Gaussian decoder. Input-image C-RADIOv3 features condition a shared trunk; reconstruction and understanding branches each use 7 Mamba2 and 1 Transformer layer. Each Gaussian carries 128-D semantic, 12-D object and 4-D part features. Shared-first-frame masks propagate along trajectories; track pooling yields semantic centroids. Direct per-Gaussian semantic loss complements rendered-feature loss. HDBSCAN groups instances within predicted semantic classes.

Static evaluation samples frames 0/20/40/60/80/100/120 from 6 trajectories; dynamic evaluation uses 0/40/80/120 from 6 trajectories. PSNR/LPIPS measure RGB. mIoU/mAcc use ADE20K classes present in each reference scene; instance predictions and references are clipped to annotated thing regions. Tube IoU sums intersections/unions across observations. At thresholds 0.25–0.75 in 0.05 increments, Hungarian assignment maximizes the count of qualifying one-to-one matches; pool TP/FP/FN across scenes. TrackPR is precision×recall and mTrackPR averages 11 thresholds, with zero-denominator ratios set to 0. This metric differs from ranked AP and IDF1.

Static SDG base PSNR/LPIPS is 25.02/0.186, mIoU/mAcc 64.1/79.2 and mTrackPR/TrackPR25 21.5/29.3. LucidLyra+ retains RGB and gives 67.9/81.7 and 22.0/31.1. ADE20K-conditioned base gives 24.72/0.199, 49.8/65.6 and 18.5/29.7; + gives 53.7/71.6 and 18.5/28.5, retaining the TrackPR25 decrease. Dynamic base gives 21.88/0.252, 53.2/69.3 and 11.7/19.7; + gives 62.6/79.3 and 12.3/20.4. Lyra RGB is 22.16/0.248. Removing C-RADIO gives mIoU 56.9 and mTrackPR 14.9. On a single A100 80GB, video latents to final RGB/semantics/instances takes 2.1 minutes, or 2.3 minutes for +.

Useful for joint evaluation of generated geometry, semantics and grouping. LucidLyra+ anchors semantics with input-image RADSeg+, changing semantic readout and derived clustering while retaining geometry/appearance. The 128-D projector gives ImageNet top-1 76.61 versus native 1152-D 83.50; 256-D training exceeds the tested 80GB budget. Shared-first-frame masks determine supervised instance coverage; test later-disoccluded objects separately. Dynamic GS states decode independently at queried times, with cosine-threshold 0.2 prototype matching; fixed topology and post-occlusion identity need independent checks. The 2.1-minute budget includes postprocessing and excludes upstream video generation, while baselines start from existing Lyra GS. Simulation collision proxies, OmniPaint edit completion and Pixal3D/PARTICULATE asset conversion use external modules with separate physical/topological contracts. Resource comparisons track the decoder, teacher preprocessing and downstream simulation, editing and asset-conversion modules as separate components.
