# Layout state, graph conditions and feasibility metrics

## Contents

- [Two state interfaces](#two-state-interfaces)
- [Conditions carry different information](#conditions-carry-different-information)
- [Feasibility needs several denominators](#feasibility-needs-several-denominators)
- [Training and resource budgets](#training-and-resource-budgets)
- [A comparison protocol](#a-comparison-protocol)

## Two state interfaces

[LaviGen](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html) accumulates a scene in3D occupancy space. At each step it reads the current scene, one supplied furniture object and instructions, then predicts an updated scene. Identity-aware positional encoding distinguishes object coordinates from scene/noise coordinates. Differencing successive states locates the added region, after which registration places the supplied mesh. Evaluate occupancy quality, object fitting and final mesh geometry separately.

Its self-rollout student sees its own earlier scenes during training. The paper's holistic teacher scores the terminal scene, while its step-wise teacher supplies object-aware intermediate supervision. In the ablation, identity-aware CF/runtime89.1/144.1 changes to79.5/24.5 with holistic guidance, then97.3/24.3 with the full objective. Faster sampling and accurate intermediate placement are distinct contributions. Record the enabled objectives, student/teacher checkpoints and fitting stage for any implementation comparison.

[Nestwork](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) instead generates node attributes on a supplied house/room/furniture graph. Type-specific message passing links scales. A slot-mediated relational field reconstructs edge features from latents so that target geometric edges are needed by the encoder but not supplied at test-time decoding. Furniture shape codes retrieve existing assets. This interface controls graph structure explicitly, while generated boxes, labels, orientations and retrieved shapes determine the resulting geometry.

## Conditions carry different information

Nestwork's single denoiser trains with50% random category masking and is evaluated as FullGraph, RoomGraph, Topology and RandMask. All modes retain node/edge types and connectivity. Topology-only therefore still provides counts and structural relationships. Its optional BERT signal summarizes a serialized masked graph; free-form text first passes through a parser that produces the graph. Evaluate parser errors separately from conditional geometry generation.

| Protocol | Actual conditions | Training/evaluation population | Output and resource scope |
| --- | --- | --- | --- |
| LaviGen | Initial scene, supplied furniture meshes, order and instructions | Approximately500K base assets;15K scene training; benchmark layouts with8–10 objects | Cumulative occupancy and registered assets; author layout Transformer/pipeline and per-object training code |
| Nestwork | Typed house graph, partial categories and house box; optional graph summary | HG-FRONT3111 graphs from6813 source houses,70/15/15 split; three seeds | Node geometry/categories and retrieved furniture; author graph preprocessing and boundary auditing |

Keep asset IDs, scene families, source licenses, training overlaps and split membership with each population. Eight rendered views per Nestwork layout, ten samples per input and three training seeds are different replication units. LaviGen's43 participants/430 answers are a human study, distinct from its number of test layouts, which is unspecified in the main text.

## Feasibility needs several denominators

LaviGen reports CF97.3/IB98.6/PSA78.8 versus LayoutVLM81.8/94.9/58.8. Its positional score76.9 and rotational score77.1 compare with LayoutGPT80.8/78.0. Physical and semantic rankings depend on the endpoint. Record collision tolerances and whether a rate counts objects, pairs or layouts before comparing papers.

Nestwork measures collision as the fraction of furniture pairs with nonzero3D IoU. RoomGraph collision10.91±0.21% exceeds the two-stage9.84±0.08%, while FID improves7.26±0.43 versus41.90±0.40 and graph satisfaction91.91±1.01% versus78.60±0.56%. These collision values cannot be converted directly into LaviGen's CF without a shared denominator and geometry test.

Nestwork walkability measures the largest connected free area divided by total free area, after0.3m room shrinkage and furniture expansion. Removing cross-attention yields collision69.28% yet walkability91.13%; the full model gives11.21/88.58. Overlapping furniture can leave a large connected empty region. Pair walkability with collision, furniture counts, occupied area and graph satisfaction. Local box coordinates should also be checked with actual containment tests.

Class-colored FID/KID assess layout distributions, with the table KID×100 convention. They do not measure photorealistic material accuracy. Nestwork's room-boundary alignment and inserted doors/windows affect display only; its reported metrics use the unmodified predictions. Preserve both geometry versions when illustrating results.

## Training and resource budgets

LaviGen reuses a structure VAE but describes a3B generator trained from scratch:20 base epochs,20K teacher steps and5K distillation steps with a frozen Qwen2.5-VL-7B. Its24.3-second reported inference time and LayoutVLM75.5 seconds need the same object count, hardware and registration boundary before a new comparison.

Nestwork reports400 autoencoder epochs and2000 diffusion epochs with200 denoising steps on one A10040GB. Its HouseDiffusion comparison retrains250K steps before DiffuScene. The SLN-Box backbone uses64-dimensional latents versus128 for the other autoencoders, so preserve capacity alongside architecture. Follow the [LaviGen author repository](https://github.com/fenghora/LaviGen) for model/pipeline configurations and the [Nestwork author repository](https://github.com/shuhanmomo/Nestwork) for preprocessing. LaviGen uses Apache-2.0; Nestwork's MIT repository license and NVIDIA terms for ATISS-derived files apply to their respective files, with separate dataset conditions.

## A comparison protocol

1. Fix scene/source families, supplied asset identities, room programs and initial conditions. Match the information available in text, graph and mesh interfaces.
2. Log scene-order and graph-mask schedules, enabled training losses, checkpoint lineage and all postprocessing. Keep raw evaluated geometry and display geometry separate.
3. Evaluate collisions with a common pair/object/layout denominator, plus containment, adjacency, occupied area and connected free area. Retain per-scene failures and object counts.
4. Separate geometry constraints from semantic ratings and distributional rendering metrics. Report uncertainty by scene; views and seed replicates retain their own units.
5. Measure complete inference including encoding, sampling, asset retrieval/registration and any repair, with teacher training and source preprocessing accounted for separately.

## Navmesh conditioning and pivot decomposition

[WorldGen](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html) extracts a navmesh from a procedural blockout and conditions whole-scene generation with point-token cross-attention. Four high-connectivity pivots plus one remainder reduce autoregressive steps; connected components split the residue. Per-object enhancement/texturing can change boundaries, so re-extract navigation geometry and test connectivity afterwards.

Fifty procedural scenes contain10–30 objects each. Normalization to[-1,1]³ and ICP precede navmesh CD0.022 versus baseline0.042/scene-adapted0.038, removing some absolute-pose discrepancy. GT→nearest-predicted part matching permits many-to-one assignment: CD0.061 and F@0.01=.322/F@0.05=.853 do not establish instance precision. One minute covers decomposition only; image-verification retries and final10-view generation/UV inpainting add costs. These are November2025 technical-report settings; conference and read-version bylines remain separate.

## City layout–asset decomposition and relational expansion

[MajutsuCity / Layout-Asset-Material](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html)

An LLM structures Layout/Assets/Materials/Skymap specifications. SD2.1+LongCLIP generates semantic layouts; layout-conditioned ControlNet predicts heights. Extrude building footprints with heights for coarse geometry, then use isometric renders with image editing/VLM calibration, or optional point-cloud/reference-image conditioning, to generate independent3D assets. Fine-tune Qwen-Image for materials/skyboxes. Organize ground/road/water/vegetation into4 planar layers; place trees with Poisson sampling and roadside objects with distance transforms, mapping buildings through similarity transforms. MajutsuAgent designs5 atomic edit/add/delete/move/replace operations, assessed separately from geometric/traffic constraints.

Layout FID22.7/KID0.013/IS3.14 versus CityCraft28.4/0.016/3.11. Ablations: short prompts35.7/0.025/3.08; detailed spatial text28.0/0.023/3.07; adding LongCLIP22.7/0.013/3.14. IS is nonmonotonic between the first two. SVC AQS GPT8.56/user8.35 and RDR34.13/26.76; LA AQS6.67/7.67 and RDR32.68/25.78, different scales. GaussianCity versus UrbanWorld GPT SVC AQS6.73 versus6.17 reverses under RDR23.56 versus25.31, showing protocol-sensitive ranking; the proposed method leads within both protocols.

Layout/height and shape conditions constrain generation; VLM calibration thresholds/loops require separate comparison with true geometric deviation. Similarity placement and planar roads do not establish complex terrain/traffic topology. Test combined generator/material/API costs, long edit-sequence stability and constraint success under matched conditions. AQS/RDR describe render ratings with retained ranking reversals; specify image repetitions and region/asset leakage controls. Distinguish author LongCLIP/ControlNet/pipeline-wrapper scope from upstream generators and separate editing-agent interfaces.

[Yo’City](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html)

A Global Planner sets city size/functional districts; GPT-4o-mini distills a Wikipedia urban-structure RAG corpus. A Local Designer jointly refines district-grid descriptions. Generate grids in parallel as isometric images with a shared platform; edit away the platform/refine appearance, apply VLM produce–refine–evaluate feedback, convert to Hunyuan3D assets and assemble roads/ground. Expansion uses VLM new-grid descriptions and qualitative-distance scene graphs. BFS supplies finite feasible positions X; minimize signed-weighted Euclidean distance plus negative SentenceBERT neighboring-grid similarity over X. Positive weights pull, negative weights repel and λ weights semantics. The finite argmin has a specified candidate domain.

City VQA0.7151 versus SynCity0.6975. Overall Realism versus SynCity wins88.00% human/84.50% GPT, separate judges. Grid Alignment0.6927/Aesthetic5.52 versus0.6572/4.95. With the same one-shot example, hierarchical VQA0.7151 versus single-stage0.7034; GPT Layout wins73.00%/Overall75.50%. Expansion over5 cities×4 steps has VQA coefficient of variation3.34%, under this sample/protocol; preserve city grouping and worst-step analysis.

Finite BFS candidates define the signed-distance argmin: boundaries, grid spacing, relationship weights and λ affect placement. Semantic similarity is a contextual proxy with separate functional-adjacency/pollution-separation requirements. VLM feedback inspects renders; generated assets need independent geometry/collision/traversability tests.100 prompts/5 cities×4 steps, API versions and correlated repeated judgments limit generalization. Sustained growth requires cumulative drift, local failures/resource growth and full-budget measurements. Time parallel-grid generation separately from sequential expansion, image editing and3D conversion.

