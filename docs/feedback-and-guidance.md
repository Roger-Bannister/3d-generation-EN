# Feedback, instance guidance and verified CAD data

## Choose the intervention and verification target

[TIMI](https://proceedings.mlr.press/v306/cai26n.html) updates latents using instance-attention constraints while keeping generator weights fixed. [VLM3D](https://proceedings.mlr.press/v306/bai26d.html) differentiates multi-view language-model judgments through rendering. [GIFT](https://proceedings.mlr.press/v306/giannone26a.html) converts verified candidate programs into offline supervised examples. Compare inference-time guidance, per-object optimization and model training with their respective costs and sources of supervision.

## Counting instances and measuring geometry

TIMI defines SSR as min(Npred,Ngt)/max(Npred,Ngt). A value1 means the counts match; centroid layout, shape fidelity and instance correspondence require additional measurements. Its30-scene SSR0.809 versus0.697 accompanies59.2 versus54.2 seconds. The500-case result0.705+/-0.020 versus0.695+/-0.019 gives marginal95% CIs. Assess paired differences with paired uncertainty; overlapping marginal intervals alone determine neither significance nor equivalence. Retain scene/object CD and the scene-CD comparison0.0424 versus MIDI0.0409.

## Preserve the critic-gradient path

VLM3D's binary log odds reduce algebraically to zYes-zNo. Content and geometry criteria share one prompt, so this produces a joint signal rather than two independently calibrated rewards. The selected MVDream code freezes VLM weights, routes rendered tensors through resize/normalization/patching and minimizes zNo-zYes by default. Compare a known perturbation of the image/geometry with the resulting reward direction before interpreting a gradient as task success.

The optimization experiment uses110 prompts, while the native experiment uses24 displayed cases and has a2.0/2.1 Hunyuan version ambiguity. Keep these populations and backbone versions in every comparison. A learned critic's Elo or visual plausibility score leaves hidden geometry and physical performance as separate outcomes.

## Verified examples and their target semantics

GIFT retains program alternatives with IoU in[0.9,0.99), while[0.5,0.9) near misses are rendered into inputs paired with original target programs. The second route teaches recovery toward the original design; its rendered input and target need not be geometrically identical. Training examples increase from163K to approximately370K, with8K test pairs and400 OOD images. Count source designs and augmented pairs separately.

IoU-best centers/scales by inertia and searches principal-axis permutations. Use absolute dimensions/pose and program usability as additional engineering endpoints. Best-of-k uses a ground-truth oracle in evaluation; deployment needs its own selection rule. Table2 single-sample IoU0.698/0.779, Table3 GIFT0.777 and Table4 SFT/GIFT0.691/0.782 remain separate source-reported values because their differences are not explained unambiguously.

## Compare budgets at the same stage

| Approach | Updated state | Required supervision/conditions | Budget and evaluation unit |
| --- | --- | --- | --- |
| TIMI | Latents during early denoising | Image instance masks and attention constraints | Per-scene guidance/backpropagation, with30/500-case tests separated |
| VLM3D | Per-asset3D parameters or sampled latents | Multi-view renderings and a frozen VLM |2.2h optimization or50-step/about60s native sampling;110 versus24 prompts |
| GIFT | Program-model weights offline | Ground-truth CAD and a geometric kernel | Candidate generation/verifier plus SFT; deployment sampling budget separately |

Training-free means no generator weight update during the intervention. It still leaves segmentation, rendering, critic calls, gradients and kernel execution in the computational budget. Explicit data split, design-family overlap, license/access and exact version records remain necessary for reuse where the selected descriptions do not provide them.

## Initialization, skeleton conditioning and ongoing silhouette correction

[HandDreamer](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html), first submitted 2026-04-06, applies a MANO-pose initialization, skeleton ControlNet condition and CHS silhouette penalty to the initial state, 2D teacher and ongoing SDS optimization, respectively. Its 5400 renders from 45 models give 120 views per model; compare text/geometry outcomes at model level. Skeleton-only CLIP 26.67→initialization 28.48→full 28.63 forms a nested path. Interpret the 0.15 CHS text gain together with side-view geometry illustrations, preserving interactions between components.

Paper Equation 5 places CHS weighting inside the term and Equation 7 repeats an outer factor; pinned source applies one cur_mano_wt×MSE with square-root global-step annealing. The paper's 2000-step silhouette initialization plus 8000-step SDS and the source's 24000-step/RGB-warmup configuration are distinct versions. Keep A6000 initialization/generation costs of approximately 15+45 minutes separate from mesh export/rigging. Diffusion-reference FID, HPSv2 proxies and human study across 50 people/30 prompts/8 methods answer separate questions.

For comparison with [geometric stylization](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html), match teacher/source pose and distinguish geometry priors, condition routing, representation regularization and continuous correction. Add finger/joint, occluded side-view and outside-region displacement metrics. A score-based initialization motivation and a general multimodal global-optimization guarantee require different arguments.

## Online group-relative updates and offline preference loops

[AR3D-R1 / Hi-GRPO](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html)

ShapeLLM-Omni uses textual semantic plans to guide 3D tokens. Hi-GRPO first generates high-level reasoning/coarse shapes, then uses the original prompt and high-level plan for low-level visual reasoning/refined objects. Each stage normalizes its own group advantages and loss; Rhigh←Rhigh+λRlow feeds final quality back to planning, with L=Lhigh+Llow. HPS/UnifiedReward take maxima over 6 views. Qwen2.5-VL judges object category in stage one and color/material/texture consistency in stage two. ShapeLLM judges part existence/completeness on mesh-sampled point clouds. The explicit inter-stage condition is the text plan; geometric preservation needs its own check.

Table 1 CLIP: base 22.7→HPS 24.0→HPS+Unified 24.6→plus LMM3D 25.2, with KDincep 0.249/0.241/0.235/0.228. Table 2 dynamic sampling gives 25.8; adding token aggregation gives 26.3; removing KL lowers it to 25.9; constrained decoupled clipping gives 26.5. Table 4 AR3D-R1 MME-3DR CLIP 28.5/FD 25.9 versus ShapeLLM 19.8/34.1 and Trellis 23.4/27.5. Toys4K gives 29.3/20.4 versus ShapeLLM 22.7/27.7 and Trellis 26.8/23.1. Tripling iterations degrades performance; separate increased data coverage from longer training.

Best-view rewards can hide poor sides; learned judges may share biases, calling for independent geometry/part tasks and unseen-source tests. MME-3DR is a challenging same-source set; CLIP gains establish rendered-semantic/feature-distribution behavior. High/low-level textual planning does not guarantee local vertex preservation. Match reward aggregation, token-loss and KL conventions in the single-stage policy-gradient implementation to the paper GRPO/DAPO/two-stage configuration before comparisons, fixing implementation and resource budgets. Account separately for weights/backbone/helper-module rights and whole-system rendering, judge and training costs.

[Circular-DPO](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html)

TRELLIS generates sparse voxel indices before SLATs; discretization prevents the final-stage DPO gradient from updating structure flow directly. Circular-DPO trains GL on human-ranked assets, pairs optimized/original GL generations under shared prompts, then decodes and voxelizes/encodes them into sparse-domain pairs for GS DPO. External-reward all-pairs win counts yield P=2C/[N(N−1)] and G=2^P−1; retain quality gaps w1>0. Reliability w2=sigmoid(rw−rl)/dataset mean scales the margin inside the DPO logsigmoid. Reconstructed asset-preference data crosses the interface; the circular diagram does not establish differentiation through discretization.

Table 1 TRELLIS: IR −0.4596/HPS 0.1991/R3D −0.7137/CLIP 0.3183; full method: −0.3146/0.2024/−0.5607/0.3290. Table 2 without bridge gives IR −0.3663, GS-only DPO −0.3748 and GL-only DPO −0.5512; the latter is below baseline −0.4596. Removing w1 gives −0.3246 and removing w2 −0.4908, separating quality filtering from reliability weighting. The MVDream branch R3D −0.1047 improves baseline −0.4292 while remaining below DreamReward 0.2733. Figure 7 reports 69% preference for ours/31% baseline; trial denominator and participant clustering are unspecified, so do not convert the percentage into exact participant counts.

Optimized-model assets still require external-reward filtering; model identity does not establish the preferred pair ordering. The w1 retention rate, w2 normalization population, rendering/views and training budgets affect comparisons. One fixed offline round does not establish indefinite-loop gains. Full-library prompt expansion calls for semantic-overlap and judge-bias checks; preserve the missing trial denominator/dependence of 69% human preference. GL-only DPO can reduce IR, and the MVDream branch does not lead every metric. Report raw table values where prose relative gains on negative rewards lack a numerical bridge.


## Word-gradient supervision and generation-time external feedback

[Semantic Bias Mitigation](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html)

Generate multiple meshes per prompt and compute local/global mean quality scores with a 3D evaluator. Sum absolute score gradients over evaluator token-embedding dimensions, then aggregate subword tokens into word importance. Preserve high-importance wh and low-importance wl while GPT-4 expands contexts; manually remove duplicates/inappropriate prompts. CFD generates textured meshes and HPSv2 filters preferred assets, forming many-to-many text/asset training pairs for TRELLIS-text fine-tuning. Gradients occur in the evaluator text branch and measure score sensitivity. Ideal quality ϕ has no independent GT; use this proxy to study word coverage and output quality.

MATE Table 1 TRELLIS-text Basic 7.39→8.19, Fantastic 6.24→6.95 and Imaginative 5.57→6.25. T3 multiple-object Quality 39.2→46.7/Alignment 17.8→28.3/Avg 28.5→37.5. Table 3 Basic gives 4.15 without gradient guidance, 7.68 with wh only and 8.19 full; isolate expansion from core-word preservation. Table 4 full 25h Basic/Refined/Spatial/Imaginative scores are 8.19/7.83/6.92/6.25 versus CFD teacher 20h scores 8.34/7.92/7.08/6.67. The 13h single-expansion scores are 8.07/7.81/6.63/6.22. At 10.5h, gradient-hard 50% gives 7.92/7.67/6.57/6.19 versus score-hard 50% 7.87/7.63/6.44/6.15.

Gradient proxies depend on the evaluator and current generated samples. With unknown ϕ, mean quality/word gradients alone cannot estimate absolute statistical bias. Expansion, manual filtering, CFD teaching, HPS selection and fine-tuning jointly change training distributions: match sample counts/budgets for component comparisons. Enhanced/evaluation prompt isolation and semantic-family overlap lack independent split audits; evaluator and optimization signals are related. The 25h student remains below the 20h direct teacher on the 4 tabulated groups, motivating preference transfer/deployment amortization comparisons with complete call, asset-encoding and human costs.

[Thoughtful3D](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html)

3DBlueprint-CoT parses objects, measurable attributes and abstract concepts, then plans usually 3 increasingly complex subprompts with smooth transition windows. In 3DRefine-CoT, an MLLM describes/scores renders, contrasts below-threshold target views with high-score references and generates repeated negative-prompt proposals. Noising/DDIM produces corrected candidates; multiple MLLMs each vote for their highest-scoring candidate, and the vote winner supplies MSE image supervision. U-Net image-query/text-key associations select Top-K image features per text token for cross-view feature proximity, combined with SDS and correction losses. The interface calls external reasoning, image teachers and rendering during generation.

GaussianDreamer CLIP B32/B16/L14 rises from 21.45/26.71/27.33 to 24.65/29.15/30.39. Removing Blueprint, Refine or feature alignment gives L14 27.56/29.11/29.42 versus full 30.39. Wonder3D image-to-3D CD 0.1335→0.1297, VolumeIoU 0.4025→0.4343, PSNR 16.050→16.353 and LPIPS 0.2047→0.1965. Zero123 CD 0.1521→0.1398 and IoU 0.3203→0.3714. Human scores are separate subjective endpoints with insufficient trial/interval details for participant/object significance inference. Matching seeds does not match the added teacher computation.

External models perform planning, reflection and voting; the reported gains apply to this inference/optimization workflow. Internal structural reasoning in the generator, CLIP semantics and geometric preservation have separate endpoints. Fix prompt-embedding and time interpolation: Eq2 defines S_o/S_a/S_h and Eq6 uses S_c, requiring an explicit mapping from S_c to the defined symbols. For cross-view features, label the B views, N image features, M text features and Top-K axis separately. The body gives Q as B×N×D, text K as B×M×D and selected queries as B×K×M×D, while Eq13 writes N as the pair-summation upper bound; specify actual view indices, word/feature order, correspondence and visibility for a numerical operator. Judges may share bias or tie; tie-breaking, thresholds and candidate budgets affect outputs. Interpret the50-object image-geometry and100-prompt text branches separately, with hidden-surface correctness measured independently. Include all MLLM, image-correction, rendering and optimization costs.


## Comparing render distributions, update order and local correction

[ProlificDreamer / VSD](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html)

ProlificDreamer optimizes a KL objective between rendered-image distributions and a 2D diffusion prior over a distribution of 3D parameters, approximated by NeRF/mesh particles. Pretrained noise predictions minus camera-conditioned LoRA predictions of the current render distribution form geometry/appearance gradients, while LoRA adapts alternately on noisy renders. Even a single particle learns a parametric render score; substituting a Dirac empirical distribution recovers SDS. Additional design axes include512² rendering, two-stage noise-time annealing and hollow scene-density initialization. VSD first optimizes NeRF, SDS refines DMTet geometry, and VSD then refines texture.

Across100 prompts,3D-FID is107.02 for VSD versus118.92 for SDS. The25-prompt comparison gives SDS191.82, VSD n1 186.87 and n4 185.88, retaining sample counts and particle-selection rules. In2D over1000 prompts, FID is90.09 for SDS,68.02 for VSD n4,66.68 for n8 and47.91 for DPM++. Sequential ablations move from64²/SDS to512², add annealing, then VSD; scene initialization, CFG and texture refinement have separate comparisons. Geometry-stage VSD and SDS have similar overall detail, so the final pipeline selects SDS for efficient geometry refinement and VSD for NeRF/texture.

Table3 reports baseline/ProlificDreamer preferences of6.87%/94.13% against DreamFusion,5.50%/94.50% against Magic3D,and9.73%/90.27% against Fantasia3D. The printed DreamFusion column sums to101.00%,while the other two columns each sum to100.00%. Using these as mutually exclusive pairwise shares or pooled estimates requires the original votes and per-column denominators.

Ideal distribution-space gradient flow, exact render scores and convergence assumptions require separate evaluation from finite particles and finite LoRA updates. Image-distribution matching also depends on multiview compatibility and camera sampling. Generation takes hours, with failures on complex prompts and Janus cases. Teacher FID reflects backbone appearance preferences, while human comparisons against original-paper figures do not share a rerun budget. Author code provides components for LoRA, score interfaces, NeRF fields and main, while scheduling, dependencies, data and models require separate configuration. Account for memory and latency across all generation stages.

[L²-VSD / Linearized Lookahead](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html)

L²-VSD addresses mismatch between current3D render distributions and lagging LoRA updates. It computes the LoRA denoising gradient on current samples, then linearizes noise prediction along that parameter direction. Pretrained predictions minus the original LoRA prediction plus its first-order lookahead correction update the3D particle. Diagnostics find large, unstable higher-order changes in full nonlinear one-step lookahead; linearization retains the local response. Approximating only the final LoRA layer reduces cost. Forward-mode autodifferentiation computes prediction changes along the gradient direction, and the correction can enter VSD, ESD and HiFA pipelines.

L²-VSD CLIP angle is0.285 versus VSD0.324, HiFA0.313 and L-VSD0.337. FID is284.06 versus301.54,292.88 and496. More LoRA updates reduce denoising loss without sustained output improvement, and full L-VSD can oversaturate or collapse. The last-layer approximation improves realism while introducing floaters. ESD combinations use sunflower/bulldozer examples, and HiFA combinations use elephant-skull/pumpkin-zombie examples to demonstrate compatibility. Combination and η results are mainly qualitative; the principal quantitative conclusion covers20 prompts under specified inputs/backbones.

First-order lookahead is a local approximation around current parameters. The main text leaves a full distribution-based objective for this update open; convergence conditions for the ideal VSD gradient flow require separate establishment. Optimization diagnostics concentrate on few prompts, and last-layer projection omits responses from other layers. Complex prompts and hidden geometry require independent tests. Directional autodifferentiation, base-score forwards, rendering and all optimization iterations jointly determine cost; one extra forward does not mean one-pass generation. Stratify complex-target performance by prompt and view, recording seed sensitivity and sparse geometry.


## Actual run conditions for policy gradients and editing directions



### AR3D-R1 / Hi-GRPO: settings and conditions

Train on 8,400 short-caption prompts, sampling G=8 descriptions/prompt and one 3D object/description; basic comparisons use 1 policy update/iteration. Rewards, dynamic sampling, token aggregation, KL/clipping and Hi-GRPO are compared incrementally: attribute gains to the actual sequence of changes. Evaluate 800 randomly selected Toys4K objects and 249 challenging MME-3DR objects from Toys4K. Authors state the difficult objects are excluded from existing generation-model/RL training; complete family overlap and pretraining exposure have no independent audit. Reward evaluation uses 6 views/object. Full GPU-hours, iteration counts/λ and every algorithm hyperparameter are not specified in the read conference body. Fix within-group prompt/description/asset order,valid samples and reward-failure masks before comparing max/mean view aggregation. The single-stage release concatenates semantic and mesh tokens and averages loss over all valid tokens. For response lengths1 and9,their weights are.1/.9,versus.5/.5 under per-response averaging;this is a given-length example. The two-stage method additionally needs separate high/low groups and λ feedback,with complete call/GPU budgets recorded independently.

Best-view rewards can hide poor sides; learned judges may share biases, calling for independent geometry/part tasks and unseen-source tests. MME-3DR is a challenging same-source set; CLIP gains establish rendered-semantic/feature-distribution behavior. High/low-level textual planning does not guarantee local vertex preservation. Match reward aggregation, token-loss and KL conventions in the single-stage policy-gradient implementation to the paper GRPO/DAPO/two-stage configuration before comparisons, fixing implementation and resource budgets. Account separately for weights/backbone/helper-module rights and whole-system rendering, judge and training costs.

### AnchorFlow: settings and conditions

Defaults: T 50, source guidance 3.5, target 7.5, nmin 1/nmax 41. Also compare (nmax,target)=(35,5.0)/(37,6.0)/(41,7.5). Eval3DEdit has 100 samples, 20 for each of 5 categories. Objaverse-XL source shapes pass aesthetics ≥7.0; Gemini2.5Pro generates categories/instructions, an 8-view selector picks a source, and Nano Banana generates targets. Final curation prioritizes frontal source conditions. Authors report 26.71 seconds per 3D edit on H100(96GB); condition-building text/vision API work, sampling variation and resource rights require separate accounting. No new model training is needed; complete independent parameter-selection splits, family-leakage audits and multi-seed intervals are unspecified. The v1 Eq10 gradient contains(2−t);literal substitution into Eq11’s additional(2−t) produces a squared factor,while Algorithm1 uses it once. At t=.5 with the same specified δ,the coefficients are2.25/1.5;an unspecified step-size convention cannot establish equivalence. With the anchor term enabled,the author-release branch additionally sums a velocity difference and an anchor regularizer;compare steps after fixing signed dt,scheduler sigma,model-t normalization and the anchor switch.

One-step noise-anchor estimation and scalar Jacobian approximation define the practical mechanism. The per-time alignment lower bound leaves temporal midpoint variance unconstrained; measure anchor drift with semantics and geometric preservation. VAE reconstruction already loses high-frequency facial/clothing features: use reconstructed-source controls to separate encoding and editing loss. Frontal views, edited targets and CLIP share semantic biases; 6-view scores do not verify unchanged-region correspondence or new physical geometry. Fix the exact sampling convention when comparing the time factor in the displayed update and Algorithm 1. Preserve parameter sensitivity, removal regressions and the 26.71/25.77-second cost difference across categories.


## Comparison conditions for candidate selection and voxel metrics



### Thoughtful3D: settings and conditions

Text evaluation uses 100 ChatGPT-generated prompts with 16 uniformly sampled 360° azimuth views/object and mean CLIP. Image-to-3D uses 50 objects jointly selected from GSO/Objaverse-XL, with one 256×256 input each. Compare 5 text-to-3D and 2 image-to-3D baselines using official/threestudio defaults with shared parameters/seeds. Extra MLLM calls, DDIM candidates, rounds/thresholds, transition windows, λ and Top-K require separate budget accounting. 30 participants assess alignment/quality/multiview consistency from 120-frame turntables/object. Full scale anchors, trial allocation, uncertainty and end-to-end time are not specified in the read body. With n candidates and m judges,one selection contains m×n candidate ratings and m votes;batching and caching can change request counts. Fix candidate/reflection counts,teacher versions,tie rules and call costs before comparing planning,correction and feature constraints.

External models perform planning, reflection and voting; the reported gains apply to this inference/optimization workflow. Internal structural reasoning in the generator, CLIP semantics and geometric preservation have separate endpoints. Fix prompt-embedding and time interpolation: Eq2 defines S_o/S_a/S_h and Eq6 uses S_c, requiring an explicit mapping from S_c to the defined symbols. For cross-view features, label the B views, N image features, M text features and Top-K axis separately. The body gives Q as B×N×D, text K as B×M×D and selected queries as B×K×M×D, while Eq13 writes N as the pair-summation upper bound; specify actual view indices, word/feature order, correspondence and visibility for a numerical operator. Judges may share bias or tie; tie-breaking, thresholds and candidate budgets affect outputs. Interpret the50-object image-geometry and100-prompt text branches separately, with hidden-surface correctness measured independently. Include all MLLM, image-correction, rendering and optimization costs.

### Dream-Cubed: settings and conditions

Generate100 samples per biome, 1500 rendered images across15 classes. Compute FID against validation references and subtract a real-reference FID using100 held-out chunks. Compare MD4/DDPM at patch2 with the same backbone; MD4 also uses patch4. Appendix training uses batch512/4 H100 GPUs, 20 epochs for patch2 and160 for patch4 to match patch-token counts, CFG dropout0.2 and sampling scale4.0. Training text reports approximately192 GPU-hours for all models, without per-model allocation.19 Minecraft-experienced institutional participants perform2AFC with rotatable views; retain clustering of repeated trials by participant.512 model-vs-model trials assess FID agreement. Patch2/4 use4096/512 patch tokens. Matching token exposure with20/160 epochs gives patch4 an8-fold greater number of chunk exposures;attention/MLP costs and measured GPU time remain separate. Each2AFC side displays4 chunks from one source,so a trial compares source sets;retain dependencies from shared biome,participant and repeated sampling.

Rendered FID covers appearance; interior, subsurface and reachability properties require actual block-level measurements. CFG strengthens biome prototypes, and repeated preferences from19 experienced users support a limited participant population. Preserve original overview/per-biome count scopes without inferring a unique nonoverlapping total. Window-overlap consistency and long-horizon playable planning are separate endpoints. User conditions also include air to prevent burial. The older game version and vocabulary compression constrain expression; maps, rendering and complete training environments have resource requirements beyond selected code components. The base model’s15-class mean and Table5’s human-augmented21-class mean cover different class sets. The59.26-versus87.69 aggregate difference cannot isolate the effect of adding human data;first compare the shared15 classes. The selected fixed MD4 branch updates only masked positions,explaining preservation of given tokens;empty-mask training fallback,forced final reveal and sampling fallback still require their actual call configuration.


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


## DreamCS / RewardCS

[DreamCS: Geometry-Aware Text-to-3D Generation with Unpaired 3D Reward Supervision](https://proceedings.iclr.cc/paper_files/paper/2026/hash/a951f595184aec1bb885ce165b47209a-Abstract-Conference.html)

RewardCS fuses meshes with text and combines scalar-score regression with negative CS divergence to separate preferred/dispreferred distributions. DreamCS connects geometric rewards through DMTet and mesh adaptation,optimizing existing3D generators with SDS−α(t)reward.

CLIP/VR evaluate rendered images;GA is trained with another RewardCS configuration and remains a same-family evaluator. Report MiniCPM-o,human ratings and Janus proportions separately. The formal main text and Table2(b) state60human-evaluation prompts,while the Table2 lead caption and Appendix E.3 state30. Keep30rating participants and60Janus judges as distinct units.

DreamFusion CP/VR/GA:0.22/−3.21/2.53;+RewardCS:0.25/−2.11/2.96;combined rewards:0.25/−2.77/3.22. Under15prompts,one L40S and20000steps,the cost table lists MVDream8.5h/21872MiB and+RewardCS11.0h/23784MiB;isosurface64/128/256 gives0.59/0.50/0.38it/s.

Useful for learned geometric/text preference signals in3D generation. Ablate regression,distribution separation,meshization,reward frequency and complete budgets separately. Treat asymptotic CS kernel-mean claims and same-prompt ranking as distinct comparison targets. Audit AMF surface deviations separately from gradients through topology selection;retain the human-prompt populations under their corresponding table labels.

## 3DrawAgent: Context experience and evaluation scales

[3DrawAgent: Teaching LLM to Draw in 3D with Early Contrastive Experience](https://arxiv.org/abs/2604.08042)

A frozen LLM turns text or reference images into cubic Bézier curves,each with4three-dimensional control points.Multi-view CLIP ranks candidates;the LLM converts preferred/dispreferred pairs into geometric and formatting experience,editing an external library with Add/Delete/Modify/Keep before inserting it into generation context.The method uses a few correct-format examples;CKE GT=False refers to generated-result/CLIP feedback during comparison.

Paper CLIP-S_T/I is mean cosine similarity over16views.AES averages view predictions from CLIPViT-L/14 and an MLP using768-dimensional features.The current author core.py reward is(cosine+1)/2;match scale,text templates,cameras and invalid-output scoring when checking numerical tables.Measure control-point depth distributions,degenerate/repeated curves and formatting validity independently to separate rendered preference and3D structure.

Gemini category CLIP/AES:0.649/4.161;Dream3DVG:0.660/4.150.Fine-grained:0.669/4.175versus0.670/4.174.Image-conditioned CLIP/AES:0.873/4.255;3Doodle:0.869/4.264.K=5CKE changes0.5735→0.6461→0.6643→0.6428→0.6416.K=10epoch2is0.5612;GT=True epoch1is0.6648.Retain epochs and input groups for each comparison.

Useful for editable3D concept curves.Match LLMs,examples and total experience-extraction budgets when comparing empty experience,random pairs and CLIP-ranked pairs on identical test prompts.Use a separate validation set for epoch-based library selection.Author Code supplies parsing,projection,rendering and reward examples;check branch pixel styling,projection approximations and metric scaling against the paper version separately.Aggregated human judgments,exact camera/FOV correspondence and full-code reproduction have separate evidence requirements.
