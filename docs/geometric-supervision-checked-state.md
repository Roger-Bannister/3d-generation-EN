# Geometric supervision and checked scene state

## Locate the feedback in the generation process

[Bridging Tokens and Geometry](https://proceedings.mlr.press/v306/guan26g.html) supplies differentiable 3D point losses while a CAD model learns argument tokens. [LabBuilder](https://proceedings.mlr.press/v306/cao26ad.html) uses explicit protocol/scene state to diagnose and repair generated layouts. The former changes a training surrogate; the latter changes generated state through checked proposals. When comparing feedback, record its timing, target data, observable state, acceptance rule and downstream endpoint.

| Study | State exposed to feedback | Measured outcome and evaluation unit |
| --- | --- | --- |
| CAD A3PL/GCO | Target-aligned sketch/extrusion arguments, lifted3D points and grammar-defined structural tokens | Five DeepCAD-derived task/model settings; primitive/extrusion F1, mean/median object CD and invalidity. The settings share a source corpus and have different modalities/representations. |
| LabBuilder | Annotated assets, ordered workflow, room/desktop poses, hard violations and agent-dilated occupancy |30 curated experiments,176 annotated laboratory entities, layout violation counts, asset completeness, navigation transitions/protocols and policy episodes. Those units have different denominators. |

Use the linked proceedings versions for data preparation and reported protocols. CAD derivative object lists and laboratory asset rights require version-specific records. A common source collection or task name does not identify independent held-out examples; retain canonical IDs, repeated-generation counts, preprocessing and permitted access when building a new benchmark.

## Keep the target-conditioned training surrogate explicit

A3PL's Point Lifting Module extrudes sketch points, then applies scale, rotation and translation. Its Equation2 uses v=p(target)·v(target). For example, target value2 and target probability0.25 give a surrogate value0.5, irrespective of how the remaining probability mass is distributed. A vocabulary-wide expected value would depend on that remaining mass. Preserve the published surrogate when implementing the geometric objective.

The sketch branch uses the target extrusion, and the extrusion branch changes one target argument while retaining the rest of the target context. ESAug samples alternate valid extrusion contexts. These are training supervision interfaces. At inference GCO fills deterministic structural tokens and the model still predicts operation semantics and numeric arguments. Report paired-target data requirements, inference inputs and executable-solid checks separately.

The ablations show why geometry and syntax need separate endpoints. Text2CAD mean CD improves30.50→22.78 and IR3.57→1.96 with the complete method. In Table3's rounded DeepCAD cells, mean CD is7.1 at baseline,8.9 for A3PL alone,9.6 for GCO alone and6.8 for the combined method. CADFusion GCO-only gives21.4 versus baseline20.8. Compare each component under its task and budget; grammar validity gains do not determine monotonic geometric gains.

## Preserve the decision rule and its budget

LabBuilder accepts a proposed layout when hard violations decrease, or when the violation count is unchanged and its score improves. This defines a lexicographic policy over violation count and score. FastRepair handles geometric conflicts; a language model proposes semantic/workflow adjustments; navigation feedback can move a whole workspace and its desktop objects together. Record which state changed, the violation diagnostics and the number of repair/model calls.

The navigation model projects scenes onto a2D occupancy grid, dilating obstacles for a0.3m robot radius. Successful A* planning tests the specified discretized free space. NavDP/iPlanner policy evaluation adds perception and control, using a0.5m goal threshold. Record grid resolution, clearance model, target construction, iteration limit and policy budget. Feasibility, plateau and maximum-iteration stopping conditions should remain visible in run records.

## Keep availability, transitions and complete workflows in their own denominators

LabBuilder reports asset availability0.833, step navigation0.966 and whole-protocol navigation0.867. Asset availability checks whether every required asset is present in a scenario. Step navigation pools ordered transitions; protocol navigation requires all its transitions. Their separately reported averages do not give the joint asset-and-navigation success rate. Compute joint success from the same scenario outcomes and retain failures in the denominator.

Chemical scores are scenario averages of availability-gated satisfaction. Appendix definitions additionally gate relevant hazards by geometric eligibility, take the lowest three satisfaction values for critical pairwise categories, and average storage/glass instances. Preserve those aggregation levels when implementing the evaluator. A reported score can change because required assets are absent, geometry is invalid, a worst-case pair worsens, or ordinary instance satisfaction changes.

## Evaluate refinement at its intended endpoint

Navigation refinement improves step/protocol scores0.870/0.533→0.966/0.867 while OB/CN remain0.07/0.17. The same comparison changes flammable/glass scores0.736/0.367→0.725/0.364. NavDP SR/SPL improve0.439/0.367→0.517/0.446. This supports a reachability/policy benefit in the reported setup and preserves the accompanying constraint tradeoffs.

OB/CN are counts per layout, unlike object collision fractions used by other scene studies. Baseline navigation cells marked not applicable under their reported interfaces are neither measured failures nor zero scores. The laboratory constraints cover modeled placement/hazard relations; equipment capabilities, manipulation and physical execution have separate requirements. Keep layout quality, modeled feasibility and task execution as distinct outcome columns.

The shared direction is to expose intermediate state that makes feedback inspectable: argument-induced points, structural tokens, protocol-to-asset grounding and navigation failures. Fix the input/state interface and task budget, then compare how a training signal or a repair operation changes geometric fidelity, validity and usable behavior.

## Structural supervision, appearance matching and visible correspondence

[Photo3D / Photo3D-MV](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html)

LLaMA-3-8B turns DiffusionDB prompts into object descriptions. Flux.1-Dev generates background-removed images; TRELLIS supplies meshes/SLATs/3DGS. Four orthographic 3DGS renders form a composite edited by GPT-4o-Image into Photo3D-MV supervision. Ladapt uses CLIP cosine differences on shared-location random crops. Lmatch averages each predicted DINOv3 patch’s maximum cosine over all target patches. TRELLIS predicts a clean latent, decodes/renders it and updates θ plus the 3D decoder. TexGaussian generates 3DGS from supplied mesh/text. Step1X-3D texturing predicts four-view latents under geometry renders, supervised through a frozen 2D decoder. Keep geometry, texture and upstream asset conditions distinct across interfaces.

ImageNet TRELLIS CLIP 0.672→0.679/KID 0.045→0.044/MANIQA 0.438→0.470/MUSIQ 69.108→72.385. On scanned assets, CLIP 0.853→0.864 while KID stays 0.002→0.002. Table 2 removes Ladapt: MANIQA 0.308, below baseline 0.438; removing Lmatch gives 0.409 versus full 0.470. L2 supervision gives CLIP 0.598/KID 0.195 versus full 0.679/0.044. Scanned-asset Step1X KID 0.004→0.004 and TexGaussian 0.039→0.039 also tie at displayed precision. Human TRELLIS ratings rise 3.4→4.4 on ImageNet and 3.9→4.8 on scans, under the stated selection/rating protocol.

Four-view synthetic enhancement provides limited visible supervision; hidden surfaces, complete textures and true PBR parameters need independent endpoints. DINO max matching can tolerate structural drift/many-to-one correspondences; CLIP crops inherit teacher semantics. Match geometry, source inputs and visible masks. ImageNet aesthetic selection, Gemini foreground completion and enhancement preferences affect generalization; separate original photographs/unseen categories. Preserve training paradigms, batch conventions and decoder-update scope. KID ties at displayed precision remain ties. Account separately for training, image-API and texture-baking costs.

[ViLearn / Visibility Learning](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html)

Render GT-visible surface points at the conditioning camera. Query pretrained VecSet decoder attention with points against shape-token keys, taking each point’s argmax and deduplicating indices into VST; remaining tokens are IST. VAPE changes MM-DiT Q/K encoding: VA-RoPE uses categorical m=0 for image tokens/VST and n=50 for IST; VA-LPE adds shared learned ev/ei. Values receive no visibility encoding. Without GT visibility at inference, use the training-statistical first 1/3 as visible and last 2/3 as invisible; for 2048 tokens, indices 1–683/684–2048. This is a grouping prior, separate from explicit inference-time visibility detection. Shared within-category rotation preserves dot products; measure cross-category effects on actual Q/K.

The 0.39B VA-RoPE model reaches baseline 110K-step Floater/IS-AS behavior at about 25K steps, a 4.4× step ratio. VA-LPE starts slower but ends comparably; vanilla RoPE without visibility priors underperforms. The 1.1B Table 1 gives IS-AS 0.702/Floater 31.5/GP 5.988/GD 2.688 versus baseline 0.656/74.8/5.826/2.623 and Hunyuan3D2.0 0.699/32.7/5.949/2.668. Large-model convergence is 4.4× for Floaters and 2.4× for IS-AS, retaining separate thresholds. Training uses 32 GPUs and 8/17 days by scale. These comparisons do not specify inference speed or a uniform whole-system cost ratio.

Training visibility uses GT geometry/cameras; the fixed inference fraction does not guarantee actual visibility for each token. Stratify heavy occlusion, truncation, multi-object inputs and viewpoints. Within-category RoPE dot products are preserved; cross-category Q/K products can increase or decrease, so empirical attention reduction is separate from an elementwise theorem. Best-of-512 IS-AS can hide input-pose error; MoGe normals and learned GP/GD judges have their own priors. Add fixed-camera/real hidden-geometry tests. Match preprocessing, token progression, batches and per-step time before efficiency comparisons, retaining step-based advantages separately from equal wall-clock training budgets.


## Measuring input geometry and predicted states

[Particulate / PAT](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html)

Particulate infers part segmentation, a kinematic tree and joint types/axes/ranges from a supplied static mesh. Coordinates, normals and PartField features form point tokens. PAT alternates part-query self-attention with query-to-point cross-attention, avoiding dense point-to-point self-attention. Supervised heads jointly predict structure with Hungarian training assignment; coordinate-wise medians of point votes locate revolute axes. Point labels map back to original mesh faces, with a maximum arborescence and optional connected-component refinement producing an articulated asset. Image-to-geometry synthesis comes from a separate upstream generator.

Connectivity-refined Lightwheel rest-state mIoU/gIoU is0.576/0.332 versus Articulate AnyMesh0.452/0.172, but PartField PC0.106 is lower than Particulate0.168. Maximum-extent OC is0.009 with refinement and0.008 without. On the Lightwheel ablation subset, full rest-state mIoU is0.551, versus0.411 without axis over-parameterization and0.491 without PartField; articulated gIoU is0.259, 0.236 and0.174 respectively. Subset ablations, full benchmarks and generated-mesh illustrations have different populations.

The main task recovers articulation on existing complete geometry; new native shapes are supplied upstream. The training limit of16 parts and the motion-tree distribution constrain generalization, while geometry/axis errors can retain inter-part penetration. Distinguish the paper tree-restriction wording from author evaluation export that skips unavailable queries and reconnects surviving ancestors/descendants. Include dense-point and PartField costs in complete inference. URDF output and maximum-extent geometry should be paired with actual simulation, full-path physics and manipulation evaluations.

[Hi3DGen / Normal Bridging](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html)

Hi3DGen bridges RGB to geometry through normal maps. Clean/noisy regression streams estimate normals:real-domain training precedes synthetic-domain finetuning of the noisy stream while freezing the clean stream. Geometry-latent training decodes predicted clean latents online and regularizes rendered normals from multiple views. DetailVerse supplies detailed synthetic geometry through prompt processing, FLUX images, TRELLIS generation and cleaning. Normal conditioning, online geometric supervision and synthetic data are three separately comparable components.

LUCES-MV NE/SNE is21.837/26.628 degrees versus Lotus-d26.386/31.232. Removing DetailVerse gives22.209/28.324, removing dual streams21.918/29.520, and removing domain-specific training23.288/29.690. Final-geometry support for normal bridging and online regularization primarily comes from comparison images and the user study; normal-score tables do not directly measure complete3D accuracy or all surface error. DetailVerse sharp-edge mean/median is45773/14521, a detector statistic separate from mesh validity or absence of spurious detail.

Normal errors, noise and spurious high-frequency details can propagate into geometry; evaluate exact input-detail alignment independently. Frequency-domain SNR motivates the design, while supervision-gradient strength depends jointly on loss, noise and network. Eq4 calls a conditional score the true velocity; fix the probability path and target conversion when comparing them. Conditional example: for the specified path x_t=(1−t)x_0+tε with standard Gaussian ε, x_0=0, t=0.5 and ε=1 give x_t=0.5, path velocity1 and conditional score−2. This example concerns that specified path. Map the author model's target through its actual path, network output and score/velocity conversion separately. Compare Dora project examples, commercial outputs and differing budgets within their own settings. The paper focuses on geometry; full textures/PBR, manufacturing and physics have separate endpoints. Complete costs include normals, latent sampling, decoding and online training-time rendering.

