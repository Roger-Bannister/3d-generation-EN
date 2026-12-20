# Assembly, temporal correspondence and motion evaluation

## Contents

- [Three different consistency targets](#three-different-consistency-targets)
- [What each ablation measures](#what-each-ablation-measures)
- [Keep populations and units attached](#keep-populations-and-units-attached)
- [Compare full costs](#compare-full-costs)
- [An evaluation recipe](#an-evaluation-recipe)
- [Development and resource routes](#development-and-resource-routes)

## Three different consistency targets

[SwiftTailor](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html) encodes panel semantics and seam relationships before constructing a garment mesh. PatternMaker predicts discrete pattern structure and continuous parameters; GarmentSewer predicts coordinate images, then remeshing and explicit stitching assemble the panels. This interface makes panel connectivity inspectable. Connected seams, body collision and realistic cloth response remain separate tests.

[BiMotion](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html) preserves an input mesh's faces while generating its vertex-displacement trajectories. Cubic B-splines compress variable-length motion into16 controls, and the latent model generates controls conditioned on shape and text. Evaluating more time samples gives a denser sampling of the same trajectory. New actions, longer semantic plans and topology changes require their own models or evidence.

[ActionMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html) first generates synchronized but independently meshed shapes for video frames. Its second stage predicts deformations of one reference mesh, giving the sequence a common connectivity and vertex interface. The reference frame's visible parts and a supplied/generated video are actual conditions; missing reference geometry can propagate into the animation.

## What each ablation measures

SwiftTailor replaces panel-type colors with a binary panel mask in its semantic ablation. The variant still receives panel layout. Adding the stitching loss changes pattern-conditioned construction MMD7.38→3.36 and COV0.58→0.88. These Table4 scores belong to a different protocol from the full-generation Table2 MMD5.31/COV0.68. With the same PatternMaker, GarmentCode and GarmentSewer both report2.98 attempts until first successful conversion, even though final mesh quality and cost differ.

BiMotion's reconstruction table averages L1 per trajectory and instance, displaying×10^-2. The full model gives1.078; the row with normals and auxiliary losses but without B-splines gives2.674. Individual removal of normal fusion, control encoding, correspondence loss and the relative-displacement-distance term gives1.328,1.648,1.303 and1.349. Retain each row's surviving components when attributing gains. Equation11 defines neighboring distances on predicted displacements; their temporal change is distinct from the length of an edge between actual vertex positions. Measure actual strain/contact separately when physical rigidity is the target.

ActionMesh's32-scene ablation gives identical CD-3D/CD-4D0.050/0.069 with and without stageII, while only the full model reports CD-M0.137. StageII supplies correspondence and a fixed mesh interface even when surface distances remain unchanged. Removing both stages keeps CD-3D0.050 but raises CD-4D to0.187, showing how independent frame alignment can hide temporal inconsistency.

## Keep populations and units attached

| Protocol | Input/output and population | Metric conditions | Data/access record |
| --- | --- | --- | --- |
| SwiftTailor | Image/text→pattern→garment mesh; official GCD-MM split | Pattern structure/parameter accuracy; full-generation versus given-pattern MMD/COV; attempts to success | Preserve garment IDs, body configuration, panel family and source rights; exact paper test count unspecified |
| BiMotion | Initial mesh+text→fixed-connectivity animation;20 objects without target motion |16-frame fixed-view VBench;20 raters each scoring10 cases;400-sequence reconstruction validation separately | BIMO38944 sequences/3682790 frames, three captions per sequence; provenance and source licenses kept by asset |
| ActionMesh | Video/reference shape→animated mesh;128 ActionBench scenes,32 for ablation | Independent-frame ICP versus first-frame global ICP versus tracked correspondence | Objaverse animation IDs; Consistent4D/DAVIS qualitative populations and foreground masks separate |

BiMotion's VBench subject consistency is0.948 versus AnimateAnyMesh0.951, while dynamic degree is0.800 versus0.100. A nearly static animation can score well for appearance consistency. Read subject consistency, motion amount, text agreement and artifact rates together. These rendered-video measures and human judgments leave forces, contact and ground-truth trajectory error to separate evaluation.

ActionMesh CD-3D aligns each predicted frame independently. CD-4D estimates a global transform on the first mesh and applies it throughout the sequence. CD-M establishes first-frame nearest-neighbor correspondences after global alignment, then tracks them over time. Preserve alignment freedom and correspondence initialization alongside every score; a fixed vertex index alone does not certify semantic correspondence.

## Compare full costs

SwiftTailor's reported14.78 seconds consists of9.93 pattern generation,0.02 construction and4.83 postprocessing. The matched PatternMaker+GarmentCode pipeline takes49.56 seconds, giving a calculated3.35× total-time ratio. The construction network and the entire assembled mesh pipeline have different timing boundaries. Its source can retain an unstitched output after a stitching exception, so successful file creation and successful assembly need different counters.

BiMotion reports4.383 seconds and1.246GB on one A100 versus AnimateAnyMesh16.847 seconds/3.102GB. Video-based baselines additionally require a video generator; record that upstream cost explicitly. ActionMesh's approximate two minutes on one H100 covers its video-to-animation core; text routes add image/video generation. Full cross-frame attention still performs quadratic arithmetic in the number of frame tokens, even with efficient attention kernels.

## An evaluation recipe

1. Fix held-out object/animation IDs and preserve source-family overlaps, input mesh quality, body configuration and reference-frame visibility.
2. Count pattern validity, seam assembly, fixed face connectivity and semantic correspondence as separate outcomes. Include missing outputs, unstitched fallbacks and exceptions in the denominator.
3. Compare per-frame aligned surfaces and globally aligned trajectories. Add per-object self-intersection, contact, actual edge-length/strain and high-frequency motion tests when relevant.
4. Match temporal duration and sample density. Test whether denser spline sampling preserves one motion, then evaluate new semantic content separately.
5. Profile all stages on stated hardware, including upstream image/video models, remeshing, stitching and extraction. Keep training resources distinct from inference timing and report uncertainty by garment, object or sequence.

## Development and resource routes

Pattern semantics make assembly relationships explicit; continuous motion controls amortize temporal representation; synchronized shape generation plus deformation decoding makes a sequence share one mesh interface. These choices address different consistency targets and can be compared through common object-level failure counts and complete costs. The [SwiftTailor author repository](https://github.com/Qualcomm-AI-research/garment-gen) supplies the pattern/geometry-image implementation with BSD-3-Clause-Clear terms. Its author-reported H100 benchmark MMD5.49/COV0.68 and the paper's5.31/0.68 remain separately versioned results.

## Explicit Gaussian deformation and video-sampling budgets

[Diff4Splat](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html) predicts canonical Gaussians and10-dimensional temporal deformations from video latents. Budget30 denoising steps separately from feed-forward LDRM reconstruction. Against ActionMesh sequences with fixed face connectivity, evaluate Gaussian identity/deformation, rendering proxies and semantic correspondence separately. Metric training scale uses SfM plus sparse anchors manually calibrated from known camera heights or object sizes before relative-depth scale/shift fitting; retain supervision provenance and coverage.

Thirty-two scenes with five camera paths yield160 conditions, grouped by scene. FVD210.153 improves on Mosca235.961, but KVD2.316 trails2.012 and background89.89 trails90.43. Keep the main30-second/45-minute comparison separate from the half-hour timing context. Camera RPE0.012/0.008 measures rendering control separately from true hidden surfaces or physical motion.

## Tracker supervision and temporal appearance

[Track4DGen](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html) constrains intermediate features and positions with8 tracks per view, then fuses visible projected features with Hex-planes. Temporal SH changes colors, so inspect motion geometry and appearance consistency separately. Removing correspondence loss gives dynamics1.505 versus full1.356, while I2V rises from0.844 to0.933 with the full model. Preserve this intensity/consistency tradeoff. Stage2 takes approximately40 minutes per object on A100, separately from feed-forward decoding. Batch1024 means16 animation groups×4 views×16 frames, not1024 objects.

## Sculpt4D

[Sculpt4D: Generating 4D Shapes via Sparse-Attention Diffusion Transformers](https://arxiv.org/html/2604.21592v1)

Extend the Hunyuan3D 2.1 vector-set VAE and 3D DiT to video-conditioned 4D meshes. Training samples preserve rest-mesh face indices and barycentric coordinates, propagate through original shared-topology meshes, then project onto per-frame watertight surfaces. Reuse first-frame FPS query indices across time. Share epsilon in VAE reparameterization so latent changes follow per-frame mu/sigma. Each 4D block applies spatial self-attention, image cross-attention and temporal attention. All frames attend to a first-frame anchor; other frame pairs use distance-dependent strides [1,1,2,4,8,16] and permit block pairs with u mod s = v mod s, preserving v = u correspondence. Sparsify connections while retaining the complete token sequence.

Evaluate geometry using CD, F-Score and voxel IoU after ShapeGen4D-protocol pose registration. Gaussian outputs from L4GM/GVFD have missing IoU entries, so compare their shared endpoints. Match F-Score thresholds, point counts and asset aggregation. Preserve Table1 main comparisons and Table2 ablations as distinct series. PFLOPs measure computation; distinguish temporal-attention layers from the complete network. Video LPIPS/CLIP/FVD and sequence latency are separate endpoints. Budget texture ARAP post-processing separately from geometry-only generation.

Main-table CD/IoU/F-Score is 0.1052/0.3381/0.3137, versus Hunyuan3D 0.1220/0.3125/0.2820 and V2M4 0.1268/0.3071/0.2909. The separate ablation gives full attention 0.0958/0.3466/0.3402 at 425.7 PFLOPs and sparse attention 0.0972/0.3451/0.3383 at 186.3 PFLOPs, preserving quality/computation tradeoffs. Removing consistent sampling or shared noise gives CD 0.1128/0.1051. At 16 frames, sparse/full ratios are 43.8% for the whole network and 35.2% for temporal attention; whole-network ratios at 8/32 frames are 68.6%/26.8%. Appendix LPIPS/CLIP/FVD/time is sparse 0.098/0.916/483.1/7 minutes versus full 0.094/0.919/477.8/16 minutes; align inference hardware and timing scope separately.

Useful for video-conditioned geometric generation, latent consistency and sparse-attention studies. Input videos already observe motion; evaluate matching visible dynamics separately from generating new force-conditioned trajectories. Rest-pose training mappings assume shared original topology; generated per-frame SDF meshes and texture alignment have their own topology conditions. Extending 16-frame training to 64 frames changes appendix CD 0.102→0.114 and F-Score 0.315→0.310. The paper’s 56% computation saving refers to the 16-frame whole-network FLOPs ratio. Report wall time, memory, VAE encoding/decoding and texture post-processing separately. The authors provide actual inference code; Minghao Yin is a distinct complete name.

## NeuROK

[NeuROK: Generative 4D Neural Object Kinematics](https://arxiv.org/html/2605.30347v1)

Given a static mesh and conditions such as forces or initial velocities, learn an instance-specific kinematic state space and solve Euler–Lagrange dynamics in latent coordinates. Jointly train a conditional-VAE prior encoder, deformation posterior encoder and decoder with deformation L2 reconstruction plus KL, using lambda 0.01. Predict the prior mean from K tokens with identity covariance. Query-point/latent attention predicts deformations, and neighboring sampled deformations drive mesh vertices. Active Subspace reduction retains directions sensitive to the output deformation norm. Decoder Jacobians define the pullback metric G = JᵀJ; dynamics retain Christoffel velocity terms and potential gradients.

Inverse-kinematics Table1 reports Chamfer(L1), Chamfer(L2) and IoU after optimizing latent coordinates against a target pose. Evaluate these separately from open-condition trajectory generation. Table2 action-alignment/realism percentages are choice shares among five methods. VBench AQ/DD/IQ and WorldScore CLIP/MM assess visuals and motion. Increasing MM reflects motion magnitude; measure physical error and energy residuals independently. Fig8 analyzes approximately conserved energy in illustrated trajectories. Record duration, numerical step size, contact/collision conditions and external work with each trajectory.

Inverse-kinematics L1/L2/IoU is 0.028/0.028/0.764, versus KPD 0.067/0.067/0.570. Removing model reduction, data augmentation or dual quaternions gives IoU 0.711/0.724/0.728. The 8-object/105-user generation study reports alignment 81.43% and realism 83.33%; AQ 0.483, DD 0.750, IQ 51.100, CLIP 0.761 and MM 2.343. AnimateAnyMesh gives preference shares 5.83%/6.67%, AQ 0.450/DD 0.625/IQ 48.370/CLIP 0.730/MM 0.889. Preserve each preference denominator and separate inverse-kinematics ablations from generation visual results.

Useful for comparing learned deformation priors, reduced coordinates and conditional-dynamics interfaces. The target is a plausible trajectory compatible with one admissible physical configuration. Materials, joints, damping and exact real trajectories remain ambiguous from a single static shape. Dynamic geometric training sequences and simulation sources are separate from the absence of physical/action labels. Mesh sequences retain fixed topology F. Evaluate contact, collisions, material identification and real-task success independently. Interpret energy conservation under the chosen potential and numerical-solver conditions, accounting for external work or dissipation in driven experiments. The author project supplies the paper and interaction descriptions; website-template source and research-model implementation are separate resources.
