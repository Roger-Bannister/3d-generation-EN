# Scene feasibility and assembly contracts

## Match construction stages to the claimed outcome

[SceneSmith](https://proceedings.mlr.press/v306/pfaff26a.html) combines hierarchical placement, asset acquisition, collision projection and physics settling. [ZoneMaestro](https://proceedings.mlr.press/v306/zhang26fl.html) internalizes zone/graph layout decisions through SFT and geometric RL rewards. [SPADA](https://proceedings.mlr.press/v306/zheng26q.html) repairs parametric assemblies with execution and tests. Evaluate generated state, postprocessed geometry, simulator behavior and task/contract success at their respective stages.

## Physics scores with explicit thresholds

SceneSmith COL is the fraction of objects penetrating another collision shape by more than1mm. STB uses5 seconds of gravity simulation at1ms steps, with displacement<1cm and rotation<0.1rad. Wall/ceiling fixtures are welded; carpets are excluded. Baselines receive collision geometry and uniform-density physical properties. The reported room COL1.2%/STB95.6% describes this augmented and postprocessed setting. Measure articulated motion, contact accuracy and manipulation success separately; the robot test's16% versus12% is a different endpoint.

## Reconcile metric names and units

SceneSmith OOB is a fraction of objects outside the floor, whereas ZoneMaestro OOB is a reported occupied-volume quantity. Compare each under its definition and numerical scale. A0.05m occupancy-grid NAV score concerns connected free space; it does not establish a robot-specific traversable path under arbitrary body size and dynamics. ZoneMaestro's NAV0.97 and ACC0.43 retain the accessibility trade-off accompanying23.35 assets per SCALE scene.

## Self-tests, benchmark tests and engineering coverage

SPADA's agent creates tests for its current specification, while the benchmark uses fixed reference-derived templates with human review. PR averages assertions within a task; APR requires valid execution and every benchmark assertion to pass. Full-assembly APR41.9%,500-task ablation39.7% and200-task verifier-audit accuracy98.5% use different populations and units. Keep these figures separate. The audit found tolerance/coverage errors and corrected identified cases; deterministic tests still need coverage review.

SPADA CD uses2000 surface samples, ICP and an unsquared Euclidean directional half-sum. ProCAD's selected metric uses a squared half-sum, and FutureCAD's paper uses a squared sum. Record the metric and alignment convention before any cross-paper ranking. CADPrompt IoU95.4% is not the full-assembly APR.

## Density and the full computational budget

SceneSmith's NoCritic ablation has no significant preference difference at the reported study power, with54.0 versus71.1 objects and study cost4.24 versus13.98 dollars. This does not establish statistical equivalence. The3h26m versus1h40m timing uses25 concurrent scenes on eight L40S GPUs. ZoneMaestro's one LLM call measures another budget boundary; include model training, asset retrieval and rendering for deployment planning.

## Dataset controls and development comparison

| Resource | Known populations | Main control | Remaining interpretation |
| --- | --- | --- | --- |
| SceneSmith evaluation |179 room/31 house prompts;205 participants/3051 responses;100 robot scenes/300 labels | Separate room/house protocols and augmented baseline physics | Generated assets and estimated properties do not establish complete training-data disjointness |
| Zone-Scene/SCALE |8500/500/1000 split;824 SCALE cases from22050 pairs | Disjoint InternScenes sources; text-only testing | Reverse-derived annotations and generated floor-plan images need independent real-world validation |
| SPADA-Bench-Verified |10000 parts/1700 assemblies;200-task verifier audit | LSH deduplication, executable filtering, fixed templates | Description rewriting leaves source-code pretraining overlap and untested design intent as separate controls |

The development path exposes increasingly checkable intermediate states: zones and object poses, collision geometry and simulator state, then program interfaces and assembly assertions. Preserve exact versions, eligibility counts, asset licenses/access and evaluation budgets when reusing each stage.

## Cross-floor geometry, physics critics and task endpoints

[MANSION / Verified Multi-Floor Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html)

LangGraph separates building planning, floor bubble graphs and cutting seeds. Subtract stair/elevator core footprints, then let MLLMs propose one room seed/area along the topological front. Constrained growth generates candidates, filters violated realized relations and ranks feasible cuts by energy. Instantiate materials, openings and objects using anchors, matrix/paired relations and priority placement, pruning unreachable/low-quality objects. UseStairs/UseElevator encapsulate floor-scene transitions. The task editor checks paths, surfaces/containers and required objects before provisioning missing preconditions on reusable buildings.

T2D Gemini micro/macroIoU is 69.98/66.40 versus CHD 76.34/72.24. MA gives 81.67/80.66 versus CHD 82.81/79.04, preserving the two-IoU tradeoff. ResPlan-1K end-to-end gives 63.56/61.65 versus 45.65/42.42 without hierarchical splitting and zero-shot CHD 29.36/22.25. Retained-object reachability is 100% across 4 room types; Classroom object count 57.3 trails Holodeck 64.4 and diversity preference 45.1 trails 51.0. BUMBLE with object types reaches 60% success on single/double floors, while all methods score 0/10 on 4 floors. Navigability and long-horizon policy success remain separate.

Aligned vertical cores/topological filtering constrain generated geometry and high-level graphs; reachability pruning can reduce requested-object coverage. Separate MA/text inputs and retrained/zero-shot CHD protocols. RPLAN-derived versus ResPlan domain shifts, room counts and near-duplicates affect generalization. AI2-THOR skills provide scene transitions, separate from continuous stair locomotion or real-building code compliance. Match buildings, tasks, assets/APIs and simulator versions when comparing structure, coverage and task success; account separately for wall-clock/API and scene-editing costs.

[SAGE / Simulation-in-the-Loop Scene Agent](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html)

An MCP agent invokes room initialization and Asset Placer/Mover/Remover. MatFuse supplies wall/floor textures, TRELLIS assets and VLM estimates of size/mass/PBR. Floor/wall/on-top categories guide DFS-constrained placement. A visual critic reads top-down plus 4 corner views; after each edit, an Isaac Sim physics critic rejects unstable/colliding candidates and returns alternatives. Augment object poses, same-category geometry/textures and background layouts. M2T2/Curobo generate grasps, RRT navigation and execution filtering produce demonstrations, and Diffusion Policy learns actions. Mobile manipulation uses 4 sequential policies with termination signals.

Main-scene average: 48.2 objects, collision 1.9%/stability 99.9%, versus SceneWeaver 24.4/32.8%/67.7%. On 15 ablation scenes, no critics gives 35.3/7.8%/80.3%, visual-only 50.1/3.7%/84.1%, physics-only 36.8/1.9%/99.6%, and both 53.7/0.8%/100%. Test policy success is pick-and-place 50.0% versus privileged 57.7%, and mobile 46.0% versus 52.8%; training gives 63.4%/54.6% separately. Cross-evaluation gives SAGE-trained policies 39.1%/24.7% on baseline1/2 scenes and 46.0% on its own source, under the specified simulation/distribution conditions.

VLM-estimated properties and short rigid-body stability tests need separate checks under prolonged actions, contact perturbations and physical-parameter error. Trajectory filtering selects successful planning/execution: data volume differs from effective coverage. 3 held-out scenes and 90 states are hierarchical units, with shared generator priors across augmentations. Separate component-emulation policy baselines from official scene comparisons, matching demonstration/scene budgets. Articulation, deformation, outdoor scenes and real-robot closed loops require different endpoints. Include critic, asset-generation, simulation and action-planning costs in scaling comparisons.


## Geometry coverage, support constraints and interaction costs

[Gen3R](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html)

An asymmetric causal adapter maps 2048-dimensional VGGT tokens from blocks 4/11/17/23 into 16-channel geometry latents. Reconstruct tokens and teacher camera/depth/point outputs; KL(qG∥qA) aligns geometry and Wan appearance posteriors. Concatenate appearance/geometry along width for joint diffusion with image masks, text and optional cameras. Sample 1-view, first-last 2-view and all-view inputs with probability 1/3 each. Separate decoders recover RGB and VGGT geometry; generated depth/cameras unproject into scene points. Geometry participates in denoising for unseen-region completion and sequence reconstruction.

1-view RE10K PSNR20.51 versus Gen3C20.26; 2-view27.05 trails LVSM29.58. On 1-view Co3Dv2, CD1.1047 improves on VGGT2.3561 and Completeness1.3811 on4.3830, while Accuracy0.8284 trails0.3291. All-view WildRGB-D CD0.1260 trails VGGT0.1165; TartanAir1.5101 improves on1.5957 while Completeness1.0959 trails0.8985. Removing KL gives 1-view RE10K PSNR16.31/Co3D CD1.9620; 2-Stage17.38/1.6223; full20.51/1.1047. RE10K camera AUC0.7443 versus0.4100 without KL supports alignment and joint generation under these settings.

Teacher supervision can retain VGGT floaters/scale bias: evaluate adapter reconstruction and generative correction separately. Filling unseen regions can improve coverage while reducing visible-surface accuracy; group by view count and GT region. Umeyama alignment removes absolute-scale error. All-view geometry shows dataset tradeoffs, and full sequences versus camera-assisted sparse generation use different information. Report sampling steps, decoding/unprojection/filtering, memory and training costs end to end. A multi-step diffusion pipeline described as feed-forward has separate latency requirements. WVD reimplementation, mixed-data/teacher overlap and scene splits affect comparability.

[HOG-Layout / Hierarchical Force Optimization](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html)

Qwen3-Embedding-4B embeds rule chunks into a1024-dimensional FAISS store; top3 rules guide LLM object/room/size/functional-group planning. A VLM reads coordinate-grid top-down views, placing groups sequentially after optimizing earlier groups. Support surfaces define parents/levels: predict XY/yaw, then derive Z from parent and object dimensions. SBERT top60 assets are reranked by CLIP and size. Accumulate same-level planar, cross-level vertical and rotational constraint forces; Euler updates poses. Push sideways to escape planar deadlock or shrink Z for vertical deadlock. Stop at a net-force residual threshold or iteration limit. Add/delete/move edits trigger optimization.

HOG OOR43.09%/OAR75.74% versus LayoutVLM38.09%/61.99%; COLob5.28%/COLsc16.00% versus29.44%/55.00%, time70.44s versus321.47s. ATR60.01% trails LayoutVLM61.79%; OOB2.45% exceeds Holodeck0.34%; NAV97.15% trails LayoutGPT99.52%. Removing HierOpt yields collision36.46%/65.00%; replacing it with GradOpt gives11.64%/28.00% and147.93s, illustrating optimizer tradeoffs. Human plausibility5.33±0.88/semantic alignment5.75±0.87. Complex add23.93±6.15s versus simple18.39±1.38s: edit latency varies with operation/object count.

Assess net-force balance separately from individual constraints, retaining the16% collision-scene residual. Parent support and projected bounding boxes simplify contact geometry/stability. Shrinking Z during vertical deadlock changes intended dimensions: evaluate geometric fidelity and constraint completion together. Giving LayoutVLM the same object list affects retrieval/layout attribution; ATR/navigation/bounds show tradeoffs. Editing covers10 scenes and subjective evaluation15 participants; report scene/participant repetitions and dispersion meaning. Generation70.44s and complex-add23.93s have separate frame-rate requirements. Split API, retrieval, rendering and optimization costs; test new asset families, rooms and rules.


## ScenDi

[ScenDi: 3D-to-2D Scene Diffusion Cascades for Urban Generation](https://arxiv.org/abs/2601.15221)

Metric monocular depth,camera poses and cross-view filtering construct RGB voxels.An occupancy/feature-branch VQ-VAE emits a3D Gaussian per occupied voxel.A3D latent diffusion model generates scenes from noise,optionally conditioned on3D boxes,road-semantic volumes or text.Coarse rendered RGB conditions video diffusion for high-frequency appearance and distant regions beyond the volume;coarse3D assets and refined videos are distinct output layers.

Report image FID/KID,video FVD,Met3R and DUSt3R-estimated camera TransErr/RotErr separately.Match input groups for3D boxes/roadmaps,BEV semantics,semantic voxels and reference images.I2V observed-image support differs from noise-generated3D scene support.Use separate endpoints for nativeGaussian geometry,refined pixels and pose-estimator success;match training budgets before comparing SVD/WAN or RGB/depth conditions.

KITTI-360SVD FID/FVD/Met3R:36.9/400.3/0.2141;WAN:22.9/262.6/0.1247.TransErr changes0.23→0.06,RotErr0.13→0.23.Under equal SVDtraining steps,depth/RGBcondition FID is78.6/36.9on KITTI-360and77.4/41.3on Waymo.Waymo VQ-VAE with BCE andG=1/G=6givesPSNR21.56/21.53andLPIPS0.321/0.317.Separate rendered-image quality and representation budgets.

Useful for cascades combining explicit road-scene state with camera-controlled video.Match generation volumes,layoutinputs,pretrained backbones and total training budgets;measure coarse3D surfaces,loop revisits,distant regions and pose proxies separately.Evaluate2D pixel refinements and distant synthesis as video endpoints;native3D quality comes from the Gaussian stage.GaussianCity/UrbanArchitect comparisons are qualitative only.Report estimator failures together with generation failures.

## Sat3DGen

[Sat3DGen: Comprehensive Street-Level 3D Scene Generation from Single Satellite Image](https://arxiv.org/abs/2605.14984)

A frozen DINO-v3 encoder and decoder map one satellite image to a tri-plane NeRF. Density/color MLPs support street-view rendering, Marching Cubes meshes and DSM export; a separate spherical feature represents the sky. Zero-padding the 16×16×1024 grid by 2 cells per side yields 20×20×1024; 16-fold upsampling produces 320×320×32×3 tri-planes. Per-image scale/shift-aligned relative depth, an epsilon-slack upward-density penalty and joint panorama/perspective training constrain the field.

Image endpoints include FID, DINO similarity, SSIM, PSNR and LPIPS. DSM reports MAE/RMSE in meters and fractions within 2.5m and 7.5m. Per-image scale/shift alignment trains relative depth; metric DSM errors are a separate evaluation endpoint. Group images by city and DSM measurements by valid tile/pixel; examine temporal differences between imagery and 2021 LiDAR, occlusion and source changes.

Table1 reports full-model FID19.2, DINO0.525, SSIM0.37, PSNR12.83 and LPIPS Alex/Squeeze0.38/0.30; matched Sat2Density++ reports40.8/0.465/0.34/12.51/0.44/0.34. Table3 full-model DSM MAE/RMSE is3.47/5.20m, with62.69%/88.68% within2.5m/7.5m; Sat2Density++ reports4.72/6.76m and49.69%/83.65%. The same-DINO-v3 canonical model has FID/RMSE35.6/6.21m; the geometry-constrained base with perspective training removed has21.6/5.23m; adding perspective training gives19.2/5.20m.

Useful for separating geometric constraints from view supervision in satellite-conditioned 3D fields. Using the base with perspective training removed, depth removal gives FID/RMSE23.7/5.75m; padding removal gives24.8/5.64m; upward-density regularizer removal gives25.9/5.21m. Retain its88.94% within7.5m to show the tradeoff between image distributions and local height errors. The penalty is an optical-density prior; physical support, mesh closure and temporal consistency need their own endpoints. Sparse static panoramas delimit these comparisons. Author source uses MIT licensing; VIGOR imagery and LiDAR retain their own data conditions. Record the backbone, checkpoint and dependency versions in runtime comparisons.
