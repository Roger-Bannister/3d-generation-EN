# Datasets, metrics and evaluation protocols

[Paper catalogue](../README.md) · [Paper analyses](paper-notes.md)

Preserve task interfaces, units, splits and metric conventions. Dataset, code and weight rights are separate.

## Population units, splits and versioned comparisons

Fix tasks and inputs before comparing paper experiment pools, author release lists and derived records. These twelve cases distinguish assets, pairs, candidate programs, shapes, parts and queries; use source CAD/data families for split and generalization comparisons. Blank data-snapshot ID/date fields retain unknown values; paper dates and software terms are separate.

### Population guide: Seek-CAD

| Field | Comparison contract |
| --- | --- |
| Task and input/output | Text requirements and retrieved examples produce parametric CAD programs followed by rendered-feedback refinement. Count retrieval assets, Text–SSR pairs, program attempts and compilable outputs separately. |
| Sources and annotation | SSR parses ABC/Onshape Developer API and FeatureScript into sketch/extrude/revolve/fillet/chamfer/shell operations. Models with unsupported-operation share>0.2 are filtered; remaining unsupported operations are ignored and edge/face references outside CapType are removed. Evaluate processed targets separately from original designs. |
| Scale and counting units | The paper uses10000 retrieval models,500 main tests and200 ablations; external DeepCAD uses4000 retrieval/300 test models. The author release separately lists approximately40000 JSON CAD models and23313 Text–SSR pairs, with5199/6825/6275/5014 pairs in four parts. |
| Splits, generalization and deduplication | The paper declares the10000 retrieval models and500 tests disjoint. Map original CAD, asset families, derived texts, filtering versions and test membership when comparing paper and release pools. Count23313 as text pairs and approximately40000 as CAD JSON models. |
| Metrics, baselines and budgets | Use2000 surface points; report conditional CD/HD/IoGT and post-compilation G-Score alongside Pass@k and all attempts. Match top3 retrieval, DeepSeek-R1 32B Q4 on1 RTX3090, Gemini feedback and0/1/2 refinement rounds. Keep DeepCAD4000/300 separate. |
| Paper version and access conditions | The read ICLR2026 formal PDF has21pages; first preprint2025-05-23 and conference2026-04 are separate from its unspecified exact PDF-version day. ABC/Onshape assets and derived annotations follow source terms; the author repository MIT grant covers software, with data rights recorded by source. [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/97e5dedbffc41f621d9cf8082f0ec00c-Paper-Conference.pdf) |
| Data snapshot ID / date |  |

### Population guide: CAD-Tokenizer

| Field | Comparison contract |
| --- | --- |
| Task and input/output | Text-conditioned CAD generation and instruction editing output parametric programs. Evaluate sequence structure, solid geometry and intended-edit preservation separately by task. |
| Sources and annotation | CADFusion and CAD-Editor both derive from SkexGen. VQ uses half the training data; the LLM also sees samples outside VQ training. Record task formats, derivation maps and the merged data separately. |
| Scale and counting units | The paper uses approximately100000 training pairs and1000 test pairs, with5:1 editing/generation sampling. CADFusion separately describes200 additional test pairs. Human evaluation covers5raters and50cases(40editing/10generation), with its own population. |
| Splits, generalization and deduplication | CAD-Editor follows original SkexGen splits; CADFusion comes from the original training pool. Deduplicate through source CAD/family, derived text and task membership. Map the1000test pairs and200additional pairs by actual IDs, keeping derived descriptions distinct from independent shapes. |
| Metrics, baselines and budgets | Report sequence F1, paired CD, COV/JSD/MMD distributions, IR, VLM scores and HE mean ranks separately; CD/distribution tables use a100 multiplier. Editing CD13.5/IR8.38 compares with CAD-Editor40.7/1.50. Preserve20LLM epochs on4 A6000 48GB GPUs andVQ on1 A100 80GB, with matched task/capacity conditions. |
| Paper version and access conditions | The read ICLR2026 formal PDF has21pages; first preprint2025-09-25,conference2026-04 andunspecified exact PDF-version day remain distinct. Data follow SkexGen/derived-source terms; define FSA candidate masks, VQ primitive pooling and full execution checks separately. [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ef770eff01386cd58f6c9712ba19f7d9-Paper-Conference.pdf) |
| Data snapshot ID / date |  |

### Population guide: GIFT

| Field | Comparison contract |
| --- | --- |
| Task and input/output | A single image produces executable CAD programs. Geometric feedback selects training candidates and rerenders near misses as supervision; compare single outputs separately from budgeted best-of-k evaluation. |
| Sources and annotation | GenCAD-Code/DeepCAD image–program pairs supply derived training data;400realistic OOD images form a separate group. Candidate programs, rerendered images and independent source designs have distinct units. |
| Scale and counting units | Main-text training/test sizes are163K/approximately8K image–program pairs;Table12 lists7355tests. The augmented total is approximately370K examples. Appendix F uses80000training images and29sampling settings to produce roughly1000000programs. Table11 selected counts10000/20000/120000/60000/120000 sum to330000candidate programs. |
| Splits, generalization and deduplication | Track source-design/family IDs through original images,candidates,FULL/FAIL/SRS selection,balancing/mixing andfinal membership. Keep stage330000,final370K andoriginal163K distinct. Attach approximately8K main-text tests and7355Table12tests to their respective table populations. |
| Metrics, baselines and budgets | IoU-best uses inertia normalization and principal-axis permutations;BLEU/METEOR/ROUGE describe program strings. Separate GT-oracle best-of-k. Training uses8 A100 80GB GPUs,batch4perGPU,up to10epochs andearly stopping; inference candidate budgets,offline sampling,CAD-kernel verification andtraining have separate costs. |
| Paper version and access conditions | The read ICML2026/PMLR306 formal PDF has35pages,with first preprint2026-03-28. Conference2026-07 andproceedings2026-09-29 are separate dates. Original CAD,derived pairs andaugmentation follow source-specific access/license terms;fix source IDs/data versions for generalization comparisons. [Paper](https://proceedings.mlr.press/v306/giannone26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/giannone26a/giannone26a.pdf) |
| Data snapshot ID / date |  |

### Population guide: BRepGrounding / FutureCAD

| Field | Comparison contract |
| --- | --- |
| Task and input/output | Detailed text generates/refines CAD programs and grounds language queries to B-Rep primitives. Separate program generation, primitive grounding and geometric execution. |
| Sources and annotation | FutureCAD extracts standard/chamfer/fillet/shell operations from human-designed ABC/Onshape CAD. Code/renderings produce descriptions andprimitive queries,with image-similarity deduplication. |
| Scale and counting units | Headline counts are approximately140K CAD entries and28K advanced entries,with90/5/5 train/validation/test percentages. Appendix C separately calls7168cases advanced tests andreports2additional strict-invalid cases. Preserve original population/subset labels. |
| Splits, generalization and deduplication | Compare CAD/family,operation complexity andderived-query IDs. DeepCAD overlaps the source collection;Fusion360 OOD uses standard operations. Reconcile7168andheadline percentages through actual split/subset membership;retain eligible denominators per primitive group. |
| Metrics, baselines and budgets | Use2048surface points with centering/maximum-radius normalization. CD sums directional mean squares andis displayed×1000. Main advanced IR1.01% allows partial-operation failures;report strict full-operation success with exact n/d separately. The arithmetic2/7168×100is approximately0.0279percentage points. Budget3SFT epochs,8RL rollouts per prompt and40grounder epochs separately. |
| Paper version and access conditions | The read ICML2026/PMLR306 formal PDF has16pages;first preprint2026-03-12 andobserved arXivv2 revision2026-04-26 are distinct. Conference2026-07,proceedings2026-09-29 andexact formal-PDF version day retain separate fields. Data/derived text follow ABC/Onshape andrelease conditions;software configuration anddata rights are separate. [Paper](https://proceedings.mlr.press/v306/li26jd.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jd/li26jd.pdf) |
| Data snapshot ID / date |  |

### Population guide: CRAG / MorphoSource

| Field | Comparison contract |
| --- | --- |
| Task and input/output | Semantic parts or fragments,optionally with a reference image,produce assembly poses andmissing geometry. Count assembly shapes,generation-evaluation shapes andfragments separately. |
| Sources and annotation | Organize PartNeXt semantic parts,Breaking Bad fractured objects andvirtually fractured MorphoSource separately. MorphoSource prose names10categories,whileTable6 lists8anatomical groups;both report3347samples. |
| Scale and counting units | PartNeXt has23519source assets,15563assembly-training/3903assembly-evaluation shapes andaseparate4626-shape generation evaluation. MorphoSource group counts1130/1015/489/198/173/129/125/88 sum to3347;retain taxonomy andanatomical-group levels. |
| Splits, generalization and deduplication | Group original shapes/asset families andfracture-augmentation IDs,with separate complete/missing-part andimage/no-image conditions. Completion baselines receive GT-prealigned fragments andanimage;CRAG also solves alignment. Compare under matched image/geometry evidence. |
| Metrics, baselines and budgets | Assembly PA uses part CD<0.01,with rotation/translation RMSE andshapeCD separate. Generation CD-L1,CD-L2/EMD andF-score retain table scales. TripoSG has1157decoding failures(25.0%) among4626generation cases;separate decoding populations fromvalid-geometry means. Paper budgets are100K warm-up/150K joint steps on32 H200 GPUs forapproximately3days,with global batch256/128. |
| Paper version and access conditions | The read ICML2026/PMLR306 formal PDF has15pages;first preprint2026-02-26 andconference2026-07 are separate fromtheunspecified exact formal-PDF version day. Record original assets,virtual-fracture variants andsource-specific access/licenses separately;retain taxonomy-to-anatomy source mappings. [Paper](https://proceedings.mlr.press/v306/jiang26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ab/jiang26ab.pdf) |
| Data snapshot ID / date |  |

### Population guide: Dream-Cubed

| Field | Comparison contract |
| --- | --- |
| Task and input/output | Given biome, time and optional supplied blocks, generate32³ Minecraft categorical block IDs. Register chunks, block vocabularies, source worlds/maps and rendered images as separate units. |
| Sources and annotation | Natural terrain, underground areas and villages come from procedural Minecraft1.12.2 worlds;6 human-authored maps were collected with creator permission. Biome labels and map names supply conditions, with separate core and human-augmented training. |
| Scale and counting units | The overview gives1667781 core chunks; Natural1521781+Cave146000=1667781. The15 Table1 rows sum to1846052, including178271 Village chunks;358762 human-map chunks are separate. Core/human-augmented vocabularies contain117/177 block types. Compare these counts by source membership and overlap. |
| Splits, generalization and deduplication | Retain world seed, map, spatial chunk position, biome, filters and train/validation/test membership. Generate100 examples per biome,1500 rendered images across15 classes, with100 held-out chunks for real-reference FID. Compare15-class base and21-class augmented models on shared classes with fixed weights. |
| Metrics, baselines and budgets | Group shared-backbone MD4/DDPM by sampling steps. Patch2/4 use4096/512 tokens and20/160 epochs to match token exposure; record repeated chunk exposure separately. Raw FID59.26/59.29 and real-reference-adjusted13.36/13.38 have distinct conventions. Aggregate512 model-vs-model2AFC trials by19 participants and biome; each trial side shows4 chunks. |
| Paper version and access conditions | First/read v1 is2026-04-22; record NeurIPS2026 acceptance separately from formal publication day. Root software is Apache2.0. Minecraft assets, creator permissions and derived data retain source-specific terms; bind data versions to world/map/chunk manifests. [Paper](https://neurips.cc/virtual/2026/poster/139806) · [PDF](https://arxiv.org/pdf/2604.22847v1) |
| Data snapshot ID / date |  |

### Population guide: ZoneMaestro / SCALE

| Field | Comparison contract |
| --- | --- |
| Task and input/output | Design instructions produce indoor objects/layouts and a derived room boundary through a zone graph. SCALE supplies text at generation time; floor-plan images support instruction construction and curation. |
| Sources and annotation | Zone-Scene-10K derives reasoning chains from InternScenes GT layouts. SCALE uses LongCat images and GPT-4o-mini inverse instructions, followed by format/quality filters, semantic deduplication, cache augmentation and balanced sampling. |
| Scale and counting units | SCALE starts with22050 images/22050 instructions. Table10 original rows sum to22043 and intermediate deduplicated rows to1324; the final824 instructions comprise563 geometry constraints+261 controls. Seven focus counts235/149/129/104/82/75/50 sum to824. Retain instruction/image/source IDs and selected membership at each stage. |
| Splits, generalization and deduplication | Zone-Scene uses8500 training/500 validation/1000 test examples with disjoint InternScenes sources. GRPO takes5120 training examples,2560 per cycle. Map main-text CLIP and appendix text-embedding-3-large cosine0.8 to actual deduplication stages; retain selection seeds and raw-to-final membership. |
| Metrics, baselines and budgets | Keep OOB/Col volume endpoints,0.05m navigation grids and six-dimensional judge scores separate. Training uses8 A100 GPUs and Qwen3-8B, with2 SFT epochs/40 GRPO steps in each of two cycles; Table11 separately lists3 self-distillation rounds. Aggregate10-person rankings, the30-rater/20-case instruction study and50-case stress test separately. |
| Paper version and access conditions | The read ICML2026 formal PDF has49 pages; first preprint2026-05-04. Conference2026-07 and proceedings2026-09-29 are separate. InternScenes, generated images/instructions and upstream generators retain source-specific access terms. Compare SCALE versions with selection stages and member IDs. [Paper](https://proceedings.mlr.press/v306/zhang26fl.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fl/zhang26fl.pdf) |
| Data snapshot ID / date |  |

### Population guide: Pano3DComposer

| Field | Comparison contract |
| --- | --- |
| Task and input/output | A single panorama and object masks produce canonical objects, background and object-to-world transforms. Register rooms, scenes, panoramas, objects and generated views separately. |
| Sources and annotation | 3D-FRONT supplies GT meshes and Structured3D supplies panoramas/GT depth. Fitting generated assets with bidirectional mesh CD or visible-depth-to-asset single-direction CD plus masks supplies pseudo-geometry supervision. |
| Scale and counting units | The paper reports approximately30000 rooms/1200 held-out rooms. The author-release README separately lists6240 training scenes/200 test scenes. Map scene→room→panorama/object membership and source datasets before comparing paper and release configurations. |
| Splits, generalization and deduplication | Check train/test intersections by room and asset family; retain real-panorama sources and effective counts. Group GT-mesh supervision, GT-depth supervision and estimated-depth inference separately. Bind paper single-panorama TRELLIS/Alignment-VGGT/Depth-Anywhere and release multi-panorama Amodal3R/OmniVGGT/DA3 to checkpoints/configurations. |
| Metrics, baselines and budgets | Report scene/object CD, F-Score and box IoU with sampling counts, thresholds and scale. Single4090 alignment training takes about2 days; C2F totals4 GPU-days. Main/C2F pipelines take20s/24s with object counts recorded. C2F fixes scale, runs at most5 steps and uses0.001 improvement threshold; GT pseudo-geometry oracle has extra-information inputs. |
| Paper version and access conditions | The read CVPR2026 formal PDF has10 pages; first preprint2026-03-06 and conference month2026-06; exact formal read-version day stays blank. Root code is MIT. Amodal3R S-Lab1.0 noncommercial terms, OmniVGGT MIT and original dataset terms apply separately. [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.pdf) |
| Data snapshot ID / date |  |

### Population guide: Affostruction / Toys4K / Affogato

| Field | Comparison contract |
| --- | --- |
| Task and input/output | Calibrated RGBD and affordance text produce a complete object and3D affordance heatmap. Active capture selects the next camera from the predicted heatmap; retain evaluation members by object, query, view and threshold. |
| Sources and annotation | Reconstruction trains on3D-FUTURE/HSSD/ABO and Affogato train, replacing source-overlapping Objaverse-XL with Affogato training data. Affordance supervision uses Affogato train. Toys4K contains4000 toy objects, with1250 selected for reconstruction. |
| Scale and counting units | Register1250 Toys objects separately from the author README’s1000 Affogato test objects. Partial evaluation defaults to the first query; all_queries uses all5 queries. Report query weights and valid view sequences on the same object population. |
| Splits, generalization and deduplication | Fix object UID, asset family, query, seed, checkpoint and source intersections. Group GT-complete-shape grounding, single-RGBD partial and active multiview protocols. Active-view initial cameras minimize GT-heatmap visibility, followed by predicted-heatmap view selection. |
| Metrics, baselines and budgets | Aggregate reconstruction IoU/CD/F@0.05, GT-shape aIoU/AUC/SIM/MAE and partial thresholds0.1/0.2/0.3/0.4/0.5 separately. Paper main reconstruction IoU32.67, Fig4 single33.32→8-view46.65 and release36.27 define distinct profiles; paper/release partial scores are9.26/.1044 versus11.56/.0988. Training uses8 A100 GPUs/1M steps. On A6000, reconstruction4.74s+affordance2.46s=7.20s with16.35GB peak; retain stage budgets. |
| Paper version and access conditions | The read CVPR2026 formal PDF has11 pages; first preprint2026-01-14 and conference month2026-06. Root MIT text credits Microsoft. Original objects, affordance annotations, models and robot platforms retain component terms; bind object/query/split and checkpoint versions. [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.pdf) |
| Data snapshot ID / date |  |

### Population guide: GenNOCS / GenOmni

| Field | Comparison contract |
| --- | --- |
| Task and input/output | Category text, manually filtered depth parents, texture variants and image-to-mesh generation produce canonical assets. Synthetic RGBD/mask/NOCS/6D labels support pose transfer and separate simulated/real grasping tasks. |
| Sources and annotation | Each category uses100 depth parents×10 textures for1000 outputs. BlenderProc creates fully synthetic and real-RGBD-background/shadow mixed images; SAPIEN uses V-HACD collision proxies with scene scales/densities for grasp supervision. |
| Scale and counting units | GenNOCS has6 categories/6000 meshes/600K images; GenOmni has153 categories/153K meshes/1.2M images. Grasp training selects100 objects per category,600 meshes total. Real tests use36 unique objects/108 pose estimates; register actual attempts/successes separately for detection and grasping. |
| Splits, generalization and deduplication | Group all10 textures from each depth parent, retaining prompts, manual filtering, generation seeds and real-background IDs. Test parent/background/category generalization separately. REAL275 downstream pose, approximately100K-image ablations, full-data/refinement and four texture train/test cells define separate protocols. |
| Metrics, baselines and budgets | Attach angular tolerance, symmetry and parent sampling units to alignment97%/96%. Pose Avg averages10 threshold scores; simulated grasp/bi/voxel IoU are separate. In approximately100K-image ablations, shadows change34.75−30.83=3.92 and33.24−29.07=4.17; mesh replacement with shadows fixed changes34.75−33.24=1.51. Compare full-data58.49 under its configuration and real laptop detection100%/grasp0% by category. Manual filtering<10min/category, about2h NOCS preparation and generation costs are separate. |
| Paper version and access conditions | The read CVPR2026 formal PDF has10 pages and conference month2026-06; first-draft and exact formal dates stay blank. Upstream generators, real backgrounds, assets and annotations retain source-specific terms. Identify data releases by parent/mesh/image and split manifests. [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.pdf) |
| Data snapshot ID / date |  |

### Population guide: SceneMaker

| Field | Comparison contract |
| --- | --- |
| Task and input/output | An occluded scene image passes through object de-occlusion, canonical geometry generation and pose estimation to form a3D scene. Register assets, rooms, scenes, images/views and objects as separate units. |
| Sources and annotation | Objaverse filtering removes transparent assets, missing BSDF/albedo and plain/very dark materials, yielding approximately90K assets. Polyhaven environments/textured ground and random rotations produce200K scenes/8M images. De-occlusion separately uses GPT captions/FLUX and synthetic cutout/crop/brush supervision. |
| Scale and counting units | Indoor MIDI3D/InstPIFu data merge by room ID into20K scenes with1K test scenes. Mixed200K open-set training has a separate1K open test set. Register10K de-occlusion triplets,1K validation images and over500 categories as a separate stage. |
| Splits, generalization and deduplication | Retain members and valid/failure counts by room, source asset family and renderer version. Compare paper indoor25K-step and mixed40K-step training with data and update budgets controlled. Map release YAML midi/openset index slices through actual loader semantics, filters and object lists to paper test members. |
| Metrics, baselines and budgets | Group de-occlusion PSNR/SSIM, object CD/F-score/volume IoU and scene CD-S/FS-S/IoU-B with fixed samples, scale and thresholds. GT-mesh pose ablations and Complete points have extra inputs. Separate2–5-object training from6/9-object examples. Bind the paper24-layer diagram and release16-layer/50-step/sep_both configuration to checkpoints. |
| Paper version and access conditions | The read CVPR2026 formal PDF has11 pages; first preprint2025-12-11 and conference month2026-06. Root code is Apache2.0. Objaverse assets, Polyhaven and FLUX/Flux Kontext/Step1X-3D/MoGe retain source terms. Bind the author data entry to member/version manifests. [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.pdf) |
| Data snapshot ID / date |  |

### Population guide: WonderZoom

| Field | Comparison contract |
| --- | --- |
| Task and input/output | A source image and scale-specific prompts progressively generate a multiscale3D world. Scale-aware surfel opacity connects scale boundaries. Count source hierarchies, new scale states, novel views and human trials separately. |
| Sources and annotation | Eight source images comprise6 real/2 synthetic examples across field/city/forest/underwater. E0–E4 from one source form a hierarchy; generative priors supply new fine-scale objects. Comparisons use matched camera paths and prompts. |
| Scale and counting units | Four added scales per source produce32 new states;9 novel views per state give32×9=288 designed state-view positions. Aggregate by8 source hierarchies and report valid positions/failures. Register200 2AFC results separately with participants, method/criterion allocation and repeated-trial relations. |
| Splits, generalization and deduplication | Pair source images, prompt families, camera trajectories and upstream versions. Aggregate rendering metrics by state and then hierarchy. Measure boundary color/opacity/depth and active primitive counts, recording retained surfels, depth fine-tuning and new-surfel optimization separately. |
| Metrics, baselines and budgets | CLIP, CLIP-IQA+, Q-align and NIQE measure semantics/perceptual quality;2AFC separates zoom, quality and prompt criteria. New-scale generation62.1s and native rendering3.40GB/97.2FPS describe different stages. The opacity-modulation ablation uses7.96GB/1.4FPS; changes4.56GB/57.29% and FPS ratio69.43 apply to that rendering comparison. Register the browser viewer under its own implementation. |
| Paper version and access conditions | The read CVPR2026 formal PDF has11 pages; first preprint2025-12-09 and conference month2026-06. The author-owned code license grant is unspecified; third-party components include noncommercial terms. Source images, generators and scenes retain original access conditions. Bind data versions to scene/scale/camera manifests. [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.pdf) |
| Data snapshot ID / date |  |

## MoCA: Mixture-of-Components Attention for Scalable Compositional 3D Generation

[Paper](https://neurips.cc/virtual/2026/poster/153055) · [PDF](https://arxiv.org/pdf/2512.07628v1)

**Data, units and access conditions**

The nearly 2M training units are part-annotated mesh assets; public/professional proportions and complete test-overlap controls are unspecified. Object tests use 200 PartObjaverse-Tiny objects and 100 ABO objects. Scenes use MIDI-processed 3D-FRONT, augmented in training with 4 isometric views per scene and randomly textured walls/floors, up to 32 instances. Ablations separately use Trellis-500K with up to 16 parts and 512 tokens per part. Mesh, part, scene and view counts are distinct units. The author project provides method/resource entry points; licenses and professional-asset access conditions follow their original sources.

**Split, baseline and budget**

Use nearly 2M public/professional watertight meshes with part annotations and up to 32 components. Train on 32 H20 GPUs for 40K steps at 512 tokens, then 10K at 1024 tokens, the appendix describes32 parts per GPU and total batch1024;the object-minibatch unit is not separately specified. Adapt scenes for another 10K steps on 8 H20 GPUs, with 7-channel image/instance-mask conditioning and image-encoder LoRA alongside the DiT. Use CFG condition dropout 0.1 and AdamW/BFloat16. Evaluate 200 PartObjaverse-Tiny objects and 100 randomly selected ABO objects. PartCrafter receives front views; other object baselines receive random views. Scenes use MIDI-processed 3D-FRONT test data; over 16 instances are primarily qualitative. Time one forward on one H20 at 1024 tokens per part. The object-stage learning rates are1e-4/4e-5 and scene adaptation uses4e-5;the random-ID codebook size is50. Record tokens,parts and objects separately at every stage.

**Metrics and comparison conditions**

Object CD and F@0.10/0.05 use fused surface points across parts, without generated-to-GT part correspondences. Self-IoU measures inter-part overlap, with lower values preferred. Scenes report scene/object CD/F@0.1 and Self-IoU separately. Runtime is in ms: local/routing/global attention and total model single-forward times for 4/8/16/32 parts are distinct from complete sampling, VAE decoding and peak memory.

## Seeing Both the Forest and the Trees: Reusing Holistic 3D Priors for Part-Decomposed Generation

[Paper](https://neurips.cc/virtual/2026/poster/153133) · [PDF](https://arxiv.org/pdf/2610.21850v1)

**Data, units and access conditions**

Training units are approximately 36K PartVerse-XL objects and 240K parts, with 24 conditioning views per object. Evaluation uses 200 PartObjaverse-Tiny objects and a fixed additional 200-object ABO subset. GT part annotations define GT-layout evaluation; Hunyuan3D/P3-SAM supplies predicted conditions. UID exclusion addresses PartObjaverse-Tiny test objects. Object, view and part counts remain separate. The author project links data/preparation information; dataset licenses and access conditions follow the respective original sources. The paired bootstrap resamples objects10000 times,retaining all matched parts within each sampled object. Unaligned taxonomies leave semantic-category overlap separate from zero UID overlap.

**Split, baseline and budget**

PartVerse-XL has approximately 36K objects/240K parts, watertight cuBVH preprocessing and 24 conditioning views per object. Training uses 8 H200 GPUs for 4 days/40K steps, an allocation of 768 H200-hours. The 200 PartObjaverse-Tiny object UIDs are excluded from training. GT-layout evaluation normalizes each GT part bbox to [-1,1]; predicted-scaffold evaluation normalizes the whole shape to [-1,1]. The matched-budget X-Part uses the same Hunyuan initialization, data, 512 tokens per part and 768 H200-hours. Released X-Part separately uses approximately 2M training objects/128 GPUs. The DiT uses hidden dimension2048/16 heads and global RoPE base40000;AdamW uses learning rate1e-4,decay0.01,bf16 and gradient clip1.0. Under the same768 H200-hours,retain STRUCTPARTS40K versus X-Part28K steps and the separate20K checkpoint.

**Metrics and comparison conditions**

Report part CD and F@0.05/0.10 in GT-layout part-normalized coordinates. Keep GT-layout assembled-shape metrics separate from predicted-scaffold whole-shape CD/F-score. Geometry stress uses normal noise at 5% of the bbox diagonal; label stress changes 20% of boundary voxels. GPU allocation is expressed in H200-hours; complete system costs also include coarse-mesh generation, segmentation and editing resampling. Part-level and object-level populations retain the original displayed CD scales.

## FlashMesh: Faster and Better Autoregressive Mesh Synthesis via Structured Speculation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

ShapeNetV2, Toys4K and commercially licensed private meshes form roughly 100K training assets. Tests use 500 ShapeNet and 500 gObjaverse meshes. Distinguish training assets, test objects and 5000 surface samples. Full family-level splits, validation and cross-source near-duplicate IDs are unspecified; the ShapeNet holdout does not establish global deduplication of private mixtures. Formal [paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) and PDF provide entry points; data follow their source terms. First arXiv:2025-11-19; formal CVPR2026 proceedings:2026-06. Exact release day of the read formal PDF is unknown. Record point-cloud conditions,test objects and surface-metric samples with their own IDs/units. Map licensing and near-duplicate control per source in the private training mixture;count100K training meshes separately from the two500-object test groups.

**Split, baseline and budget**

Train on roughly 100K ShapeNetV2/Toys4K and licensed private meshes, filtering face counts>10000. Tests contain500 held-out ShapeNet and 500 gObjaverse meshes. Training uses16 H20 GPUs:0.5B/1B/Mesh-RFT/2B variants run3/5/5/10 days at lr8e-5. Measure TPS on H20 with default face/point drafts18/15. The reproduced Mesh-RFT baseline includes the hourglass backbone without M-DPO. Preserve parameters and denominators for main, ablation and model-size tables; separately record complete object latency, resolution and sampling policy. Fig5 illustrates acceptance of a contiguous matching segment at D=2;the verified new main token and subsequent drafts advance into the next pass. Map the prose latest-match description to first-mismatch,random sampling and fallback rules in one implementation. Fix reference point clouds,output coordinate quantization,temperature/seed and generated-token counts,then record drafting,correction,verification and cache-update costs per call.

**Metrics and comparison conditions**

CD/HD use 5000 uniformly sampled surface points from each generated/GT mesh, while bboxIoU measures global boxes. TPS is total generated tokens divided by total seconds, and speed ratios use the corresponding backbone TPS. Preserve token budgets, actual vertex/face counts, model sizes and hardware with geometry errors. Accepted-token means, draft lengths and verification overhead have different denominators. Evaluate throughput, complete-object latency, topology validity and exact sampling-distribution preservation separately. Face draft lengths use multiples of9 and point draft lengths multiples of3. Table3 Face-Acc/Point-Acc are mean correctly verified tokens per draft prediction. Drafts overlap across levels,so local yield from the mean divided by draft length should accompany final new tokens per pass and wall-clock TPS.

## MeshFlow: Efficient Artistic Mesh Generation via MeshVAE and Flow-based Diffusion Transformer

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Training uses roughly 600K proprietary artist meshes, without a complete public training download or asset-family split IDs. Toys4K supplies the standard test source; GT surface points provide shape conditions, which must remain explicit when comparing unconditional generation. Record train/validation/test deduplication and data terms separately. Official [author source](https://github.com/facebookresearch/meshflow) uses FAIR Noncommercial Research License v1, updated 2026-05-26. Preserve research-use, upstream-component and controlled-weight access conditions separately. First manuscript day is unknown; formal CVPR2026 proceedings:2026-06. Exact release day of the read formal PDF is unknown.

**Split, baseline and budget**

Use roughly 600K proprietary professional assets. The 233M VAE has 8-layer/1024-dimensional encoder and decoder; the 427M DiT has 18 layers/1024 dimensions. Test point-cloud-conditioned generation on Toys4K with 5000 GT surface samples; the text states compared models were not trained on this test set. Table2 scales CD/HD by 100 and follows FastMesh batch-average timing; most AR numbers are imported from FastMesh. Main-text hardware, complete GPU-hours and actual batch denominator are unspecified. The formal paper repairs boundary loops with k<5 by default. At the pinned commit, run calls decode_latent with fill_holes=False;20 is a potential max_cycle_size while repair is disabled. Group results by actual profile.

**Metrics and comparison conditions**

Separate generated CD/HD×100 and average output vertices from AE reconstruction CD, encoding compression and edge F1. Directly predicted normals produce abnormally high NC, which the authors omit; surface distances do not measure flipped faces, holes or connectivity errors. Table3 scales values by 100: edge F1 at 88.82 and 92.65 corresponds to 4-fold and 2-fold compression. Printed Eq2 uses d≤τ, whereas positive-edge Eq4 loss and pinned extract_mesh use d>τ. Fix score direction for exact connectivity reproduction while preserving both source statements.

## Native and Compact Structured Latents for 3D Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_Native_and_Compact_Structured_Latents_for_3D_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Training uses the PBR-filtered TRELLIS-500K subset of Objaverse-XL, ABO and HSSD, extended with TexVerse to roughly 800K generation assets. The 16 views per asset are rendered conditions, not independent objects. Toys4K and 90 Sketchfab assets evaluate reconstruction; 100 AI images are generation conditions without 100 new GT objects. The paper states unseen tests but does not list complete asset-family/near-duplicate split IDs or validation proportions. Separate novel condition images from semantic overlap with training assets. Official [author source](https://github.com/microsoft/TRELLIS.2) provides an entry point; MIT root-source, weight, data and upstream-asset terms differ. First submission: 2025-12-16; formal CVPR2026 proceedings: 2026-06. The read PDF has no precise release day. The author project limits its displayed materials to academic research use;check root-source MIT terms separately from project materials,models,data and upstream-asset terms.

**Split, baseline and budget**

Filter PBR assets from TRELLIS-500K for VAE training on 16 H100s/batch128. Extend generation training to roughly 800K assets with 16 rendered conditions each; each DiT has roughly 1.3B parameters and uses 32 H100s/batch256. Progress from 512³ to 1024³ outputs and 32³ to 64³ latents. Evaluate reconstruction on Toys4K and 90 held-out complex-PBR Sketchfab assets; generation uses 100 AI condition images and roughly 40 preference participants. The experimental-settings paragraph labels runtime measurements A100: Table1 is decoder-only, while Fig8 gives full 1024³ sampling at 20 seconds or 20+3 seconds with extra computation. The pinned README labels roughly 17 seconds at 1024³ on H100; keep hardware and endpoints separate. The formal introduction and current author project label full shape+material generation at512³/1024³/1536³ as3/17/60seconds on H100;retain the A100 labels in the experimental-settings paragraph and Table1. Match run records by paragraph,hardware,recursion and timing boundary;keep Fig8 at20 and20+3seconds separate.

**Metrics and comparison conditions**

All-surface MD is bidirectional point-to-mesh distance including internal structures; outer-surface CD uses visible-surface point clouds. Table1 scales both displayed distances by 10^6 and labels F1 thresholds literally 1e-8 and 1e-6; preserve conventions and calibrate distance implementations. Normal PSNR/LPIPS, CLIP/ULIP2/Uni3D, preferences and PBR renders have distinct endpoints. The 16-fold factor is spatial downsampling. A 9.6K-token/306K-dimensional latent and another 9.6K-token/77K-dimensional latent have different capacities. Time decoding, full sampling, preprocessing and recursion separately.

## RnG: A Unified Transformer for Complete 3D Modeling from Partial Observations

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiang_RnG_A_Unified_Transformer_for_Complete_3D_Modeling_from_Partial_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Training filters113.5K Objaverse objects using LVIS/LGM lists; testing uses1030 Google Scanned Objects. Distinguish objects, source views, target queries and pixel/point samples. Cross-source GSO testing has specific rendering conditions, while complete training-family near-duplicate and validation splits are unspecified. Official [project](https://npucvr.github.io/RnG/) and [author source](https://github.com/XiangMochu/RnG) provide entry points. MIT root terms and VGGT/data/weight terms differ. First arXiv:2026-03-01. The read source is the 11-page formal CVPR2026 paper, proceedings month2026-06, exact PDF release day unknown.

**Split, baseline and budget**

Use 113.5K Objaverse training objects with 4 unposed source views and 1 target per sample. Test GSO1030 with 4 inputs/10 targets. Train at 256²/patch8 on 8 A800s for 40K steps/batch96. The 15K ablation uses only 44.5K objects, so main-model gains combine data and steps. Cameras look at the normalized object center; the first frame defines coordinates, and fused point clouds use GT-scale alignment. Separate the 85ms single-target result from source-cache construction, all10 target queries and fusion. The pinned1029-target-token setting matches the current resolution. At fixed source images,positional encodings and eval mode,compare source-cache construction,repeated target queries and final point fusion as three budgets;changing the source set requires rebuilding the state. Separate Eq3’s literal binary-logit multiplication from hard exclusion by bool SDPA,and interpret source-state independence through the actual mask interface.

**Metrics and comparison conditions**

Group RA@5/RT@5/AUC@30 and source/target depth Rel/a1 separately. Novel-view PSNR/SSIM/LPIPS and fused CD measure recovery of the same observed object. Preserve GT versus estimated cameras, known versus unknown scales and source versus target views. Full/masked image scores do not replace tests of cache-state invariance. Single-target memory/FLOPs/latency differ from full mesh budgets; CD comparisons need occlusion, alignment and fusion protocols.

## Learning Compact 3D Representations from Feed-Forward Novel View Synthesis

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/An_Learning_Compact_3D_Representations_from_Feed-Forward_Novel_View_Synthesis_CVPR_2026_paper.pdf)

**Data, units and access conditions**

RealEstate10K for multi-view novel-view synthesis; ScanNet/Replica for two-view semantic feature lifting; VGGT/DINOv2/DINOv3 features for correspondence. PCK is stratified by 0-15, 15-30, 30-60 and 60-180 degree viewpoint changes. Dataset release sizes are not substitutes for actual evaluation split counts.

**Split, baseline and budget**

Input images are unposed, while training and target rendering use known target cameras. Train at 224x224 with SH degree 0, 450K steps, batch 8 per GPU on 8 H100 GPUs. Decoder/encoder learning rates are 1e-4/1e-6. Low-pass scale decreases from 10 to 0.3 over the first 4K steps. Evaluate RealEstate10K with 12/24/36 views; ScanNet and Replica feature lifting uses two inputs. Per-scene optimization baselines use all scene images, a different information budget. Test-time Gaussian densification is separated from feed-forward output.

**Metrics and comparison conditions**

PSNR/SSIM/LPIPS; Gaussian count; representation storage and rendering FPS; open-vocabulary segmentation mIoU/accuracy; PCK@10 pixels. Report feed-forward and test-time optimized results separately. For capacity comparisons,fix input-view count,encoder,query count and TTO budget. Report Gaussian count,representation MB,PSNR,mIoU,accuracy and LPIPS on the same target-view set. Separate feature-branch configurations from the geometry training schedule,and align freezing rules/checkpoint provenance before comparing complete training costs.

## TopoMesh: High-Fidelity Mesh Autoencoding via Topological Unification

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Luo_TopoMesh_High-Fidelity_Mesh_Autoencoding_via_Topological_Unification_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Sketchfab supplies320K training meshes. The 1000-object remeshing set,1400 complex Dora shapes and 1000 sharp-edge-selected TopoBench objects are distinct protocol populations. TopoBench draws from Objaverse, Thingi10K and Toys4K, so pooled counts need asset-ID deduplication. Complete train/validation/test family splits, near-duplicate IDs and per-asset terms are unspecified in the main text. The official [author project](https://logan0601.github.io/projects/topomesh/index.html) and paper provide entry points; source assets follow their own terms. First arXiv:2026-03-25; metadata v2:2026-03-26. The actual read source is the 11-page formal CVPR2026 paper, proceedings month2026-06, exact release day unknown.

**Split, baseline and budget**

Train on 320K Sketchfab meshes with 64 A800s and lr0.0001. The VAE uses batch64 for 160K/160K/380K steps at 32³/64³/128³, totaling700K; DiT uses batch512 for 200K/300K/300K steps, totaling800K. Remeshing tests contain500 Objaverse and 500 Thingi10K objects; AE uses roughly 1400 Dora L3-L4 and 1000 TopoBench objects. Table2 outputs are1024³ except TRELLIS256³. Table3 first compares mesh/render losses by single-shape overfitting; its last rows compare Dora resolutions. Generation is separately tested on Toys4K. GT occupancy is supplied for teacher-forced geometry training;GT narrow-band pruning is also a training setting,while inference uses predicted structure. Each quad splits into4 training triangles and2 inference triangles;normal supervision duplicates the corresponding GT triangle over each predicted pair.

**Metrics and comparison conditions**

Separate CD displayed×10^5, F1, absolute normal consistency ANC and F1-Sharp. F1-Sharp samples near edges/corners with dihedral angles sharper than 30 degrees; sharp-feature selection changes the population. Preserve latent counts and dimensions per token in AE comparisons. Generation uses FID/KID, with Table4 KID displayed×10^3. Keep remeshing averages18.5 seconds/28.7MB, the Fig6 example14.6 seconds and local attention74GB→3.8MB separate. Local-map storage is not full-model peak memory.

## Text-Image Conditioned 3D Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cen_Text-Image_Conditioned_3D_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Training uses TRELLIS-500K. Toys4K contains roughly 4K objects/105 categories; UniLat1K combines 500 Sketchfab and 500 Toys4K objects, so pooled analyses need unique-asset deduplication. The author [project](https://jumpat.github.io/tigon-page) and [code](https://github.com/Jumpat/tigon) provide resource entry points. Data, weights and upstream assets have separate terms; complete train/validation/test asset-family splits and cross-source deduplication IDs are not listed in the main text. First arXiv submission: 2026-03-22; formal CVPR2026 proceedings: 2026-06. The read formal PDF gives no precise release day. The root-source license is Apache-2.0;CLIP/DINO,rendering dependencies,models and original assets follow their own access terms.

**Split, baseline and budget**

Train on TRELLIS-500K. Initialize the image branch from UniLat3D and train the CLIP-conditioned text branch for 1M steps/batch256/lr1e-4, then jointly fine-tune for 50K steps/lr1e-5 using 64 A800 GPUs, BF16 and ZeRO-2. Evaluate Toys4K and UniLat1K under front/top/bottom reference-view settings. The main text does not list per-view output denominators or aggregation weights; record single-image and multi-image interfaces separately. Stratify Table2 by mesh/3DGS and condition combination. Table3 compares bridges, joint fine-tuning and fusion rules with matched joint inputs. Full training duration, NFE and dual-branch inference latency are unspecified. The fixed joint pipeline uses CLIP text and configurable DINO image conditions;the README prepares DINOv3,while the pipeline also contains a DINOv2 branch,77-token CLIP truncation and a592-pixel image-encoding path. The sampler alternate state flips per call;positive/negative conditions share that call state inside the CFG interval. Preserve its initial state across runs and map checkpoint-selected flow,bridge and sampler configurations to the formal dual-branch comparisons.

**Metrics and comparison conditions**

CLIP and FDDINOv2 use generated/GT renderings. ULIP and Uni3D measure image–point-cloud alignment and are reported only for mesh outputs. Separate cross-modal information gains in Table2 from matched-input architectural ablations in Table3, preserving rendering, views, output representation and pretraining. UniLat1K includes a Toys4K subset, so the two tables are correlated. Alignment scores and holes, normals, parts or task usability require their own endpoints.

## Mesh BDF: Barycentric Dominance Field for 3D Native Mesh Generation

[Paper](https://neurips.cc/virtual/2026/poster/154136) · [PDF](https://arxiv.org/pdf/2606.31777v2)

**Data, units and access conditions**

TexVerse supplies approximately 180K training assets with geometry, connectivity and material; BDF labels exist only on intersected grid edges. Toys4K evaluation uses 200-object and 100-object complexity groups whose intersection size is unspecified. Additional QEM evaluation uses 100 outputs. Object counts, output face counts and 30K sampled points remain separate units. The author project/repository provides method and codec entry points; data access/licenses follow original TexVerse/Toys4K releases. Main geometry tables use a generated dense reference; leakage and accuracy relative to original artist assets require independent measurement.

**Split, baseline and budget**

Filter approximately 180K TexVerse training assets. Use 8 H200 GPUs, batch 8, 16 hours for the BDF VAE and 24 hours for its flow, learning rate 1e-4, weight decay 0.01 and CFG condition dropout 0.1. Upstream-prior pretraining is separate. Toys4K groups contain 200 objects with 0–10K faces and 100 with 0–40K faces; sample 30K surface points per mesh. First generate a TRELLIS.2 dense mesh from the input image. AR baselines receive its surface points, while BDF also receives its shape latent; the generated dense mesh is the geometry reference. An additional 100 outputs with approximately 8K–12K faces are compared with QEM at matched output face counts. Same-version Table5 reports512/1024-cascade stages in seconds:sparse4/4.1,shape2.7/16.2,material1.9/8,BDF2.7/13.5,decode1.1/1.7 and flood1.7/8.7,totaling14.1/52.2 with peak7086/9841MB,excluding I/O. The table leaves the timing GPU unspecified;separate it from training H200 hardware.

**Metrics and comparison conditions**

The main CD display is labeled ×10^-3; preserve its printed values. HD and absolute normal consistency measure surface retention relative to the generated dense reference. Vertex-reconstruction F1 uses tolerances of 0.5/1/2/3 voxel lengths, separate from 30K-point surface metrics. Same-face-budget QEM controls output complexity. BDF labels are normalized as (3x-1)/2, with BCE on valid intersections and extra weight near vertices. Measure closure, manifoldness, face orientation and original-object accuracy as separate output properties.

## IterCAD: An Iterative Multimodal Agent for Visually-Grounded CAD Generation and Editing

[Paper](https://aclanthology.org/2026.emnlp-main.1466/) · [PDF](https://aclanthology.org/2026.emnlp-main.1466.pdf)

**Data, units and access conditions**

IterCAD-Draw has1000 test drawing tasks,IterCAD-Edit200 Fusion360-history-derived editing tasks,Text2CAD8046 parts and CADPrompt200 instructions. Count28K training trajectories and2K RL tasks separately. Appendix C.1 reports exclusion of Draw/Edit test instances and a scripted cross-split exact/near-duplicate check with no overlap,printing minimum normalized CD1.10. Record its scale separately from main-table CD×1000;public split IDs and external-benchmark/pretraining overlap need independent checks.

**Split, baseline and budget**

Use 20K expert and 8K on-policy SFT trajectories, then 2K hard drawing tasks for RL. Train on 8 A100 GPUs; SFT runs 3 epochs and RL uses trajectory groups of 8, at most 5 interaction turns, and a GVPM window of 2. Evaluate 1000 drawing tasks, 200 editing tasks, 8046 Text2CAD parts and 200 CADPrompt instructions. The same agentic prompt, sandbox, feedback and maximum turns apply across compared models. Unit-diagonal, centered geometry is used for CD. SFT/RL learning rates are1e-5/1e-6 and format/progress weights0.5/0.2;the geometric reward is piecewise linear between delta_min and delta_max. Appendix D describes all IterCAD-Draw results as pass@2;map repeated-candidate selection/aggregation to the evaluation implementation.

**Metrics and comparison conditions**

Invalid ratio; mean/median CD on valid executions, displayed x10^3; full-population CD tolerance-recall and normalized AUC-TR. Sweep x=-log10(tau) over [1,5] using 401 uniformly spaced values; trapezoidal integration is divided by interval length 4. Failed, missing, non-finite and negative final_cd records remain in the denominator with zero recall. Average turns measures interaction length.

## Rethinking 3D Shape Generation: Diffusion over Superquadrics

[Paper](https://proceedings.mlr.press/v306/liu26eo.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/liu26eo/liu26eo.pdf)

**Data, units and access conditions**

ShapeNet Chair/Airplane/Car with pre-fitted primitive decompositions. Per-category train/test counts and asset-level decomposition-quality filters are unspecified in the selected main-text reading. Extracted Airplane/Chair/Car primitive counts have P90 values17/36/38 and maxima52/123/100,all below the128-slot cap. The joint-model approximately8000-object training collection is separate from per-category counts. Dataset licensing/access follows ShapeNet;primitive fitting and its label errors belong to preprocessing.

**Split, baseline and budget**

Fit ShapeNet Chair/Airplane/Car assets with Marching-Primitives before model training. Train category-specific models for 4000 epochs, batch 64, on one RTX4090, approximately 2 hours and 2GB working memory per category. Sampling uses 100 denoising steps with batch 1. Evaluation decodes to 2048 surface points. The table cites mixed timing sources, largely RTX3090 baselines, while the reported training/setup uses RTX4090. Adam uses LR1e-4 and existence threshold0.5. The separate class-conditioned joint model trains on about8000 objects for6 hours on one RTX4090 and evaluates1000 generated objects per category;its category index passes through a3-layer MLP.

**Metrics and comparison conditions**

CD-based 1-nearest-neighbor accuracy, ideally near 50%, and coverage, higher is better; diffusion-state bytes; denoising time. Point-cloud sampling and overlap filtering affect distributional metrics.

## HIVE-3D: Hierarchical Voxel Enhancement for High-Quality 3D Scene Generation

[Paper](https://proceedings.mlr.press/v306/zang26c.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zang26c/zang26c.pdf)

**Data, units and access conditions**

Objaverse-XL: 10000 training assets, 24 rendered views per asset; 3D-FRONT and real scene photographs for evaluation. Assets, image-voxel pairs, scene components and complete scenes are separate units.

**Split, baseline and budget**

Train adapters on 10000 Objaverse-XL assets rendered from 24 viewpoints, using 4 RTX4090 GPUs. The image condition is 518x518; a sparse VAE encodes coarse voxels. Evaluate single-image scene generation on 3D-FRONT and real photographs. Recursion depth and voxel conditioning are separate ablations. Exact evaluation sample counts and training-step budget are unspecified in the main setup;the embedded appendix supplies the adapter training schedule. Appendix training uses100000 iterations,total batch24,about3 days on4 RTX4090s,AdamW LR1e-4/decay1e-2,CFG dropout10% and EMA0.9999. RANSAC uses voxel0.0156,normal radius0.0312,FPFH radius0.0780,200 neighbors,correspondence threshold0.0234,edge similarity0.9,3-point samples,100000 iterations and confidence0.999.

**Metrics and comparison conditions**

Scene CD, F-score, volumetric IoU and average scene-generation time; rendered SSIM/PSNR/LPIPS/CLIP for visual ablations. Registration appearance metrics are separate from explicit transform error and physical validity.

## CG-MLLM: Captioning and Generating 3D content via Multi-modal Large Language Models

[Paper](https://proceedings.mlr.press/v306/huang26be.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/huang26be/huang26be.pdf)

**Data, units and access conditions**

Trellis500K and Objaverse++/MIX geometry assets; LLaVA-OneVision image-text examples; Toys4K held-out evaluation. Asset, rendered image, short synthetic caption, questionnaire and rating counts are distinct. A complete asset-level leakage audit is unspecified in the selected setup. The selected Objaverse++ aesthetic score is3. Surface preprocessing initially presamples124928 uniform and124928 importance points,then uses uniform points only. Report source asset licenses and access separately from the model repository.

**Split, baseline and budget**

Use LLaVA-OneVision for image-text tasks and Trellis500K plus selected high-aesthetic Objaverse++/MIX assets for geometry; hold out Toys4K. Train on 16 H20 GPUs with a progressive 512-to-4096 geometry-token budget, condition dropout 0.9 to 0.1 and learning rate 1e-4 to 5e-5. Sampling uses 50 steps and CFG 7.5. The user study contains 100 questionnaires and approximately 2400 evaluation points; these units do not establish 100 distinct participants. Main training maximum sequence budget grows36864→51200. The separate8-GPU cost table fixes20480 tokens per GPU:512→4096 geometry tokens changes total samples300→100 and3D samples118→32,so memory75→43GB is batch-conditioned.

**Metrics and comparison conditions**

Rendered p-FID/p-KID, lower is better; CLIP-IQA+, MUSIQ, CLIP alignment and user ratings, higher is better. Captioning uses BLEU-1, ROUGE-L and METEOR, with image-input and 3D-latent-input methods grouped separately.

## CADFit: Precise Mesh-to-CAD Program Generation with Hybrid Optimization

[Paper](https://proceedings.mlr.press/v306/nehme26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/nehme26a/nehme26a.pdf)

**Data, units and access conditions**

The official DeepCAD test split supplies 300 high-STEP-face-complexity shapes. Fusion360 Gallery supplies 300 shapes approximately uniform in face complexity. ABC supplies 300 Easy/Medium/Hard objects per group and separately 150 image-input objects per group. Object counts, analytic STEP faces and output triangle faces are distinct units. The upstream generated mesh and original CAD target are different geometry references. The prior labels sketches from their use in optimization-recovered programs; exact training/test overlap controls require original dataset documentation. The project links implementation; data access/licenses follow original DeepCAD/Fusion360/ABC releases.

**Split, baseline and budget**

Mesh-to-CAD uses 300 complex DeepCAD test shapes, 300 Fusion360 Gallery shapes and 300 ABC objects per group, with STEP-face windows 1–15/16–150/151–1500. Image-to-CAD uses 150 objects per ABC group and 1 isometric image per object, followed by Hunyuan3D, watertight processing, Taubin smoothing and decimation. Rigid/global-scale alignment precedes CD/IoU, with GT normalized to [-1,1]³. The no-prior ablation samples 100 loops randomly. The method independently samples profiles by compatibility probability, while Table4 discusses a ranked subset; specify these selection semantics separately. Account for kernel calls, candidate budgets and upstream image generation separately. For the same input mesh,distinguish the paper’s probability inclusion,Table4 ranked subset and the read commit’s optional threshold filter. The release defaults to filtering off and beam refinement on,with beam width12/depth8;record these profiles before comparing903.7/311.8s and candidate budgets.

**Metrics and comparison conditions**

Aligned symmetric CD, volumetric IoU and invalid-program ratio IR measure surface error, solid overlap and execution validity separately; report program length and runtime in seconds alongside them. Alignment removes absolute pose/scale error, while IoU matching cannot identify a unique design history. Table3 compares IoU and valid program length on 300 complex DeepCAD objects. Mesh-input and image-input settings have different sample counts; retain explicit candidate selection, search and upstream/downstream costs.

## 3D MeanFlow: One-Step Point Cloud Completion and Generation via Average-Velocity Transport

[Paper](https://proceedings.mlr.press/v306/zhong26b.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhong26b/zhong26b.pdf)

**Data, units and access conditions**

ShapeNet category-specific training/test shapes, each test shape evaluated through 20 partial inputs of 200 points, with 2048 output points. nuScenes validation and KITTI test data support detection evaluation. Shape, partial, frame and proposal/RoI are different counting units. The footprint table reports2458 training shapes/352 test shapes and8.5 training hours for its stated configuration;it does not identify these as every category combined. CID normalization uses training-split statistics,while each detector gets its own CID/ACG;explicit frame/scene separation and runtime feature availability remain comparison conditions.

**Split, baseline and budget**

Train independent ShapeNet Airplane, Chair and Car models. Render 20 partial views per test shape, sample 200 visible points per view and output 2048 points, then average over partials. Report own batch-1 per-shape forward time on an A800; main-table baseline times are inherited from their papers. Evaluate car-only completion inside nuScenes and KITTI detector pipelines with end-to-end per-frame latency. Adam uses LR1e-4,beta1=0.5,decay0,LR factor0.998,clip1,batch64 and2500 epochs;decoder EMA0.9995. The appendix matched A800/batch1/2048-point rerun gives PointFlow/PVD/DPF-Net/PSF times0.184/20.37/0.227/0.061s versus3DMF0.005/0.013s. PointPlug trains a detector-specific ACG;its appendix lists a pre-completion BEV-IoU feature at inference alongside a separate predicted-IoU feature. The runtime reference/estimator for the former and train/test feature mapping need specification before treating this as a deployable no-oracle gate.

**Metrics and comparison conditions**

Completion CD displayed x1000 and EMD x100, lower is better; unconditional-generation 1-NNA should approach 50%. Detection uses AP/NDS and end-to-end latency per frame; point-sampling forward time per shape is a separate measure.

## SphericalDreamer: Generating Navigable Immersive 3D Worlds with Panorama Fusion

[Paper](https://proceedings.mlr.press/v306/schnepf26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/schnepf26a/schnepf26a.pdf)

**Data, units and access conditions**

Main comparisons use shared text prompts;image-conditioned baselines receive a Flux image from the same prompt. Appendix Table4 lists6 named prompts,but repeated seeds and realized-world counts per table are unspecified. The20 rotation/20 translation/20 combined cameras per scene total60 repeated views;N=3–7 counts construction panoramas. A separate Replica2K table evaluates the depth-estimation module;its dataset name is not an observed sample count. Complete generated worlds lack paired3D truth. Audit data,models,input images and code access/licenses separately.

**Split, baseline and budget**

Use N=3 panoramas in the main outdoor/natural-scene comparison. Scale-align worlds, then sample 20 rotation-only, 20 translation-only and 20 combined camera poses per scene; use perspective renders for quantitative metrics. Table10 reports 39m19s total on one A100, including 2m36s video rendering; harmonic blending takes 14m41s. Read the component timing separately from the headline total.

**Metrics and comparison conditions**

Non-reference BRISQUE image quality, lower is better; coverage is the fraction of pixels receiving a projected world point, higher is better. These assess rendered appearance and image occupancy under sampled camera trajectories. Appendix ablations add CLIP-Score, C-CLIP, CLIP-IQA and Q-Align. Depth completion separately measures cross-boundary absolute Depth Transition Score and GT MAE in a narrow missing-region band;Replica2K reports AbsRel/RMSE/SI-RMSE and delta thresholds. Evaluate local boundary smoothness,module depth accuracy and complete-world geometry/traversability separately.

## PhysForge: Generating Physics-Grounded 3D Assets for Interactive Virtual World

[Paper](https://proceedings.mlr.press/v306/yang26cf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yang26cf/yang26cf.pdf)

**Data, units and access conditions**

PhysDB: 150000 part-structured Objaverse objects across seven broad categories, with human-screened model annotations. PartNet-Mobility/Infinite-Mobility supply numerical joint supervision. Evaluation populations contain 200,1000,1000 and340 objects/cases for different tasks. Training/evaluation asset overlap controls, complete split identities and licensing/access details are unspecified in the selected paper setup.

**Split, baseline and budget**

Annotate 150K selected Objaverse objects using a multimodal model followed by human screening/correction. These annotations cover physical attributes and joint types; continuous axis supervision comes separately from PartNet-Mobility and Infinite-Mobility. Evaluate 200 PartObjaverse-Tiny objects, 1000 PhysXNet objects, 1000 category-sampled PhysDB cases and 340 articulated objects. Separate optional masks, PartField ground-truth part counts, common-five-category joint tests and all-category joint tests.

**Metrics and comparison conditions**

Geometry CD/F1 after normalization to [-0.5,0.5]; bounding-box and voxel IoU; paper-labeled property MAE and textual CLIP similarity; joint-axis/pivot errors on common-five and all-category populations. Absolute-scale MAE uses cm on PhysXNet and m on PhysDB. Interpret categorical-property MAE with its encoding.

## CRAG: Can 3D Generative Models Help 3D Assembly?

[Paper](https://proceedings.mlr.press/v306/jiang26ab.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/jiang26ab/jiang26ab.pdf)

**Data, units and access conditions**

PartNeXt semantic parts:15563 training and3903 assembly-evaluation shapes from23519 assets; the separate generation evaluation uses4626 shapes. Breaking Bad everyday and virtually fractured MorphoSource support fracture tasks; the prose describes3347 samples across10 categories,while Table6 lists8 anatomical groups totaling3347. FRACTURA provides qualitative real-scan examples. Shape, fragment and fracture augmentation are distinct units; complete asset-level overlap accounting is unspecified. Table6 group counts1130/1015/489/198/173/129/125/88 sum to3347. The taxonomy mapping between10 categories and8 groups is unspecified;retain both scopes.

**Split, baseline and budget**

Train separately for semantic part assembly and fracture reassembly. Paper setup uses100K assembly warm-up steps and150K joint steps on32 H200 GPUs for approximately3 days; global batches256 then128. PartNeXt assembly uses15563 training/3903 evaluation shapes with2–20 parts; generation uses a distinct4626-shape evaluation population. Compare complete/missing parts and with/without reference images. Completion baselines receive ground-truth pre-aligned fragments and an image, while CRAG solves alignment jointly. CFG image dropout rises from0.1 to0.5,and warm-up samples t uniformly. The pinned selected stage2 YAML sets max_steps100000,batch4,and inherits a stage1 configuration outside the selection. Keep the paper150000-step joint stage separate from this snapshot;map complete overrides,global batches and checkpoints independently.

**Metrics and comparison conditions**

Assembly uses Euler-angle rotation RMSE, translation RMSE, part accuracy defined by per-part CD<10^-2 and full-shape CD. Generation uses displayed CD-L1 x10^-2, CD-L2/EMD x10^-3 and F-scores at1%/5%. Count empty/degenerate marching-cubes outputs as decoding failures and report their population separately from geometric means.

## XSpecMesh: Quality-Preserving Auto-Regressive Mesh Generation Acceleration via Multi-Head Speculative Decoding

[Paper](https://proceedings.mlr.press/v306/chen26dn.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/chen26dn/chen26dn.pdf)

**Data, units and access conditions**

Approximately10K Objaverse training shapes and200 upstream-generated test reference meshes. Difficulty groups occupy approximately20%/40%/40%. The reference meshes are synthetic assets generated from repository image examples. Participant, questionnaire case, response and mesh are distinct units; asset-level overlap provenance is not fully specified.

**Split, baseline and budget**

Train on approximately10K Objaverse shapes using two A800 GPUs for about8 hours:30 head-only epochs followed by10 joint epochs. Use D=4 and delta=0.5. Generate200 test reference meshes using image examples from Hunyuan3D2.0/TRELLIS repositories and their upstream models. Sample1024 surface points per reference/output for CD/HD. Measure complete mesh-sequence time on an RTX3090. The study has70 participants,20 cases per questionnaire and1400 responses. AdamW betas0.9/0.99 and gradient-norm clip1.0 accompany cosine learning rates5e-4→5e-5 for the head stage and1e-4→1e-5 for joint training. Keep upstream-prior pretraining separate from this adaptation budget.

**Metrics and comparison conditions**

CD/HD, lower is better; accepted tokens per decoding step (SCR); per-step latency and full mesh-sequence latency. Watertight/two-manifold ratios are higher-is-better, boundary/nonmanifold edge ratios lower-is-better. Human preference compares shuffled anonymous meshes and wireframes.

## SAMT: Generating Structured Avatar Meshes and Textures from a Single Image

[Paper](https://proceedings.mlr.press/v306/wang26bf.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/wang26bf/wang26bf.pdf)

**Data, units and access conditions**

Ava-256, FaceScape and NPHM supply35K cleaned/cropped/watertight head meshes with multi-view images; identities and expression meshes are distinct units. Fifty portrait cases support similarity metrics; RenderMe-360 supports geometry evaluation with an unspecified selected-test sample count. Full identity-level leakage control, expression split and license/access records are unspecified in the selected setup. Head meshes undergo cleaning,torso cropping and completion for watertightness,then scale/coordinate normalization. Portrait-similarity text is generated by GPT-5.2;source rights and identity overlap require dataset-specific inspection.

**Split, baseline and budget**

Curate35K watertight heads from Ava-256, FaceScape and NPHM, covering1300+ identities and20+ expressions per identity. Joint adaptation uses backbone learning rate5e-6 and LoRA2e-4. Evaluate reference-free point/image/text similarity on50 cases, and geometric CD/F1 at threshold0.01 on RenderMe-360 samples. Texture comparisons hold the untextured mesh and input image fixed. Report frozen-backbone LoRA separately from joint optimization. AdamW uses a cosine schedule. The stated35K face meshes belong to domain adaptation,with general Objaverse-XL pretraining accounted separately;epochs,batch size,hardware and end-to-end latency are unspecified in the read setup.

**Metrics and comparison conditions**

Geometry CD and F1 at0.01; ULIP/Uni3D point-cloud to image/text similarity. Fixed-mesh texture uses CLIP score, FID-CLIP, CMMD and ArcFace distance, with lower ArcFace indicating greater identity similarity. Ground-truth geometry and reference-free semantic populations differ.

## TextMesh4D: Zero-shot Text-to-4D Mesh Generation

[Paper](https://proceedings.mlr.press/v306/dai26h.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/dai26h/dai26h.pdf)

**Data, units and access conditions**

A union of baseline-paper prompt sets, with48 prompts in the reported human study. Participant, prompt, rendered view, video frame and rating are distinct units. No real4D ground-truth trajectories or measured dynamics anchor the main comparison. Baseline sources and input modalities vary; no new4D generator is trained for each prompt.

**Split, baseline and budget**

Optimize static and dynamic stages per prompt for approximately1.5 hours on one RTX A5000 with about24GB memory, using Adam learning rate0.01. Sample multiple camera views and times for CLIP. The human study contains31 participants and48 prompts, with1–5 ratings on five dimensions. Separate official reruns, author reimplementations and project-demonstration results, and group zero-shot versus data-driven and text/image/video/3D-input baselines. Static3D/2D prior weights change0.7/0.3→0.5/0.5. Dynamic global/local/smoothness/dof weights are0.1/0.0001/0.1/0.1. The appendix includes camera-conditioned LoRA VSD and adjacent-frame L1 Jacobian/translation/rotation smoothing;single-prompt optimization includes this adaptation.

**Metrics and comparison conditions**

Multi-view/time CLIP alignment; GPT-4V selection percentages over the relevant comparison set; human1–5 ratings for appearance, structure, motion, text alignment and overall quality. Report per-prompt optimization time/memory separately from dataset training budgets.

## TIMI: Training-Free Image-to-3D Multi-Instance Generation with Spatial Fidelity

[Paper](https://proceedings.mlr.press/v306/cai26n.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cai26n/cai26n.pdf)

**Data, units and access conditions**

30 synthetic3D-FRONT scenes,20 Real-Data images and20 generated stylized images; a separate500-sample extended evaluation and TRELLIS transfer experiment. Scene, image, instance and sample are distinct units. Exact extended-set composition, split overlap and the subjective-study participant count are unspecified in the selected description.

**Split, baseline and budget**

Use Hunyuan3D2.0 defaults and Grounded-SAM instance masks. Guide early attention layers l<=4 and denoising steps t<=15 with alpha0.1, Gaussian sigma1.5 and epsilon1e-6. Main sets contain30 3D-FRONT scenes with at least two adjacent instances,20 real images and20 FLUX.1-Kontext stylized images. A separate500-case test gives marginal95% CIs, and a TRELLIS transfer test examines backbone dependence.

**Metrics and comparison conditions**

Scene/object CD and F-score; LCD is bidirectional nearest-neighbor Euclidean distance between centroid sets. SSR=min(Npred,Ngt)/max(Npred,Ngt) measures count agreement. Report shape/position/correspondence separately. Marginal95% CIs do not specify paired-difference uncertainty. Include total reported generation time.

## GIFT: Bootstrapping Image-to-CAD Program Synthesis via Geometric Feedback

[Paper](https://proceedings.mlr.press/v306/giannone26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/giannone26a/giannone26a.pdf)

**Data, units and access conditions**

GenCAD-Code/DeepCAD:163K training and8K test image/code pairs; approximately370K augmented training examples;400 OOD image cases. Generated programs and rendered near-miss images expand examples without increasing the number of independent source designs by the same factor. Full design-family leakage/access/license records are unspecified in the selected setup. Table11 gives input counts10000/10000/40000/10000/10000 and selected-program counts10000/20000/120000/60000/120000 across the five budgets,summing to330000 programs. Keep these stage counts separate from the final370K augmented total. Appendix F retains a single best SRS candidate,whereas the main formulation/Algorithm1 admits every candidate in the interval and differs in inclusion of the0.9 boundary. Actual selection,balancing,design IDs and the7355 test subset require a stage-by-stage mapping.

**Split, baseline and budget**

Use163K GenCAD-Code training image/program pairs and8K test pairs derived from DeepCAD, plus400 realistic OOD images. Expand the training set to approximately370K examples. Train up to10 epochs with early stopping after two non-improving epochs, typically converging in3–4. Execute programs, center and scale solids using inertia-tensor trace, align principal axes, then take maximum IoU over axis permutations. Separate single-sample generation from ground-truth-oracle best-of-k evaluation. Table12 specifies AdamW LR2e-5,cosine scheduling,batch4 per GPU,BF16 and8 A100 80GB GPUs. It lists7355 IN test examples,while the main text summarizes8K;retain both source layers. Appendix F starts from80000 training images and29 temperature/top-p configurations,generates about1000000 raw programs,and constructs FULL/FAIL/SRS splits with balancing.

**Metrics and comparison conditions**

IoU-best after inertia normalization and principal-axis permutations; mean geometry quality over sample budgets and oracle best-of-k. BLEU/METEOR/ROUGE describe program-string similarity and remain separate from executable geometry. Preserve which table and sampling population produced each value. The stated approximately80% reduction concerns the inference candidate budget at the displayed quality level;account for offline sampling,CAD-kernel CPU verification and training separately. Apply IoU thresholds with the same geometry normalization.

## Let Language Constrain Geometry: Vision–Language Models as Semantic and Spatial Critics for 3D Generation

[Paper](https://proceedings.mlr.press/v306/bai26d.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/bai26d/bai26d.pdf)

**Data, units and access conditions**

GPTEval3D110 prompts for optimization-based evaluation;24 displayed-example prompts for native sampling. Prompt, rendered view, asset and pairwise judgment are different units. The native cases do not establish an unbiased complete-benchmark sample. Judge/model versions and query/view selection affect interpretation.

**Split, baseline and budget**

The MVDream-based optimization experiment uses110 GPTEval3D prompts, GPT-4o-mini pairwise comparisons/Elo and one A100 for2.2 hours per asset. The native experiment uses50 sampling steps at about60 seconds per asset and24 prompts from displayed examples. Its implementation description names Hunyuan3D2.0 while comparison text/figures name2.1, so version and selection conditions remain explicit. The same-version native-TTG appendix first generates a reference image with MVDream,then decodes/renders512×512 and backpropagates each step;guidance decays linearly10→0 over50 steps. Separate this native path from the read MVDream selected configuration of10000 steps,4 views and64→256 resolution.

**Metrics and comparison conditions**

Six GPT-Elo dimensions: text alignment,3D plausibility, texture/geometry detail, texture-geometry coherence and overall. Native CLIP-D/FID/CLIP-FID/Geometry are lower-is-better as defined in the source. Logit reward and learned-judge preference are separate from measured geometric correctness.

## Clarify Before You Draw: Proactive Agents for Robust Text-to-CAD Generation

[Paper](https://proceedings.mlr.press/v306/yuan26p.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/yuan26p/yuan26p.pdf)

**Data, units and access conditions**

DeepCAD-derived CadQuery/text pairs with deduplication, leakage filtering and geometric completeness checks. Keep perturbed cases only when they harm the fixed coder by at least a10x CD ratio beyond the quality threshold. The human setup samples100 objects/cases; this is not a participant count. Exact effective denominators and design-family leakage controls remain partly unspecified.

**Split, baseline and budget**

Curate10K descriptions; train the coder on1600 examples and test on1000, using two H200 GPUs for two epochs. Clarifier data contains6063 training/2469 test cases, roughly half clear and half ambiguous. GPT-5-mini simulates users, with a Haiku transfer test. The human setup samples100 cases and supplies annotators with precise original specifications and reference images; the effective invalid-rate denominator or repeated-run averaging is unspecified. The paper coder uses batch16,LR1e-5 and200 steps;the clarifier separately reports367 steps with the same hyperparameters. The pinned clarifier YAML sets1.0 epoch,device batch2 and accumulation4;GPU count/overrides and the paper-run mapping remain unreviewed,so checkpoint equivalence is not assumed.

**Metrics and comparison conditions**

Displayed CD x1000; selected source computes half the sum of directional mean squared nearest-neighbor distances. Report invalid ratio separately from geometry on successful outputs. Efficiency scores question coverage/redundancy and Resolution scores ambiguity removal; neither is a measured token/time saving. The pinned source returns half the sum of directional mean squared nearest-neighbor distances. The pipeline calls normalize_mesh separately on GT and generated meshes, then samples 8192 points. The normalization and sampling implementations determine units and randomness; match these conditions across comparisons.

## Towards High-Fidelity CAD Generation via LLM-Driven Program Generation and Text-Based B-Rep Primitive Grounding

[Paper](https://proceedings.mlr.press/v306/li26jd.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/li26jd/li26jd.pdf)

**Data, units and access conditions**

FutureCAD parses ABC/Onshape human-designed CAD with image-similarity deduplication; standard plus chamfer/fillet/shell subsets. Detailed descriptions and primitive queries are generated from code/renderings. DeepCAD overlaps the source collection and is not an independent OOD benchmark. Appendix test/subset denominators require reconciliation with headline split counts; do not derive exact counts from approximate140K/28K totals. Appendix C calls7168 cases the advanced test samples,while the headline gives approximately140K total/28K advanced and90/5/5 splitting. Preserve the reported7168 population without deriving its relation to the headline split. The same appendix reports2 extra invalid cases under strict evaluation and a rounded1.01% IR;exact strict/lenient invalid numerators and population mapping are needed to reconcile those statements.

**Split, baseline and budget**

Use approximately140K CAD entries with90/5/5 train/validation/test split and about28K advanced-operation entries. Provide detailed textual descriptions at evaluation. Use 3 SFT epochs, eight RL rollouts per prompt and40 grounder epochs. Restrict Fusion360 OOD testing to standard operations. Sample2048 surface points, center them and normalize by maximum radius. Main advanced validity allows partially failed primitive operations. The Qwen2.5-7B-Instruct SFT/RL learning rates are1e-5/1e-6. BRepGround uses dimension1024,8 fusion layers/8 heads/FFN4096,AdamW1e-4 with decay5e-5. The selected YAML agrees on40 epochs and these fusion/optimizer settings;its device count1 and batch32 are snapshot defaults,not an identified full paper launch.

**Metrics and comparison conditions**

Generation/refinement command F1; grounding retrieval/mAP/F1; sum of directional mean squared CD, displayed x1000; kernel invalid ratio. The selected evaluator averages CD over valid cases and averages each command-F1 group over valid records with that group score>0, so eligibility counts matter. Compare lenient partial-operation validity with full-operation success separately. The evaluator exposes f1_included separately for each command group,uses a lower median,and requires prediction IDs to equal the selected split. Retain those counts when comparing command coverage,geometric fidelity and invalidity.

## Rethinking Human Intent-to-CAD: Parametric CAD Model Generation via Cooperative Multi-Task Alignment and Spatial-Aware Reinforcement Learning

[Paper](https://proceedings.mlr.press/v306/zhang26de.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26de/zhang26de.pdf)

**Data, units and access conditions**

HiCAD extends DeepCAD/CAD-Recode with synthetic sketches, complete descriptions and sentence-deleted partial descriptions. Counts82075/4536/4015 denote train/validation/test entries, not independent modalities. Human drawings cover100 known test objects. Sketch-embedding deduplication is an explicit control; complete design-family leakage equivalence is not established. Sketch canvases are512x512;HLR visible edges are drawn and hidden edges participate in framing. Paper Algorithm1 subdivides/jitters every polyline;the pinned author tool makes jitter opt-in with defaultFalse. Map preprocessing launches,seeds and actual input files to the experiments. The selected data loader reads published PTD directly instead of dynamically deleting test sentences.

**Split, baseline and budget**

Start from Qwen3-VL-4B, run two SFT epochs on four A100-80GB GPUs and lower learning rate from1e-5 to1e-6 for RL. Deduplicate sketches by DINOv3 similarity>0.99 and retain DeepCAD splits of82075/4536/4015. Evaluate100 human-drawn sketches made from selected test-object renderings. Retrain specialist baselines on the same data; general VLMs use two-shot prompts. SFT uses batch8 per device,warmup10%,BF16 and DeepSpeed ZeRO3;the visual encoder is frozen while the projector and LLM are updated. SARL selects20000 examples per task and keeps other GSPO settings at defaults. General VLMs evaluate only500 randomly selected test examples;their2-shot examples are retrieved with DINOv3 or CodeBERT from a separate500-example training knowledge base. CAD-Coder is trained from scratch;Cadrille adaptation starts from already RL-trained weights,so retain baseline initialization separately.

**Metrics and comparison conditions**

IoU and invalid ratio in percent; mean/median CD displayed x1000 under the cited evaluation protocol. Face-adjacency graph GED is a reward component, distinct from task-level mechanical functionality. Preserve input-information and table-specific evaluation populations.

## SceneSmith: Agentic Generation of Simulation-Ready Indoor Scenes

[Paper](https://proceedings.mlr.press/v306/pfaff26a.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/pfaff26a/pfaff26a.pdf)

**Data, units and access conditions**

SceneEval-derived prompts plus room-type, density, theme and multi-room additions; ArtVIP articulated assets, generated static meshes and HSSD retrieval ablation. Prompt, room, scene, object, participant and pairwise response are distinct units. On-demand synthesis does not by itself establish complete generator/policy training-data disjointness. The210 prompts comprise94 SceneEval rooms,50 type prompts,25 density prompts,10 themes and31 houses. House comparisons include methods supporting multi-room generation.

**Split, baseline and budget**

Evaluate210 prompts as179 room and31 house scenes. Collect3051 valid pairwise responses from205 complete participants. For physics, use object-level penetration>1mm and a5-second/1ms-step stability test with displacement<1cm and rotation<0.1rad. Weld wall/ceiling fixtures and exclude carpets. Augment baselines with V-HACD collision geometry and estimated uniform-density properties. The separate robot test uses100 scenes and300 state judgments. Property estimation uses6 views and19 material types;per-link masses sum to total mass and inertia assumes uniform density. V-HACD hull caps are128 for furniture,64 for wall objects/manipulands and16 for ceiling objects;baseline density is1000kg/m3. SNOPT optimizes translations only with separation tolerance1e-5m. Fallen objects are removed after gravity settling,so retain object counts.

**Metrics and comparison conditions**

Pairwise realism/faithfulness, with faithfulness ties excluded from win-rate denominators; SceneEval requirement scores and object-fraction OOB; Drake object-fraction collision/stability metrics under explicit thresholds. NAV/ACC are scene usability proxies; robot success and judge-label agreement are separate measurements. Report study cost and concurrent-throughput timing. Human comparisons use two-sided binomial tests,BH FDR over28 tests and95% Wilson intervals. Agreement is299 of300 judge states,or99.7%,separate from task success. The selected agent collision-check interface has floor tolerance0.05m and current-manipuland/support tolerance0.02m;these construction-feedback settings require an independent evaluation call for benchmark1mm COL.

## SPADA: A Verifiable Test-Driven Agent for Controllable Parametric CAD Assembly Generation

[Paper](https://proceedings.mlr.press/v306/zheng26q.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zheng26q/zheng26q.pdf)

**Data, units and access conditions**

SPADA-Bench-Verified derives from human CAD programs in public collections/repositories, using token-shingle LSH deduplication, executable filtering, description/interface rewriting and difficulty filtering. CADPrompt is a separate benchmark. Task, part, assembly, assertion and reviewed test are different units. Rewriting descriptions does not prove that source code is absent from model pretraining. A200K executable-program candidate pool is filtered into11700 tasks. Part counts for OpenSCAD/CadQuery/Build123d are6824/2107/1069;assembly counts are1183/347/170. The paper states that redistribution-compatible license metadata is stored per task;check actual asset rights/access against the release. The expert study uses100 assemblies,5 experts and796 pairwise judgments. The200-task adaptation split is separate from the200-task verifier audit.

**Split, baseline and budget**

Use10000 part and1700 assembly tasks across OpenSCAD, CadQuery and Build123d, with Gemini-3-flash-preview as the default backbone. Keep500-assembly feedback ablations and100-part/100-assembly self-refinement subsets separate from full tests. Audit verifier tests on200 sampled tasks. Uniformly sample2000 surface points and apply ICP rigid alignment before CD/HDD. API settings use temperature0,max output8192 tokens,a300-second task wall-clock budget and4.1 iterations on average;the default60-second compilation timeout is separate. Keep the main default backbone separate from the embedded200-task Qwen3-VL-30B-A3B/16-bit LoRA SFT/RFT/DPO adaptation experiment.

**Metrics and comparison conditions**

Invalid rate, volumetric IoU and ICP-aligned geometry. CD is the half-sum of directional mean unsquared Euclidean nearest-neighbor distances; HDD is the maximum nearest-neighbor distance, with table scale10^-3. PR averages tests within a task; APR requires executable output and all benchmark tests passed. Verifier-audit accuracy measures tests, not full-task pass.

## Orchestrating Spatial Semantics via a Zone-Graph Paradigm for Intricate Indoor Scene Generation

[Paper](https://proceedings.mlr.press/v306/zhang26fl.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/zhang26fl/zhang26fl.pdf)

**Data, units and access conditions**

Zone-Scene-10K derives from InternScenes with synthesized zones, instructions and monologues. SCALE spans nine irregular-boundary categories and824 curated instructions. Scene, generated image, instruction, zone, asset and human judgment are distinct units. Source-disjoint train/test selection is reported; synthetic-image/VLM curation is separate from measured physical feasibility. The SCALE appendix uses greedy text-embedding-3-large deduplication at threshold0.8,while the main text names CLIP;cache augmentation and balanced sampling also occur. Final824 comprises563 geometry-constrained examples and261 controls;focus counts235/149/129/104/82/75/50 sum to824. Intermediate Table10 deduplicated counts sum to1324 and original rows to22043;keep these stages/source layers separate from raw22050 and final824.

**Split, baseline and budget**

Use8500/500/1000 Zone-Scene-10K train/validation/test examples from disjoint InternScenes sources. Train Qwen3-8B on eight A100 GPUs for 2 cycles, each with 2 SFT epochs and40 GRPO steps. Sample5120 RL examples,2560 per cycle. Filter22050 generated image/instruction pairs into824 SCALE cases; both evaluations provide text only. Separate10-person preference ranking from30-evaluator/20-case instruction-following judgments. Embedded Table11 lists SFT global batch8/gradient accumulation8,GRPO batch32/group8,AdamW SFT1e-5/GRPO5e-6,KL0.04 and boundary/zone/collision weights1.0/0.5/2.0. It lists two alternating cycles and3 self-distillation rounds separately;map their schedule before deriving total budgets.

**Metrics and comparison conditions**

Reported OOB/collision volume values and asset counts; exact common volume units are unspecified in the selected main table. GPT-4o-mini scores six dimensions on1–10; human rank is lower-is-better. Compute NAV/WFR/ACC/MCW/REACH/E-NAV from0.05m occupancy grids. Report generation success and LLM calls separately from full system runtime.

## MeshWeaver: Sparse-Voxel-Guided Surface Weaving for Autoregressive Mesh Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_MeshWeaver_Sparse-Voxel-Guided_Surface_Weaving_for_Autoregressive_Mesh_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Training merges Objaverse++,ShapeNet,3D-FUTURE,HSSD and ABO. Toys4K inventory is 4000 meshes/105 categories,separate from eligible evaluated outputs. Sampled points/normals and surface-occupancy voxels are distinct conditioning inputs. Cross-source duplicate IDs and train/test membership require separate accounting.

**Split, baseline and budget**

Train a 600M-parameter,24-layer LLaMA3-style model on 800K meshes with 1000–16000 faces,7-bit quantization and a two-level 16×8 partition. Use 8 GPUs,batch 4 per GPU,200K steps over approximately 2 weeks,and AdamW with cosine learning rate 1×10^-4→1×10^-5. GPU model is unspecified. Toys4K comparisons share the seed and temperature 0.5;cache throughput uses 200 meshes on the same GPU.

**Metrics and comparison conditions**

CD, HD, signed NC and absolute NC; preserve the original CD column label ×10^-1 and its displayed values. Compression is sequence length L divided by 9N for N triangle faces. Cache throughput is generated tokens per second on a 200-mesh subset, separate from whole-asset latency, encoding cost and quality. Sparse occupancy does not measure self-intersection, manifoldness or watertightness.

## FACE: A Face-based Autoregressive Representation for High-Fidelity and Efficient Mesh Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_FACE_A_Face-based_Autoregressive_Representation_for_High-Fidelity_and_Efficient_Mesh_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Keep the 130K reconstruction training set,50K image-latent training subset,500/900/100 evaluation populations and 380K internal scaling set separate. The paper reports evaluation data excluded from training; canonical duplicate identifiers and family-level cross-source overlap checks are additional controls for reuse. Dense surface distance tests assess reconstruction; image-conditioned comparisons use displayed EdgeRunner examples.

**Split, baseline and budget**

Base ARAE uses 500M parameters,130K Objaverse meshes with <4000 faces,8192 normal-bearing points,a 2048×64 VecSet and 128 bins. Train on 8 A100-80GB GPUs for 100K steps with Muon,learning rate 6×10^-4 and weight decay 0.1;decode deterministically with top-1 predictions. The image DiT has 350M parameters,50K meshes×10 views,32 A100 GPUs/400K steps,Muon learning rate 1×10^-4 without weight decay and 100 Euler steps. Test populations are 500 Objaverse/900 Toys4K/100 Famous. Smaller decoders serve ablations;large 1.2B jointly changes the data to 380K internal meshes,65536 points and 1024 bins.

**Metrics and comparison conditions**

HD and CD on sampled surface points; the selected main evaluation does not specify an exact distance sample count or squared/unsquared convention. Main-Transformer sequence length is N instead of 9N, giving compression 0.11. The 81-fold self-attention computation reduction is the theoretical squared sequence-length ratio; full pipeline time includes the encoder, face-internal coordinate steps and image DiT. Topological quality requires connectivity and intersection metrics in addition to distances.

## MeshRipple: Structured Autoregressive Generation of Artist-Meshes

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lin_MeshRipple_Structured_Autoregressive_Generation_of_Artist-Meshes_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Training combines Objaverse-XL, G-Objaverse, ShapeNet, Toys4K and 3D-FUTURE. The 400-artist and 500-synthetic-dense test populations are distinct. Source-specific holdouts and cross-source mesh duplicates need separate records. Image-conditioned output first uses TRELLIS to create a mesh and then conditions on its points. The 3D-FRONT demonstration generates a shell and furniture boxes before independently inserting furniture meshes. For400 artist meshes and500 TRELLIS-generated dense meshes,record original mesh IDs,point-sampling seeds,quantization versions and exclusions separately. Deduplicate multisource training objects by canonical asset ID and near-duplicate geometry;record upstream sources separately for image-path TRELLIS assets,room shells and independently generated furniture.

**Split, baseline and budget**

Train on roughly 300K meshes after 500–20000-face, component-count and intersection filters, using 256 coordinate bins, a 100-class root head and a[4,4,9] hourglass. Sample 40960 surface points and randomly condition on 16384 through Michelangelo. Use 1000-face input windows, a 20000-face generation maximum and 16 A800 GPUs for 16 days. Artist evaluation holds out 300 G-Objaverse plus 50 Toys4K and 50 ShapeNet meshes; dense evaluation uses 500 TRELLIS-generated meshes. Evaluate geometry with 1024 sampled points; ablate on 128 meshes with 5000 faces. Table 4 resource tests average 128 iterations, with window sizes changing across face budgets. In pinned code,the root head first masks offsets exceeding the available range and samples with temperature1/top-k1/top-p1;the supplied face-coordinate configuration uses temperature0.7/top-k50/top-p0.95. The wr_fix function default is true while that full-attention configuration specifies false. When enabled,a recent invalid-argmax fraction>0.01 triggers root-motion intervention;retain the1000-token error window and actual call arguments with the checkpoint.

**Metrics and comparison conditions**

CD is displayed at ×10^3; HD and signed NC use 1024 surface samples. Root ablation reports MMD,1-NNA and coverage. Table 4 reports time and memory for fixed context/window configurations; it is separate from per-asset generation latency. Component tokens and root attachment constrain local growth, while global intersections, watertightness and frontier size remain separate properties. Table4 uses1K/1K/2K/5K/5K face windows for5K/10K/20K/50K/100K contexts;means over128 iterations belong to those resource configurations. Compare kernel time and memory at matched context/window settings,then report full-asset prefill,per-token generation,point encoding and upstream TRELLIS time separately,alongside generated face counts and frontier-span distributions.

## UniPart: Part-Level 3D Generation with Unified 3D Geom-Seg Latents

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.pdf)

**Data, units and access conditions**

300K segmented objects, with connectivity-derived annotations filtered using exploded views; remeshing fills holes/gaps and transfers labels from original faces. Separate raw object, repaired object, part and latent-mask units. ABO/Objaverse/Objaverse-XL are upstream source collections, with dataset-specific asset rights and access conditions. Canonical member IDs, source-overlap deduplication and train/test membership are needed when reconstructing the curated set.

**Split, baseline and budget**

Curate 300K objects from ABO, Objaverse and Objaverse-XL using mesh connectivity labels, exploded-view filtering, winding-number remeshing and nearest-original-face label transfer. Build the VAE and whole-level flow on Hunyuan3D-2.1, initialize the part model from it, and train on 8 A800-80GB GPUs with batch size 32,AdamW weight decay 0.01 and CFG dropout 0.1. Merge all generated parts before geometry evaluation; normalize meshes to [-1,1] and take the best result across four quarter-turn orientations. Mesh-input baselines receive an upstream Hunyuan3D-2.1 object. The main setup does not enumerate the held-out object list, evaluation count, sampling budget or complete segmentation comparison.

**Metrics and comparison conditions**

Merged-object CD ×10^2, F1 at threshold 0.1 ×10^2 and IoU ×10^2; VAE comparison uses CD ×10^4 and F1 at 0.01 ×10^2. Preserve the differing scales and thresholds. Best-of-four orientation removes a component of pose error. Merged surface/volume measurements and per-part boundary, semantic or motion correctness are different endpoints.

## PartDiffuser: Part-wise 3D Mesh Generation via Discrete Diffusion

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Objaverse and 3DFront supply the filtered training corpus; the three 300-object evaluation populations are distinct. PartField cluster counts are sampled within a prescribed range and determine the part blocks and conditioning point labels. Keep the mesh, part, token block and sampled point units separate. Training and test source names overlap for two collections; source membership alone does not establish object-level holdout.

**Split, baseline and budget**

Train a 0.3B model with 4096-token context and 1024-token part blocks. Filter Objaverse/3DFront samples if any part exceeds 1024 tokens, leaving approximately 81K samples. Pretrain on 8 H100-80GB GPUs for three days and fine-tune on 4 H100 GPUs for two weeks. Randomly select 300 test samples from each of Objaverse, HSSD and 3DFront. Condition ablations start from the full model and train for an additional 30% of the original steps after removing an input condition. The main setup does not supply a canonical object-level split/deduplication list.

**Metrics and comparison conditions**

CD averages squared nearest-neighbor distances and is displayed at ×10^3; HD measures maximum surface deviation, with EMD and F1 as additional endpoints. The exact F1 threshold and distance sample count are not specified in the main metric paragraph. Table3 gives mean inference seconds per mesh and diffusion steps per part block. Within-block parallel prediction coexists with sequential parts and repeated denoising.

## Particulate: Feed-Forward 3D Object Articulation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

PartNet-Mobility follows an existing train/test split; all articulated GRScenes training assets are used. The combined3800 training objects/50 categories are distinct from full source-library sizes. Lightwheel provides an independent243-object/14-category articulation benchmark under CC-BY-NC as stated in the paper, with no version specified. Full-mesh surface sampling can access internal geometry hidden from external images. Hunyuan-generated mesh examples illustrate upstream synthesis plus articulation inference; full quantitative text/image-to-interactive-asset populations remain separate. The official project links data; data and software have separate usage terms.

**Split, baseline and budget**

Train on3800 PartNet-Mobility/GRScenes objects across50 categories, excluding objects with more than16 articulated parts. Of2048 training points, half are uniform and half come from sharp edges above30 degrees; inference uses102400 points. A150M-parameter, 8-block model trains for100K steps with global batch128 on8 H100 GPUs. Test PM seven categories and243 Lightwheel objects/14 categories. Paper metrics use1000000 surface points; the DATA.md cache recipe separately uses100000. Compare raw/refined outputs and retain privileged GT part counts for PartField, GT point prompts for P3SAM, best-of-10 SINGAPO and GT motion ranges for AnyMesh.

**Metrics and comparison conditions**

Use Hungarian set matching on part-centroid distances and average over predicted and GT sets separately. Penalize unmatched parts with gIoU=-1, mIoU=0 and PC equal to half the input bbox diagonal. Keep rest-state segmentation separate from maximum-extent articulated geometry. OC is whole-object bidirectional CD and PC is part-level CD. Maximum extent is a motion proxy; full-path collision, reachability and manipulation success require independent measurements. Identify connectivity refinement, point density, tree-export reconnection and privileged inputs with each result. Also fix point-sampling seeds,active-part masks,motion-range provenance and connected-component refinement,and retain separate correspondence tables for rest state and maximum extent. Preserve the paper’s1000000-point evaluation and DATA.md’s100000-point cache recipe as separate configurations;state which one a comparison uses.

## Bridging Tokens and Geometry: Token-wise 3D Supervision for CAD Generation

[Paper](https://proceedings.mlr.press/v306/guan26g.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/guan26g/guan26g.pdf)

**Data, units and access conditions**

Five task-specific derivatives share DeepCAD provenance; they are five evaluation settings, not five independent source corpora. Conditional modalities and CAD token representations differ. Record canonical object IDs, preprocessing, train/test membership, text/view derivation and source rights for each derivative when reconstructing experiments. Unknown exact split counts and invalid-output eligibility for CD remain explicit protocol fields. Appendix G groups test sequences by curve count:1–10 easy,11–20 medium,and over20 hard,with approximately5.8k/1.5k/0.7k test samples. These are complexity groups of a test population;they do not specify every task training count or deduplication across derivatives.

**Split, baseline and budget**

Evaluate five DeepCAD-derived settings: DeepCAD sequence modeling, Text2CAD and CADFusion text conditioning, Drawing2CAD SVG conditioning, and DeepCAD-LFA point-cloud conditioning. Use eight RTX3090 GPUs and each baseline's original implementation settings. Both geometric-loss weights are10. ESAug probability is0.7 for Text2CAD/Drawing2CAD,0.5 for DeepCAD-LFA, and0.1 for CADFusion/DeepCAD. Preserve the paired task/input/representation when comparing results; the main setup does not enumerate a unified object-level split, sample count or distance-eligibility rule. Appendix D in the same proceedings PDF specifies task budgets: DeepCAD uses Adam/0.001,2000 warmup steps,1000 epochs/batch512;Text2CAD uses AdamW/0.001,160 epochs/batch512 and a512-token maximum,with expert-level prompts for both paired variants. Drawing2CAD uses Adam/0.001,200 epochs/batch512 and2000 warmup steps. CADFusion uses LLaMA-3-8B,1024 tokens and LoRA rank/alpha32;AdamW/1e-4,40 initial epochs then5 cycles of5 visual-feedback epochs plus1 sequence-learning epoch,batch8. DeepCAD-LFA uses8192 points,KNN16,decimation4,four LFA layers of32/128/256/512 channels and an8-layer decoder;AdamW/0.001,150 epochs/batch128,the first15 epochs sorted by curve count,and ExponentialLR0.999.

**Metrics and comparison conditions**

Primitive/extrusion F1, mean/median CD displayed at ×10^3, and invalidity ratio. F1 depends on the CAD representation; the baseline DeepCAD and Drawing2CAD F1 cells are absent because their representations differ. Grammar compliance, executable-solid validity and design fidelity are different endpoints. Record distance sampling, norm and invalid-output handling before constructing a cross-study geometry ranking. Missing F1 cells remain distinct from a score of0.

## LabBuilder: Protocol-Grounded 3D Layout Generation for Interactable and Safe Laboratory

[Paper](https://proceedings.mlr.press/v306/cao26ad.html) · [PDF](https://raw.githubusercontent.com/mlresearch/v306/main/assets/cao26ad/cao26ad.pdf)

**Data, units and access conditions**

LabForge's176 annotated entities include reagents, instruments and room infrastructure; this is an entity count rather than a count of independent scene meshes. The experiment library covers seven reaction types, with30 curated workflows used in the benchmark. Keep knowledge-base entries, required assets, generated layouts, navigation transitions and policy episodes as different units. Exact repeated-generation counts, independent holdouts and complete asset-license inventory are not supplied by the main comparison table. Reuse upstream asset rights and annotate source/version and permitted access per asset.

**Split, baseline and budget**

Compare the same30 curated experiments using a common annotated asset pool. Holodeck+ receives the same structured protocol information; other navigation cells are not applicable under the reported baseline interfaces. The asset knowledge base annotates176 laboratory entities, distinct from the30 workflow tasks. The planning model uses a0.3m robot collision radius; policy success uses a0.5m goal threshold. Report step-transition and all-transitions-per-protocol reachability separately. Repair stopping can use feasibility, plateau or iteration limits; budgets belong to the run configuration.

**Metrics and comparison conditions**

OB/CN are violation counts, while asset availability is the mean of scenario-level all-required-assets indicators. Step navigation aggregates feasible ordered transitions; protocol navigation requires every transition to pass. Chemical scores are averaged across scenarios after gating by asset availability. Appendix constraints also use geometric eligibility, worst-three satisfaction for critical pairwise hazards, and ordinary averaging for storage/glass placement. Keep these nested units distinct. Semantic scores range from0 to10; policy navigation reports SR/SPL with a0.5m goal threshold.

## MatLat: Material Latent Space for PBR Texture Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yeo_MatLat_Material_Latent_Space_for_PBR_Texture_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

40723 training assets,128 held-out evaluation meshes and20 rendered views per mesh are different units. Captions, assets, material channels, viewpoints and HDR maps retain their own versions and access rights. The128-mesh split is reported as absent from training; cross-source near-duplicate and pretrained-generator exposure controls require additional member-level records. Dataset, code and checkpoint permissions are separate.

**Split, baseline and budget**

Train on40723 Objaverse-XL PBR assets, using Bootstrap3D/Cap3D captions and26 fixed training views per mesh. Hold out128 meshes and evaluate20 views per mesh under the same sampled HDR lighting for generated and target materials. VAE/flow training uses200K/20K steps; the Frozen-VAE comparator receives45K flow steps to match the reported overall training compute. External baselines use official checkpoints/default configurations with shared rendering/evaluation, while their training data and priors differ. The20 evaluation views comprise8 azimuth-spaced views at0 degrees elevation,6 at30 degrees,4 at45 degrees,and2 poles at±90 degrees. Keep this evaluation camera set separate from the six canonical generation views.

**Metrics and comparison conditions**

FID in CLIP embedding space, Inception-based KID, text-image CLIP similarity, roughness/metallic RMSE, correspondence PSNR and seconds per PBR texture. The main text defines c-PSNR through corresponding visible pixels; detailed aggregation and eligibility are specified outside the main text. Preserve the within-study variant comparison without inventing an unprovided formula. Mesh-level uncertainty should respect correlation across20 views of the same object.

## TEXTRIX: Latent Attribute Grid for Native Texture Generation and Beyond

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zeng_TEXTRIX_Latent_Attribute_Grid_for_Native_Texture_Generation_and_Beyond_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Keep training assets, sparse occupied voxels, grid resolution, latent channels, rendered images and meshes as different units. The two100-mesh segmentation groups are separate evaluation sets and are not asserted to contain200 unique objects. Labels use random RGB part codes; preprocessing and the upstream mask/merge pipeline affect the resulting part ontology. Attribute training depends on a supplied target geometry and its position/UV maps.

**Split, baseline and budget**

Derive2048-by2048 texture/label targets and conditioning images from Objaverse/Objaverse-XL assets. Train on32 A100 GPUs with batch16 per GPU for about30K iterations. Use1000 flow-training timesteps,15 inference steps and guidance3.0. Compare input-front reconstruction and novel-view quality separately. Part segmentation uses two100-mesh Objaverse groups: random and complex, the latter having over10000 sharp edges identified with DORA. Exact texture-test counts, object-level split membership and group overlap are unspecified in the main setup. AdamW uses learning rate1e-4,betas=(0.9,0.999) and conditional drop probability0.1. The reported16 per GPU across32 GPUs gives a nominal global batch of512;gradient accumulation is unspecified in that setup paragraph.

**Metrics and comparison conditions**

Front-view PSNR/SSIM/LPIPS, novel-view CLIP score and CLIP-FID; segmentation mIoU on each group. A spatial resolution such as1024 cubed does not specify the number of occupied sparse voxels or actual memory. Main quantitative tables cover color/label attributes; PBR-channel accuracy has a separate evaluation requirement. Field queries should be checked for coordinate conventions, corner weights, constant-field preservation and surface seams.

## MatSpray: Fusing 2D Material World Knowledge on 3D Geometry

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Langsteiner_MatSpray_Fusing_2D_Material_World_Knowledge_on_3D_Geometry_CVPR_2026_paper.pdf)

**Data, units and access conditions**

ARIA objects, per-object observed/test views, NAVI real objects and relighting/ablation subsets retain separate counts. The main task uses multiple observed images and per-object optimization to reconstruct materials; this provides a useful inverse-rendering comparison for mesh-conditioned generative texturing. Camera/normal quality, object masks, material predictors and lighting conditions form the observation interface.

**Split, baseline and budget**

Optimize geometry for30K iterations and materials for10K on an RTX4090. Quantitative ARIA evaluation uses17 objects with100 training and200 evaluation views per object. Real NAVI cases use the available images, averaging27 views per object. Relighting Table2 combines additional ARIA/Stanford-Orb/NeRF-Synthetic subsets; component ablations use another subset whose exact size is not stated in the table. Extend R3DGS to support metallic; IRGS metallic cells are not applicable.

**Metrics and comparison conditions**

PSNR/SSIM/LPIPS for material channels and novel-light renderings. Perfect zero-error metallic maps can have infinite PSNR; the finite metallic mean excludes those objects, so preserve its eligible population separately. Not-applicable metallic output is distinct from a measured failure. Per-stage optimization and full pipeline time should be reported separately. When reusing finite metallic PSNR,retain its eligible object list and count. Aggregate complete-pipeline and separate geometry/material optimization budgets by object,and compare material channels and renderings on the same relighting subset.

## CustomTex: High-fidelity Indoor Scene Texturing via Multi-Reference Customization

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.pdf)

**Data, units and access conditions**

10 scenes are distinct from object instances, reference images, sampled cameras, rendered evaluation images and optimization iterations. Retain scene IDs, instance-to-reference assignments, UV preprocessing and source asset permissions. A multi-reference interface supplies explicit assignment information that a stitched image alone does not encode. The main setup does not give an independent large held-out scene benchmark or a full material-channel ground-truth evaluation.

**Split, baseline and budget**

Use the10-scene3D-FRONT evaluation set inherited from SceneTex, with supplied geometry, UVs and instance assignments. Presample5000 camera viewpoints and optimize30000 iterations, reporting approximately48 hours on one A800 GPU for4096-by4096 textures. Disable the SR term for5000 iterations, then set its weight to1.2. External single-image baselines receive stitched references; the method receives separate instance references. The text comparison constructs reference-image prompts using the paper's GPT-4v route, an additional conditioning stage. Texture-field and LoRA learning rates are0.001/0.0001. The first5000 iterations sample t uniformly from[0.02,0.98],then progressively move to[0.02,0.5]. Preserve the paper description of the GPT-4v route as reference image prompts;the additional image-generation backend and prompt-construction cost belong with the experiment settings.

**Metrics and comparison conditions**

Image-reference CLIP-I/CLIP-FID, text CLIP-T and Inception Score, plus Q-Align image quality and aesthetics. Q-Align scores are learned assessments rather than human-rater counts. Diffuse RGB appearance and physically measured roughness/normal/metallic accuracy need separate endpoints. Compare repeated views at scene/object level when reporting uncertainty.

## MV2UV: Generating High-quality UV Texture Maps with Multiview Prompts

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Separate training objects, UV islands, generated multiview conditions, rendered target views, the two200-object test sets and10 occlusion cases. Keep re-unwrapping, object IDs, split/deduplication and source rights in the data record. Generated-view and target-rendered-view experiments have different information quality. Images rendered from one object are correlated evaluation samples.

**Split, baseline and budget**

Train on approximately80K MaterialAnything/Objaverse samples; merge object components and re-unwrap with xatlas. Use six768-square views and1024-square UV maps. Apply lighting and MV-Adapter redraw augmentation at the reported20% sampling probabilities. End-to-end testing uses200 GSO and200 DTC objects with generated multiview conditions. Reconstruction/conflict ablations instead use six rendered views and26 surrounding evaluation views, including a back-view replacement with MV-Adapter strength0.5. Occluded-region evaluation uses10 samples. Full hardware/step/runtime budgets are not enumerated in the main setup. MV-Adapter redraw strengths are[0.1,0.25,0.5]. Lighting augmentation and redraw each have a20% sampling probability;their joint sampling rule requires the concrete training configuration. Mark generated versus ground-truth-rendered conditions for each experiment,and retain the displayed KID unit×10^-4.

**Metrics and comparison conditions**

FID/KID for end-to-end renderings; preserve the paper's displayed ×10^-4 KID convention. Reconstruction/conflict tests report PSNR/SSIM and FID/KID on their own view populations. Occlusion scores use selected masked/zoomed regions. Exact image/region sampling, aggregation and object-level uncertainty accompany comparisons, especially for the10-case occlusion test.

## CaliTex: Geometry-Calibrated Attention for View-Coherent 3D Texture Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

80K training objects, six training views,32 evaluation views, test meshes and25 human raters are different units. Keep object IDs, source access rights, game-asset licenses, pose sampling and held-out membership with the benchmark version. PartField clusters are model-derived groups, distinct from verified part labels.

**Split, baseline and budget**

Train on80K Objaverse-XL/Texverse objects with six768-square views and a random reference view. Initialize FLUX.1-Kontext and use rank16 LoRA, 8 GPUs and about600 GPU-hours. Evaluate32 albedo views per mesh; game characters use a randomly posed reference and a canonical A-pose target mesh. Collect1–5 ratings from25 participants. The main text does not enumerate the total test-object count, complete generation sampling budget or a numeric correspondence threshold for MV-MSE.

**Metrics and comparison conditions**

FID, CLIP-FID, CMMD, CLIP-I and LPIPS on albedo renderings; human texture quality, geometry alignment and multiview consistency ratings. MV-MSE averages appearance differences for valid projected same-location pixels across the six views. Its threshold, visibility/empty-pair handling and aggregation are part of the metric protocol. Pairwise consistency and reference fidelity remain separate measurements. Equation9 averages squared error over valid projected correspondences within each view pair before aggregation. Specify ordered versus unordered pair indexing together with its2/[N(N−1)] factor,and preserve empty-valid-set handling. Count25 raters and1–5 ratings separately from test meshes and32 views per mesh.

## Fast3Dcache: Training-free 3D Geometry Synthesis Acceleration

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_Fast3Dcache_Training-free_3D_Geometry_Synthesis_Acceleration_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Count71 objects,12 views per object and852 image-conditioned samples separately. Retain filtering, background removal, object IDs and view memberships; aggregate uncertainty by object. No additional model training is required, while inference scheduling still has model-specific parameters. Toys4K asset rights and upstream model licenses remain separate.

**Split, baseline and budget**

Use one RTX4090 with FlashAttention. Filter71 Toys4K objects and render12 fixed views per object, producing852 separately fed image conditions. Views from one object remain correlated. Normalize shapes to a unit cube, align with ICP and evaluate F-score at0.05. Timing covers the initial sparse-structure stage; SLAT, textures and the complete asset pipeline have separate costs. Preserve the table unit iter/s.

**Metrics and comparison conditions**

Reported structure-stage iter/s, TFLOPs, aligned normalized Chamfer Distance and F-score@0.05. Keep measured throughput, arithmetic cost and geometry quality as separate endpoints. Record the measured stage time fraction f before using1/((1-f)+f/S_stage) as an idealized whole-pipeline speedup estimate, then measure end-to-end time.

## LATTICE: Democratize High-Fidelity 3D Generation at Scale

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_LATTICE_Democratize_High-Fidelity_3D_Generation_at_Scale_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The approximately2B generation-model training claim uses64 GPUs for less than24 hours. VAE training, upstream coarse generation and full-pipeline cost require separate accounting. LATTICE-Bench(R) contains detailed reconstruction assets, with exact object counts and full splits unenumerated in the main text. Generation similarity and commercial-model preference tests use separate populations; the human-study participant count is unspecified.

**Split, baseline and budget**

The model family spans0.6–4.5B parameters; the main generation comparison uses1.9B. DINOv2-G encodes1022-square images, while common baselines use518-square inputs. Query ablations train each DiT for200K steps:100K with1024 tokens and100K with3072. Reconstruction normalizes to[-1,1], uses point-to-surface distance and F1 threshold0.001. Table3 holds4096 tokens fixed while varying query resolution. Query jitter uses per-axis offsets in[-1/(2R),1/(2R)],where R is the minimum supported resolution. Generation uses aspect-preserving cropped DINOv2-G features without the class token. Test-time expansion from6144 training tokens to12288/24576 increases inference work.

**Metrics and comparison conditions**

Point-to-surface reconstruction CD×10^4 and F1×10^2 at threshold0.001; ULIP/Uni3D text/image similarity for generation. Compare latent token counts together with channel counts, query support, image conditioning and decoder cost. The preference plot labels its axis win-rate difference while its caption says win rate; numeric human-preference claims are withheld pending the exact definition.

## LoG3D: Ultra-High-Resolution 3D Shape Modeling via Local-to-Global Partitioning

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yang_LoG3D_Ultra-High-Resolution_3D_Shape_Modeling_via_Local-to-Global_Partitioning_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Separate approximately500K training meshes, active UDF voxels, UBlocks, latent tokens, test meshes and rendered normal maps. Preserve source asset rights, filtering, splits and overlap controls. iHome access and precise membership remain unspecified.2048 cubed is field resolution, distinct from sample count or output vertex count.

**Split, baseline and budget**

Train on approximately500K filtered ABO/HSSD/Objaverse-XL meshes using 8 H20 GPUs for5 days and batch size1, first at1024 cubed then fine-tuning at2048 cubed. Evaluate a detailed Toys4K subset and private category-OOD iHome data; exact test counts/membership are unspecified in the main text. Quantitative tables primarily evaluate VAE reconstruction; section4.4/Figure5 show qualitative image-to-3D generation. Baselines include256-cubed and1024-cubed resolutions. AdamW starts at learning rate5e-5. Record the8 H20/5-day model training budget separately from2048-cubed extraction time. Padding2 expands8-cubed blocks to12 cubed;overlap UDF values are averaged,and the latent token count varies with active blocks.

**Metrics and comparison conditions**

Table1 reports CD×10^5 and F1@0.001/0.01×100, with rendered-normal NMSE and sharp-region SNE. Preserve each distance definition, normalization and display scale when comparing with LATTICE point-to-surface CD×10^4. Quantitative reconstruction and qualitative image-to-3D generation are separate endpoints; rendered views are grouped by object.

## Split-and-scale Latent 3D Representations

[Paper](https://neurips.cc/virtual/2026/poster/153852) · [PDF](https://arxiv.org/pdf/2611.16126)

**Data, units and access conditions**

Separate train/validation/test objects,200 reconstruction objects,2000 generation objects,150 input views,100 supervision views and16M points. A held-out LiTo split does not imply a held-out comparison for other models; preserve aesthetic selection and baseline training exposure. Gaussian appearance, mesh decoding and flow-sampled point clouds are distinct outputs, with source asset/rendering rights recorded separately.

**Split, baseline and budget**

Split the Objaverse-XL/TRELLIS subset80/10/10. Reconstruction randomly selects200 objects from the1000 highest-aesthetic test objects, uses1036-square renders,150 back-projected input views with16M sampled points and100 supervision views. Generation evaluates the2000 highest-aesthetic test objects with separate input, horizon and random cameras; train450K iterations at batch256 and evaluate CFG3. The authors explicitly state that these test objects belong to the TRELLIS and TRELLIS2 training sets. Train the occupancy model for100K steps and threshold active voxels at0.5;the generation DiT has hidden dimension1152 and16 heads. The LiTo generation baseline uses240K steps versus AR450K,with different complete-object exposure per step;retain both compute and target scope.

**Metrics and comparison conditions**

LPIPS/PSNR/SSIM and separate mesh/flow point-cloud Chamfer distances. Generation reports FID and the table KID10^-3 convention for input, horizon and random cameras. Table1 memory and one forward-plus-backward runtime describe a training step, distinct from per-object generation time; estimated FLOPs assume backward costs twice forward.

## SILSA: Sliding-Window Slice Latents for Topology-Preserving High-Resolution 3D Generation

[Paper](https://neurips.cc/virtual/2026/poster/149726) · [PDF](https://arxiv.org/pdf/2610.02201)

**Data, units and access conditions**

Separate training meshes, per-axis windows/384 tokens,16-cubed anchors,256-cubed decoder grids,200 test objects and50 real images. Retain source IDs, asset licenses, normalization, overlap controls and image provenance. Real images without ground-truth geometry cannot automatically enter topology statistics that require target meshes. The main text does not map every metric sample to the two evaluation groups. Training sources are Objaverse-XL/ABO/3D-FUTURE/HSSD. The384×512 representation has196608 latent scalars;count tokens,scalars,200K points per mesh and128 sampled cross-sections separately.

**Split, baseline and budget**

Train on Trellis500K and evaluate200 randomly sampled Toys4K assets and50 in-the-wild images. The authors state no training overlap; main-text membership lists/checking details are unspecified. VAE training memory uses batch4 on one A100; Table3 labels inference as end-to-end seconds per shape, with exact timing boundaries/sampler settings requiring the corresponding implementation protocol. Read revisionv2 dated2026-11-25; the NeurIPS poster is dated2026-12-12 and the proceedings date is unknown. Appendix B of the same archived v2 specifies200K oriented points per mesh and latent C=512. The VAE uses AdamW1e-4,batch16,8 A100s and5 epochs,with loss weights depth1.0/normal0.5/mask1.0/KL1e-4/topology0.1. Topology uses128 cross-sections per axis and occupancy temperature0.02. The flow has24 layers,hidden1024,16 heads and a16-cubed VAL;AdamW2e-4/cosine,batch256,8 A100s and300K steps. Inference uses50 Euler steps followed by frozen VAE decoding. Table3 memory batch4 is a measurement setting,distinct from training batch16.

**Metrics and comparison conditions**

Reconstruction CD, F-score@0.01/0.005, IoU and average Betti error; generation CLIP/FD/KD/PSNR/LPIPS/COV/MMD. Express PSNR changes in dB and retain tied KD results. Memory, fixed sequence length and reported seconds/shape measure separate costs; volumetric decoding/extraction remains. Average topology error and exact per-object topology accuracy are distinct endpoints.

## BLIP-3D: Fully Open Recipe and Data for Unified Text-to-3D and Image-to-3D Generation

[Paper](https://arxiv.org/abs/2612.04855v1) · [PDF](https://arxiv.org/pdf/2612.04855v1)

**Data, units and access conditions**

Separate asset totals/PBR subsets,200 objects/169 artists,199 material cases,40 swapped-color pairs/80 prompts and 5 raters/50 cases. Removing test/validation assets from every pool is the authors’ protocol; private baseline training exposure cannot be exhaustively checked here. Preserve asset-specific, derived-synthetic, encoder and VAE licenses.

**Split, baseline and budget**

Table2 totals1915823 assets:1433828 real plus481995 synthetic, with1516829 PBR assets. New BLIP3D-Real contributes646328; reprocessed TexVerse494287 and TRELLIS293213 are separate sources. Train each cascade stream300K steps at batch256; sample real/synthetic captions60%/10%, one image15% and multiple images15%. Test200 comprises169 artists and is disjoint from validation200; exclude hash/exact-geometry matches and structure-latent cosine similarity>=0.95 from training. Evaluate at512 resolution/seed0: geometry n200, reference-geometry material n199 and human preference 5 annotators/50 cases.

**Metrics and comparison conditions**

Geometry CD/F-score@0.01/0.05/NC/HD95; material LPIPS/PSNR/SSIM/FID/CLIP-FID/CMMD on fixed reference geometry. Separate text H-CLIP/KD/FD from prompt similarity; rare concepts have no target asset. Four views include the opposite side; three-view tests exclude it. A blind VLM judge scores swapped color pairs, with a second-judge agreement check. The80 prompts in40 color-swapped pairs have separate both-colors and pair metrics;Table4’s90%/88% use different success events. Rare concepts have at most5 real training assets;100 such concepts use prompt alignment,while common concepts use val200 reference fidelity. Preserve these two evaluation units.

## SwiftTailor: Efficient 3D Garment Generation with Geometry Image Representation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Pham_SwiftTailor_Efficient_3D_Garment_Generation_with_Geometry_Image_Representation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Separate garment objects, pattern panels/edges/stitch pairs, image/text conditions and reconstruction attempts. Preserve inherited GCD-MM splits, GarmentCodeData provenance, body configurations, pattern-family overlap controls and source licenses. The README500-sample statement describes a repository configuration; its membership list is outside the selected archive. Exact paper evaluation counts remain unspecified.

**Split, baseline and budget**

Use the official GCD-MM train/validation/test split. Train each model on four A100 GPUs for about 3 days, with regression/stitch/normal weights1/1000/0.01, edge width10 and edge weight100. Evaluate GarmentSewer outputs directly without resimulation. Keep Table2 full-pipeline tests separate from Table4 pattern-conditioned construction ablations. Main-text test counts/timing hardware are unspecified; the fixed repository README separately describes a500-sample benchmark and H100 results.

**Metrics and comparison conditions**

Pattern vertex/rotation/translation L2 and panel/edge/stitch accuracy; mesh MMD-CD/COV-CD, mean attempts until first success and stage-specific seconds. Table4 pattern-conditioned CD/EMD/MMD/COV and full-pipeline scores are different tests. Connectivity, body collision, deformation and cloth response require distinct endpoints.

## BiMotion: B-spline Motion for Text-guided Dynamic 3D Character Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_BiMotion_B-spline_Motion_for_Text-guided_Dynamic_3D_Character_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

BIMO combines DeformingThings4D Animals and ObjaverseV1/XL, with human descriptions from OmniMotionGPT and GPT-5-generated/inspected captions, three descriptions per sequence. Separate sequences, frames,400 validation sequences,20 static objects,16 rendered frames and20 raters/10 cases each. Retain object/motion-family overlap controls, asset provenance and licenses. The generation set has no ground-truth motion.

**Split, baseline and budget**

BIMO contains38944 sequences/3682790 frames, with raw lengths5–200 and400 design-validation sequences. Sample4096 points per step into512 tokens, with k=Tprime=16. The paper describes VAE/velocity training on eight L40 GPUs for seven days; do not infer fourteen total days from this statement. Main generation uses20 static meshes without target motion and16-frame fixed-view VBench renderings. Two video baselines additionally use Kling videos. Twenty raters each review 10 cases on a1–5 scale; efficiency uses one A100. The VAE uses Adam1e-4 with weight decay0.01;velocity training uses Adam1e-5 with linear warm-up from0 over1000 iterations. FP16 and FlashAttention are used;CLIP ViT-L/14 supports77 tokens and condition dropout0.1. Separate the8 cross-attention/8 self-attention layers from the12 DiT blocks.

**Metrics and comparison conditions**

Rendered-video VBench OC/SC/TF/AQ/DD; human text agreement/motion plausibility/expressiveness. Validation on400 sequences reports trajectory/instance-averaged L1 with Table2 display scale×10^-2. Record seconds/animation and peak GB separately. Equation11 defines r using neighboring predicted displacement-field distances; their temporal variation and actual-position edge length/strain are different measurements.

## ActionMesh: Animated 3D Mesh Generation with Temporal 3D Diffusion

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Sabathier_ActionMesh_Animated_3D_Mesh_Generation_with_Temporal_3D_Diffusion_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Separate128 animated scenes, the32-scene ablation subset, per-scene frames/meshes/points and real videos/foreground masks. Retain animation asset IDs, source licenses, train/test/source-family overlap controls and the chosen reference frame. Full training membership is not enumerated in the main text. Visible reference parts and externally generated videos are conditioning inputs. The author ActionBench entry describes paired-video/animated-point-cloud evaluation. Fix the reference frame with the asset ID to compare occluded or missing parts.

**Split, baseline and budget**

Evaluate128 Objaverse animated scenes in ActionBench and32 scenes for ablation. Consistent4D/DAVIS comparisons are qualitative, with foreground segmentation for DAVIS. Main-table timing uses one H100; approximately 2 minutes covers the video-to-animation core, while text inputs add image/video generators. Main-text total training examples, GPUs and steps are unspecified. Evaluate independent per-frame ICP, fixed first-frame global ICP and first-frame correspondence tracking separately.

**Metrics and comparison conditions**

CD-3D aligns every frame independently with ICP. CD-4D estimates global ICP on the first mesh and reuses it throughout the sequence. CD-M establishes first-frame nearest-neighbor correspondences after global alignment, then evaluates bidirectional tracked distances. Fixed connectivity, correspondence accuracy, self-intersection and physical behavior are separate endpoints. Full attention retains quadratic arithmetic in NT; FlashAttention improves its implementation/memory.

## Repurposing 3D Generative Model for Autoregressive Layout Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Feng_Repurposing_3D_Generative_Model_for_Autoregressive_Layout_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Separate training assets, approximately15K scenes, test layouts,8–10 objects/layout and43 raters/430 responses. Preserve asset licenses, scene-family/train-test overlap controls, supplied furniture, initial scenes and placement order. Occupancy supports layout and registration; the furniture geometry comes from condition assets.

**Split, baseline and budget**

Train the base for20 epochs on approximately500K Objaverse-XL/ABO/3D-FUTURE/HSSD assets, then teachers for20K steps and distillation for5K on approximately15K3D-FRONT/InternScenes layouts. Ordering can follow semantic encoding or user specification. Evaluate the LayoutVLM benchmark with8–10 objects/layout; CF/IB/Pos/Rot/PSA range0–100. 43 participants answer ten questions each, totaling430 responses. The main text does not enumerate the full test-scene count, timing hardware or ICP timing boundary.

**Metrics and comparison conditions**

Collision-Free, In-Boundary, text position/rotation coherence and composite Physically-Grounded Semantic Alignment. For cases without target layouts, GPT-4o scores top/side views; human preference is separate. Retain per-layout/object denominators and collision tolerances. State which generation and registration stages enter the runtime.

## Nestwork: Conditional 3D Furnished House Layout Generation through Latent Heterogeneous Graph Diffusion

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Miao_Nestwork_Conditional_3D_Furnished_House_Layout_Generation_through_Latent_Heterogeneous_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Separate3111 house graphs,6813 source houses, room/furniture nodes, 8 views/layout,10 sampled layouts/input and three training seeds. Node counts, types and topology are supplied; masking reduces category information. Record3D-FRONT/3D-FUTURE rights and furniture shape-code coverage separately. Text is parsed into a graph; parser errors are not independently quantified in the main text.

**Split, baseline and budget**

Filter6813 houses from3D-FRONT into3111 HG-FRONT graphs with a70/15/15 split. Train the autoencoder400 epochs and DDPM2000 epochs/200 denoising steps on one A10040GB. Retrain HouseDiffusion250K steps followed by DiffuScene for a RoomGraph-conditioned comparison; report mean±standard deviation over three seeds. Render8 class-colored256-square views per layout. Boundary repair/door-window insertion affects visualization only, leaving reported metrics unchanged. AdamW starts at learning rate1e-4 with weight decay1e-4;ReduceLROnPlateau uses factor0.5,patience100 and minimum LR1e-6. Frozen BERT supplies768-dimensional text conditions,combined with house geometry through separate MLPs and learned coefficients.

**Metrics and comparison conditions**

Class-colored FID/KID, preserving the table KID×100 convention. Collision is the proportion of furniture pairs with nonzero3D IoU. Graph satisfaction measures adjacent/far edges. Walkability aggregates largest connected free area/total free area after shrinking rooms by0.3m and expanding furniture footprints by0.3m. Category KL and 10-sample box-size/location-meters/yaw-radians diversity are separate endpoints.

## Points-to-3D: Structure-Aware 3D Generation with Point Cloud Priors

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Separate objects/scenes,24 conditioning views,50000 points/visible subsets, target-derived partial priors, VGGT estimates and rendered test views. Preserve asset IDs, splits, training/test overlap controls and licenses. Target-depth visible points provide additional observations beyond an image-only interface. Sensor noise, density and calibration require their own conditions.

**Split, baseline and budget**

Train on3D-FUTURE/HSSD/ABO, with24 views and50000 sampled surface points per object; select visible points using rendered depth/tolerance. Use four A100 GPUs,20K iterations and batch8. Structure sampling uses50 steps. Toys4K objects and3D-FRONT scenes each compare accurate partial clouds with VGGT clouds inferred from one image. Pix3D real-image examples are qualitative. Main-text exact train/test object counts, geometric F-score threshold and whole-pipeline time are unspecified. The same partial-cloud voxels define the VoxHammer Unedited Region. Compare structural inpainting/global refinement allocations within a fixed50-step budget. The4 A100/20K-iteration/batch8 budget concerns structure-network fine-tuning;SLAT generation and asset decoders have separate costs.

**Metrics and comparison conditions**

RGB PSNR/SSIM/LPIPS, the table DINO(%) downward convention, CD/F-score and normal PSNR/LPIPS. Evaluate full geometry separately from observed-support regions. Retain distance scale, F threshold and correspondence rules; leave main-text unknowns explicit. Prior error, unseen completion error and boundary error are separate endpoints.

## Order Matters: 3D Shape Generation from Sequential VR Sketches

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The900 real sketches comprise300 chairs and200 each tables/cabinets/airplanes. Separate20838 synthetic pairs, real500/400 and3DVRChair1005. Distinguish15 collectors/about225 person-hours,40 human-study sketches/100 sketch-shape pairs and38 raters/1900 ratings. Retain ShapeNet asset/object/collector split controls, snapping settings and source rights. The20 free-hand sketches have no target geometry.

**Split, baseline and budget**

Use20838 synthetic training pairs and900 reference-surface-snapped sketches collected from15 people, split into500 fine-tuning and400 test pairs;3DVRChair803/202 is separate. Pretrain200 epochs/batch16, fine-tune300 epochs/batch12 and sample100 DDIM steps. Evaluate4096 points per mesh with target-bounding-box translation/scale alignment and paper F threshold0.02. The additional40-sketch study has20 free-hand/20 reference sketches;38 raters each score50 pairs, totaling1900 ratings.

**Metrics and comparison conditions**

Paper CD×1000 and F-score@0.02 with4096 sampled surface points and target-box scale alignment. Zero-shot chair ablations and four-category fine-tuned testing are different settings. Likert1–5 rates sketch-shape correspondence; rater counts and sketch counts differ. RTX4090 complete time includes encoding, denoising and SDF/Marching Cubes; training and synthetic-sketch preprocessing are separate costs.

## From None to All: Self-Supervised 3D Reconstruction via Novel View Synthesis

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_From_None_to_All_Self-Supervised_3D_Reconstruction_via_Novel_View_CVPR_2026_paper.pdf)

**Data, units and access conditions**

RE10K/DL3DV provide training video/image sequences. Separate scenes/videos, context/target views, pixels and depth points. Preserve source splits, video/trajectory deduplication, frame-interval curriculum and licenses across training and cross-domain sets. Target images help predict target poses during training, while masked context Gaussians remain independent of target tokens. Predicted-camera rendering and target-camera rendering have different information.

**Split, baseline and budget**

Train on RE10K/DL3DV and test zero-shot on ACID/DTU/ScanNet++, with BlendedMVS downstream depth/pose tests. Use one A100, VGGT-style224-square or MASt3R-style256-square architecture and two context views by default. Assume a centered principal point, identical horizontal/vertical FOV and shared intrinsics within a scene; initialize cameras to identity and focal length to image size. Default NVS renders with predicted target poses. Known-intrinsics-I and supervised depth fine-tuning are separate. Main-text exact scene counts/total training steps are unspecified. Count the paper’s default unknown-intrinsics setting separately from known-intrinsics-I. In the read selected YAML,estimating_focal=false makes the encoder lift with context intrinsics. Matching the main unknown-intrinsics table requires the corresponding experiment override and data interface,together with estimating_pose,equal_fxfy and equal_view_intrinsics settings.

**Metrics and comparison conditions**

NVS PSNR/SSIM/LPIPS; pose AUC@5/10/20 degrees, with overall error the maximum of rotation/translation angular errors; depth absolute-relative error and inlier ratio at1.25. Evaluate cameras, geometry and rendering together, retaining scale alignment, intrinsics, initialization and context-view count. The masked context-to-context path constrains input dependence of each sample’s Gaussian state;target images still train target poses and the photometric loss. At matched context count,initialization and intrinsics,read pose AUC,depth rel and NVS separately to assess camera-depth compensation alongside rendering quality.

## BrepGaussian: CAD reconstruction from Multi-View Images with Gaussian Splatting

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yu_BrepGaussian_CAD_reconstruction_from_Multi-View_Images_with_Gaussian_Splatting_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Separate CAD objects,50 observed views, per-view masks/manual corrections,20000 target points/densified reconstructed points, patches and edges. Retain ABC-NEF IDs, mask versions, split/training overlaps, primitive distribution and licenses. ABO/smartphone examples are qualitative, separate from the main synthetic benchmark. Keep20/30/40/50-view ablations with their observation budgets.

**Split, baseline and budget**

Use50 ABC-NEF views/object, manually refining SAM masks through a script for about 3 minutes/object; sample20000 target points from ABC. Segmentation baselines receive the same reconstructed densified points or target points separately. Point2CAD receives method-derived or PCER-Net labels in separate rows. Patch matching uses directional mean nearest distance at threshold0.08 and allows many-to-one matches. Main-text total test-object count, full runtime/hardware and topology-validity rate are unspecified.

**Metrics and comparison conditions**

Patch/edge precision/recall/F1 use directional thresholded nearest matching, distinct from one-to-one assignment; fragmentation and merging can change precision/recall. Surface/curve CD uses table×10^-2 and HD×10^-1. Closure/manifold/topology and manufacturing constraints need separate endpoints. Manual masks and automatic SAM are different conditions. Directional mean-nearest matching averages distances over each predicted or GT patch before applying the0.08 threshold for precision/recall;small-patch fragmentation and large-patch merging change the two directional denominators. Match densified points/labels,manual-mask versions and the50-view budget,and additionally report one-to-one correspondence and closure/manifold/topology outcomes.

## ArtLLM: Generating Articulated Assets via 3D LLM

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The filtered 20673 articulated objects comprise 2168 PartNet-Mobility, 7672 PhysX3D and 10833 Infinite-Mobility objects across 43 merged categories. Distinguish the approximately 12K raw procedural assets from the retained 10833. Filter objects exceeding 20 joints and small parts, merge fixed joints and jointly normalize geometry/kinematics. Main test: 77 objects/7 categories; ablation: 144 objects separately. Full validation membership, cross-source duplicate controls and per-asset licenses are unspecified.

**Split, baseline and budget**

The main SINGAPO split holds out 77 PartNet-Mobility objects in 7 categories. Hunyuan3D 3.0 first generates a mesh from the input image. Predictions and targets undergo scale/offset and axis-convention alignment, then Hungarian matching by part centers. Compute category scores and macro-average; URDFormer covers only 5 categories. Merge fixed joints and remove GT parts from the ArtAny retrieval library. Table 3 separately trains on PartNet-Mobility for 30 epochs and reports 144 test objects; keep this population separate from the main 77.

**Metrics and comparison conditions**

Part mIoU/CD; joint type accuracy, angular axis error, minimum axis distance/pivot error, range IoU and kinematic-graph accuracy. Category macro-averages do not share an integer denominator of 77 objects. Hardware and upstream-mesh/XPart/refinement timing components behind 19 seconds are unspecified. 3 real-trajectory replay tasks in simulation are application demonstrations.

## Lafite: A Generative Latent Field for 3D Native Texturing

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_Lafite_A_Generative_Latent_Field_for_3D_Native_Texturing_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The training unit is approximately 1M 3D assets. Source-specific counts, full train/validation/test membership and cross-source deduplication rules are unspecified. Approximately800 meshes and 200 reference images represent different units; group shapes generated from the same reference. Emissive materials are composited into canonical colors and outline shells removed, changing the target appearance definition. The user study has 20 users, 30 cases per user and 600 choices; the number of distinct cases is unspecified.

**Split, baseline and budget**

Approximately 1M textured assets come from Objaverse, Objaverse-XL and TexVerse. Train the VAE for 600K steps on 16 A100 GPUs, batch 16, and albedo flow for 500K steps on 32 A100 GPUs, progressing from 64³ to 128³; then fine-tune for PBR. AdamW uses 1e-4. Training describes approximately 2M surface points for the VAE and 5M for latent caching; Table 3 separately ablates 20480–4096000 points. Generation uses approximately 800 commercial-model meshes derived from 200 prompt images, rendered from 3 canonical views. Match roughness,metallic,lighting and views for PBR/default-material comparisons,and report RGB/albedo and RM metrics separately. Group approximately800 geometries by their200 reference images and record commercial-geometry-generator/appearance-reference relationships.

**Metrics and comparison conditions**

VAE: multiview-rendered PSNR/SSIM/LPIPS for known-texture reconstruction. Generation: unshaded/shaded FID and CLIP/DINO-feature FD/KD. The generation values below use the unshaded setting. PBR-versus-default-material comparisons require fixed roughness and lighting. User-study shares are three-way preferences. Table 4 is a separate VAE-design ablation.

## Diff4Splat: Repurposing Video Diffusion Models for Dynamic Scene Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Pan_Diff4Splat_Repurposing_Video_Diffusion_Models_for_Dynamic_Scene_Generation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.00503v2)

**Data, units and access conditions**

Approximately 130000 curated training scenes/videos combine 7 synthetic sources—TartanAir, MatrixCity, PointOdyssey, DynamicReplica, Spring, VKITTI2 and MultiCamVideo—with 2 real sources, RealEstate10K/Stereo4D. Source-pool scene/frame counts are separate from filtered totals. Real-data metric scale uses SfM with sparse anchors manually scaled by known camera height/object size, then depth scale/shift fitting. Relative depth alone does not establish absolute scale. Complete retained memberships, splits, cross-source deduplication and asset-specific permissions are unspecified.

**Split, baseline and budget**

Train 40K iterations on 256² static scenes, 40K on 512² static scenes and 20K on dynamics: 100K total, approximately 7 days on 32 A100 GPUs. Inference uses 30 denoising steps followed by feed-forward LDRM reconstruction, without per-scene optimization. Evaluation combines 32 distinct text-captioned scenes with 5 camera paths each, giving 160 conditions. Paths remain grouped by scene. Report 30 seconds versus 45 minutes for AC3D+Mosca with their respective system boundaries; exact hardware/frame duration is unspecified. The read body uses AdamW initial LR1e-5,weight decay1e-4,cosine scheduling and BF16. Total photo/geo/motion weights are1.0/0.5/2.0;LPIPS inside photo has weight0.5 and motion fitting weight2. The first two stages freeze the8-layer DPT deformation head;dynamic fine-tuning unfreezes joint training.

**Metrics and comparison conditions**

FVD/KVD, CLIP semantics/aesthetics and QA; MASt3R match counts and subject/background consistency are visual proxies. Camera RPE is separate from target 3D geometry or real-motion error. Explicit-field rendering enforces the requested camera path; evaluate control fidelity separately from hidden-shape correctness. Main-table percentage consistency and embedded Table C values on a 0–1 scale remain separate.

## WorldGen: From Text to Traversable and Interactive 3D Worlds

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_WorldGen_From_Text_to_Traversable_and_Interactive_3D_Worlds_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.16825v1)

**Data, units and access conditions**

AssetGen2 and scene training use an internal artist-asset repository with unspecified size, splits, licenses and access. Scene-part data use VLM selection, vertex welding/connected components, preserved ground, small-part merging and quality filtering. Mesh enhancement simulates limited-capacity reconstruction on 2×2/3×3 object grids and extracts degraded parts at known locations, with floater/missing-surface augmentation. Keep 50 navmesh-test scenes separate from the decomposition benchmark, whose exact scene/part counts are unspecified.

**Split, baseline and budget**

Navmesh evaluation uses 50 procedural scenes, each with 10–30 objects and moderate vertical variation. Normalize geometry to [-1,1]³, re-extract navmeshes and ICP-align before CD. Decomposition separately creates synthetic scenes with jointly watertight objects/terrain and GT parts. Each GT part chooses its nearest predicted part, without one-to-one assignment. Image-verification IoU thresholds, retry counts and full hardware/training budgets are incompletely specified. Approximately 1 minute concerns decomposition only. Training scales the navmesh with the corresponding target scene mesh and translates them jointly;inference uses the procedural blockout scale. Retain blockout,reference image,generated mesh and re-extracted navmesh when comparing interventions,so normalization,image conditions and geometric control can be assessed.

**Metrics and comparison conditions**

Normalized, ICP-aligned navmesh CD measures shape alignment separately from absolute placement, full-path traversability or game-task success. Decomposition uses GT→nearest-predicted part CD/F-score at 0.01/0.02/0.03/0.05; extra-prediction penalties and unique correspondence are undefined. Per-object enhancement and scene style are primarily qualitative.

## NaTex: Seamless Texture Generation as Latent Color Diffusion

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lai_NaTex_Seamless_Texture_Generation_as_Latent_Color_Diffusion_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Supplied mesh/reference image; the MaterialMVP test set is reused, with exact members and independent-object count unspecified. Training scale, splits, cross-source duplicates and asset licenses are unspecified. Point-color PSNR is separate from PSNR*/SSIM*/LPIPS* over six orthogonal rendered views; views remain grouped by asset. Part-color transfer from an input 2D segmentation is distinct from an independently supervised part-label benchmark.

**Split, baseline and budget**

NaTex-2B trains with at most 6144 tokens of 64 dimensions; reconstruction compares 6144/12288/24576 tokens. Quantitative generation follows the MaterialMVP test set and albedo protocol. Commercial-model illustrations use their own geometry, without a common mesh. PBR requires a separate material generator of the same architecture. Five-step refinement and 1/5/10-step generation have qualitative examples. Training-source scale, exact test object count, hardware and full sampling latency are incompletely specified. The6144/12288/24576×64 settings measure VAE reconstruction capacity;6 orthogonal views of the same object provide starred metrics. Channel-concatenating geometry/initial-color conditions retains sequence length while increasing input channels and projection work;include decoder queries and UV baking in the budget.

**Metrics and comparison conditions**

Generated albedo: cFID/CMMD/CLIP-I/LPIPS. VAE: point-color PSNR and six-view rendered PSNR*/SSIM*/LPIPS*. UDF geometry supervision and color reconstruction have different targets. Geometry-control, one-step and PBR illustrations do not supply independent systematic quantitative evaluations.

## NI-Tex: Non-isometric Image-based Garment Texture Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Objaverse/TexVerse PBR and BEDLAM garment sequences train the model. DeepFashion2 wild-image prompts use SAM2 masks; industrial and Hunyuan3D-generated target meshes are separate, with qualitative same-person cross-pose 4D-Dress evaluation. Count edits, frame meshes, frame pairs, objects and sequences separately; combinatorial pairs do not increase distinct objects. Exact train/validation/test members, source overlap and asset-specific permissions are unspecified.

**Split, baseline and budget**

Training uses over 100K Objaverse, 90K TexVerse, over 150K BEDLAM frame meshes and approximately 50K edited images;8 H200 GPUs for approximately 10 days at 512². The distribution of the reported batch 2 across devices is unspecified. BEDLAM uses synthetic roughness U[0,1] and metallic 0, with shared albedo across frames. Iterative high-error view addition/regeneration/baking stops at a view limit or score threshold. Main evaluation has 10 objects/10 image prompts, multiple views and 42 seed settings; views/seeds are not independent physical objects.

**Metrics and comparison conditions**

KID/FID compare rendered-image distributions; real metallic/roughness parameter error is not quantified. SSIM-derived UQ is a learned IQA score. Eq. 7 iUQ/icvg are argmax selected-view indices, not quality percentages. Preserve the implementation’s candidate weighting when reconciling mean-pixel prose with the equation’s pixel sum.

## Tracking-Guided 4D Generation: Foundation-Tracker Motion Priors for 3D Model Animation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sun_Tracking-Guided_4D_Generation_Foundation-Tracker_Motion_Priors_for_3D_Model_Animation_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2512.06158v1)

**Data, units and access conditions**

MV-Video training comes from Animate3D; complete scale and membership are not repeated here. Filter Diffusion4D overlaps with Animate3D training to retain 305 objects; Animate3D video testing is separate. Sketchfab28 bakes four-point direct/indirect illumination into vertex colors before Gaussian conversion, separately from unlit albedo; another 20 Animate3D assets evaluate 4D generation. Per-asset rights, release versions, near-duplicate controls and rater assignments are unspecified. For305 objects,28 assets and20 assets,retain source asset IDs,training-overlap removal criteria,action prompts and view/frame indices separately. Four-light direct/indirect baking changes Sketchfab28 input vertex colors;fix the same baked asset and cameras in comparisons. Aggregate views,frames and repeated judgments by original asset,and report valid samples and failures for each population.

**Split, baseline and budget**

Stage 1 uses 16 frames/4 views per animation, 20 epochs on 16 H100 GPUs for approximately 12–14 hours, and 25 sampling steps. The reported batch 1024 is 16 animation groups×4 views×16 frames, not 1024 independent objects. Stage 2 has 750 reconstruction iterations followed by 250 SDS/ARAP iterations, taking approximately 40 minutes per object on one A100. Video evaluation filters training overlap to 305 Diffusion4D objects. Keep 28 Sketchfab28 and 20 Animate3D 4D assets separate. Pair fixed asset/prompt/camera/time/seed conditions,ablate tracking losses,diffusion features and4D SH separately,and record surviving visible projections. Stage1’s16 H100 GPUs×12–14 hours correspond to192–224 GPU-hours;approximately40 A100 minutes per asset belong to Stage2. Time training,tracker-trajectory preprocessing,static-asset lighting baking,25-step video sampling and per-asset optimization separately.

**Metrics and comparison conditions**

Video: DINO I2V, motion smoothness/temporal fidelity, flow-derived motion intensity and LAION aesthetics. 4D: CLIP object/frame image/text similarities and composite CLIP-C, whose full aggregation weights are unspecified. 20 participants use 1–5 ratings; Figure 11 actually shows separate reference-image, text, visual and motion rows. Case counts/per-rater assignment are unspecified. Keep semantic/visual scores separate from geometric correspondence and physical dynamics.

## DirectUV: Image-Conditioned UV Texture Generation with Surface-Aware Positional Encoding

[Paper](https://neurips.cc/virtual/2026/poster/153147) · [PDF](https://arxiv.org/pdf/2609.34651v4)

**Data, units and access conditions**

Training units are approximately 100K textured meshes from TexVerse, PartNext and Objaverse. The 200 GSO test objects fall into island-count groups of 77/48/23/46/6. Held-out TexVerse groups contain 220/134/64 objects, totaling 418, at 10K–20K/20K–50K/>50K islands. Multiple renders remain correlated within an object; the six-object highest GSO group contributes 48 renders. The paper states training exclusion but does not list all object IDs or validation-set size. Source-asset and model access/licensing follow their respective official terms.

**Split, baseline and budget**

Merge and filter TexVerse, PartNext and Objaverse to approximately 100K textured meshes with 1024×1024 textures/CCMs, excluding excessive face counts and poor or severely fragmented UVs. Four canonical views use azimuths 0/90/180/270 degrees and elevation 5 degrees; each training step samples 0/1/2/4 projected views with mixed shaded/albedo illumination. Train on 8 A800 GPUs, batch 16/GPU, for 170K steps. Evaluate 200 GSO objects declared disjoint from training, using identical meshes/front-reference images and full-direction albedo renders including top/bottom. An additional 418 held-out TexVerse objects test high island counts. Inference uses Kiss3dGen views, coarse projection and 28 Euler steps. On one A100-80GB at batch 1, denoising alone takes 36.40 seconds/18.04 GiB at 1024² and 13.38 seconds/15.20 GiB at 512². The8-bit AdamW uses LR1e-5,weight decay1e-4,betas(0.9,0.999) and gradient clip1.0,with bf16 and gradient checkpointing. The frozen FLUX VAE downsamples spatially by8 with64 latent channels;noisy/coarse UV concatenate into128 input channels and64 output channels. DINOv2 ViT-L/14 includes registers;CLIP is ViT-B/32.

**Metrics and comparison conditions**

Global albedo PSNR/SSIM/FID/KID; preserve the printed Table 1 KID values, while Table 8 explicitly labels KID×10^4, so harmonize scaling before cross-table comparison. The seam protocol matches strips one texel inside the two UV charts of a shared surface edge. GT-referenced discrepancy is the absolute difference between predicted and GT cross-seam RGB-jump magnitudes, with RGB in [0,1]. Union projection masks define visible/unseen regions for masked PSNR/SSIM/LPIPS improvements. Island-count trends use per-image metrics while retaining object counts.

## UniTEX: Universal High Fidelity Generative Texturing for 3D Shapes

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_UniTEX_Universal_High_Fidelity_Generative_Texturing_for_3D_Shapes_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Input is a textureless mesh and one reference image; output is complete RGB/diffuse texture. Stage 1 uses six orthographic 512² views; stage 2 consumes partially colored points and a 3D color field. Keep artist-created meshes separate from Craftsman/Hunyuan-generated meshes. Query points, UV texels, rendered views, mesh objects and preference choices are distinct units. Main text supplies no total training N, complete split or object-level leakage inventory; citing the Meta TextureGen evaluation setting does not identify this study's full object list. The author repository provides FLUX texturing/delighting implementations; underlying model, asset and data permissions remain separate.

**Split, baseline and budget**

Artist-created meshes follow the Meta 3D TextureGen evaluation setting; generated meshes come from Craftsman and Hunyuan3D 2.0, with separate visual/semantic and preference evaluations. Refinement holds stage-1 images fixed and compares Paint3D-UVpaint, TexGEN and LTM, separating valid-UV from invisible-UV regions. The TF ablation directly queries the whole object without partial-texture blending, a distinct protocol from refinement Table 2; some ablations use fewer training iterations. Drop-training cost uses A800, batch 4 and equal iteration counts: 38.76→21.50 seconds/step and 69.2→53.6 GB. Main-text totals for training objects, exact train/validation/test splits, whole-system inference time and rater/question counts are unspecified. Drop-training Table3 matches iteration counts;training-step cost and complete inference time remain separate. TF Table4 queries the full object with partial-texture blending disabled;Table2 preserves projected texture and evaluates unseen UVs. Match masks and blending within each table.

**Metrics and comparison conditions**

Artist-created meshes use CMMD/FIDCLIP/CLIPscore/LPIPS; generated meshes use CLIPscore and preference share. Refinement Table 2 uses PSNRuv over all valid UVs and PSNRuv* only over invisible regions, separately from rendered PSNR/SSIM/LPIPS. TF Table 4 removes partial blending and reports UV and rendered PSNR. Drop-training seconds/iteration and GB measure training cost. Match inputs, rendering, masks and units within each table; retain the original population boundaries of preference percentages.

## Image-Guided Geometric Stylization of 3D Meshes

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Input is a fixed triangle mesh plus 4–12 style images; output is a stylized mesh with preserved face connectivity. Counts of 2K–20K describe vertices per mesh, 500 describes encoder-fitting image/latent pairs, 8 describes user-study tasks and 32 describes participants. Reference styles, source shapes and PartField semantic parts belong to different stages. Main text does not provide a complete train/validation/test or cross-style leakage inventory; check source-material rights individually. The paper supplies the GeoStyle project entry; quantitative interpretation follows the conference body.

**Split, baseline and budget**

Source meshes typically contain 2K–20K vertices. Train rank-16 LoRA with 4–12 references, fit the approximate encoder on 500 render–latent pairs, and optimize each asset through coarse/fine stages. The 5 baselines yield 6 compared methods: Paparazzi, Neural 3D Renderer, MeshUp, Text2Mesh and TextDeformer. The last two replace text embeddings with CLIP features from the same references; MeshUp uses Textual Inversion and DeepFloyd-IF. Each of 32 participants ranks 8 tasks on 3 criteria, then ranks are converted to descending scores. Tasks are shape/style cases; raters and views remain separate units. Main text omits complete GPU, LoRA/coarse/fine iteration budgets, total runtime and source/style access/split inventories.

**Metrics and comparison conditions**

User study assesses geometry alignment, content preservation and aesthetic style transfer. Ranks become descending scores, summarized graphically for 6 methods in Figure 6. Encoder, cage and symmetry ablations, joint text/image conditioning and localized editing are qualitative. Add outside-region vertex displacement, face flips/self-intersection rates and source-topology preservation when comparing editing: fixed connectivity, valid embedded surfaces and perceived style are separate endpoints. Main text gives no exact score table, confidence intervals or error bars.

## HandDreamer: Zero-Shot Text to 3D Hand Model Generation using Corrective Hand Shape Guidance

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Rosh_HandDreamer_Zero-Shot_Text_to_3D_Hand_Model_Generation_using_Corrective_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Text plus a specified MANO pose/shape produces a NeRF and exportable mesh. The 45 text conditions/3D models, 5400 rendered views, 30 user-study prompts and 50 participants are distinct units. Main text does not identify full per-case lists or overlap between objective and human-evaluation prompts. The method uses pretrained SD1.5/ControlNet1.1 and MANO priors, with no newly trained diffusion foundation model's paired 3D training set in this experiment. Account for correlated renders and upstream-prior data coverage. MANO models, diffusion weights and threestudio dependencies have separate official access/licensing conditions.

**Split, baseline and budget**

The paper uses A6000 48 GB: 2000 initialization steps take approximately 15 minutes; 8000 SDS steps take approximately 45 minutes/30 GB. Same-pose initialization can be reused across prompts; changing poses requires rechecking. Objective evaluation has 45 prompts/45 models, rendered at 5400 equidistant views, or 120 per model. FID references come from a pretrained diffusion model. User study has 50 volunteers aged 21–35, 30 prompts and 8 methods, with blinded randomized videos scored from 1 worst to 8 best. Pinned source defaults to 24000 total steps and 2000 warmup; its README separately describes 10000 steps at approximately 45 minutes. Preserve these boundaries alongside the paper's 2000+8000 protocol. Exported meshes have approximately 300K vertices before separate rigging.

**Metrics and comparison conditions**

CLIP-L14 measures text/render alignment; FID compares renders with diffusion-generated reference images; HPSv2 is a learned preference proxy. Human ratings separately assess geometry, texture and text consistency on a 1–8 higher-is-better scale. Three-component ablations report CLIP-L14 and illustrate side-view geometry. Physical hand shape, joint/bone correctness and view consistency require geometric endpoints; distributional image scores and subjective rankings have their own scope. Group multiview observations by the 45 models.

## TeHOR: Text-Guided 3D Human and Object Reconstruction with Textures

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Nam_TeHOR_Text-Guided_3D_Human_and_Object_Reconstruction_with_Textures_CVPR_2026_paper.pdf)

**Data, units and access conditions**

One observed image and its extracted descriptions produce a reconstruction of the same human/object scene. Open3DHOI over 2.5K images/133 categories and BEHAVE approximately 4.5K test images/8 total subjects/20 total objects are distinct units; classes and frames are not independent scene counts. The paper provides no complete object-overlap list, non-contact-subset N or leakage audit of every upstream prior. VLM descriptions, human/object initial geometry and background come from different models. Dataset, SMPL-X, diffusion and reconstructor access terms apply separately.

**Split, baseline and budget**

Open3DHOI is evaluation-only, with over 2.5K images/133 object categories. BEHAVE uses its official approximately 4.5K-image test set; the full dataset has 8 subjects/20 objects, separate from test-image counts. All comparisons share Multi-HMR human, InstantMesh object and ZoeDepth pose initializations, and align the human root to GT before CD evaluation. Main results use contact-adjusted meshes; dagger results use Gaussian centers without SMPL-X contact F1. The non-contact subset is selected using GT absence of contact, with exact N unspecified. Pinned source configures 200 steps, init_train_step 50 and 512² training/800² testing, enabling SDS/contact/collision after the gate. Main text does not fully specify total runtime, hardware or upstream costs. The paper’s main tables use adjusted meshes and measure contact F1 only on SMPL-X topology;the Gaussian-center dagger branch retains its defined CD/Collision endpoints. The read main postprocessing call uses default top10/0.2,while the model translates all human/object vertices separately;preserve the version bridge to the paper’s contact-region vertex adjustment.

**Metrics and comparison conditions**

CDhuman/CDobject compare predicted and GT surfaces in centimeters after human-root alignment. Contact is F1 over SMPL-X vertices within 5 cm of the object, requiring GT-compatible topology. Collision measures human vertices inside the object mesh; retain printed 0.xxx table values and label any conversion to percentages. Dagger Gaussian-center and mesh geometric errors have different endpoints; dagger has no contact F1. Input-view reconstruction, semantic plausibility, non-contact cases and executable physical tasks need their respective evaluations. For a nonempty active-contact set,Eq3 factors into the active fraction times its mean nearest distance;an empty active set gives loss0.record both to separate the local attraction range from alignment quality. Preserve the10cm optimization gate,5cm mesh/contact-evaluation threshold and the release’s default0.2 coordinate threshold separately,and bridge them after matching coordinate scale.

## ELITE: Efficient Gaussian Head Avatar from a Monocular Video via Learned Initialization and Test-time Generative Adaptation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Youwang_ELITE_Efficient_Gaussian_Head_Avatar_from_a_Monocular_Video_via_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Input is a monocular person video and FLAME tracks; output is a controllable Gaussian avatar of that identity. NerSemble-V2 supplies multiview/expression prior data, with 334 as the largest training-ID ablation. INSTA supplies talking-video tests; 3 real supervision frames, 600 held-out frames and generated images are separate units. Main text does not list total INSTA identity N, per-identity frame indices, Ngen or a full upstream train/test identity-similarity audit. Group results by identity instead of treating 600 consecutive frames as independent people. FLAME, video and SD-Turbo access/licensing remain separate.

**Split, baseline and budget**

MGPM trains on synchronized multiview NerSemble-V2 videos; the largest ablation uses 334 identities, while approximately 400 denotes dataset scale. INSTA uses 3 supervision frames per identity, excluding the final 600 frames. Self re-enactment is quantitative over those 600 driving frames; cross re-enactment uses other sequences and is mainly visual. Stage 2 adds generated images; main text omits Ngen, complete adaptation steps and hardware. Avatar creation takes approximately 20 minutes per identity versus CAP4D 400 minutes, a 20-fold ratio. Image enhancement takes 0.3 versus 18 seconds, a separate 60-fold ratio. Track offline tracking, prior/enhancer training and per-identity costs separately.

**Metrics and comparison conditions**

Self re-enactment uses PSNR/SSIM/LPIPS and identity CSIM; final-avatar CSIM and enhancer-image CSIM are separate evaluations. Cross re-enactment and unseen-view/expression behavior are mainly visual, without a full independent quantitative population in main text. Keep seconds/image, minutes/identity and offline training/tracking budgets separate. Training-ID/frame-count ablations show quality/time tradeoffs; preserve graph trends without inventing exact untabulated means. Fix FLAME tracking,real-frame indices,clean-reference selection and generated-view/expression distributions. Compare enhancer-image CSIM,final-avatar CSIM and extreme-view geometry separately. Aggregate self/cross re-enactment by identity,and report real frames,generated frames and offline prior/enhancer training as distinct information and budget sources.

## Realiz3D: 3D Generation Made Photorealistic via Domain-Aware Learning

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Sobol_Realiz3D_3D_Generation_Made_Photorealistic_via_Domain-Aware_Learning_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2605.13852v1)

**Data, units and access conditions**

The 120K count denotes training assets; 4 views/asset and 2×2 grids are correlated renders. Photorealistic training images are base-model generations, separately from captured photographs. The 40 evaluation objects, 20 held-out tuning objects and 42×4=168 curated ImageNet references are distinct populations. The read version does not provide full internal-asset/base-model access rights or complete training splits; upstream exposure to reference objects/categories has no independent leakage audit. Normal/position maps and text generate RGB views projected onto a supplied mesh; LGM supplies 3D lifting for the text-multiview branch. View/reference counts are not independent asset counts.

**Split, baseline and budget**

Use 120K internal synthetic 3D assets with 4 orthographic 512² views and normal/position maps per asset. The photorealistic pool is generated by the same base T2I model using identical prompts and 4 images/prompt; training restricts attention within each image and removes view-direction text. Evaluate 40 Sketchfab objects; another 20 held-out objects tune domain switches once. ImageNet references use LLM-selected 42 categories and CLIP-selected 4 validation images/category, segmented into 168 reference images; retain class/object grouping. Train on 64 H100 GPUs, batch 8, lr 5e-5 for 10 epochs, with separately trained adapters using 3 epochs. Global/per-GPU batch convention is unspecified. Sampling uses 50 DDIM steps; under 1 hour describes once-only tuning, not per-example or end-to-end inference latency. Appendices C/B of the same read PDF select layer cutoffs over0–40% in10% increments,then time cutoffs over800–1000 in50-step increments,using20 held-out objects once. SDEdit injects shared grid noise at500 and denoises images independently;separate that baseline from50-step multiview DDIM generation.

**Metrics and comparison conditions**

For texturing, project generated images onto the mesh and re-render the same views; PSNR/SSIM/LPIPS measure self-reprojection consistency. Text-multiview evaluation first lifts with LGM. FIDB/KIDB use same-prompt base-generated photorealistic references; FIDI/KIDI use curated ImageNet references, measuring prior preservation and distributional distance to a limited photographic pool. CLIP measures text alignment. These are separate from measured geometry GT or PBR-parameter errors. No confidence intervals are reported for 40 objects/168 curated references; preserve both population units.

## REVIVE 3D: Refinement via Encoded Voluminous Inflated prior for Volume Enhancement

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2604.27504v1)

**Data, units and access conditions**

The 2,232 count denotes test input images spanning humans, animals and characters, selected for little shading/occlusions and related flattening failures; paired 3D ground truth is unavailable. ModelNet40 supports category-level metric sanity checks. Roughly 100 Art3D images and qualitative Edit3DBench editing examples are separate populations. The read version does not give per-image provenance/licenses, duplicate-family splits or complete access terms for the new set; upstream backbone exposure to characters/images has no independent audit. Outputs are explicit meshes. Rendered views, participants, images and ratings remain different units.

**Split, baseline and budget**

A training-free plug-in with global/local inflation c=1.5, t0=0.8, guidance 7.0 and 50 steps by default. Authors report about 3 minutes/image on an RTX6000 Ada: roughly 2 minutes for Stage 1 and 1 minute for Stage 2; retain segmentation, backbone and upstream pretraining costs separately. A newly collected 2,232-image challenging flat-image set is evaluated, with roughly 100 Art3D images used for additional analyses. The user study has 51 participants rating Quality/Volume/Details on 5-point scales for rotating renders from 6 methods on 10 randomly selected challenging images. The appendix reports 918 individual ratings; participant-to-image allocation is incompletely specified, so retain that reported count. Full parameter-selection splits, repeated seeds and confidence intervals are unspecified. Save global/local c,initial noise,backbone,masks and seed as a joint profile. For the same input and masks,compare the prior,refined mesh and mesh after measurement repair,recording Stage1/Stage2 time and mesh states separately. Preserve the distinct units of51 participants,10 images,6 methods,3 questions and918 reported ratings;check the participant×image×method×question allocation table separately.

**Metrics and comparison conditions**

Compactness C=36πV²/S³ and NA=1−H(p)/log128 use volume/area and an area-weighted 128-bin spherical face-normal histogram. High C indicates compact volume; low NA indicates dispersed normals. Merge meshes, center at the centroid and scale the longest oriented-bounding-box side to 1. Valid watertight meshes use analytic V/S; other meshes use pitch 0.02 voxels, hole filling/closing and the largest 6-connected component before measuring V/S and clipping C to [0,1]. Processing can erase fine holes/fragments, and spherical inflation can improve volume proxies. Pair them with Uni3D/ULIP image–point-cloud cosine and input semantics. Check rotation sensitivity of fixed directional bins; these scores do not measure GT Chamfer accuracy. Report valid and failed counts separately for analytic V/S and the voxel fallback. Fallback filling/closing,largest-component selection and boundary-face area after marching-cubes failure change the measured object. ModelNet40 statistics exclude meshes with loading or metric failures;retain original and excluded counts by category. NA uses128 fixed directional bins;also apply rigid rotations to the same mesh and report the score range to check directional-discretization sensitivity.

## AnchorFlow: Training-Free 3D Editing via Latent Anchor-Aligned Flows

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html) · [PDF](https://arxiv.org/pdf/2511.22357v1)

**Data, units and access conditions**

The 100 count denotes editing samples/tasks with instruction, source 3D, source image and target image: 20 each for action change, addition, removal, replacement and style change. Source geometry is from Objaverse-XL. Frontal-view/editability selection introduces conditioning bias; 100 tasks need not be 100 independent design families. Targets are image-editor generations, with no vertex-aligned edited 3D GT. Upstream image-model exposure and source-family overlap have no independent audit. Exact sample versions and weight/API/asset usage rights require separate access terms; the method description does not grant dataset rights.

**Split, baseline and budget**

Defaults: T 50, source guidance 3.5, target 7.5, nmin 1/nmax 41. Also compare (nmax,target)=(35,5.0)/(37,6.0)/(41,7.5). Eval3DEdit has 100 samples, 20 for each of 5 categories. Objaverse-XL source shapes pass aesthetics ≥7.0; Gemini2.5Pro generates categories/instructions, an 8-view selector picks a source, and Nano Banana generates targets. Final curation prioritizes frontal source conditions. Authors report 26.71 seconds per 3D edit on H100(96GB); condition-building text/vision API work, sampling variation and resource rights require separate accounting. No new model training is needed; complete independent parameter-selection splits, family-leakage audits and multi-seed intervals are unspecified. The v1 Eq10 gradient contains(2−t);literal substitution into Eq11’s additional(2−t) produces a squared factor,while Algorithm1 uses it once. At t=.5 with the same specified δ,the coefficients are2.25/1.5;an unspecified step-size convention cannot establish equivalence. With the anchor term enabled,the author-release branch additionally sums a velocity difference and an anchor regularizer;compare steps after fixing signed dt,scheduler sigma,model-t normalization and the anchor switch.

**Metrics and comparison conditions**

EVA02-E-14-plus CLIP: render 6 views/edited mesh at 512×512, 15° elevation and radius 2.4. Average CLIPimg against the generated target image and CLIPtxt against a target caption constructed from the source caption plus instruction. The paper treats CLIPimg as an identity proxy; its measured endpoint is target-image alignment. Add source-mesh correspondence on unchanged regions, back-side correctness and edit success. The 100 tasks×6 views are correlated observations: group by task and the 5 categories, separating view similarities from face/vertex correspondence errors.

## Are We Ready for RL in Text-to-3D Generation? A Progressive Investigation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tang_Are_We_Ready_for_RL_in_Text-to-3D_Generation_A_Progressive_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The 8,400 count denotes training text prompts; 800 and 249 denote random/challenging evaluation objects. MME-3DR comes from 105-category Toys4K and groups cases into 5 types: spatial structure, mechanical affordances, biological/organic shapes, rare world knowledge and stylization. These evaluations share a source, so retain that dependence. Objects and their 6 renders are separate units. Captions come from several 3D sources; complete prompt/instance deduplication, family splits and upstream exposure are unspecified. Toys4K, backbone, reward weights and code have separate access/license terms; no new data or weights are acquired. Both the800-object and249-object evaluations derive from Toys4K. Six views specify4800 and1494 render positions,respectively;aggregate by object/source family and avoid summing them as independent assets without ID intersections. Track8400 training prompts,8 descriptions/group,objects per description and valid views separately,and distinguish backbone-pretraining exposure from RL-prompt deduplication.

**Split, baseline and budget**

Train on 8,400 short-caption prompts, sampling G=8 descriptions/prompt and one 3D object/description; basic comparisons use 1 policy update/iteration. Rewards, dynamic sampling, token aggregation, KL/clipping and Hi-GRPO are compared incrementally: attribute gains to the actual sequence of changes. Evaluate 800 randomly selected Toys4K objects and 249 challenging MME-3DR objects from Toys4K. Authors state the difficult objects are excluded from existing generation-model/RL training; complete family overlap and pretraining exposure have no independent audit. Reward evaluation uses 6 views/object. Full GPU-hours, iteration counts/λ and every algorithm hyperparameter are not specified in the read conference body. Fix within-group prompt/description/asset order,valid samples and reward-failure masks before comparing max/mean view aggregation. The single-stage release concatenates semantic and mesh tokens and averages loss over all valid tokens. For response lengths1 and9,their weights are.1/.9,versus.5/.5 under per-response averaging;this is a given-length example. The two-stage method additionally needs separate high/low groups and λ feedback,with complete call/GPU budgets recorded independently.

**Metrics and comparison conditions**

CLIP measures text/render semantics; KDincep/KDdinov2 and FDincep measure rendered-feature distributions. Tables multiply KD by 100; preserve this scaling and its separation from geometric error. Max aggregation over six-view HPS/Unified rewards favors the best view; Qwen multiview consistency and point-cloud part judges address additional endpoints. Retain worst/mean-view behavior, unseen prompts and judge disagreement. Rendered CLIP on mechanical-affordance categories does not verify joint motion, physical feasibility or causal reasoning. Match backbone, rendering/material settings, prompts and training budget across reward/algorithm comparisons. The release’s exp(ℓ−stopgrad(ℓ)) has forward value1 and derivative1 with respect to ℓ,so it retains a policy-gradient signal. This differs from retaining old-policy log-probabilities for repeated clipped updates. Compare the local gradient of one on-policy update at ratio=1 separately from repeated updates and clipping-region behavior. A reward-function exception assigns that component a constant.5 across the batch in the selected branch;group centering can cancel a constant component,so separately report failures and missing scores.

## Circular-DPO: Aligning Multi-Stage 3D Generative Models via Preference Feedback Loop

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Li_Circular-DPO_Aligning_Multi-Stage_3D_Generative_Models_via_Preference_Feedback_Loop_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The 1,000 count denotes initial preference prompts, with 9 ranked assets each; the actual fixed training-pair count is unspecified. The 100 test prompts comprise 30 original-library and 70 generated expansions. Complete DreamReward/3DRewardDB instance/text overlap, train/validation/test splits and upstream exposure are incompletely specified in the read body; group semantic families for leakage control. 20 denotes participants, 6 assets/person and 5 both rating dimensions and scale levels. Conference metadata uses Jiarui Ma; the read conference PDF cover prints Jirui Ma. Preserve both versioned bylines. Dataset and backbone rights require separate checks. 1000×9 gives9000 prompt–asset ranking records;record unique assets,sampled pairs and pairs retained after w1 filtering separately. Preserve original asset,SLAT and re-encoded sparse IDs for each pair to trace structural supervision through conversion. Group the100 test prompts by original source and semantic family.

**Split, baseline and budget**

Start with DreamReward: 1,000 prompts×9 ranked assets/prompt, sampling higher/lower-ranked same-prompt pairs. A fixed offline dataset supports one GL→asset resampling→GS optimization round; indefinite self-improvement is unevaluated. Test 100 prompts: 30 from 3DRewardDB and 70 expanded by Gemini2.5Pro using the full collection; deduplicate semantic source/family groups. 20 experienced 3D modelers each assess 6 random assets on 5 criteria using 5-point scales plus overall preference. The 120 participant–asset evaluations need not denote 120 unique assets. The read body lacks full hardware/runtime, exact pair counts/retention rates and uncertainty intervals. w2=σ(reward gap)/E_D[σ(reward gap)] enters the logsigmoid inside its βT multiplier. Retain the normalization population D,pre/post-filter samples,βT and margin distributions. Unit mean weight over the same D is a separate condition from its mean in a current batch or retained subset. Match stage updates,decode/voxelize/encode calls and retained-pair counts when comparing feedback circulation.

**Metrics and comparison conditions**

ImageReward, HPSv2, Reward3D and CLIP assess rendered/multimodal preference and text alignment. Human criteria include text-asset alignment, 3D plausibility, texture/geometry details and text-geometry alignment. Match prompts, renderer, views and backbone for GL/GS/data-loop comparisons; complete view/seed conventions are unspecified. Pair-filtering/weighting rewards may correlate with test judges: retain independent human evaluation and geometric validity. Reward values do not measure GT topology or physical utility directly. Interpret negative rewards with raw scores/differences, avoiding unsupported relative percentages.

## Multimodal Semantic Bias Mitigation for Diverse Text-To-3D Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Min_Multimodal_Semantic_Bias_Mitigation_for_Diverse_Text-To-3D_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The 160 and 300 counts denote evaluation prompts; 8 and 3 denote protocol groups. Expansion counts 0/1/4 and training fractions 50%/100% are distinct from independent asset counts. MATE single-object groups are Basic/Refined/Complex/Fantastic; multi-object groups are Grouped/Action/Spatial/Imaginative. CFD supplies synthetic asset teachers, while GPT-4 and human filtering jointly define the prompt pool. Full new-pair counts, source families, train/validation/test deduplication and upstream overlap are unspecified. Evaluator, CFD, TRELLIS, HPSv2 and generated image/mesh access rights require separate checks; no datasets or weights are acquired.

**Split, baseline and budget**

Evaluate 160 MATE-3D prompts in 8 overall-quality groups and 300 T3Bench prompts in 3 groups: single objects, single objects with surroundings and multiple objects. T3 uses 512×512 renders at 5 focal lengths: 3.0/4.0/5.0/6.0/7.5. Use TRELLIS training strategies on A6000-48GB. Table 4 reports about 25h for 100% samples/4 expansions, 13h for 100%/1 expansion and 10.5h for score- or gradient-selected hard 50%/1 expansion. These reported synthesis/fine-tuning settings are separate from per-asset latency. Exact pair/step counts, seeds, manual curation effort and evaluation-prompt isolation are incompletely specified. Use minimal text substitutions for the same mesh to measure evaluator sensitivity. Separately change prompts under fixed seeds and generation budgets to inspect actual local-part and relation changes. Log wh/wl preservation,GPT-4 expansion,manual filtering,CFD teaching,HPS selection and student fine-tuning by stage;keep a test prompt and its expansions within one source-family split.

**Metrics and comparison conditions**

MATE-3D group-mean overall quality and T3Bench quality/alignment have different scales. T3 maps original quality [−2.5,2.5] and alignment [1,5] to [0,100]. Word importance measures evaluator-score sensitivity to token embeddings; its magnitude does not establish causal generator bias or error against ideal ϕ. Match evaluator, renderer and focal lengths, adding independent judges, human part checks and unseen semantic families. Keep quality/alignment scores, gradient distributions and GPU-hours separate from measured surface topology or GT geometry error. Retain valid counts for each of MATE’s8 protocol groups over160 prompts;list T3’s3 groups over300 prompts separately. Fix5 focal lengths and512×512 renders before comparing external judges and human part checks. Aggregate gradients by word length,tokenization and prompt type,and interpret sensitivity alongside actual generation changes.

## Think-Then-Generate: Structural Chain-of-Thought Reasoning for Consistent 3D Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_Think-Then-Generate_Structural_Chain-of-Thought_Reasoning_for_Consistent_3D_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The 100 count denotes text prompts, 16 CLIP evaluation views/object and 50 total objects across two 3D sources, not 50 per source; 256×256 is the image-input resolution. 30 denotes participants, 120 frames/object and 3 human-rating dimensions; these do not multiply into independent assets. 2 high-resolution Google Images examples support qualitative displays, separately from the 50 geometry-GT objects. Input/sample IDs, complete random splits and upstream exposure are unspecified. ChatGPT, MLLM/image-teacher versions and dataset/asset/API terms require separate checks.

**Split, baseline and budget**

Text evaluation uses 100 ChatGPT-generated prompts with 16 uniformly sampled 360° azimuth views/object and mean CLIP. Image-to-3D uses 50 objects jointly selected from GSO/Objaverse-XL, with one 256×256 input each. Compare 5 text-to-3D and 2 image-to-3D baselines using official/threestudio defaults with shared parameters/seeds. Extra MLLM calls, DDIM candidates, rounds/thresholds, transition windows, λ and Top-K require separate budget accounting. 30 participants assess alignment/quality/multiview consistency from 120-frame turntables/object. Full scale anchors, trial allocation, uncertainty and end-to-end time are not specified in the read body. With n candidates and m judges,one selection contains m×n candidate ratings and m votes;batching and caching can change request counts. Fix candidate/reflection counts,teacher versions,tie rules and call costs before comparing planning,correction and feature constraints.

**Metrics and comparison conditions**

Text uses CLIP ViT-B/32, B/16 and L/14 averaged over 16 rendered views. Higher means can reflect global semantic/appearance improvement: separately measure worst views, duplicate parts and cross-view correspondence. The image-conditioned branch uses CD/VolumeIoU for geometry and PSNR/SSIM/LPIPS for image quality. Match normalization, sampling, cameras and materials; full conventions are unspecified. Cross-view U-Net feature proximity is a semantic proxy, separate from GT geometric correspondence or hidden-surface guarantees. Human alignment/quality/consistency and geometric endpoints remain separately reported. If the selected scalar-feature lists for the same word are[0,1] and[1,0],direct rank alignment gives Euclidean distance√2,while optimal pairing gives0. This is a conditional set-permutation example. An implementation comparison must specify view/token axes,Top-K order,visibility and correspondence.

## Photo3D: Advancing Photorealistic 3D Generation through Structure-Aligned Detail Enhancement

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liang_Photo3D_Advancing_Photorealistic_3D_Generation_through_Structure-Aligned_Detail_Enhancement_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Photo3D-MV contains 10K objects across 373 of LVIS’s 1.2K categories. Four orthographic images/object and generated geometry/latents are correlated supervision, separate from independent asset counts. GPT-4o supplies enhanced images and TRELLIS supplies base geometry; these are separate from observed hidden surfaces or complete-surface texture GT. The 400 scanned assets and 1,000 curated ImageNet images form separate test pools, modified by aesthetic selection/foreground completion. Training/test instance/category overlap and upstream exposure lack complete audits. Check source data, API outputs, models/decoders and weight rights separately. The author resource notes possible size/orientation mismatches between some grids and meshes. Link original grids,cameras,mesh IDs and any re-edited versions. Manage the external400/1000 test populations separately from the release grid-training95/5 ID split,and check asset/prompt families;an ID-tail split alone does not test independent geometric generalization.

**Split, baseline and budget**

Use 8 H20 GPUs and AdamW. Train TRELLIS 1.1B for 100K steps, batch 1/lr 1e-4; the Objaverse-pretrained text-conditioned TexGaussian for 10K steps, batch 5/lr 4e-4; Step1X texturing for 10K steps, batch 1/lr 1e-4. Inputs/outputs are 512×512; DINO matching upsamples to 1024. Select 400 scanned GSO/OmniObject3D/DTC assets by aesthetics and another 1,000 ImageNet images by aesthetics, with Gemini-2.5-Flash foreground completion and BLIP-2 captions. Twenty people rate realism on a 1–5 scale; the table specifies 20 objects/method. Full trial allocation, global/per-GPU batch convention, GPU-hours and image-API costs are unspecified. Fix the same Step1X-3D-generated geometry when comparing TexGaussian with its enhanced variant,then vary texture training. TRELLIS updates both its flow and3D decoder,whereas Step1X texturing freezes the2D decoder. Release examples also distinguish decoder checkpoints and optional DINO injection;record how those input conditions map to the formal training profile.

**Metrics and comparison conditions**

CLIP/KID assess render/input-image fidelity and feature distributions; MANIQA/MUSIQ estimate rendered quality, and NIMA/Aesthetic estimate aesthetics. Gemini-2.5 supplies model-pair preferences; human realism uses 1–5 ratings. Aesthetic selection and test aesthetics are related: retain selected/original-input groups. One-way maximum patch matching allows several predicted patches to reuse one target patch, without explicit positional or one-to-one constraints. Add surface correspondence, silhouettes, occlusion and relighting/material tests for structural/PBR preservation. Keep geometry/appearance endpoints, 20 objects/20 participants and compared preference pairs as separate units. Ladapt uses shared crop locations to retain local spatial correspondence,while Lmatch relaxes patch position. Add target-patch coverage,reused-match rates and silhouette/depth/normal comparisons on fixed geometry. Retain masked and empty-foreground-skipped view counts to distinguish per-view from per-patch averaging.

## ViLearn: Accelerating Training Convergence of Image-to-3D Generation via Visibility Learning

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_ViLearn_Accelerating_Training_Convergence_of_Image-to-3D_Generation_via_Visibility_Learning_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The 270K/1.1M counts denote training samples, 0.39B/1.1B model parameters and 256/1024/2048/4096 shape-latent tokens. Visible-point queries and shape-token counts are distinct. The 1,100 evaluation images include 510 Hi3DEval multi-object compositions and 590 AI-generated characters/animals; these need not be equally many independent assets or unseen training families. GT-visible surfaces/cameras support training preprocessing; the inference 1/3 ratio comes from training statistics. Complete asset versions, instance/family/category splits, upstream exposure and source access/license terms need separate checks.

**Split, baseline and budget**

Use AdamW lr 0.0001, 32 A800 GPUs and BF16. The 0.39B ablation uses 270K samples for about 8 days; 1.1B scaling uses 1.1M samples for about 17 days, matching the same-size baseline’s training conditions. Ablation token progression is 256 at 0–20K steps→1024 at 20K–40K→2048 at 40K–110K; scaling adds 4096 at 80K–110K. Evaluate 1,100 inputs=510 Hi3DEval+590 AI images. Visibility grouping is precomputed during data preparation; separate preprocessing and upstream model costs. Global batch, full data splits/seeds and active GPU-hours are unspecified. Compare training steps to a specified metric threshold. At25K the model is in the1024-token stage,while at110K it uses2048 tokens;late scaling further uses4096. The110/25=4.4 ratio compares steps to a matched metric threshold across progressive stages. Report each stage’s actual batch,mean step time,VG preprocessing and consumed samples/tokens before calculating wall-clock or training-FLOP cost ratios.

**Metrics and comparison conditions**

Floaters counts disconnected 3D mesh components; table aggregates are separate from success percentages. Fix small-component thresholds/cleanup. IS-AS compares MoGe-2 estimated input normals with DINOv2 cosine features of mesh-normal renders over 512 canonical viewpoints, reporting the maximum. This permits best-rotation alignment; additionally report fixed input-camera behavior. GP/GD judges are trained on human/GPT-4o scores and rate geometry plausibility/details from 360° renders, separately from hidden-surface GT. Convergence speed denotes training steps to a matched metric threshold; per-step cost, inference latency and full preprocessing have separate budgets. IS-AS takes the maximum similarity over512 canonical views. Report fixed-input-camera and best-view scores separately,and measure the winning view’s angular displacement from the actual camera. Fix cleanup/small-component thresholds for Floaters and relate the score to raw component counts,hidden-region geometry and GP/GD evaluation.

## MeshMosaic: Scaling Artist Mesh Generation via Local-to-Global Assembly

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xu_MeshMosaic_Scaling_Artist_Mesh_Generation_via_Local-to-Global_Assembly_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The 310K count denotes training meshes; 90K is a component-annotated subset. Surface patches/components are separate from articulated semantic parts. Each of 3 test pools has 100 objects. The 16,384 points are per patch, whereas baselines use one set per whole object: match this conditioning budget. 27 denotes participants, 10 models, 5 methods and 4 criteria; rank scores are separate from asset counts. Audit training/test families, asset versions/rights and PartField/Michelangelo exposure separately. The code root LICENSE is AGPL-3.0; model/data rights have separate terms.

**Split, baseline and budget**

Initialize DeepMesh 0.5B. Train on 310K meshes, about 90K with component annotations, for 7 days on 32 H20 96GB GPUs; cosine lr 1e-4→1e-5, 9K-token windows with 50% overlap, temperature 0.5 and KV caching. Random partition count uses Nfaces/2000 times λ∈[0.5,2.5]; inference uses PartField defaults. Evaluate 100 objects each from ShapeNet, Thingi10K and Objaverse. 27 professionals judge 10 models across 5 methods and 4 criteria, assigning top-3 ranks 3/2/1 and 0 otherwise. Full splits/repeated seeds, aggregate patch costs and generation times are incompletely specified in the conference body.

**Metrics and comparison conditions**

Table 1 HD, CDL1 and ECD retain their raw units; only the CDL2 column is displayed ×10³. NC/F1/EF1 have their respective consistency/F-score conventions. Sharp-edge ECD/EF1 assess detail preservation, requiring matched thresholds, sampling and normalization. Full boundary/manifold/collision settings are unspecified. Human Neatness/Artistry/Similarity-to-GT/Detail-Recovery are mean top-3 rank points with a maximum of 3, separate from a 5-point satisfaction scale. Report points, faces/tokens, seam holes, distant symmetry and edit preservation alongside geometry fidelity, artist topology and semantic-part capability.

## PixARMesh: Autoregressive Mesh-Native Single-View Scene Reconstruction

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_PixARMesh_Autoregressive_Mesh-Native_Single-View_Scene_Reconstruction_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The 22,673 count denotes scene images, separate from independent rooms/objects. 3D-FRONT contains over 16K 3D-FUTURE meshes; assets can recur across images/rooms, calling for instance/asset-family leakage controls. The 100/156 scene counts support different object/scene protocols. The 4096/8192 object points, 16,384 global points and 10K evaluation points/mesh have distinct roles. Masks determine foreground instance existence; walls/floors are excluded. Keep image, asset and room units separate. Source datasets, Grounded-SAM/DepthPro/DINOv2, base models and weights have separate terms; the code root LICENSE is CC BY-SA 4.0. The README flattened training uses instance sampling so objects in crowded scenes retain sampling weight;22,673 remains a scene-image count. Record instance counts,reused assets and room IDs separately. Evaluation entries provide undecimated GT and aligned DepthPro inputs;map planar-decimated training targets and inference-depth preprocessing by version.

**Split, baseline and budget**

Train on 22,673 3D-FRONT scene images with 3D-FUTURE assets after planar decimation; evaluate object metrics on 100 scenes and scene metrics on 156. Use 8 H100 GPUs, AdamW lr 1e-4, 500 warm-up iterations and cosine decay: about 18h for BPT and 2 days for EdgeRunner. Sample 4096/8192 object points for BPT/EdgeRunner and 16,384 scene points. Augment vertical-axis rotation [−45°,45°], scale [0.75,1], shift [0,0.2] and depth jitter 0.02. Real Pix3D/Matterport3D/ScanNet inputs use PerspectiveFields camera estimates and qualitative results. Account separately for perception, per-instance AR and alignment time, and audit training families. The fixed README trains layout-only first,then the full AR sequence from that checkpoint;map the formal18h/2days training durations to both stages and their budgets. The README object-evaluation example uses GT layout+GT mask+predicted depth,while the scene example uses predicted layout+predicted mask+predicted depth;distinguish those entry points and individual table rows.

**Metrics and comparison conditions**

Sample 10K points/mesh with F1 threshold 0.002. CD/CD-S are displayed ×10⁻³ and F1 in percent. Object metrics normalize each mesh to a unit cube; scene metrics align assembled output using global scale+translation. These endpoints do not verify unaligned absolute metric scale/position. CD-S is directional coverage; fix its direction and missing-instance convention. The main scene row uses estimated inputs;the main object row requires its own mask/layout-input mapping. Table 3 uses predicted depth+GT masks,and GT depth/layout combinations are separate upper bounds. Compare joint/separate pose-shape prediction with distinct object geometry, scene completeness, collision and upstream-detection endpoints. The fixed evaluation helper obtains Euclidean distances from cKDTree and computes precision/recall with d²≤tau,default tau=0.002;the corresponding distance radius is sqrt(tau). get_normalized_pcd scales the longest bounding-box side to1;pose-token space[-1,1] is separate. The formal text states threshold0.002;match the squared-distance convention,normalization and caller parameters in comparisons.

## MANSION: Multi-floor lANguage-to-3D Scene generatIOn for loNg-horizon tasks

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Che_MANSION_Multi-floor_lANguage-to-3D_Scene_generatIOn_for_loNg-horizon_tasks_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Authors report MansionWorld with >1,000 buildings, 2–10 floors and >10,000 rooms. Buildings, floors, rooms and task variants are distinct units. The author repository links the official [MansionWorld entry](https://huggingface.co/datasets/superbigsaw/MansionWorld); check scene assets, customized AI2-THOR, floor-transition skills and data versions/licenses separately. T2D derives from RPLAN and ResPlan-1K is an external-distribution subset. MA uses geometric supervision, separate from text-only input; group variants by building/asset families. The 100% reachability endpoint concerns retained objects after pruning and does not establish full requested-object coverage.

**Split, baseline and budget**

Compare micro/macroIoU using a shared polygon→raster label pipeline on T2D/RPLAN. MA supplies GT room-centroid seeds and GT areas; end-to-end runs use Moonshot-v1-8k or Gemini-2.5-Pro separately. ResPlan uses a 1K subset mapped into CHD categories; CHD remains zero-shot without retraining, and nearly 50% exceed 8 rooms. Object placement uses 4 room types×10 runs/method plus 52 preference participants. Retrieval/delivery tasks use 10 trials each for 1/2/4-floor settings. Full LLM/API cost, seeds, geometric resolution and duplicate-family controls are incompletely specified. The selected fixed core validator has max_rounds2,core_size2.0 and enable_snap defaultTrue. Failed repairs or round limits can return normalized cores;the regular branch also snaps/quantizes. Map experiment launches,returned cores and final rejection checks explicitly.

**Metrics and comparison conditions**

MicroIoU aggregates pixels; macroIoU averages room classes. Shared rasterization still has finite-resolution effects: preserve coordinate/quantization conventions. Placement #Obj counts objects, with small items in parentheses; #CN counts collided object pairs, #OB out-of-bound objects and #Rch reachable floor objects in percent. Keep Realism/Diversity/Layout preferences separate from task success, retrieval progress and navigation progress. Cross-floor skills unload the current floor and load a target floor, providing high-level transitions; continuous stair dynamics and real-robot tasks have separate endpoints.

## SAGE: Scalable Agentic 3D Scene Generation for Embodied AI

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xia_SAGE_Scalable_Agentic_3D_Scene_Generation_for_Embodied_AI_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Paper policy data includes >28K pick-and-place demonstrations/264 unique objects and nearly 50K mobile demonstrations/50 scenes. Demonstrations, objects, scenes and repeated initial states are distinct units. The author [resource page](https://nvlabs.github.io/sage/) separately describes SAGE-10k as 10,000 scenes, 50 room types/styles and 565K generated objects; this resource collection is separate from the paper’s 50-training-scene task protocol. Exact resource version dates/licenses and complete splits require checks. Pose/category augmentations share scenes/generative teachers: group by scene/asset family for leakage control. SAGE-10k with10000 scenes/50 room styles/565K objects is the author resource-page collection;the paper nearly50K demonstrations/50 training scenes are task data. Preserve their versions and splits separately.

**Split, baseline and budget**

Use gpt-oss-120b for agent/tool language reasoning and Qwen3-VL-30B-A3B-Instruct for vision. Main scene comparison uses 10 scenes for each of 3 room types; critic ablations use 5 each, a different population. Instability means translation >0.2m or rotation >8° after 120 simulation steps; trimesh checks collision separately. IsaacLab/L40S policy evaluation uses 3 held-out scenes×90 random initial states. Pick-and-Place uses one policy and Mobile uses 4 stages. Complete generation/simulation/model/API budgets, physical calibration and all seeds/splits are unspecified. Pick-and-Place is mug→bowl;Mobile navigates to a coke can,picks it up,navigates to another desk and places it. Franka Panda and Omron LD-60 configurations are specified in simulation. Each of three held-out scenes has90 initial states;aggregate within scene before reporting the mean.

**Metrics and comparison conditions**

GPT-4.1 rates Realism/Functionality/Layout/Completeness. Collision is mesh-intersection ratio; stability is the fraction stable after short simulation under the 0.2m/8°/120-step criterion. Match masses, friction and collision geometry. Near-100% static stability does not establish grasp reachability, articulated/deformable dynamics or real-robot success. Policy success averages held-out scenes and 90 initial states; the privileged planner has full 3D access, while learned policies see partial RGB-D. Policy baselines remove critics, replace generated assets with retrieval and/or fix orchestration to emulate prior approaches, separately from official-code scene baselines. When the timestep is absent from the same setup,do not convert120 simulation steps to seconds. Match mass,friction,collision decomposition and fixture welding when comparing against Drake durations/displacement thresholds.

## Gen3R: 3D Scene Generation Meets Feed-Forward Reconstruction

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_Gen3R_3D_Scene_Generation_Meets_Feed-Forward_Reconstruction_CVPR_2026_paper.pdf)

**Data, units and access conditions**

10 mixed sources supply >300K calibrated multi-view scenes: RealEstate10K, DL3DV-10K, ACID, TartanAir, KITTI-360, Waymo, Co3Dv2, MVImgNet, Virtual KITTI 2 and WildRGB-D. MLLMs supply text. RE10K uses the official train/test split; other datasets randomly allocate about90% of scenes to training and the remainder to test. Geometry supervision comes from VGGT outputs. Scenes, sequences, frames and sampled points are distinct units; cross-source near-duplicates, teacher-pretraining overlap and split seeds are incompletely specified. Original dataset licenses/access/version conditions apply separately. The paper and [author project](https://xdimlab.github.io/Gen3R/) provide method entry points; a separate aggregate-data license and complete scene list are unspecified.

**Split, baseline and budget**

Train the adapter on 24 H20 GPUs at 560×560: 25 frames/15K iterations, per-GPU batch2/accum4, total192; then 49 frames/6K with batch1/accum8. Fine-tune the Wan2.1 image-camera model for 49 frames/8K iterations, batch4 on 24 H20; text dropout20%, camera dropout50%. Appearance: 200 camera-conditioned sequences each from RE10K/DL3DV. Geometry: 300 each from Co3Dv2/WildRGB-D and80 TartanAir sequences. All-view reconstruction uses those geometry sequences without camera conditions. Authors reimplement WVD under the same training strategy and use official implementations for other baselines. The 2-Stage baseline generates RGB on the same training data then applies VGGT; match conditions/budgets separately.

**Metrics and comparison conditions**

Evaluate RGB with PSNR/SSIM/LPIPS and VBench I2V Subject/Background/Imaging Quality, separately from geometry. Umeyama-align points to GT, FPS-sample20K from each cloud, and compute Accuracy/Completeness/CD, lower better. Aligned distances exclude absolute-scale assessment; report directed precision and coverage together. Camera control uses AUC@30 involving relative rotation/translation. Preserve camera-conditioned generation versus camera-free all-view reconstruction. VAE-only reconstruction, full diffusion and two-stage generation have separate endpoints.

## HOG-Layout: Hierarchical 3D Scene Generation, Optimization and Editing via Vision-Language Models

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_HOG-Layout_Hierarchical_3D_Scene_Generation_Optimization_and_Editing_via_Vision-Language_CVPR_2026_paper.pdf)

**Data, units and access conditions**

SceneEval-100 provides indoor text descriptions/constraints; 3D-FUTURE and Objaverse supply retrieved assets. Outputs are new layouts/renderings with object IDs, positions, yaw, scale and support relations. The100 evaluation scenes,30 edit prompts and15 participants are distinct units. No new layout-generating network is trained: pretrained LLMs/VLMs use rule/asset retrieval. Fix rule coverage, asset-family near-duplicates and benchmark overlap with the retrieval corpus. The paper cites original resources; complete rule/asset subsets, version dates and license/access conditions require source-specific checks.

**Split, baseline and budget**

SceneEval-100 supplies100 text scenes/10 room types/3 difficulties. Methods share GPT-4o and 3D-FUTURE/Objaverse assets. LayoutVLM receives this method’s object list and text, sharing retrieval conditions. GPT-5 rates SP0–100; LONG-CLIP-L measures image/text agreement. Editing:10 scenes/30 instructions;5 simple scenes with<5 objects and5 complex scenes with>7 objects; add/delete/move per scene. 15 participants rate10 scenes per method on a7-point scale; preserve reported means±dispersion, with participants and scenes as different repetition units. Complete hardware/API/token budgets, seeds and end-to-end timing boundaries are unspecified. Time rule/asset retrieval,VLM group generation and the Euler solver separately. Common SceneEval generation uses GPT-4o,while GPT-5 is the evaluator;retain the independent human7-point endpoint. Keep Table4 fixed-object-list retrieval experiments separate from Table1 full generation.

**Metrics and comparison conditions**

CNT/ATR measure object count/attributes; OOR/OAR measure object-object/architecture relations, percentages higher better. COLob/COLsc are object/scene collision percentages, lower better; SUP/NAV/ACC measure support/navigation/accessibility, higher better; OOB measures bounds violations, lower better. Report SP, CLIPsim and generation seconds separately. Eq10 sums per-object norms of net forces/torques; a small residual can include cancellation between opposing constraints, separate from individual constraint satisfaction. Support/collision proxies and VLM semantics have different endpoints from dynamics/robot closed loops. The Euler static force/torque residual sums constraint forces within each object before taking a norm. Report collision,boundary and support violations independently to test opposing-force cancellation. Record edit-completion latency by operation and object-density distribution.

## GaussianZoom: Progressive Zoom-in Generative 3D Gaussian Splatting with Geometric and Semantic Guidance

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_GaussianZoom_Progressive_Zoom-in_Generative_3D_Gaussian_Splatting_with_Geometric_and_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Mip-NeRF360 and Tanks&Temples supply real multi-view images/cameras and downsampled reference targets. Fix input/supervision resolutions and held-out viewpoints separately. Correlated frames and same-scene repetitions differ from independent scenes; complete scene counts and per-level ROI-image counts are unspecified. Reference HR exists at4×; generated16/32/64× details have no matching GT, within the frustum-intersection domain. Original dataset license/access/version conditions apply independently. The paper and [author project](https://zju3dv.github.io/GaussianZoom/) provide method entry points; layered Gaussians and pretrained SR/VLM versions/rights are separate resources.

**Split, baseline and budget**

Mip-NeRF360 images are about3000×4000: LR1/8→HR1/2; Tanks&Temples1/4→1, both4×. Hold out every8th frame. The64× ROI intersects camera frustums, with focal1→64 trajectories. Initialize RaDe-GS for30K iterations; use DLoRAL SR and Chain-of-Zoom-tuned Qwen-VL-2.5-3B-Instruct prompts. Each step uses s=4, HR/LR/geometry loss weights0.6/0.4/0.05 on one RTX4090. SuperGaussian substitutes BasicVSR for VideoGigaGAN; fix this alternative configuration. SRGS/Sequence Matters follow their implementations to make SR images then train GS. Complete timings/memory/per-level iterations/VLM-call budgets are unspecified.

**Metrics and comparison conditions**

At4×, report PSNR/SSIM higher better and LPIPS/FID lower better; FID compares rendered/GT feature distributions. At16/32/64×, CLIPIQA/MUSIQ higher and NIQE lower measure no-reference perceptual quality, separately from authentic high-frequency geometry/material recovery. SR-sequence FVD lower is a temporal/cross-view distribution proxy, separate from geometric correspondence/occlusion error. For LoD checks, fix ψ=d/f,s=4, creation/rendering cameras and cross-layer opacity composition. Eq9 symmetrically attenuates log-ratio distance: a primitive peaks at ratio1 and has 0 weight at 4 and1/4.

## Extend3D: Town-Scale 3D Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Yoon_Extend3D_Town-Scale_3D_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The100 wide-scene images combine synthetic/real sources;45 UrbanScene3D images with GT meshes assess geometry separately. The14 human-evaluation scenes and10 participants are hierarchical units. Input is a single image plus MoGe-2 geometry; output is wide-scene structure/SLAT and renderable3D. Point priors cover visible surfaces; generative priors complete occlusions. Training-free freezes TRELLIS; distinguish its pretraining data and evaluation near-duplicates. Overlap/splits between100 images and45 pairs, asset families and exact versions are incompletely specified. Original images, UrbanScene3D and pretrained models retain separate license/access conditions.

**Split, baseline and budget**

Main setting a=b=2, division d=4. Render100 wide-scene images back to the input view with estimated cameras for RGB; use45 UrbanScene3D image/GT-mesh pairs for geometry. 10 participants compare14 images/scenes on geometry, faithfulness, appearance and completeness. SynCity uses text; the comparison first converts keywords to images with ChatGPT before Extend3D, adding an upstream conditioning stage. Separate d=2/4/8 and initialization/SS/SLAT ablations. Under-noising uses n_iter=1 without optimization:0.6/0.8 versus equal-noise0.6/0.6,0.8/0.8 and over-noise0.8/0.6. Complete hardware/iteration/time budgets are unspecified in the main body; training-free does not quantify cost. Increasing d reduces stride and increases repeated overlap computation. Under the main uniform sliding-window rule with a=b=2,each axis has(2-1)d+1 positions,so d2/4/8 yields9/25/81 patch pairs,excluding the separate dilated branch or data-dependent empty-patch handling. These are logical patch counts derived from the stated sampling rule;measure actual throughput separately.

**Metrics and comparison conditions**

Input-view LPIPS lower/SSIM/PSNR higher measure conditioning-image reconstruction, separately from unseen-camera quality. Geometry uses CD lower/F-score@0.05 higher with matched GT alignment/normalization units. Main text incompletely specifies physical units for0.05 and point sampling/alignment: fix these for comparisons. Human preference reports four win-rate percentages, with50% interpreted as a tie. CLIP/HPSv3 higher measure text/appearance; Intra-LPIPS lower measures within-scene patch distances, separately from exact geometry. The36× latent extension concerns representational extent; measure physical coverage with calibrated scale.

## Pano3DComposer: Feed-Forward Compositional 3D Scene Generation from Single Panoramic Image

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Qiu_Pano3DComposer_Feed-Forward_Compositional_3D_Scene_Generation_from_Single_Panoramic_Image_CVPR_2026_paper.pdf)

**Data, units and access conditions**

3D-FRONT supplies rooms/GT meshes and Structured3D photorealistic panoramas/GT depth. Pseudo-geometry first fits the generated shape, addressing mismatched GT-object poses. Count rooms, objects, rendered views and test panoramas separately; asset-family/near-duplicate isolation beyond room holdout, real-image counts and all version dates are incomplete. The paper’s30K/1,200 protocol differs from release-README lists of6,240 training/200 test scenes. Preserve both records. Original datasets, generators and background models have separate license/access conditions; the [author project](https://qiuzidian.github.io/pano3dcomposer-page/) provides the method entry. The paper approximately30000 rooms/1200 holdouts and release README6240 training scenes/200 test scenes need scene→room→panorama/object ID mapping and separate Structured3D provenance. Count rooms and scenes separately and preserve source IDs for their mapping.

**Split, baseline and budget**

About30K rooms/1,200 held out from3D-FRONT and Structured3D: mesh versus GT-depth/mask supervision; real panoramas are mainly qualitative. Freeze DINOv2/VGGT frame attention, batch1,lr1e-4 cosine; CD/PGD/mask weights0.1/1.0/0.1. Alignment uses2 days on one4090; C2F totals4 GPU-days. Adapt SceneGen with8×4090×7 days. C2F stops within5 steps when CD improvement to estimated-panorama-depth points is<0.001. Each step avoids gradient optimization but still rerenders/runs a predictor. Text tasks first generate panoramas with Diffusion360; account for that upstream stage. The pinned selected release defaults to amodal3r,first-pair pose fusion,upright/refine True,maxsteps5/minimprovement1e-3,physics False and seed42;target depth samples are capped at10000 points. Local rendered views precede world crops in depth-conditioned OmniVGGT. Keep c2w/normalized K/ray-length-to-z-depth interfaces separate from the paper w2c equations.

**Metrics and comparison conditions**

CD-S/CD-O lower measure scenes/objects; F-Score-S/O and IoU-B higher measure point coverage and bounding-box overlap. Complete F thresholds, point counts and normalization scales are unspecified in the main text: match them across papers. GT-mesh bidirectional CD, partial-GT-depth-to-generated CD and estimated-depth stopping CD use different information. Separate C2F fixed-scale pose refinement from true geometry gains; report seconds per object/step and full background/generation/alignment/refinement costs. The fixed refiner rejects a candidate and stops when its CD≥best;it accepts a positive improvement below threshold before stopping,with scale fixed. Upright removes pitch/roll while preserving yaw. Optional physics translations can change CD again;returned best_cd precedes contact resolution while stages separately store post-physics CD,so identify the residual stage.

## SceneMaker: Open-set 3D Scene Generation with Decoupled De-occlusion and Pose Estimation Model

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Shi_SceneMaker_Open-set_3D_Scene_Generation_with_Decoupled_De-occlusion_and_Pose_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Curate90K Objaverse assets into200K scenes/8M images: filter transparent materials, missing BSDF/albedo and flat/dark albedos; use Polyhaven environments/textured floors and random object rotations. Assets, scenes and images are distinct units; scene holdouts alone do not eliminate asset-family/generator leakage. MIDI1K, severe-occlusion indoor1K and open1K tests are different groups; real images are mainly qualitative. The author [data entry](https://huggingface.co/datasets/LightillusionsLab/SceneMaker) and paper provide resources. Dataset version dates, licenses/original-asset access and exact splits are source-specific; keep release counts separate from paper training counts. Track90K assets,200K scenes and8M images separately. An asset may recur across scenes and views;inspect test splits by asset family and source room. Map the formal20K indoor/1K test and200K open-set/1K test populations to actual loader indices,object lists and renderer versions,retaining valid counts,filtered samples and failure denominators.

**Split, baseline and budget**

De-occlusion:10K masked-image/text/target triplets,1K validation images across>500 classes. GPT captions/FLUX targets plus cutout/right-angle/brush masks simulate occlusion. Merge MIDI3D/InstPIFu indoor data by roomID into20K scenes,1K held out; train pose from scratch for25K steps. Mix200K open scenes for40K steps and hold out1K open tests. Training scenes contain2–5 objects;6/9-object generalization is visual. Pose-attention ablations use GT meshes to isolate geometry error; Complete points is an additional-observation upper bound. Complete GPU-hours/seeds/geometry point counts/thresholds are unspecified. Table3 compares25K-step indoor training and40K-step mixed training as distinct profiles. Preserve room/scene/asset IDs,actual updates and sampling proportions by domain before separately testing data coverage and training budgets. Table5 GT meshes and complete points define separate input conditions;compare each with the final predicted-geometry pipeline.

**Metrics and comparison conditions**

De-occlusion PSNR/SSIM use synthetic targets; CLIP uses class labels. Separate object-generation CD/F-Score/VolumeIoU from scene CD-S/FS-S, object CD-O/FS-O and bounding-box IoU-B. GT meshes in pose ablations differ from final predicted geometry; Complete points supplies extra geometry. Fix thresholds, normalization and point budgets. CD distances, F coverage and box overlap can move in different directions: group by indoor/open domain and occlusion. Pose IoU has a separate endpoint from collision/settling or downstream task success, which are unevaluated here.

## MajutsuCity: Language-driven Aesthetic-adaptive City Generation with Controllable 3D Assets and Layouts

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_MajutsuCity_Language-driven_Aesthetic-adaptive_City_Generation_with_Controllable_3D_Assets_and_CVPR_2026_paper.pdf)

**Data, units and access conditions**

OSM supplies13,300 layout/height samples with5 semantic classes and GPT-5-mini captions across multiple continents. Split near-duplicates by region/city. 10 building styles×20 types×5 commercial systems yield1,000 generated3D assets, distinct from layout samples or real-building counts. Another2,300 PBR sets/1,000 HDR skyboxes come from sources including AmbientCG/PolyHaven with text metadata. The paper assigns a CC0 framework to materials and source-specific terms to generated buildings; these are separate rights records. The author [data entry](https://huggingface.co/datasets/SereinH/MajutsuDataset) provides a collection path. Exact version dates, full splits and asset-level terms remain source-specific.

**Split, baseline and budget**

Layout/height512×512; AdamW lr1e-5,4 A100 GPUs/100 epochs/global batch128. Both stages use DDIM50 steps/CFG9.0; generation uses one A800. Case-study3D assets all use Hunyuan3D; other generators construct the asset dataset, a separate condition. Layout FID/KID/IS compare InfiniteGAN/CityDreamer/CityCraft. Scene comparisons against CityDreamer/GaussianCity/UrbanWorld/CityCraft use GPT-5 and20 people for SVC/SRC/MTF/LA. AQS uses1–10 absolute ratings; RDR uses at least10 pairwise comparisons per image followed by TrueSkill. Complete test counts/splits, stage calls/latency/memory and evaluator uncertainty are unspecified. The pinned release configuration uses an Omni shape backend,50 surface points,seed42 and at most3 VLM attempts;CLI VLM review requires explicit enablement. The supplied wrapper forwards the enable flag and attempt count downstream,and cache/skip-existing versus overwrite changes the executed stages. Save each building’s inputs,switches,reuse state and retry/failure denominators before comparing total costs.

**Metrics and comparison conditions**

FID/KID lower and IS higher evaluate2D layout distributions; test condition satisfaction/road connectivity separately. Scene SVC measures structural/view consistency, SRC richness/complexity, MTF material/texture fidelity and LA lighting/atmosphere through multi-view render ratings. AQS1–10 and TrueSkill RDR have different scales. GPT/users, people/images/pairwise comparisons are distinct repetition units; aggregate repeated image judgments by image/scene. Render preferences and VLM shape calibration have separate endpoints from point/mesh GT errors, collision, navigation and engineering constraints.

## Yo'City: Personalized and Boundless 3D Realistic City Scene Generation via Self-Critic Expansion

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_YoCity_Personalized_and_Boundless_3D_Realistic_City_Scene_Generation_via_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Evaluate100 city prompts and generated city/grid collections, with Wikipedia as reference planning knowledge. Prompts, cities, districts, grids, views and judgments are distinct units. Human/GPT prompts span styles/functions, separately from real-city reconstruction GT. Maps are absent as inputs; generator pretraining, Wikipedia and reference-city overlap can affect generalization. No new task-specific training split is defined. API versions, Wikipedia snapshots, scene/view counts, raw expansion-task lists and resource-license details are incomplete. Fix prompt/asset families and regional conditions for comparison.

**Split, baseline and budget**

100 city prompts:30% human/70% GPT-4o. GPT-4o plans, GPT-Image-1 edits and Hunyuan3D API generates3D. Compare TRELLIS/Hunyuan3D/CityCraft/SynCity using identical prompts and VQAScore. GPT-5 and10 people compare5 visual dimensions pairwise, repeating each comparison2 times. Hierarchical/single-stage planning ablations share a one-shot example. Quantitative expansion uses5 cities×4 tasks, evaluating each step against the global city prompt; longer examples are qualitative. Complete API charges/generation/retry counts, end-to-end latency, scene/judge sampling and error bars are unspecified. Figure5 has5 city sequences,each with step0 and4 expansions:20 added steps and25 city-state score positions. Preserve within-city dependence and aggregate by city. Record produce/refine/evaluate calls,termination rules and parallelism separately from subsequent sequential expansion,and report complete source-to-city time and cost.

**Metrics and comparison conditions**

VQAScore measures city-prompt/render semantics. Geometric Fidelity/Texture Clarity/Layout Coherence/Scene Coverage/Overall Realism are GPT-5/human pairwise visual-preference dimensions: percentage win rates are separate from true mesh errors. Grid Alignment uses VQA with a city query; Aesthetic uses a10-point predictor. Keep scales separate. Expansion VQA coefficient of variation describes relative fluctuation in finite sequences; report means, worst steps and failure proportions alongside it. A stable global score differs from new-grid constraint satisfaction, road connectivity and collision. CV=standard deviation/mean is unchanged when the same scores are reordered. Also report first-to-last change,worst steps,new-grid instruction completion and road/boundary constraints. Map the precise across-city/step aggregation of3.34% to the raw score table;global-city VQA and local expansion tasks use different queries.

## WonderZoom: Multi-Scale 3D World Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Cao_WonderZoom_Multi-Scale_3D_World_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

8 source images span fields/cities/forests/underwater; sunflower/coral are synthetic and the rest publicly available real images.32 counts generated finer-scale states;9 views repeatedly observe each state. Aggregate by source/hierarchy/view. Prompts may insert objects absent at coarser scales; authentic fine-scale GT is unavailable. Initial scenes, prompt families, camera paths and generator/pretraining overlap affect comparisons. Source-image licenses, released scenes and upstream model versions/conditions are separate. The paper and [author project](https://wonderzoom.github.io/) provide entries. Small examples and long-term stability at arbitrary scale counts need different tests. The32 added-scale states×9 views specify288 scene-view positions;aggregate by8 original source hierarchies and list valid positions and failures separately. Map the200 2AFC results to participants,method/criterion assignments and repetitions;percentages such as77.8% do not determine unique vote counts.

**Split, baseline and budget**

8 source images:6 real/2 synthetic;4 new scales each yield32 new scenes. E0–E4 belong to the same hierarchy. Fix camera paths/prompts across methods. Evaluate each new scene at9 sudoku-like novel views for CLIP/perceptual quality;200 2AFC results cover zoom accuracy/visual quality/prompt match, separately from independent scenes or participant counts. Use official WonderWorld/HunyuanWorld/Gen3C/Voyager implementations, with distinct3D/video output interfaces. Complete generation hardware, depth-tuning/new-layer iterations, calls and worst-case multi-scale budgets are unspecified; generation seconds and rendering FPS are different stages. Fix renderer filter_scale,weight cutoffs and focal masks,then measure opacity,color,depth and active primitive counts across scale boundaries. Preserved old surfels,depth-estimator fine-tuning,new-surfel optimization and auxiliary-view generation have separate costs. The browser viewer and native scale-aware renderer use different implementations;keep demo FPS separate from paper Table3.

**Metrics and comparison conditions**

CS is prompt CLIP; CIQA is CLIP-IQA+; QIQA/QIAA are Q-align quality/aesthetics, with NIQE lower better. These measure render semantics/perception, separately from true geometry/occlusion consistency. Keep2AFC preferences and automatic scores separate. Time is seconds per new-scale scene; FPS/GB measure rendering of a given representation. Eq4 sums adjacent colocated surfel log weights to1. Alpha compositing also depends on base opacity, color and order: complementary weights and constant final pixels are separate properties.

## FreeScale: Scaling 3D Scenes via Certainty-Aware Free-View Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Jiang_FreeScale_Scaling_3D_Scenes_via_Certainty-Aware_Free-View_Generation_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Inputs are posed real-image sequences/reconstructed GS; outputs are free-view image/pose pairs for original-scene/NVS training. DL3DV, Mip-NeRF360, Tanks&Temples and Nerfbusters have separate source/version/license conditions. Scenes, real/generated views and training batches are distinct units. The formulation expands captured Sk into the same scene’s Fk. Complete synthetic-view counts/distributions, regional near-duplicates and pretraining overlap are unspecified. Preserve official held-out scenes/temporal splits and prevent reference/graph selection from reading test images/poses. Record quality-filter selection bias.

**Split, baseline and budget**

LVSM uses4 inputs/2 targets,1,900 DL3DV training scenes/official110 tests, filtering image/COLMAP mismatches/corruption. OOD Mip-NeRF360+Tanks contains16 scenes. Small motion has maximum frame distance≤20; large motion minimum≥20, separately from physical baseline. Per-scene reconstruction trains on the first70% DL3DV/80% Tanks trajectory frames; Nerfbusters follows its official protocol. Virtual poses are generated without test-camera-distribution knowledge. Table5 feed-forward ablations train8K iterations, separate from main runs. Sparse initialization uses5% training data;10/20/40/50% overall density is a different ablation. The same view graph serves distinct selection objectives:reference selection uses high overlap for compatible rectification,new pseudo-target selection uses low overlap for added coverage,and feed-forward batches follow an overlap curriculum. The read WIoU implementation takes minimum intersections of nonnegative weighted masks and union as summed weights minus intersection,adding1e-6 to the denominator.

**Metrics and comparison conditions**

PSNR/SSIM higher and LPIPS lower assess target-view renders; Time records per-scene reconstruction minutes. Independent mesh/depth GT error is unevaluated. Certainty is an opacity/volume heuristic; WIoU projection masks have different semantics from true visibility or calibrated probabilities. Keep dataset groups, small/large frame motion, zero-shot models and per-scene training separate. Retain Table5 random-FV PSNR gains alongside LPIPS regressions. Budget graph generation/filtering/DIFIX/training end to end with generated-view counts. At fixed real training views,pseudo-view counts and DIFIX-reference budgets,compare selected-overlap distributions,quality-filter retention and downstream PSNR/LPIPS separately. Frustum masks describe projection support;evaluate actual occlusion visibility and certainty calibration against GT geometry or held-out observations.

## ShapeR: Robust Conditional 3D Shape Generation from Casual Captures

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Siddiqui_ShapeR_Robust_Conditional_3D_Shape_Generation_from_Casual_Captures_CVPR_2026_paper.pdf)

**Data, units and access conditions**

600K artist-created meshes support object pretraining; Aria Synthetic Environments supplies object crops with realistic occlusion and SLAM noise for tuning. The main paper does not break down source libraries, individual licenses or overlap control for the600K assets. ShapeR Evaluation contains7 real-scene sequences and178 object references, calibrated images/poses, SLAM points and machine captions. Its complete references are generated and manually corrected;178 is not a count of independently scanned ground-truth meshes. Official entry: https://huggingface.co/datasets/facebook/ShapeR-Evaluation. Access data and weights under their separate data/model cards. Official data-card metadata dated2026-01-21 marks CC BY-NC4.0 and non-gated access; the main paper does not detail object-level training/evaluation deduplication or validation splits. Code CC BY-NC4.0 and NOTICE dependency terms apply to their own scopes.

**Split, baseline and budget**

Visual-inertial SLAM,3D detection and SAM2 cleaning of spurious points precede view selection and machine captions. Training uses2 views/object; inference uses up to16 images at280×280. The main evaluation covers178 objects in7 recordings of distinct cluttered scenes. Complete reference meshes are produced by internal image-to-3D modeling under ideal conditions and manually refined/aligned. Single-image generators receive manually selected clear views and interactive SAM2 masks; ShapeR receives automatic multiview poses/metric points, so compare within input-condition groups. The preference table totals660 responses;81.11% is its win rate against Hunyuan3D-2.0, with response and participant counts kept separate. Pinned code offers quality16views/50steps, balance16/25 and speed4/10. The main paper does not associate these presets with end-to-end timing or specify a training GPU budget.

**Metrics and comparison conditions**

The paper specifies normalized-space Chamfer ℓ2 Distance, NC and F1@1%, displaying CD×100; interpret2.375/.810/.722 under that paper protocol. Pinned evaluation/eval.py instead computes the bidirectional mean nearest-point L1 distance, scales both meshes by2×max(bounds), and uses F threshold linspace(1/144,2,1000)[10]≈0.026895. The bridge between this length and normalized units determines comparability. Keep paper-table and release-evaluator conventions distinct; fix distance power, scale, point sampling, F threshold and postprocessing before cross-implementation ranking. Report normalized shape scores and absolute-size errors separately.

## GIFSplat: Generative Prior-Guided Iterative Feed-Forward 3D Gaussian Splatting from Sparse Views

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Chen_GIFSplat_Generative_Prior-Guided_Iterative_Feed-Forward_3D_Gaussian_Splatting_from_Sparse_CVPR_2026_paper.pdf) · [Code](https://github.com/terencepp/GIFSplat)

**Data, units and access conditions**

DL3DV and RealEstate10K provide indoor/outdoor scene training and held-out NVS; DTU evaluates only the RE-trained model out of domain. DL112 counts unseen scenes;8/9,2/3 and2/4 count input/target views. Preserve official FLARE/NopoSplat evaluation splits and avoid treating target views as independent scenes. The main paper does not fully enumerate training scenes, validation subsets, cross-corpus deduplication or individual licenses. Follow its cited official DL3DV, RealEstate10K and DTU resources under their separate access terms. Resources include the CVF open main paper and verified author implementation, with separate access terms for data and weights.

**Split, baseline and budget**

Train the initializer, then freeze it and supervise an unrolled3-step head with stage2 weights[0.4,0.3,0.3]. Training uses ground-truth pose supervision; inference requires no supplied intrinsics/extrinsics. DL3DV follows the FLARE split with112 unseen scenes,8 input/9 target views at448×448. RE10K follows NopoSplat with2 input/3 target views at256×256 and small/medium/large overlap groups. The RE-trained model is evaluated cross-domain on DTU with2 input/4 target views. Experiments use4 H200141GB GPUs; DL initializer/head train30K/300K steps, and RE50K/100K. Sharing keeps head parameter size fixed while rendering, feature encoding and DIFIX calls grow with step/view budgets. The main paper lacks a complete end-to-end latency table.

**Metrics and comparison conditions**

PSNR↑, SSIM↑ and LPIPS↓ assess held-out rendering, with input views, resolution, overlap and pose conditions fixed. Separate RE small/medium/large groups and average from DL and cross-domain DTU. Observation residuals, enhancement residuals and true geometry error measure different quantities; main tables do not independently score mesh/depth/material accuracy. Multistep supervision and shared parameters do not ensure strictly decreasing per-scene error at every step. Timing comparisons need a common hardware budget for initialization and repeated rendering/encoding/DIFIX calls. Report input-view error,held-out rendering,Gaussian visibility-weight coverage and full per-step cost together,and compare by scene. Fix target/reference-view counts and prior calls before assessing PSNR/SSIM/LPIPS changes and hidden-geometry error as the shared head receives more iterations.

**Author implementation profile：** The author implementation initializes from AnySplat and reads observation/prior feature residuals. Observed RefinementHeadCfg defaults are enabled=False,num_refine=3,num_blocks=6,state_channels=256,num_heads=4,window_size=128,grid_resolution=384 and loss_weights=[0.4,0.3,0.3]; experiment configuration determines active branches. Match configuration, checkpoint, views and refinement rounds when comparing observation-only and DiFiX-cue branches. Author-owned source declares CC-BY-NC-4.0; AnySplat-derived and other components retain their own terms, with model/data conditions checked separately.

## Affostruction: 3D Affordance Grounding with Generative Reconstruction

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Park_Affostruction_3D_Affordance_Grounding_with_Generative_Reconstruction_CVPR_2026_paper.pdf)

**Data, units and access conditions**

3D-FUTURE, HSSD and ABO supply object/scene assets; Affogato train supplies functional annotations. Excluding Objaverse-XL addresses its known overlap with Affogato test sources; other cross-corpus duplicates and class-level train/validation counts are not detailed in the main paper. Reconstruction evaluates1250 of Toys4K’s4000 toy objects, counted in objects. Affogato complete/partial use its test split with different inputs. The pinned release README lists1000 test objects and a partial protocol using the first query per object by default, with an all5queries option; query counts do not create new objects. Official paper/project entry: https://chrockey.github.io/Affostruction/. Upstream data, models and robot platforms retain separate access/licenses; the root MIT text credits Microsoft, with third-party/data rights treated separately. The release partial protocol defaults to the first query per object,with all_queries enabling all5 queries;the same1000 objects can receive different query weights. Preserve Toys1250 object IDs,Affogato1000 object IDs and query/threshold/view sequences separately,and audit intersections by asset family and source.

**Split, baseline and budget**

Reconstruction trains on3D-FUTURE/HSSD/ABO and Affogato train, replacing the source-overlapping Objaverse-XL with Affogato train; affordance training uses only Affogato train. Training uses1M steps,8 A100 GPUs, batch8/GPU, AdamW lr1e-4 and10% unconditional dropout, randomly sampling1–8 views each iteration. Toys4K evaluates1250 objects; partial Affogato uses the first RGBD view, while complete-input grounding receives GT shape. Active-view evaluation uses the Furnitures test subset, selecting the initial view by minimum GT-heatmap visibility, then comparing predicted heatmaps, random selection and a fixed trajectory. RTX A6000 timing separates reconstruction/affordance; paper reconstruction uses5 sampling steps against TRELLIS25. The paper active-view protocol selects the initial camera by minimum GT-heatmap visibility,then uses predicted heatmaps for later views;this defines a difficult-start evaluation population. The release defaults to voxel raycasting,with a separate mesh backend. Blender c2w flips columns1/2 before inversion to OpenCV w2c,and intrinsics are FoV-normalized. The release README defaults affordance sampling to50 steps,CFG1.0,noise scale0.1 and a zero negative condition. The paper Table4 five-step setting belongs to reconstruction,against TRELLIS25. Record seed,noise and sampler parameters by stage before comparing runtime.

**Metrics and comparison conditions**

Reconstruction uses volumetric IoU, CD and F-score@0.05; RGB/normal renderings from a random radius2/FoV40° view use PSNR/LPIPS, with -N marking normals. GT-complete-shape grounding reports aIoU/AUC/SIM/MAE. Partial-input evaluation averages IoU/CD over thresholds0.1/0.2/0.3/0.4/0.5 on complete-object point sets including unobserved regions, coupling geometry and functional localization.32.67 is reconstruction IoU,19.1 is GT-shape aIoU, and9.26 is single-RGBD full-object aIoU; preserve their distinct inputs/populations. Report reconstruction/grounding time and peak memory. Heatmap scores and actual manipulation success require separate measurements. The voxel backend normalizes camera rays and samples the ray-length interval0.4–3.6,with1 sample per voxel length by default;it accumulates probability at the first sampled occupied voxel. Its pixel grid is R² and depth count is ceil((far−near)R q)+1. Compare score rankings at identical cameras/heatmaps to measure thin-surface misses and backend differences;finite sampling has its own surface-visibility conditions.

## CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Huang_CUPID_Generative_3D_Reconstruction_via_Joint_Object_and_Pose_Modeling_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Toys4K and GSO support the main object tests; approximately3K/1K describe the authors’ evaluation, distinct from the overall Toys4K corpus size. Training builds on TRELLIS canonical-asset priors and uses random conditioning masks for scene occlusion adaptation. The main paper does not enumerate the complete training asset composition, object-level deduplication, validation split or evaluation sample IDs. Real GSO objects do not supply an independently measured hidden-surface endpoint in this experiment. Official entry: https://cupid3d.github.io. Author code has a root MIT license; README lists separate diffoctreerast/Modified Flexicubes terms. Data, weights and submodules retain their respective licenses/access conditions. The arXiv v1 title is CUPID: Pose-Grounded Generative 3D Reconstruction from a Single Image,while the formal CVF title is CUPID: Generative 3D Reconstruction via Joint Object and Pose Modeling. Retain these version-specific titles under the same ID with unchanged author order and first submission2025-10-23.

**Split, baseline and budget**

Main evaluation uses approximately3K synthetic Toys4K objects and1K real GSO objects. Depth/cameras unproject GT points; full3D methods render only visible depth to obtain point sets, followed by MoGe scale–shift alignment. VGGT additionally receives GT masks. Input consistency re-renders each method’s estimated camera, supplying GT intrinsics to OpenLRM/LaRa. Full3D quantitative evaluation uses4 uniformly spaced views around the vertical axis on Toys4K for CLIP. Pose-conditioning ablations separate GT coarse geometry/pose from first-stage samples. The main paper does not specify exact train/validation splits, training GPU/step budgets or common-hardware end-to-end latency. Scene/multiview extensions are mainly qualitative; subsequent GenSfM results are separate. Before camera decoding,the fixed release maps voxel centers as(coord+0.5)/resolution−0.5;DLT is default and EPnP optional. UV support defaults to structure occupancy and relaxes the logit threshold by0.05 until at least10 voxels activate. This provides a count floor;test geometric rank and outlier correspondences separately. The camera is de-cropped before final output;preserve pixel normalization,crop parameters and K/R/t together.

**Metrics and comparison conditions**

Visible geometry uses MaskIoU, mean/median CD and F@0.01/0.05, preserving MoGe scale–shift alignment and VGGT’s GT-mask condition. Input re-rendering uses PSNR/SSIM/LPIPS; SSIM appears on a percentage scale such as96.81. Complete-object quantitative evaluation measures CLIP image similarity from4 novel views, with ViT-B/16 and ViT-L/14 separately. Semantic similarity, visible geometry and true hidden-surface error are distinct endpoints. Report UV/camera fitting separately from multi-object global-scale/pose alignment; input PSNR gains alone do not establish scene-wide geometry gains.

## Meshy T2: Fast Native Mesh Generation with Flow Matching

[Paper](https://arxiv.org/abs/2607.28675) · [PDF](https://arxiv.org/pdf/2607.28675)

**Data, units and access conditions**

The115-asset curated evaluation pairs photographs with same-provider Meshy6-generated100K-triangle references, distinct from scanned ground-truth geometry. Training artist-mesh totals, licenses, train/validation/test deduplication and source distribution across the115 examples are not fully enumerated. Mesh-flow training uses GT-voxelized scaffolds while inference uses first-stage samples, preserving their conditioning-distribution difference. The Lighthouse photograph alone is credited under CC BY-SA4.0. Resource entry: arXiv2607.28675, first submitted2026-07-28; the read version is v3 dated2026-08-12. Open paper access, code/weight terms and training-asset rights have separate scopes.

**Split, baseline and budget**

Evaluation uses115 reference photographs spanning objects, architecture, creatures and characters, with Meshy6-generated geometry decimated to100K triangles. Budget-aware methods target roughly4K faces/2K vertices. Retopology gives MeshyT2/MeshFlow image+high-poly mesh and AR methods high-poly or MC-preprocessed inputs. Image-to-mesh receives only images; AR baselines run image→dense mesh→artist mesh. Geometry uses10K surface points with bbox normalization; FD compares fixed-front-camera wireframe renders with photographs. Success requires completion within20min, no CUDA error and at least one triangle. Time is the median over successes; report success rates, timing boundaries and excluded outputs together. Complete training-asset inventories, GPU/step totals and common-hardware budgets are not detailed. The768×768 image with16-size patches supplies2304 tokens;the16³ coarse latent grid supplies4096 condition tokens. During mesh-flow training,the voxel encoder is fine-tuned at0.25 times the learning rate. Include these condition tokens,the33-channel latent with existence and output-mesh size in memory/throughput budgets.

**Metrics and comparison conditions**

CD/HD use10K uniform surface samples for average/maximum deviation; NC is the bidirectional nearest-face-normal absolute-dot-product mean↑. Report Inception-v3 and DINOv2 FD separately as wireframe-render versus reference-photo distribution distances. Mean non-manifold edges are counts, while the positional-encoding ablation uses an edge ratio. Tri-to-quad measures the percentage of triangles mergeable by Blender defaults, separate from semantic parts/articulated usability. With N latent slots, retained vertices satisfy≤N; pad ratio p describes the intended training range[N/(1+p),N], while learned existence decisions do not enforce its lower bound. Face counts depend on Euler characteristic and boundaries. Position-encoding ablation bands are10-step-window min–max envelopes and curves use a10-tap EMA;uncertainty inference requires separate independent-training or resampling statistics. List absolute retopology NME,the VAE-validation NME ratio and output sizes across face budgets separately.

## Nexus: Native Mesh Generation with Diffusion

[Paper](https://doi.org/10.1145/3811344) · [PDF](https://arxiv.org/pdf/2607.13563)

**Data, units and access conditions**

Approximately1M Objaverse/ObjaverseXL training meshes pass the<20K-face filter. The500 Objaverse tests come from the non-training portion;900 Toys4K tests pass<4K faces. Both tests are declared excluded from training. Per-asset licenses, cross-corpus content deduplication and validation splits are not fully detailed. Real images are mainly qualitative;50 random image-conditioned outputs form a gallery, distinct from a separate ground-truth geometry test. Formal entry: DOI10.1145/3811344, ACM TOG45(4)Article71, publication metadata2026-07-03. The read arXivv1 is dated2026-07-15 and has13 pages; registry pagination1–14 is a separate version record. Paper CC BY4.0, data/code/model terms are independent; Code is blank.

**Split, baseline and budget**

Training uses approximately1M Objaverse/XL meshes with<20K faces, holding out500 Objaverse models and900 Toys4K models with<4K faces. Point inputs contain8192 surface points/normals; images are512×512. Evaluation normalizes meshes to bbox[-1,1] and samples50K surface points.32 A100 GPUs train vertex/topology-AE/topology-flow for400K/50K/200K steps. DPM-Solver uses20 steps per octree depth and another20 for topology. The paper reports roughly60s for≤20K faces on a single24GB GPU; account separately for tree levels, topology, orientation postprocessing and complete budgets. User evaluation collects1221 pairwise comparisons, distinct from participant/asset counts.

**Metrics and comparison conditions**

Point conditioning uses50K-sample CD/HD, with edge-only sampled ECD separate. Image conditioning adds CD/HD and ULIP/Uni3D image–3D embedding cosine similarities. AE edge/face precision, recall and F1 assess connectivity recovery separately from generation. Human evaluation estimates Elo/preference from1221 comparisons; Elo1440.4 is not a sample count. The paper describes NC as a neighboring-face-normal average dot product but gives range[0,2] and value1.5441. Cross-method normal ranking requires an explicit unit/transform convention; compare CD/HD/ECD and clearly specified AE connectivity metrics here.

## LATO: 3D Mesh Flow Matching with Structured TOpology Preserving LAtents

[Paper](https://proceedings.mlr.press/v306/zhao26bw.html) · [PDF](https://tianhaozhao668.github.io/LATO/static/paper/2603.06357v1.pdf)

**Data, units and access conditions**

Approximately 400K mixed training assets and 200 artist/200 generated-dense tests have separate units. Generated dense references differ from scanned ground truth. Artist tests are described as held out; cross-source deduplication, source proportions and validation splits are not fully detailed. Urban examples use website-collected data without a specified reusable corpus size/license. First arXiv2603.06357 submission is 2026-03-06; the author PDF typesetting footer says2026-03-09. ICML2026 PMLR306:162865–162881 is a separate formal record. Author code has root MIT terms; third-party/data/weight rights are separate.

**Split, baseline and budget**

Approximately 400K training assets come from TRELLIS-500K/Objaverse/Toys4K/ABO, retaining open meshes. Artist tests contain200 held-out G-Objaverse/Toys4K/ShapeNet assets; dense tests contain200 TRELLIS-generated samples. The VAE samples 819200 surface points/mesh and trains 4 days on 8 H100s at batch 8/GPU; the two flows train7 days total at effective batch 128. Main geometry-conditioned comparisons derive structure voxels from the same source geometry as baseline point clouds; image-generated structure is demonstrated separately. Single-batch H100 timing spans200 meshes and lists actual output face counts, distinct from equal-face pairings. The read author v1 has16 pages; the formal17-page PMLR identity is recorded separately. Fix directional symmetrization together with the edge threshold. The pinned release uses σ(l_ij+l_ji);the paper’s average of two outputs needs a specified logit or probability domain. With both directional logits equal to1,sigmoid after summation is.8808 versus.7311 after averaging logits,producing different selections at threshold.8. This is a conditional example. At threshold.5,both logit scalings retain the same sign decision.

**Metrics and comparison conditions**

VAE tables report dense/artistic CD-L2, CD-L1, HD and absolute NC. Geometry-conditioned generation reports CD-L2/HD/absolute NC, separating populations and AE endpoints. Timing includes actual face counts on a single H100. Exhaustive vertex-pair connectivity has quadratic scaling; parallel flow does not remove size dependence. Evaluate edges, triangle faces, manifoldness, open boundaries and normal orientation separately. Identical edge graphs can represent different open/closed face sets, requiring additional face decisions.

## Topology-Preserved Auto-regressive Mesh Generation in the Manner of Weaving Silk

[Paper](https://arxiv.org/html/2507.02477v3) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/b739d7ae14c0dd4c7619476f3f80ec98-Paper-Conference.pdf)

**Data, units and access conditions**

The approximately 280K gObjaverse parent corpus differs from the final 100K mixed training set. The 1200 reserved tests and main 500 examples are not new training corpora. Non-manifold preprocessing follows quantization/augmentation; connected components differ from semantic/articulated parts. Preserve complete meshes, training-token limits and long-tail resampling. Cross-corpus duplicates, category splits and per-asset licenses are not fully documented. The formal ICLR 2026 title/6 authors match the author MeshSilksong project and arXiv 2507.02477v3 frontmatter. First submission is 2025-07-03; read v3 is 2026-03-02; exact formal publication month/day remain blank. Paper CC BY4.0 and code MIT have separate scopes from Michelangelo, weights and data. Table5 groups Manifold,Non-manifold and Manifold-to-Non-manifold by pre/post-quantization status. The third column’s whole-population fraction has a different denominator from the conditional probability of conversion among originally manifold samples. Keep IDs/counts separate for the approximately100K main training set,280K parent corpus,approximately250K window-statistics set and50K/13K fine-tuning sets. When preprocessing follows rotation/scaling and quantization,audit splits by the same source asset.

**Split, baseline and budget**

Approximately 100K training meshes mix gObjaverse/ShapeNetV2/3D-FUTURE/Toys4K, excluding >10000 tokens or >200 vertices/layer .1000 gObjaverse+200 other-source meshes are reserved; the main comparison samples 500 held-out gObjaverse meshes. A separate non-manifold fine-tuning ablation uses new 50K versus manifold-only 13K with 1000 tests. The 24-layer/hidden1024 model has roughly 500M parameters, trains about 15 days on 16 H800s and conditions on 4096 surface points with 7-bit quantization. Roughly100 instance-balanced epochs precede200 epochs transitioning to class balance. Image/text extensions first obtain dense meshes from TRELLIS/LumaGenie, then sample4096 points, distinct from direct image/text AR conditioning. Use separate checkpoints for7-bit quantization,training-time non-manifold processing,sampled-token validity,layer-face decoding and manifix postprocessing. The pinned release raises on mismatched layer-matrix dimensions and can exit early after some decode exceptions;retain counts for complete,truncated and invalid outputs. For manifix,record the switch,actual removed/added faces and exception fallback,and inspect the test caller’s defaults separately.

**Metrics and comparison conditions**

CD/HD assess geometry; NC and absolute NC distinguish oriented/unsigned normal agreement. CompressionRatio=token_length/(9×faces); bits-per-face=token-per-face×log2(vocab). Compare vocabulary and sequence lengths under the same 7-bit quantization. About 4 tokens/vertex and 2 tokens/face yield approximately .22 compression, with boundary/Euler conditions affecting the face–vertex relation. Vocabulary 10267, token cap 10000 and layer-width cap 200 are different budgets; component counts also differ from independent-asset counts. For a triangular2-manifold,let B count boundary edges and χ denote the Euler characteristic. Face/edge counting gives F=2V−2χ−B;a closed sphere has χ=2 and B=0. Approximately4 tokens/vertex yields an approximately2/9 compression ratio when F is large relative to topology and boundary terms. Actual statistics should include C/U/E,COO and multi-token rows,and report components,layers,V/E/F,boundary edges and valid sequences separately. Graph components differ from semantic parts.

## Muses: Designing, Composing, Generating Nonexistent Fantasy 3D Creatures without Training

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The method adds no new training and uses pretrained TRELLIS/Puppeteer/LLM/image-editing priors; source assets and skeletonizable categories determine coverage. Automatic30 examples, human10 examples/60 participants and 3 bins of 100 skeletons are different units, not one total of independent generated assets. The main paper gives no unified train/validation/test split, prompt deduplication or complete source-asset license list. The author project links the paper/examples; backbone, generated-asset and third-party-model rights remain separate. First arXiv2026-01-06 and formal CVPR2026-06 are distinct timelines.

**Split, baseline and budget**

TRELLIS uses CFG5.0 and 25 sampling steps; Puppeteer block depth1, Qwen-Plus and FLUX .1 Kontext complete the pipeline. A single RTX A6000 produces a reported instance in under1 minute, without a stagewise/remote-service timing breakdown. Automatic metrics use 30 random samples;60 volunteers choose visual/text preferences over10 examples. Robustness uses 100 skeletons per complexity bin: joint counts<25/[25,40]/>40 and counts of degree≥3 nodes<3/[3,5)/≥5. Classification and LLM failures are separate marginals without a joint-failure table. Fix source assets,skeleton initialization and part labels separately before comparing LLM layout,skinning,16³/64³ interpolation,image editing and final SLAT refinement. Record stage success conditions,retries,generated/manually assembled inputs and remote-call latency,while retaining the original timing scope of the A6000 under1minute statement.

**Metrics and comparison conditions**

CLIPScore and VQAScore measure text–render alignment. Main-table visual/text numbers are human preference shares; VQA 1 uses CLIP-FlanT5 and VQA 2 ShareGPT4V. Keep complexity, per-bin denominators and serial dependencies for module-failure rates; unknown overlap prevents adding them into a pipeline failure rate. Surface CD, seam geometry, topology, articulation and contact mechanics need separate endpoints. Fixed voxel support and image-style agreement alone do not guarantee these properties. If both modules label failures on the same100-case cohort with matched events,the union failure rate lies between max(pA,pB) and min(1,pA+pB). Table3 marginals conditionally imply easy5–9%,medium7–12% and hard11–19%. These are mathematical bounds under the same-population assumption;measured pipeline rates still require a joint table and stage-gate denominators.

## M3DLayout: A Multi-Source Dataset of 3D Indoor Layouts and Structured Descriptions for 3D Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.pdf)

**Data, units and access conditions**

Formal layout counts are 5754/1684/13929 and instance counts39494/21212/373136 across the three sources; Inf contributes65.2% of layouts. The registered total is 433842, while size columns169966+263866=433832 differ by 10; preserve both original fields. Global descriptions, major-furniture relations and small-object arrangements use templates/GPT-4o/sampled human checks. Code is MIT; assets, scans and derived data at the author entry [Dataset](https://huggingface.co/datasets/Metaverse-AI-Lab/M3DLayout) require separate license checks. Keep versions and scene/room/house units distinct. Source-specific train/validation files alone do not establish house-level isolation or freedom from asset leakage. In formal Table1,Inf large/small counts117700/255426 sum to373126,10 below its Total373136;this row accounts for the total discrepancy,so retain the printed columns. The current author-repository inventory of Infinigen15999 scene rooms,15864 rendering rooms and5173 3D-FRONT rooms belongs to different versions/processing levels from the formal21367 layouts;do not merge them into one split total.

**Split, baseline and budget**

The formal CVPR version has 21367 layouts/433842 objects. FID/KID use separate source references with the same 1500 prompts across methods; retrieval/rendering also affect distributions. Human ratings use 42 participants/15 scenes/3 room types and 6 dimensions on a 1–5 scale. The main paper delegates exact train/validation splits, complete budgets and data ablations to a separate document; no details are inferred for its main table. Pinned configs specify120 diffusion slots, AR length121,1000 training timesteps, v-parameterization and loss_iou=true. Their actual-run relation to the printed epsilon objective is separate, with no measured collision rate. The training entry merges the same dataset configuration with train_data and val_data separately. A validation sampler with shuffle=false controls ordering;dataset switches still govern random description rewriting and small-object filtering. Fix evaluation samples and texts,and disable or record augmentation before comparing layout density and text matching.

**Metrics and comparison conditions**

FID and KID use 3D-FRONT/Matterport/Inf references separately; the KID table uses a×0.001 display scale. CLIP is text–render cosine, and 1–5 human ratings cover text, visuals, richness, position, orientation and overall preference. Evaluation code uses ViT-B/32, truncates to 300 characters before tokenization and averages surviving pairs after exceptions. Preserve valid-pair denominators and long-text token settings:300 characters do not guarantee fitting the token window. Object count, density, collision/support relations and new-geometry quality are independent endpoints. CLIP first asserts equal numbers of text records and PNGs,then opens images by scene_index;equal counts still require ID-level correspondence. Long text keeps the first300 characters plus an ellipsis,and tokenization exceptions are skipped. FID/KID independently process image directories,so each metric family needs its own valid-population record.

## PrITTI: Primitive-based Generation of Controllable and Editable 3D Semantic Urban Scenes

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Tze_PrITTI_Primitive-based_Generation_of_Controllable_and_Editable_3D_Semantic_Urban_CVPR_2026_paper.pdf)

**Data, units and access conditions**

The 61913/1233 counts are pose-centered layout blocks, potentially sharing nearby city content; preserve spatial grouping and scene identities. KITTI-360 supplies primitive/ground annotations merged into 16 categories, with 11 object and 5 ground representations. The paper delegates Argoverse2 to a separate supplement; its main table supports KITTI-360 only. Original data, annotations and backbone rights follow their respective terms. Formal CVF June2026 and first arXiv2025-06-23 are separate dates; the formal PDF release day is unknown.

**Split, baseline and budget**

KITTI-360 provides ego-centered64×64m blocks at 61913 training/1233 test poses and 16 merged classes. The paper aims to minimize spatial overlap; exact split IDs are outside the main table. Ground resolution is 256², channels per branch32, with 6 layers each in object encoder/decoder and 514 queries. Generation uses training references and 256² semantic BEV maps for FID/IS; P/R use 1000 maximally spaced references and k3. Each method generates as many outputs as references with 250 DDPM steps. PrITTI balances3 vegetation labels without CFG; baselines are unconditional. Timing averages100 samples, accumulating hierarchical stages. Main-text hardware/full training budgets remain unknown.

**Metrics and comparison conditions**

Reconstruction IoU is foreground occupancy; mIoU excludes empty space. AP3D excludes vegetation ellipsoids and averages IoU thresholds .05–.50, while AP50 fixes .50; height MSE has a×10^-2 table scale. Generative FID/IS/P/R describe semantic BEV distributions against training references. Native 2.52MB is per-sample representation storage, not peak GPU memory or model weights. Primitive editing, ground–object consistency, road connectivity/collisions and photorealistic texture have separate endpoints. Match conditioning distributions, reference selection and budgets before ranking generation metrics.

## Breaking the 3D Dataset Bottleneck: Fast Scalable Generation of Aligned 3D Assets from Scratch for Category 6D Pose Estimation and Robotic Grasping

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Guillaume_Breaking_the_3D_Dataset_Bottleneck_Fast_Scalable_Generation_of_Aligned_CVPR_2026_paper.pdf)

**Data, units and access conditions**

GenNOCS3D/6D and GenOmni3D/6D distinguish meshes, categories and annotated-image counts. Texture siblings sharing100 depth parents call for parent-grouped leakage checks; full parent IDs/train–validation/category isolation are unspecified. Mixed rendering reuses real RGBD backgrounds/depth/shadows, so synthetic target labels and real pixel sources are separate. NOCS REAL275 is a downstream test, distinct from simulated grasping and the 6-class real evaluation. dataset, backbone-model and asset rights require separate confirmation. Formal CVF month is 2026-06; first-draft and exact formal-PDF dates remain unknown. Split all10 texture siblings from each depth parent together. Carry parent ID,prompt,filtering selection,geometry-generation seed and real-background ID through meshes/images. Keep separate inventories for the full153-category generation population and6-category grasp subset before testing unseen parents,backgrounds and categories.

**Split, baseline and budget**

Each category uses 100 depth parents×10 textures for 1000 outputs. GenNOCS has 6 categories/6000 meshes/600K images; GenOmni has 153 categories/153K meshes/1.2M images. The 5 roughly 100K-image data ablations evaluate DualPoseNet on REAL275; full-data/refinement Avg 58.49 is separate. Grasp training selects100 objects per category,600 meshes total, and crosses native/randomized textures. Real tests report36 unique objects/108 pose estimates with separate detection/grasp percentages; actual grasp-trial denominators are unknown. Filtering under 10min/category and about 2h manual NOCS preparation are distinct. Image-to-mesh under 1min and roughly 3min/asset for the pipeline cover different stages. For the roughly100K-image Table5 comparisons,fix DualPoseNet and the REAL275 test before changing mesh source and shadows separately. Retain all four texture train/test cells:native→native,random→native,native→random and random→random. Record real grasp attempts/successes and detection conditions by category;108 pose estimates do not supply every grasp denominator.

**Metrics and comparison conditions**

Canonical-orientation consistency is reported separately for NOCS/Omni categories without one explicit angular tolerance or sampling confidence interval. Pose evaluation uses symmetry-aware rotation/translation thresholds and IoU 50/75. Avg averages10 heterogeneous threshold metrics; it is not one pose-correctness probability. Simulation measures grasp success, bidirectional surface error bi and voxel IoU. Real detection/grasp percentages retain separate denominator semantics. Measure template-related shape diversity, alignment, downstream completion/grasping and source-asset quality independently.

## OMGTex: One-stage Multi-style Facial Texture Reconstruction without Geometry Guidance

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Xiao_OMGTex_One-stage_Multi-style_Facial_Texture_Reconstruction_without_Geometry_Guidance_CVPR_2026_paper.pdf) · [Code](https://github.com/XZT24/OMGTex)

**Data, units and access conditions**

CANVAS pairs multistyle face images with UV maps through existing face textures, AvatarTex geometry, Kontext augmentation and artist edits; FFHQ/LPFF supply real-face tests. The 500 CANVAS test examples are sample counts; identity/style-family independence, source-pair sibling groups and total training size are incompletely specified. Face-only inference, geometry-dependent training targets and shared rendering geometry are separate conditions. arXiv v1 was first submitted on 2026-05-25; the reviewed CVF paper has a proceedings month of 2026-06. Original-data, backbone and derived-texture rights remain separate.

**Split, baseline and budget**

Tests use 1000 random FFHQ images,1000 LPFF images and 500 dedicated CANVAS examples. Results share FLAME UV and FreeUV geometry for rendered PSNR/SSIM/LPIPS/FID. Main-text training pair totals, identity-level train/validation isolation, compute and exact sampling steps are unknown. Reported time is 7s versus AvatarTex90/Soap360/FreeUV20, without one main-text hardware/preprocessing boundary. Figure 1 explicitly overlays cropped input glasses on display renderings; distinguish display processing from UV-model output. That caption alone does not establish whether all quantitative tables use this overlay.

**Metrics and comparison conditions**

Rendered PSNR/SSIM/LPIPS/FID and landmark L2 measure appearance and UV component position separately. Interpret comparisons under fixed canonical UV/shared geometry. RGB maps, relightable PBR, occlusion completion and local-edit preservation need distinct tests. Spectral SNR concerns observability; training gradients also depend on loss/time weighting, so a natural-image spectrum alone does not fix high-frequency supervision strength. One-stage describes pipeline organization; report exact NFE and gradient-correction counts with the configuration. For structural guidance,report UV landmark L2 from the same landmark detector alongside rendered metrics,and aggregate by identity/source-pair family. Record measured canonical-energy improvements,the natural-image spectrum hypothesis and actual loss/time weighting separately;fix the backbone and sampling budget when comparing gradient guidance with ControlNet.

**Author implementation profile：** The author infer.py example uses FLUX.1-dev,single-condition LoRA,512×512 output,cond_size=512,max_sequence_length=512,25 steps,guidance_scale=3.5 and gradient_guided_refine=False. Specify this switch and the actual checkpoint when comparing base diffusion output,gradient-guided texture alignment and subsequent texture optimization. The repository describes two checkpoint variants; report fidelity and style generalization by selected version. Author-owned source has a root MIT license; EasyControl and FLUX model conditions are separate.

## FISHuman: Fine-grained Single-image 3D Human Reconstruction via Multi-view 4D Remeshing

[Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026/papers/Liu_FISHuman_Fine-grained_Single-image_3D_Human_Reconstruction_via_Multi-view_4D_Remeshing_CVPR_2026_paper.pdf)

**Data, units and access conditions**

THuman2.1 training scans,2K2K/Sizer test subjects and SHHQ/self-collected qualitative images are different sets. The 25 paired RGB/normal views per scan are correlated observations; complete identity-level cross-source deduplication, validation proportions and synthetic-view isolation are unspecified. Video priors complete backs/occlusions, while later mesh fitting targets the input identity. Data, Wan2.1, repose models and external rigging tools have separate rights/access terms. Formal CVF month is 2026-06; first-draft/exact PDF dates remain blank.

**Split, baseline and budget**

Training selects 1559 THuman2.1 scans with 25 RGB/normal views each at 480p on 2 A100s, using AdamW lr1e-4. Full training duration/LoRA rank are unknown. Optimize a static mesh for 300 steps, canonical/offsets jointly for 200 and UV for 500; Lap/ARAP weights are .4/.03 and TV .5. Tests use 100 random2K2K subjects and 50 Sizer subjects. Arbitrary poses receive quantitative evaluation; A-pose conversion is mainly qualitative. Human3Diffusion training includes 2K2K, a separate baseline-overlap condition. Single-A6000 stages take5min video,2min remeshing and 10s UV, totaling 430s.

**Metrics and comparison conditions**

Geometry uses CD/P2S in centimeters and NC separately. Rendered PSNR/SSIM/LPIPS evaluate the observed identity’s appearance. The 4D index is a view: distinguish canonical mesh, view-specific deformations and the final front-view output from physical-time motion. Shared connectivity/UV correspondence and unique canonical decomposition need separate verification. Canonical/offset compensation can preserve the same deformed result, so canonical interpretation requires explicit anchors. Editable appearance, standard rigging and measured animation stability have different endpoints. Detached canonical coordinates control the offset network’s backward-gradient interface;canonical and offset states still receive joint supervision through deformed rendering. Export canonical geometry,per-view deformations and the front-view mesh separately,and compare regularization/anchoring conditions under the same normal/silhouette supervision.

## FullPart: Generating each 3D Part at Full Resolution

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2510.26140v1)

**Data, units and access conditions**

PartVerse-XL draws from Objaverse-XL. Connectivity/UV/material cues and SAM-2/Samesh presegmentation precede Blender-based human merging/splitting/filtering, retaining textures. Qwen2.5-VL captions use corresponding whole-object/isolated-part views. Distinguish40K objects,320K parts and 100 test objects; identity/asset-family split IDs, validation proportions and per-asset licenses are not fully listed. The author [project](https://fullpart3d.github.io/) links resources; data, models and source assets have separate rights. First/read arXivv1 is 2025-10-30. Formal ICLR2026 identity is separate, with exact publication month/day unknown.

**Split, baseline and budget**

PartVerse-XL reports 40K objects/320K parts across over 200 categories, with 100 manually selected untrained test objects. Training uses 8 A100s: layout 96h/batch 64, structure 144h/batch 8 and texture 144h/batch 8. Training keeps the 30 largest boxes. Select 1 of 24 rendered views/object, drop conditions with probability .1 and use CFG3.5. Inference filters malformed boxes and applies NMS IoU .7; sequential sampling for over 30 parts fixes previous global tokens. Part-CD uses matching layout boxes; layout-generation error and local geometry are separate. The main table does not give complete inference latency/memory.

**Metrics and comparison conditions**

Global F-score at threshold .1, CD and ULIP alignment differ from Part-CD under matching boxes. Full distance-normalization/squaring conventions are not detailed; match scales for absolute cross-dataset comparisons. Per-part 64³ resolution,2048³ address coordinates and the 30-part cap are different budgets. All-token inter-part attention scales with the total part/token population. Semantic parts, mesh-interface correspondence, articulation and collision/assembly validity need separate measurements; visual edit preservation and quantified stability are separate endpoints.

## Structured 3D Latents for Scalable and Versatile 3D Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2025/papers/Xiang_Structured_3D_Latents_for_Scalable_and_Versatile_3D_Generation_CVPR_2025_paper.pdf)

**Data, units and access conditions**

The 500K assets come from Objaverse-XL, ABO,3D-FUTURE and HSSD; Toys4K is described as excluded from training. Assets,150 rendered views per asset and 68 text/67 image preference conditions have different units. Complete asset-family splits, validation proportions and near-duplicate IDs are unspecified in the main text. Novel AI conditions do not establish semantic isolation from training assets. Official [project](https://trellis3d.github.io/) and [source](https://github.com/microsoft/TRELLIS) provide entry points. MIT root-source, data, model and upstream-component terms differ. First manuscript date2024-12-02 is retained from the existing arXiv record. The read 12-page formal CVPR2025 paper has proceedings month2025-06, exact release day unknown.

**Split, baseline and budget**

Use roughly 500K Objaverse-XL/ABO/3D-FUTURE/HSSD assets, GPT-4o captions and 150 rendered views per asset, with CFG drop0.1. Basic/Large/XL have 342M/1.1B/2B total parameters. XL uses64 A100 40GB GPUs for 400K steps/batch256 at lr1e-4. The paper describes CFG3 and 50 sampling steps. The pinned source has independent structure/SLAT sampler configurations; record each stage configuration and call count. Quantitative tests use Toys4K, normally Gaussian appearance and mesh geometry. Preference tests use 68 AI text/67 AI image conditions and over 100 participants. Table4 changes the current stage at Large scale while keeping the other stage at XL;interpret structure/local-generation ablations separately. Table5 reports the overall B/L/XL capacity comparison independently. Record each sampler’s time coordinate,step sign,CFG and actual call count before summing structure,SLAT and output-decoder time.

**Metrics and comparison conditions**

Group AE appearance PSNR/LPIPS separately from mesh CD/F-score/normal rendering. Generated FD/KD uses distinct Inception-v3, DINOv2 and PointNet++ features; Table2 displays KD×100. CLIP and human preferences have their own condition populations. Gaussian/RF appearance and mesh geometry come from different decoders. The 64³×8 and 32³×64 configurations change spatial organization and channels; preserve sparse active-token counts and time complete sampling separately from decoding. The paper’s CFM path is x(t)=(1−t)x0+tε,with target velocity ε−x0. Sampling from noise to data requires checking integration direction in that same time coordinate. Evaluate fixed-structure detail variation,local-latent editing and complete-mesh surface preservation through separate endpoints.

## HilbertGen-3D:Hilbert--Multifractal Conditioning for Topology-Aware 3D Generation

[Paper](https://neurips.cc/virtual/2026/poster/152101) · [PDF](https://arxiv.org/pdf/2610.22720v1)

**Data, units and access conditions**

The ShapeNet overview contains51127 shapes/55 classes; main comparisons train Chair/Airplane/Car, with Lamp/Vessel in the samePDF appendix. Category scope and whole-library size are separate. Build the inference bank from the train split; the VAE learns training-shape condition distributions, and evaluation references have a separate split. Code configurations sample2048 points per shape; the validation scorer selects points10000:12048 per file and averages8-vs-8 groups over3 permutations. Identify this interface separately from main-table/sensitivity settings. The author repository provides method code; ShapeNet access/licenses follow the original dataset release.

**Split, baseline and budget**

Chair/Airplane/Car from ShapeNet form the main experiment. The configuration uses 2048-point clouds, 32³ voxels, patch4 and1000 DDPM steps, with batch512 for10000 epochs, HMC scales3/4/5, window64 and bottleneck depth4. The separate condition VAE uses latent64, batch256, 2000 epochs and beta0.05. Main tables separate bank/VAE conditions. Airplane ablations use batch128/2000 epochs; sensitivity uses4 seeds0/11/12/13 and validation N664. Source also exposes a default reference/test condition path; explicitly choose the corresponding bank/VAE source for those tables and fix the evaluation split/grouping protocol.

**Metrics and comparison conditions**

CD/EMD define generated-to-reference point-cloud distances for percentage1-NNA and COV. Interpret1-NNA using absolute distance from50%, including values below50; COV measures the reference-shape share covered by generated samples, with geometry quality assessed separately. Keep main bank/VAE tables, smaller ablations and validation-group statistics distinct. Hilbert reordering preserves voxelized mass and generalized dimensions are order-invariant; holes, connectivity and Betti/persistent-homology properties need independent topology measurements.

## Dream-Cubed: Controllable Generative Modeling in Minecraft by Training on Billions of Cubes

[Paper](https://neurips.cc/virtual/2026/poster/139806) · [PDF](https://arxiv.org/pdf/2604.22847v1)

**Data, units and access conditions**

Minecraft1.12.2 uses32³ chunks as asset units. The core vocabulary has117 blocks; 6 human-authored maps add358762 chunks and expand it to177 blocks. The p3 overview reports1667781 core chunks, while the15 Table1 rows sum to1846052, including178271 Village chunks; excluding that row gives1667781. The Natural subsection1521781 plus Cave146000 also equals the overview. Preserve these source-specific counts; unique deduplicated core size and set overlap are unestablished. Human maps were collected with creator permission; data, game assets and software have separate terms. The official repository links original data entry points.

**Split, baseline and budget**

Generate100 samples per biome, 1500 rendered images across15 classes. Compute FID against validation references and subtract a real-reference FID using100 held-out chunks. Compare MD4/DDPM at patch2 with the same backbone; MD4 also uses patch4. Appendix training uses batch512/4 H100 GPUs, 20 epochs for patch2 and160 for patch4 to match patch-token counts, CFG dropout0.2 and sampling scale4.0. Training text reports approximately192 GPU-hours for all models, without per-model allocation.19 Minecraft-experienced institutional participants perform2AFC with rotatable views; retain clustering of repeated trials by participant.512 model-vs-model trials assess FID agreement. Patch2/4 use4096/512 patch tokens. Matching token exposure with20/160 epochs gives patch4 an8-fold greater number of chunk exposures;attention/MLP costs and measured GPU time remain separate. Each2AFC side displays4 chunks from one source,so a trial compares source sets;retain dependencies from shared biome,participant and repeated sampling.

**Metrics and comparison conditions**

Adjusted per-biome FID subtracts real-reference FID from generated FID and measures rendered appearance distributions. Separately assess block frequencies/vocabulary coverage, hollow interiors, subsurface structure, traversability and interaction tasks. Report2AFC win rate, trial counts and participants as separate units. Analyze FID/human agreement using the same generated samples, stratified by biome FID gap; distinguish CFG-prototypical preferences from realism. Keep training allocation, chunk sampling and H100 world-extension latency separate. Subtracting a fixed real-reference FID preserves model ordering within that biome;cross-biome means additionally require fixed class sets and weights. The fixed-source calc_fid path takes directory-to-directory FID and averages successful biome results,skipping a class if its reference directory is missing;the inspected path performs no real-reference FID subtraction. Record raw/adjusted conventions,actual class coverage and cached reference statistics before comparing run output with Figure2. Vocabulary coverage and JS exclude air;underground structure,traversability and user-condition accuracy each require separate endpoints.

## Hi3DGen: High-fidelity 3D Geometry Generation from Images via Normal Bridging

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Ye_Hi3DGen_High-fidelity_3D_Geometry_Generation_from_Images_via_Normal_Bridging_ICCV_2025_paper.pdf)

**Data, units and access conditions**

DetailVerse contains700K synthetic meshes; normal training uses500K of these assets to form20M image pairs, and geometry training also uses170K Objaverse assets. Approximately14M DiffusionDB raw prompts pass through LLaMA processing, FLUX.1-Dev generation, OrientAnything filtering, TRELLIS lifting and human/automatic cleaning. LUCES-MV evaluates real-world normals; complete train/test overlap controls are not detailed in the selected main text. Assets, RGB-normal pairs, prompts and rendering views are distinct units. Dataset, foundation-model and software terms follow their original releases.

**Split, baseline and budget**

Normal training combines real-domain data with20M RGB-normal pairs rendered from500K DetailVerse assets; geometry training uses170K cleaned Objaverse and700K DetailVerse assets. Evaluate normals on LUCES-MV and render generated geometry normals from22 views. The3D user-study pool contains300×6 generations:50 amateur users assess100×6 sampled outputs and10 professionals assess20×6. Images, methods and participants are distinct units. Dora comparisons use project-page examples; retain available inputs, sampling and training budgets for public/commercial methods separately. The main text gives no unified GPU budget.

**Metrics and comparison conditions**

NE is normal angular error in degrees; SNE emphasizes sharp-edge regions. Geometry-normal evaluation uses22 views, with image-to-normal scores separated from complete3D geometry and user preference. Preference concerns overall shape/local-detail consistency with the input image. Retain the original sharp-edge detector and mean/median convention for DetailVerse statistics. Visual sharpness, visible-surface consistency, hidden-surface accuracy and material quality are separate endpoints. Preserve the original inputs and populations for NiRNE normal metrics,22-view normal-to-geometry evaluation and the two preference groups. Track700K training assets,the500K subset and20M image pairs in their respective units.

## Baking Gaussian Splatting into Diffusion Denoiser for Fast and Scalable Single-stage Image-to-3D Generation and Reconstruction

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Cai_Baking_Gaussian_Splatting_into_Diffusion_Denoiser_for_Fast_and_Scalable_ICCV_2025_paper.pdf)

**Data, units and access conditions**

Object training uses730000 Objaverse assets and220000 MVImgNet samples, retaining each source definition of a3D asset or multiview sample. Objaverse renders32 random views per object at50° field of view. Scene sources include approximately80000 RealEstate10K video clips and10510 DL3DV-10K videos spanning96 complex scene categories; video counts and mesh counts have different units. RealEstate10K uses its standard train/test split; object tests use ABO and GSO. Audit cleaning, cross-source overlap and true hidden-surface geometry by asset ID. The paper/author project provide resource entry points; original dataset access and licensing terms remain separate.

**Split, baseline and budget**

Object decoding uses depth0.1–4.2 and clips centers to[-1,1]³; scene depth is0–500. After mixed training, only the corresponding branch is fine-tuned. Mixed training uses32 A100 GPUs for40000 steps with batch16 per GPU, followed by64 A100 GPUs for object80000 steps/batch8 or scene54000 steps/batch16; increasing256² to512² adds20000 steps. RGB L2/VGG19 supervise denoising and novel views, with an object-distribution warm-up. Each evaluation instance has1 input/10 test views. The5.8-second256² A100 timing covers image-to-Gaussian inference; external text-to-image/video frontends require separate timing.

**Metrics and comparison conditions**

PSNR/SSIM/LPIPS assess selected test views; FID assesses rendered distributions. Measure consistency from shared3D rendering separately from hidden-geometry accuracy. The user study has27 participants rating14 objects on a1–7 scale; distinguish participants, objects and ratings. Table2 adds modules cumulatively, so each increment depends on previously enabled modules. For unit ray direction d, RPPC point p can be obtained from Plücker moment m by p=d×m, with inverse m=p×d. Fix rays, normalization and camera ranges when testing the learning effect of this parameterization. Record noisy RGB,predicted Gaussians and rerendered x0 at each step,then compare image denoising,cross-view shared state and final3D geometry separately. Table2’s17.63/20.57/20.94/21.73/22.07 forms a cumulative ablation;compare marginal results against the preceding configuration. Account separately for30-step DDIM,training and image-generation frontend costs.

## MS3D: High-Quality 3D Generation via Multi-Scale Representation Modeling

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Luo_MS3D_High-Quality_3D_Generation_via_Multi-Scale_Representation_Modeling_ICCV_2025_paper.pdf)

**Data, units and access conditions**

Training uses a filtered Objaverse subset whose asset total is unspecified in the main text. Each object has36 views, with24 and12 at two elevation levels; preprocessing makes meshes watertight for SDF computation. Testing uses all1030 GSO objects. OmniObject3D text states5 randomly sampled per category and1038 total shapes; preserve both source statements and verify the category/sample list. Evaluation uniformly samples20000 surface points per shape and aligns predictions to GT. Text demonstrations use480 prompts from DreamFusion/MVDream sources. Record train/test asset IDs, cross-source duplication and frontend-pretraining overlap separately. Dataset access/licenses follow their releases.

**Split, baseline and budget**

Geometry and texture train separately on8 A800 GPUs with batch1 per GPU: geometry100000 steps/5 days and texture40000 steps/2 days. SDF supervision combines512³ grid centers with near-surface points; Dual Marching Cubes extracts meshes and nvdiffrast renders them. In main single-image comparisons, MS3D, InstantMesh, MeshFormer and TRELLIS* use Zero123++ views/normals, while CRM/LGM retain original frontends. Module ablations instead use GT posed views; the fixed24-hour supervision comparison is separate. Under5 seconds refers to reconstruction, with under1 second for the texture module; external generation frontends require additional timing. The main table uses generated multiview frontends,while Table2 module ablations use posed GT images. Treat the image frontend,camera correspondence,structure/features and rendering supervision as separate comparison axes. Preserve the actual budget of the24-hour rendering-supervision experiment and list the full table configuration independently.

**Metrics and comparison conditions**

Color/normal PSNR and LPIPS assess view reconstruction; F-score and Chamfer distance assess aligned mesh surfaces, using20000 points per shape. The selected main-text scope does not specify the F-score distance threshold. Separate real multiview inputs, generated multiview frontends and text conditioning, pairing comparisons by frontend and asset split. Fix inputs/training budget for multiscale/single-scale, DINO/SAMv2 and sparse-convolution ablations. Keep GT-view module-ablation values distinct from the main single-image pipeline, and report texture-module time separately from full latency.

## ProlificDreamer: High-Fidelity and Diverse Text-to-3D Generation with Variational Score Distillation

[Paper](https://proceedings.neurips.cc/paper_files/paper/2023/hash/1a87980b9853e84dfb295855b425c262-Abstract.html) · [PDF](https://proceedings.neurips.cc/paper_files/paper/2023/file/1a87980b9853e84dfb295855b425c262-Paper-Conference.pdf)

**Data, units and access conditions**

The3D evaluation uses100 text prompts from DreamFusion/Magic3D/Fantasia3D;25 are a randomly selected subset. Count objects, views and reference images separately. The2D FID experiment randomly selects1000 MSCOCO2014 validation prompts and1 generated image per prompt, comparing against the entire validation image distribution. Human evaluation uses15 prompts/109 volunteers, with1635 pairwise judgments reported in the text; baseline displays use original-paper figures. Cluster repeated judgments by participant and prompt. No new3D training dataset is required; access/licenses for the pretrained2D backbone, COCO and base models follow their releases. The author code has a root Apache2.0 license.

**Split, baseline and budget**

Default experiments use1 particle and at most4 under resource limits; an identity-rendering 2D isolation experiment also tests8 particles. Noise time changes from U(0.02,0.98) to U(0.02,0.5), with VSD CFG7.5 versus SDS100. Each of100 prompts renders10 uniformly spaced views at30° elevation, totaling1000 images; the reference has500 images per prompt,50000 overall, from50-step DPM-Solver++. The25-prompt multiparticle comparison randomly selects1 particle per prompt. Source README examples use25000/15000/30000 steps, approximately27GB/<20GB/512² texture rendering, and100000 steps for4 particles. Keep these entry-point budgets separate from paper results; time scheduling, backbone inference and all stages together for the end-to-end budget.

**Metrics and comparison conditions**

The3D-FID metric is FID between2D renders of3D outputs and teacher2D images; assess true surfaces, hidden-view geometry, Janus artifacts and editability separately. Matched512² rendering and annealing help isolate SDS/VSD score updates; identity-rendering2D experiments isolate sampling. Distinguish random seeds of single-particle runs, joint multiparticle optimization and FID from1 randomly selected particle per prompt; full diversity needs coverage/quality over all particles. Specify effective conditional/unconditional CFG coefficients: the source training-guidance and2D sampling-helper interfaces use same-named scales whose coefficients differ by1. The100 prompts with10 views each yield1000 renders;500 reference images per prompt yield50000 references. Record these units separately. The25-prompt multiparticle comparison randomly selects1 particle per prompt and evaluates that selected marginal distribution;report coverage and inter-object diversity across all particles separately.

## Advancing Text-to-3D Generation with Linearized Lookahead Variational Score Distillation

[Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.html) · [PDF](https://openaccess.thecvf.com/content/ICCV2025/papers/Lei_Advancing_Text-to-3D_Generation_with_Linearized_Lookahead_Variational_Score_Distillation_ICCV_2025_paper.pdf)

**Data, units and access conditions**

Quantitative evaluation randomly selects20 text prompts from the DreamFusion gallery; a2D Gaussian example isolates update order and overfitting. Report prompt, view and teacher-reference image counts separately. The selected main text does not fully specify the latter two, so prompt counts cannot supply image sample sizes. No new3D training set is required; the method depends on an existing2D diffusion backbone. Record backbone-pretraining overlap, prompt selection, cameras and reference-sampling settings separately during verification. Data/model terms follow original releases.

**Split, baseline and budget**

Compare SDS/VSD/ESD/L-VSD/HiFA within threestudio at rendering resolutions64 and256. LoRA-step/order diagnostics mainly use a hamburger prompt with γ=1/2/5/10; L-VSD additionally tests learning rate scaled to0.1. The first-/higher-order norm diagnostic sets η0.01. Qualitative η ablations use0.001/0.01/0.1/1, with a separate last-layer approximation. Each iteration adds1 LoRA forward pass over VSD, while complete generation still takes hours. The main text does not specify a complete GPU or pipeline training/generation budget; the incremental step cost is separate from total latency.

**Metrics and comparison conditions**

CLIP takes the angle after image/text embedding cosine similarity; the table uses↓ for smaller angles, with units unspecified in the selected main text. FID compares randomly rendered images against the text-conditioned teacher distribution. Evaluate hidden-surface geometry, cross-view identity and Janus separately, distinguishing teacher2D-image FID from geometry truth. LoRA denoising loss, prediction norms and first-/higher-order correction norms diagnose optimization and do not independently measure3D output quality. For the20-prompt comparison, preserve prompt lists, views and repeated seeds; last-layer approximations need total budgets and floater measurements. For current LoRA prediction f and denoising gradient g,record the first-order response along−ηg separately from nonlinear prediction after the actual parameter update. Use identical rendered samples,noise and cameras for both. Report floaters,final geometry and complete optimization time for the last-layer approximation.

## UniLat3D: Geometry-Appearance Unified Latents for Single-Stage 3D Generation

[Paper](https://openaccess.thecvf.com/content/CVPR2026F/html/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.html) · [PDF](https://openaccess.thecvf.com/content/CVPR2026F/papers/Wu_UniLat3D_Geometry-Appearance_Unified_Latents_for_Single-Stage_3D_Generation_CVPRF_2026_paper.pdf)

**Data, units and access conditions**

Training draws approximately450000 curated assets from Objaverse(XL), ABO,3D-FUTURE and HSSD. Testing uses all3218 Toys4K objects. The complex set combines500 Sketchfab and500 Toys4K assets,1000 overall; its Toys4K component shares source membership with the main test, so compare groups separately. GSO provides additional geometry evaluation; the selected main text does not enumerate its test size or a cross-source train/test deduplication list. Conditions come from previous methods or VLM generation and should be stratified against real photographs. Dataset, base-model and website access terms are separate from the author-code root Apache2.0 license; code provides reference inference.

**Split, baseline and budget**

VAE and flow train on64 GPUs within two weeks; GPU types and allocation between components are unspecified. Approximately450000 public3D assets train the system, with reconstruction supervised by color L1/LPIPS/SSIM, KL and occupancy/geometry losses. Generation uses4-view DINOv2-feature FD, with Blender rendering at FOV40°, resolution512 and object normalization. Report A100 timing and parameters separately for Gaussian/mesh outputs.19 participants choose the best among4 models over23 image prompts; account for repeated votes by person/prompt. The pinned commit is a reference inference entry; include condition encoding, sparse libraries, decoding/repair and sampling in the budget. The selected reference pipeline chooses DINOv2 or DINOv3 from the pretrained image_cond_model configuration;record this conditioning field separately from the DINOv2 encoder used for FD evaluation. The default run entry uses50 steps/CFG5;align paper-table sampling,attention implementation and output type before comparing latency.

**Metrics and comparison conditions**

CLIP measures rendered/conditioning-image similarity and FD uses DINOv2 features. Table ULIP/Uni3D values are multiplied by100. GSO CD table values use the10⁻³ scale, with F-score threshold0.01. Compare VAE PSNR/SSIM/LPIPS separately from generation-distribution metrics. One flow counts generative stages; end-to-end cost still includes sparsification, the two decoder types and mesh post-processing. Interpret parameter-scaling and joint/split dense-VAE ablations under their fixed tasks, with separate endpoints for Gaussian appearance, mesh geometry and physical materials. The formal Findings version’s32s mesh and8s/3s Gaussian timings each retain their output and attention conditions;the19-page draft’s36s remains separate. Treat the complex test’s500 Toys4K members as a source-overlap group,aggregate by asset,and cluster repeated user votes by person/prompt.

## Wayfarer: Expanding Explorable 3D Worlds via Consistency-Driven Image Generation

[Paper](https://arxiv.org/abs/2612.04915v1) · [PDF](https://arxiv.org/pdf/2612.04915v1)

**Data, units and access conditions**

Evaluation units are24 two-panorama scenes,12 outdoor scenes,5 long-route inputs,8 ablation worlds and4 free-space-pruning scenes. Human evaluation has27 participants over7 scenes and8 questions per opponent:4 route videos and4 screenshots. Sharpness/fidelity each have216 answers, stability/completeness each108, totaling648 aspect judgments. Distinguish participants, scenes, questions and aspect judgments, clustering repeats by participant/question. The system uses existing image generators, VLMs, PaGeR/WorldMirror and ArtiFixer without a new training dataset. External model/API, generated-asset and input-image access/license terms remain separate.

**Split, baseline and budget**

Each step tests distances1.5/1/0.5 times current median non-sky depth, with at most2 repair rounds. Delete new Gaussians inside0.9 times earlier radial depth; the previous far-field PSNR-drop threshold is1dB. Expand24 synthetic inputs once, including a12-scene outdoor subset, with matched routes/cameras:13 positions per segment×4 headings,8 lateral held-out cameras and the input camera. For5 long-route inputs, each method follows a suitable path and comparisons match distance normalized by initial median non-sky depth, with near0–3 and far3–10. Count all generation/check/optimization/repair calls; unified hardware/end-to-end cost tables are unspecified in the selected scope. Magnification divides the nearest earlier camera-to-surface distance by the new camera-to-surface distance. Thresholds0.8/2 define keep,detail and create regions,and paste-back additionally requires depth agreement. World checks use the preceding world as the retention reference;0.9 radial-depth pruning applies at initialization and after densification.

**Metrics and comparison conditions**

Start PSNR/LPIPS measure preservation of the input view, while CLIP-IQA+/Q-Align assess no-reference rendered appearance. Coverage is the pixel fraction with opacity at least0.5 and does not supply new-region geometric truth. Far-field PSNR measures retained observations; record VLM consistency and human preferences with question/model versions. Long-route tables sample paired distance ranges, so Wayfarer samples/values can differ by opponent. User overall pools648 aspect judgments, with27 participants retained as clustering units. Evaluate static-world exploration, lighting, physics and interaction as separate endpoints. Measure input preservation,far-field retention before/after a world update,route appearance and opacity coverage separately. Each opponent’s648 user-study judgments arise from27 participants×(4 videos×4 aspects+4 screenshots×2 aspects);cluster by participant and question. The216/108 aspect counts use different denominators.

## TopoRefine: Geometry-Guided Topology Refinement for Native 3D Generation

[Paper](https://arxiv.org/abs/2612.05606v1) · [PDF](https://arxiv.org/pdf/2612.05606v1)

**Data, units and access conditions**

Reconstruction uses nearly900000 curated meshes from internal collections, Objaverse and TexVerse; private-data proportions and complete licensing are unspecified. Adaptation adds nearly400000 TaoFlowForge generated/reference pairs and synthetic reference-vertex corruptions. TaoFlowForge/MeshFlow each supply300 test meshes with the same reference-asset set, excluded from training. Compare generator outputs with paired references;600 outputs do not imply600 independent reference assets. Additional LATO.2 tests examine large structural omissions/distortions. Record data access, generator versions, reference frames and pair licensing separately; the author project is a resource entry point.

**Split, baseline and budget**

Fine/coarse grids are512³/64³ with at most128 vertices per cell; the encoder has1024 latents of960 channels. Count decoding uses4 blocks/1024 channels/16 heads, and coordinate decoding9 blocks/960 channels/15 heads. Synthetic adaptation uses64 examples per GPU,300 warm-up updates and BF16. Clean-input probability is0.15, with local additions/removals of20%–50%. Coordinate training/adaptation use GT-count queries; inference uses predicted counts. Entire over-capacity pairs are discarded. Synthetic corruption precedes equal mixing with TaoFlowForge errors; MeshFlow is unseen during adaptation. Complete GPU counts, stage steps and latency are unspecified in the selected setup. Appendix adaptation equally mixes synthetic and TaoFlowForge examples while freezing both decoders. The512³ fine grid,64³ coarse grid and128-per-cell capacity separately constrain coordinates and counts. Corruptions preserve the original occupied coarse cells;evaluate entirely missing cells with a mechanism that expands candidate support.

**Metrics and comparison conditions**

Compute per-asset metrics and macro-average within each generator: reported CD-L1/ECD/Euler values are multiplied by100, and HD/NC by10. Euler error is absolute Euler-characteristic difference divided by reference-face count; separate it from surface geometry, edge connectivity and manifoldness. T-F1 matches endpoints/reference edges at0.005D/0.01D, where D is the reference bounding-box diagonal. NME is the percentage of unique undirected edges incident to more than2 faces. eV/eF are absolute natural-log vertex/face-count ratios. Jointly assess vertex F1, geometry, T-F1, count errors and NME so that surface deletion remains visible. Within a candidate cell,the complete-prefix score sums the selected slot logits;the remaining Bernoulli prefix log-likelihood terms are shared across candidate lengths. Compare allocation,coordinates and connectivity on the same candidate-cell set,then evaluate surface distance,reference topology and NME as three endpoints.

## SARe++: Appearance-Aware 3D Fragment Reassembly with Online Diffusion Reinforcement

[Paper](https://arxiv.org/abs/2612.05199v1) · [PDF](https://arxiv.org/pdf/2612.05199v1)

**Data, units and access conditions**

Breaking Bad Everyday/Artifact use non-volume-constrained fractures with synthetic textures. OmniObject3D propagates original source-mesh texture to fragments, and RePAIR uses native scanned textures. Geometry, GT poses, contact graphs and fracture-region labels supply training supervision; evaluate synthetic texture separately from native RGB. Four dataset groups appear in the main paper, without complete training/validation/test asset counts or fixed split lists. Keep standalone supplementary Fantastic Breaks/FRACTURA results separate from main tables. Deduplicate/split by complete-object ID, then count fragments, queries and candidates per object. Original dataset licenses and texture-generation-tool access terms remain separate.

**Split, baseline and budget**

Each object has5120 surface queries allocated by area, with a frozen ShapeVAE geometry encoder and TriPoSG texture tokens;Fig2 marks the texture branch as trainable. Supervised training uses100 epochs,4 RTX4090 GPUs and AdamW learning rate10⁻⁴. RRF adds20 epochs on objects with at least15 fragments and samples8 complete candidates per object. Rewards combine pose/shape/contact/verify terms; the main paper does not specify all definitions/weights. Inference uses50 Euler steps, up to50 fragments and at least20 queries per fragment; hard-case budget tests use more than15 fragments. Training rewards use GT quality supervision, while inference requires no GT reward. Account for sampling, rigid alignment and optional second-pass structural refinement.

**Metrics and comparison conditions**

PA is the fragment share with placement CD below0.01, reported in percent. Object CD is displayed after multiplication by10³, rotation RMSE in degrees and translation RMSE after multiplication by100. PA counts fragments and object CD counts assemblies; queries are not independent evaluation samples. Separate SARe-Gen, zeroed-texture controls with the same branch, random/aligned texture and full RRF to test input evidence and post-training objectives separately. Compare50-step/query-budget timing under matched hardware and fragment difficulty, with independent measures for contacts, missing-fragment robustness and physical bonding strength. Separate the main-table geometry-only baseline from same-architecture zero/random/aligned texture controls before assessing RRF post-training. The query-budget table fixes training at5120;inference budgets1280/2560 yield PA66.65/83.25,CD5.35/2.19 and latency0.35/0.46s. Cluster by object when assessing fragment PA and assembly CD.

## DuetCrafter: Agentic Hybrid 3D Modeling with Geometric Tools for High-Fidelity Mesh Generation

[Paper](https://arxiv.org/abs/2612.06105v1) · [PDF](https://arxiv.org/pdf/2612.06105v1)

**Data, units and access conditions**

Evaluation contains16 representative assets spanning characters, animals, furniture and architecture with differing part complexity. An asset is the evaluation unit; its4 views are repeated observations. The selected setup does not fully list the provenance/licenses of approximately650000 generator-training assets or their overlap with the16 examples. Fixed train/validation/test IDs and benchmark access terms require accompanying records. Control leakage by complete-asset ID and record part-count/layout prompts separately. The project page introduces the method; assets, base models and external image services have separate access and usage conditions.

**Split, baseline and budget**

Multi-view training uses approximately650000 assets,32 GPUs,27000 updates and batch4 per GPU. SMD distillation uses32 GPUs,6000 updates and batch8; the student generates each part in4 Euler steps with conditional-only evaluation. Global/part image synthesis uses the GPT Image2 interface. Agent comparisons share GPT6-Astra(high), with GPT6.1-Sol(high) and matched Sol ablations reported separately. The16 examples are centered, normalized by longest dimension and rendered in4 orthographic clay views. Timing uses one H100 for geometry/texture; record image-API, reasoning, assembly and retry costs together. Fig8 lists planning2min27s,decomposition8min25s,generation19min04s and assembly37min07s. Their sum is4023 seconds,while Fig7 reports4015 seconds for the complete pipeline. Preserve both original aggregates and their8-second difference,and check the aggregation conventions separately. A direct-assembly comparison with the same generated part meshes isolates the assembly-harness setting.

**Metrics and comparison conditions**

CLIP-T/I average4 views with a100×2.5 reporting scale. CLIP-T uses a fixed reference-derived description; CLIP-I uses the original image. SigLIP2 So400m/16 at384×384 uses normalized image embeddings. VLM Geo/Aes/Sem scores on1–10 axes are normalized by clip((s−1)/9,0,1), assessing visible geometry, aesthetics and semantics. Report additional part counts for PartCrafter, masks for OmniPart,3D boxes for FullPart and2D prompts for FlexPart. The4-step claim concerns the native part student; measure end-to-end minutes and contact/interpenetration separately. Contact regions map through pixel-to-face correspondences to actual mesh vertices before SE(3) least-squares alignment. ARAP optimizes local rotations and vertices subject to control targets and fixed anchors. Evaluate contact correspondence,rigid registration,local deformation and complete-assembly geometry as separate endpoints.

## ContiStyle3D: Continuous Reference-Guided 3D Stylization with Texture-Color Control

[Paper](https://arxiv.org/abs/2612.05511v1) · [PDF](https://arxiv.org/pdf/2612.05511v1)

**Data, units and access conditions**

Ten content images crossed with12 textures and cyclic assignment of15 palettes produce120 triplets and480 endpoint GLBs, drawing references from MorphAny3D, StyleSculptor and DiDE. Table7 limits reference agreement, geometry and component ablations to10 triplets from1 content object; generation coverage and quantitative coverage have distinct units. Interaction ablation uses two7×7 fireplace grids; a bull grid is qualitative. Full splits, reference deduplication, licenses and access terms remain unspecified. Split by content ID and count triplets/endpoints/views separately; record backbone provenance and audit evaluation-set/implementation matching for external rows.

**Split, baseline and budget**

TRELLIS.1 image-large is frozen, with seed20260626 and sparse/auxiliary-SLAT/texture sampling of8/8/80 steps. Each color endpoint uses30 Adam iterations, learning rate0.015 and gradient clip1.0. The recorded device is RTX6000 Ada48GB; decoder-loss resolution is16³. Palette targets and preservation anchors are fixed before branch fitting; shared initialization undergoes texture-direction projection and RMS rescaling. Normalization, smoothing neighborhoods, palette spatial assignment and some loss subterms remain incompletely defined. Frozen weights retain per-instance generation/optimization costs; complete runtime is unreported. Regional appearance groups use normalized patch descriptors,luminance,detail and image coordinates,while attention keys/values retain original encoder tokens. Each color-fitting branch fixes its own carrier-relative target and preservation anchor. Frozen weights still incur per-instance sampling,30 Adam iterations and decoder-loss costs.

**Metrics and comparison conditions**

Canonical256×256 F11 renders use CLIP-I,5-scale RGB MS-SWD, HSV Bhattacharyya C-Hist with8 bins per channel, and grayscale-reference LPIPS/SSIM; displayed SSIM is multiplied by1000. The main text names InternVL2.5-8B as VLM evaluator while the appendix calls identity/prompt/scale/aggregation unspecified; retain this reporting discrepancy and calibration gap. Geometry uses100000 sampled points after independent centering/unit-sphere normalization, with CD/HD multiplied by100, excluding absolute pose/scale error. Grid RGB MAE uses0–255 union foreground and42 adjacent pairs per direction; report25 strict interior points separately from the joint corner. The bilinear latent derivatives are ∂F/∂β=ΔCs+αK and ∂F/∂α=ΔT+βK,with mixed derivative K. Evaluate source-adjacent boundaries,joint-corner algebraic recovery and decoded target attainment at25 strict interior points separately;compare geometry and cross-axis change at matched palette attainment.

## TOPFlow: Tree-Structured Occupancy Posterior Flow for Mesh Vertex Generation

[Paper](https://arxiv.org/abs/2611.37005) · [PDF](https://arxiv.org/pdf/2611.37005v1)

**Data, units and access conditions**

Toys4K has 1068 test objects, Objaverse 500 and DenseMesh 222, excluded from training by UID. The first two contain existing meshes; DenseMesh contains dense generative outputs. Their surfaces supply both conditioning points and references for compact-mesh generation. The appendix normalizes the longest reference bounding-box extent to 1.98 and derives UID-dependent seeds from 42. The 128 development and 256 report objects are disjoint and balanced by reference-vertex complexity. Preserve object IDs, reference mesh/normal preprocessing, generator versions and licenses. Assets, conditioning points, generated meshes and sampled queries are separate units; follow paper references to original dataset publishers.

**Split, baseline and budget**

Approximately 1.17M filtered Objaverse/XL assets use a 1024³ grid of depth 10. Training takes about 6 days on 8 H20 GPUs, with 350000 updates, global batch 128 and AdamW at 10⁻⁴. Inputs contain 16384 or 40960 surface points with normals; inference uses 20 Euler steps per level and CFG 2. Toys/Objaverse have no final-count condition; DenseMesh uses 4000. Nexus is a matched reimplementation; parameter overhead covers only the vertex denoiser. Search 125 temperature combinations on 128 development objects, then report fixed selections on 256 disjoint objects. Across 4 complexity groups, 10000 stratified paired bootstrap resamples yield 95% intervals for vertex DCD and mesh endpoints.

**Metrics and comparison conditions**

Mesh CD is the bidirectional mean unsquared distance to continuous triangles, multiplied by 1000. Sampled HD is multiplied by 100; NC uses absolute normal inner products and ignores orientation, with 100000 area-uniform queries per surface. V2S measures generated vertices against the reference surface. DCD penalizes nearest-match multiplicity among unique vertices, with exponential distance coefficient 1000. Surface F-score uses 20000 points per surface and threshold 1/128, equal to 4 finest voxel widths; percentages also depend on connectivity. Temperature confidence intervals resample paired objects. Record vertex/mesh endpoints with resolution and input conditions; rematch sets and normalization before cross-paper DenseMesh comparisons. At t≤1−δ,the appendix bounds local velocity error by16KL/δ²;evaluate finite-step integration,temperature and guidance through independent generation experiments. Metrics normalize the longest reference bounding-box extent to1.98;100000 area-uniform surface queries use a UID seed derived from42.

## Rattan: Growing Meshes with Structured Discrete Flows

[Paper](https://arxiv.org/abs/2611.36991) · [PDF](https://arxiv.org/pdf/2611.36991v1)

**Data, units and access conditions**

Training and test sets are strictly disjoint. Toys4K has 1068 objects and Objaverse 500, filtered to at most 4000 faces with 64–8136 vertices. DenseMesh contains 222 generated assets of about 500000 triangles each. BPT produces no valid mesh on 27 cases, so Table1 compares all methods on the common 195 cases; Rattan succeeds on all 222. Keep the 222-object inventory, 195-case comparison subset and 27 failures separate. GT-vertex connectivity, predicted-vertex full meshes and qualitative single-image results have separate units. Preserve IDs, failure rules and generator versions, distinguish image/point-cloud conditions, and follow original paper-linked data/model access and licenses.

**Split, baseline and budget**

About 1.17M filtered Objaverse-XL meshes with fewer than 8K vertices use a 1024³ grid of depth 10. Octree/Edge training uses 500000/200000 updates, global batch 128, with 8 GPUs for point clouds and 16 for images. Inputs are 40960/16384 points with normals or DINOv2-L features from 518×518 images. Octree sampling uses a 50-point physical-time grid, ε 0.05, M 128 and pattern temperature 0.1; edges use 50 steps and β 0.3. CFG is 0 for Toys/Objaverse, 1 for DenseMesh and 2 for images. The appendix substitutes predicted means and drops posterior variance in the missed-expansion criterion; frozen-rate simulation is approximate. Both Nexus stages are controlled reimplementations with matched data, architectures and budgets. Among222 Dense Mesh objects,the main table uses the common195 objects on which BPT succeeds;track Rattan’s222 successful objects separately. Adaptive τ-leaping constructs its missed-expansion criterion from predicted first moments;inspect posterior second moments and actual NFE independently.

**Metrics and comparison conditions**

CD uses 100000 point-to-continuous-triangle queries in a symmetric unsquared mean multiplied by 1000; sampled maximum HD is multiplied by 100. NC takes absolute normal inner products in normalized [−1,1]³ coordinates. GT-vertex Edge F1=100×2|E∩Egt|/(|E|+|Egt|) differs from face orientation, manifoldness and full-mesh quality. Training speedups of 4.9–12.0 measure updates to fixed metrics; separately measure step time and topology-VAE training. H20 NFE/seconds cover only vertex generation. Match inputs for the controlled Nexus comparison, retain other baseline interfaces, and reevaluate the actual 195-case subset before cross-paper DenseMesh rankings.

## Mining and Simulating Engineer Workflows for Agentic CAD Modeling

[Paper](https://arxiv.org/abs/2611.38444) · [PDF](https://arxiv.org/pdf/2611.38444v1)

**Data, units and access conditions**

Workflow-CAD-Bench has 200 tasks: 100 text-to-part, 50 three-view and 50 motion-aware assemblies containing 629 component occurrences. Experts directly author about 50 cases; an LLM creates about 150 with continuous expert guidance. Every case receives review, and prompts/drawings derive from finished models. Workflow mining uses CAD-1K, Fusion360 and AutoMate; constructive benchmark coverage and real-user generalization require separate evaluation. External Text2CAD deduplicates DeepCAD test models and samples 200 by sequence length. Preserve IDs, overlap with mining corpora and prompt-model versions. Tasks, component roles and source CAD models are different units; trace source terms separately from benchmark noncommercial licensing.

**Split, baseline and budget**

Main comparisons use Qwen3.8-Flash-Next-FP8 at temperature 0, medium reasoning and no caching. Parts allow 40 calls; assembly allows 40 per generated part and 100 for assembly in SolidWorks 2025. Atomic API emits one complete plan without intermediate observation/repair, whereas Workflow is closed-loop; the 0.78 versus 0.21 comparison includes interaction-policy differences. A separate expert-designed/data-mined workflow comparison holds loop, backend and budgets fixed. The 3 mechanical-engineering students each attempt 200 tasks with 2 hours per task; record tool/time budgets separately. Code uses PolyForm Noncommercial 1.0.0, benchmark CC BY-NC 4.0, and commercial software requires its own license.

**Metrics and comparison conditions**

Pass@1 requires one autonomous multi-turn run to deliver an artifact passing every check. Weighted geometry/structure scores and core-form rates are separate; evaluation reads only final CAD and rubrics. For 33 rotary-input assemblies, trajectories normally use 121 frames/1 revolution; two multicycle systems use 361/3. Native interference is checked at only 13 frames. The other 17 assemblies use 3 prescribed poses, with collision/stability credit gated by key-point success. Three-view scoring compares silhouette/depth/thickness over 24 proper axis rotations, excluding reflections. Text2CAD IoU gives failures zero; CD/HD average successful cases only, so report success rate and cases above a fixed cube baseline. Assembly failures use the first failed stage in the order part generation,structure,motion. Of50 tasks,25 pass and1/8/16 fall in the respective failure classes. Motor cases use121 or361 trajectory frames with interference sampled at13 frames;pose cases use3 configurations. Preserve each group’s gates and coverage separately.

## Spe3DUp: Faithful Trajectory Distillation for Fast Image-to-3D Generation

[Paper](https://arxiv.org/abs/2611.34141v1) · [PDF](https://arxiv.org/pdf/2611.34141v1)

**Data, units and access conditions**

Inputs are reference images; coarse meshes then condition refinement. The main paper does not list complete latent/image training pairs, train/validation/test counts or split lists. Define reference-asset reconstruction separately from category-level generation; input-fidelity claims do not replace leakage checks. The paper describes coarse, full-cascade and fixed-teacher-coarse experiments on the same test set. Preserve asset IDs, reference meshes, cameras, normalization and paired seeds before aggregation. Trace base-model data and condition encoders to original papers. Dataset scale, licenses, access conditions and weight terms remain unspecified where unverified.

**Split, baseline and budget**

Hunyuan3D-2.1 coarse generation feeds UltraShape refinement. Teachers use 50/50 steps with dual-branch CFG; students use 10/5 without runtime CFG. Primary DMD costs about 570 A800 GPU-hours versus FTD 1300; extended DMD at 1400 is a separate budget study. Fixed teacher coarse geometry isolates refiner effects. Full-pipeline timing uses L20, decoder-configuration field timing uses A800, and simplification uses 16 workers. Keep hardware/stages separate. The main text delegates dataset and interval-grid details to an appendix. Exact sample counts, teacher substeps and version settings must accompany each experiment.

**Metrics and comparison conditions**

Displayed CD is multiplied by 1000; F-score threshold is 0.01. Normal consistency, silhouette IoU and ULIP-2 measure geometry and image correspondence separately. Fixed-teacher-coarse refiner tables differ from cascades using each model’s own coarse output; silhouette examples use pose/scale alignment. Decoder deviation against original decoder outputs differs from target-reference CD, as field timing differs from total latency. Single-DiT speedups, the 5.9 full-pipeline speedup with matched processing and 7.7 against the original teacher have different baselines. Stage speedups of 10.0/19.9 cannot be combined directly as total speedup. The noise-to-data path is x(t)=(1−t)ε+tz. Starting from the same x(a),the student matches the teacher interval endpoint with one(b−a)v update. The refinement null-image branch retains the same coarse geometry;pair comparisons by image,coarse geometry and starting state.

## CADMAGEDDON: High-Fidelity CAD Reconstruction with Local Inference

[Paper](https://arxiv.org/abs/2611.22563) · [PDF](https://arxiv.org/pdf/2611.22563v2)

**Data, units and access conditions**

DeepCAD/Fusion360/MCB each have 300 cases, BenchCAD 1000 and CADENA-Bench 60, plus 23 public BenchCAD-2 cases. The first three sample 100 per face-count tercile; BenchCAD is randomly sampled. CADENA samples 10 per each of 6 families within the 5–95 percentile; 4 repaired reference meshes enter the main table, with 56 unrepaired-reference cases reported separately. Inputs are clean, single-part CAD-derived meshes. Audit training contamination, damaged scans and assembly generalization separately. Preserve sample IDs, repair versions, frames and source licenses; attempts and saved versions are not independent assets.

**Split, baseline and budget**

Qwen3.8-27B FP8/vLLM uses temperature 0.2 and a 250K context; reported runs use 4-GPU tensor parallelism. Main tables use one attempt per part: 30 commands for DeepCAD/BenchCAD and 60 otherwise, with truncated-reply retries from 15K to 30K counted separately. Public BenchCAD-2 has 23 cases and best of up to 5 attempts, versus 2 for Qwen Code; its private 28-case/four-view leaderboard differs. Fig3 chooses the GT-best saved version within budget, an upper bound; the actual driver selects by input-mesh residual. Separate single-48GB model fit from multi-GPU reported quality/cost, and pair MIT code with CAD-kernel/serving requirements. After the model declares DONE,the driver continues when connected mismatch patches cover at least1% of the target surface;a clean residual also limits the total volume of tiny fragments to0.2%. Within budget it returns the saved version minimizing missing+extra volume;record evaluation GT and the budget-curve oracle selector separately.

**Metrics and comparison conditions**

Reference-bbox longest extent is normalized to 1 and geometry compared in that frame. IoU/GMS average cases with geometry; report IR separately. CD uses 8192 surface points, a symmetric distance and the across-part median multiplied by 1000. Official BenchCAD 64³ voxel IoU scores delivered STEP with failures 0, separately from Table1 in-house IoU. BenchCAD-2 combines 0.8 corrected 128³ voxel IoU and 0.2 Betti topology, with sF1, counts at least 0.9 and all-attempt cost. Input-mesh residual uses no GT program; Fig3 GT-best curves and actual delivered means have different selectors and failure denominators. Table1 rescores CADENA/CADFather/StepCAD prediction meshes,while CADFit imports existing per-part metrics and handles timeouts under an external fixed compute budget. Record metric provenance,the conditional denominator of returned geometry,IR and all-attempt costs;combine volume residuals with surface-type GMS when assessing recovery quality.

## Parametric CAD Bench v3: Evaluating Agentic Parametric CAD Authoring from Text and Engineering Drawings

[Paper](https://arxiv.org/abs/2611.02659) · [PDF](https://arxiv.org/pdf/2611.02659v1)

**Data, units and access conditions**

The 100 tasks use 30/30/40 workflow weights. Base/target pairs yield 130 reference documents; the 100 final references contain 687 feature objects. Document/object counts are not task counts. Generic Part::Feature objects count as features, so counts do not establish editability. Drawings provide dimensions/sections/views; full specifications and references remain grader-only. Create-and-edit supplies no external starting CAD, and two artifacts do not prove history inheritance. Public tasks create leakage risk: retain unknown training provenance, task IDs, versions and family dependencies. Official cadbench.ai, Harbor and HF provide protocol/runtime/data entry points; verify version-specific licenses/access separately. The100 final references have mean6.87,median6 and range1–20 features. Editing base/target means are2.47/5.60 over30 documents each. A pattern counts as one feature;preserve the native-object definition and reference-construction choices.

**Split, baseline and budget**

The fixed 2026-09-24 snapshot evaluates 13 complete model-agent systems with one selected final trial per task. FreeCAD 1.1.0, Harbor 0.23.0, schema 1.3 and validator 0.6.0/v2 scorer are distinct version identifiers. References/graders are isolated from agents. The 95% intervals use the mean over 100 tasks ±1.96 standard errors; comparisons pair task IDs, not repeated-run variance. Harness versions, budgets and image-bridge configurations remain confounders. Cost is total API expenditure for 100 tasks divided by the 0–100 score; duration includes setup/agent/verifier rather than isolated inference.

**Metrics and comparison conditions**

The primary metric is mean continuous task reward; perfect means reward exactly 1, with scored/positive/exception counts separate. OBB error at least 10%, more than 5000 faces or face/vertex-count discrepancy above 50% sets geometry to 0. Volume earns full credit within 0.1% error and zero at 1%. Specification failure budget is min(n,10), costing 0.1 per failure when n is at least 10. H(g,s) is zero when either axis is 0. Paired 95% intervals concern the fixed task sample; reward differences at most 0.05 are descriptively similar, not statistically equivalent. Cost/score is an observed ratio, not marginal cost per improved point. After geometry gates pass,the scorer weights surface-type/volume/area/moments by0.05/0.175/0.175/0.10 and divides by0.50,then multiplies by0.50+0.50qICP. This multiplier’s floor applies after all gates pass;a structure or OBB gate failure sets g=0. Editing takes another harmonic mean over the base and target H(g,s),constraining both deliverables.

## BrickWright: Agentic Creation of Physically Feasible Brick Builds

[Paper](https://arxiv.org/abs/2610.31651) · [PDF](https://arxiv.org/pdf/2610.31651v1)

**Data, units and access conditions**

The 512 prompts are VLM descriptions of human-made brick builds. LDraw’s 17000+ counts catalog parts; generated part count, distinct part IDs and connected components are different units from prompt samples. Image conditioning, scenes, examples up to 29667 bricks, editing, articulation and restricted catalogs are qualitative extensions. Pin the 512 prompt IDs, agent versions/seeds, catalog/connector versions and review rules. Complete overlap auditing against base-model training is unspecified. Follow BrickNet/LDraw original data/geometry sources; MIT code does not automatically cover parts, renderers or trademarks.

**Split, baseline and budget**

BrickNet-512 text prompts use 4 agent backends at High reasoning with a 5-dollar budget per case; budget exhaustion returns the latest completed artifact. Baselines have general file/script access, while BrickWright limits agents to build.py, tools and text-only exploration. Main-table values follow expert review of potential false positives, including collisions fixable by shifts at most 0.2mm and missing connector annotations. Removing the validator also removes rendering/built-in physical checks while allowing custom checks, confounding single-module attribution. Fixed-commit code is MIT, with no task-specific fine-tuning; external catalog/rendering terms remain separate. Main-table human review applies fixed rules to collisions fixable by shifts of at most0.2mm and missing connector annotations. For example,Codex(Sol) collision-free increases by1.4 percentage points. Automatic-validator rules,human-review rules and raw/post-review counts form distinct evaluation layers.

**Metrics and comparison conditions**

Main-table validity, collision-free, floater-free and component counts accompany VQAScore/PE/SigLIP2 prompt agreement. Geometric feasibility and semantic fidelity are distinct. valid@k is the share with at least one passing fixed/custom validation among the first k calls, not first-generation success; final validity can include more revisions. Tokens include cached input and reasoning/output; costs use 2026-10 cache-adjusted prices and time covers each complete prompt run. Checks cover tolerance-based collisions, support and connections; static stability, loads, executable assembly order and continuous-motion collision require separate endpoints. Table2 measures syntax/runtime/physical/custom outcomes over failed validate calls. Collision/floater/connectivity use the physical-test-failure subset as denominator,and one call can carry multiple physical labels. Keep call-level failures,prompt-level final validity,valid@k and post-review aggregates separate.

## Look Where You Can: Active View Selection for CAD Reconstruction under Occlusion

[Paper](https://arxiv.org/abs/2610.11954) · [PDF](https://arxiv.org/pdf/2610.11954v1)

**Data, units and access conditions**

CAD-Recode 523K and Text2CAD 44K objects are embedded in 7 SceneNet room variants under floor/wall/corner occlusion. Each placement yields 36 images at 256×256, with image/object units separate. Policy evaluation uses 4000 objects with fixed placements. External DeepCAD/Fusion each use 100; T-LESS has 30 synthetic/138 real multiview sets and MP6D 20 synthetic/200 real sets. Raw/canonicalized conditions reuse captures with different pixels, not new objects. Preserve object IDs, train/test/family overlap and camera/anchor/scene versions; follow original licenses/access. Real camera poses use GT annotations.

**Split, baseline and budget**

K ranges from 1–5 and the generator initializes from cadrille/Qwen2-VL at about 2B parameters. SA-max uses 8000 GT surface-point raycasts and a 0.01 visible-area threshold for feasibility/coverage; GT visibility gates are training assumptions. Joint training uses G4/4 GPUs/global batch 64; generator tuning uses G8/batch 12 per GPU, temperature 0.9 and KL 0.02, with 1 epoch per phase. Policy-neutral evaluation fixes one generator; co-adapted policies/K have matched generators. Real industrial inputs add align-net and 20° lattice snapping. Canonicalization additionally changes segmentation/exposure/background via SAM, requiring separate accounting. Joint-stage generator supervision gates require0.05 per-view and0.3 cumulative coverage;the0.01 SA-max feasibility threshold applies to candidate views. Separate visibility gates,selection policy and final-geometry evaluation. The inference generator consumes K images while the selector encodes all36.

**Metrics and comparison conditions**

IR counts failed execution or empty solids. Median CD multiplied by 1000 and mIoU use valid cases; mIoUeff assigns failures 0. Policy comparisons share canonical frames and absolute scale, while external methods independently normalize to unit cubes, removing absolute-scale error. K limits generator inputs, excluding acquisition/encoding of all 36 selector images. Paired 4000-object bootstrap 95% intervals and Wilcoxon tests characterize the fixed set. Separate co-adapted generator gains from policy-neutral selection effects and report raw-real/canonicalized inputs independently.

## CADWorld: Computer-Use Benchmark for Long-Horizon Computer-Aided Design

[Paper](https://arxiv.org/abs/2609.16251) · [PDF](https://arxiv.org/pdf/2609.16251v2)

**Data, units and access conditions**

The200 tasks span11 workflows and183 concepts, authored from FreeCAD capabilities, tutorials/documentation and targeted coverage gaps over about1300 person-hours. Sketch63/Part77/Assembly25/CAM15/FEM3 leave17 appearance, point-cloud, macro, measurement, mesh and TechDraw tasks.100 tasks have preconditions;122 counts instruction images.190 coverage tasks plus10 short tasks form the evaluation suite, with unequal category sizes. Author project links provide tasks, VM and references. Check code, VM, FreeCAD and task-resource terms separately. Training allocation and base-model leakage lack a complete audit.

**Split, baseline and budget**

The 200 tasks and 7 agents share Ubuntu22.04 under Docker/QEMU/KVM, with at most 100 GUI model steps and 10 recent context turns. One step may contain multiple actions, so average actions104.6 and the step cap use different units. Main GUI runs exclude direct filesystem/FreeCAD scripting; a separate terminal subset has 50 tasks. VM defaults are64GB disk/8GB RAM/8CPUs, with1920×1080 screenshots. The87% human score is one expert reference pass. Provider reasoning, coordinate conversion and open-model serving differ. Pin VM, FreeCAD, task/check versions, budgets and model interfaces for comparisons. Input packaging places precondition files in the VM and exposes them through screenshots;image/file-limited models receive the current screenshot,compact trajectory or labeled multi-image reference. Fix observation packaging,action-sequence length,allowed interfaces and the native-artifact evaluator together when comparing persistent GUI state with terminal code interfaces.

**Metrics and comparison conditions**

Success/Score is binary all-checks-pass, without partial credit for near geometry. Appendix E defines Finish as absence of normalized execution errors, including successful episodes. Table3 caption instead says finished but wrong; use the explicit workbook definition and avoid treating Finish as a disjoint failure rate. Report all-run/finish-only/success-only tokens, actions, cost and time, excluding only fixed startup grace from time. The11 diagnostic classes use first-applicable checks;F11 denotes unavailable evaluation infrastructure. Tokens include provider-reported reasoning, unavailable cost remains blank, and action efficiency requires the success denominator. AppendixE defines Finish by an empty normalized execution-error field and Success/Score by passing all task checks. Compute Fin./Succ. efficiency on their respective filtered populations;interpret17.5% success and62.5% Finish against the same200-task population.

## IterCAD: Iterative Program Repair for CAD Code Generation from Orthographic Views

[Paper](https://arxiv.org/abs/2608.24020) · [PDF](https://arxiv.org/pdf/2608.24020v2)

**Data, units and access conditions**

All experiments use CADExpert dimensioned orthographic drawings and editable CAD programs. IterCAD-RS supplies intermediate-state supervision, not an independent cross-domain test. The8960 source pairs and22000 derived samples do not count disjoint objects; the additional4480 RL examples also require family-level split/leakage checks. Body, cut, hole_pattern, edge_finish and extra-modifier perturbations preserve executability to focus learning on geometry errors and timely stopping. The main text does not enumerate full test size, derivation mappings or access/license details; verify them at the original CADExpert source.

**Split, baseline and budget**

StageI uses8960 view-code pairs and StageII22000 revise/stop samples from the same SFT split; StageIII4480 samples are disjoint from the earlier stages. Qwen3.5-9B and Qwen3-VL-8B use1epoch per stage and lr1e-5, with4 GRPO rollouts per sample and at most4turns. A terminal STOP without code falls back to the latest valid code. Eq2 defines state using original orthographic views and prior think/decision/code history; define any fresh per-turn inference-observation interface separately. Eq10 adds format/syntax/decision terms to Rfinal with weights0.10/0.05/0.20, constraining format, syntax and revise/stop decisions respectively. The main text gives the combination and term roles. Numerical comparisons require an explicit Rfinal geometry function, sufficiently-good STOP threshold, training/test IDs and inference-timing boundary, with training reward, execution evaluation and inference observations recorded separately.

**Metrics and comparison conditions**

IoU measures volumetric overlap, Mean/MedianCD point-cloud geometry, and Exec the executable fraction; preserve subsets, failure handling and normalization. Cumulative STOP fractions by turn quantify adaptive budgets. Effective-code fallback differs from the last textual code block.99.33% is finite-test executability and does not establish equal success in tolerances, design intent or engineering use. The paper reports one-/multi-turn average time without hardware, timing boundaries or synchronization details, so speed values remain report-local context. Full reward/decision thresholds and CD scaling require implementation calibration.

## RA-CAD: Learning Post-Execution Critique for State-Aware Text-to-CAD Generation

[Paper](https://arxiv.org/abs/2608.05714) · [PDF](https://arxiv.org/pdf/2608.05714v5)

**Data, units and access conditions**

CADFusion and Text2CAD are reparameterized into one sequence format. Removing non-instantiable GT leaves about20000/60000 examples, retaining train/validation/test90/5/5. Only intermediate-level Text2CAD descriptions are used; more detailed levels change input information. Basic line/arc/circle F1 and extrusion F1 use distinct semantics, while code sequences, CAD objects and text-annotation versions need separate records. Cleaned IDs, family duplicates and split mappings are needed for generalization/leakage checks. Follow both original datasets’ official access/license terms; full derived-set terms are unspecified.

**Split, baseline and budget**

Meta-Llama3-8B uses9 CCB LoRA epochs, rank/alpha32 and lr1e-4. FAO uses lr1e-6,8 trajectories per input,batch16 and at most5turns. Terminal reward is0.1 mean basic-sketch-token F1+0.9exp(-gamma CD), with gamma1; the CD term is0 for failed execution. KL beta is1e-3 and lower/upper clips0.2/0.3. The main text reports2 RTX4090 GPUs with48GB in parentheses, without establishing per-card memory. Repeat-5 takes the first executable sample; Turns-5 can revise using feedback. Match execution budgets and geometric selection rules, and separate8-shot general models from domain-trained models. AppendixD samples8 trajectories per input:16 prompts yield128 trajectories,with mini-batch8 and per-GPU micro-batch4. Prompt and per-turn response caps are1024 tokens each;overlong sequences raise errors. The main text names AgentLightning,while the appendix describes verl with asynchronous vLLM;record both interfaces and versions when matching the training environment.

**Metrics and comparison conditions**

All main-table indicators are multiplied by100; retain this scale for mean/median CD, IR and token F1 before comparing CAD reports. Avg F1 averages line/arc/circle only; Ext F1 is separate. CD measures instantiated geometry and IR execution invalidity. The terminal exp(-CD) reward uses its distance convention, without substituting displayed table values directly into the exponent. Critique acceptance/turn counts and final geometry need separate endpoints. Reward improvement does not verify each critique statement, and text/execution diagnostics differ from image-conditioned settings. The policy uses the same group-relative advantage for code and critique tokens within each trajectory and normalizes by that trajectory’s generated-token length. Continuous parameters use6bit quantization over0–63;dequantize with source coordinate/extrusion ranges before execution and geometry evaluation. Set separate endpoints for executability,token matching,final geometry and critique semantics.

## ArtiCAD: Articulated CAD Assembly Design via Multi-Agent Code Generation

[Paper](https://arxiv.org/abs/2604.10992) · [PDF](https://arxiv.org/pdf/2604.10992v2)

**Data, units and access conditions**

The120-item ArtiCAD-Bench open designs have no unique GT geometry;30 Fusion assemblies have assembly/per-part reference images. CADPrompt200 tests single-part text generation and ACD354 single-image articulated containers. Keep tasks and counting units separate. An evolving Good/Issue store carries earlier task information forward, requiring fixed task order, initial memory and retrieval snapshots plus leakage checks. Verify source/Fusion licenses, VLM access and FreeCAD versions separately. The paper project supplies resource entry points; author implementation is unverified here. Views/keyframes are judge observations, not independent object samples.

**Split, baseline and budget**

Default Gemini3Flash evaluates120 tasks:90 open designs and30 Fusion assemblies with2–6parts. The90 include50 articulated/40 static designs, with text/image/both shares30/30/40. The single-VLM baseline also permits up to5 repair retries.3 judges score geometry/detail/motion on1–5; static Motion defaults to5 but is excluded from its average. Success only requires all parts and valid compilation. CADPrompt200 uses matched Gemini3Pro,Refine-2,1000 points,ICP and unit-cube normalization. ACD354 uses bounding-box-diagonal normalization then ICP, separate from preserving native dimensions. When evaluating the evolving store,fix initial Good/Issue contents,task order and retrieval snapshots after each write. Derived symmetric parts apply the same rigid transform to geometry and connectors. Account separately for memory updates,geometry generation and deterministic assembly,with matching backbones and a5-repair limit.

**Metrics and comparison conditions**

Geometry/Detail/Motion are judge Likert scores; compilation Success is separate from geometric/kinematic correctness.3-rater mean ICC(2,3)>0.81 and Krippendorff alpha0.58–0.64 describe judge agreement, not engineering truth. CADPrompt failures receive PCD/HD sqrt(3) and IoGT0; IoGT is bounding-box overlap, not full solid IoU. ICP/unit-cube normalization removes pose/absolute-scale errors. ACD resting CD/IoU and movable type/F1 are separate; correct joint type does not ensure axes or continuous paths. Preserve static-Motion defaults and averaging rules, and account for retries independently. Sum nominal tree-joint freedom using Fixed0,Revolute/Slider1,Cylindrical2 and Ball3. Evaluate limits,geometric consistency and collision through additional checks. Treat connector-conditioned independence as a generation-factorization assumption;record local-frame alignment cost,affected-part retries and actual whole-assembly query budgets separately.

## Instruct-Particulate: Scaling Feed-Forward 3D Object Articulation with Kinematic Control

[Paper](https://arxiv.org/abs/2606.14699v1) · [PDF](https://arxiv.org/pdf/2606.14699v1)

**Data, units and access conditions**

Table4 lists PartNet-Mobility2300,GRScenes1800,generic part-segmented117000,pseudo-kinematic27000 and Articraft10000 assets. Existing articulated collections and agent assets supply motion supervision;117000 adds captions/parts,while27000 uses multiview color masks projected into3D with occlusions possibly unlabeled. Total objects therefore differ from complete joint-ground-truth counts. Pseudo assets span432 categories and agent assets200;Lightwheel243 objects/14 categories define evaluation. Pin source IDs/splits,family/category overlap,VLM/annotation versions and licenses. Follow the author project’s original resource entries; no single combined-asset license is established.

**Split, baseline and budget**

The v1 PDF has17pages. Training uses16 Blackwell GPUs,100000steps/global batch128,10240 shape points compressed to2048tokens,6blocks/dimension768,4096 training queries and102400 inference queries. Direction/axis-point/limit loss weights are5/5/10. Source sampling weights0.17/0.10/0.18/0.22/0.33 differ from uniform object sampling. Lightwheel243 is evaluated as image-only,GT mesh,or GT mesh+kinematic/point input. The first two also use VLM conditions; image mode adds HY3D3.1. Data ablations select each run’s best checkpoint; selection criteria and validation/test separation require calibration. Symmetric parts sharing captions retain point prompts. Augmentation drops text and points separately while retaining at least one condition per part. Training routes joint losses with GT part assignments,and inference aggregates after predicted segmentation;compare this switch separately from102400/4096 query scaling and best-checkpoint selection.

**Metrics and comparison conditions**

Part sets are Hungarian-matched by centroid distance;matched gIoU≥0 defines valid pairs,with precision/recall separate from geometry. Rest-pose gIoU/PC/mIoU describe segmentation;articulated gIoU/PC/OC are measured with every movable joint at its predicted upper limit,and OC is whole-object Chamfer. AE measures axis-angle error and LE location error. One limit pose does not test full-path collisions or static stability. GT conditions/points and VLM conditions carry different information budgets. Account for external mesh/VLM calls,dense queries and geometric fitting; a feed-forward network does not make the whole pipeline a single call.

## Seek-CAD: A Self-refined Generative Modeling for 3D Parametric CAD Using Local Inference via DeepSeek

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/97e5dedbffc41f621d9cf8082f0ec00c-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/97e5dedbffc41f621d9cf8082f0ec00c-Paper-Conference.pdf)

**Data, units and access conditions**

SSR data parse ABC through Onshape Developer API/FeatureScript,retaining supported sketch/extrude/revolve/fillet/chamfer/shell operations. Models are filtered only when unsupported-command share exceeds0.2;remaining unsupported operations are ignored. Refinement references to intersection edges/faces outside CapType are removed,so target geometry can reflect processing. The10000 corpus and500 tests are declared disjoint,and external4000/300 use a separate setting. Pin source/family IDs,text annotations and processing maps for leakage checks;retain ABC/Onshape licensing/API conditions without inferring one combined license. The [author resource repository](https://github.com/Sunny-Hack/Seek-CAD) separately lists approximately40000 JSON CAD models and23313 Text–SSR pairs,in four parts of5199/6825/6275/5014 pairs. Keep these distinct from the paper’s10000 retrieval assets,500 main tests,200 ablations and DeepCAD4000/300 setup;map actual asset IDs,text derivations,filters and intersections. Check root MIT software terms separately from ABC/Onshape and source-data access rights.

**Split, baseline and budget**

The10000-model retrieval corpus uses bge-m3/full-text weights0.3/0.7 and top3 examples. DeepSeek-R1 32B Q4 runs on1 RTX3090,with context15000,temperature0.7/top-p0.8 and Gemini2.0 feedback. Implementation/Table2 use1 refinement round and compare0/1/2;the method paragraph separately states a maximum2 and the diagram labels k2. Compare the experiment-specific rounds/call budget. Geometry uses2000 sampled points,500 main tests and200 ablations;DeepCAD uses4000 retrieval/300 test models. Account separately for versions/costs,retrieval and rendering. Table2 reports Pass@2 .77/.72/.55 for0/1/2 rounds on500 inputs,while geometric scores condition on compilable outputs. Report initial/final success sets,all attempts and failures,and compare paired geometry on the common successful-ID intersection. Pass@2 involves two generations and cannot directly weight single-output quality;count feedback,syntax repair,rendering and retrieval calls separately.

**Metrics and comparison conditions**

CD/HD/IoGT and Gemini1–5 G-Score exclude compilation failures,requiring Pass@k coverage alongside conditional quality. Novel uses ResNet50 rendering similarity with threshold0.8 and proportion0.8;it measures image distance from retrieval assets,not copyright status or engineering novelty. Pass@k counts at least one compilable result among k generations,and revisions can introduce errors. Human helpfulness categories for feedback differ from independent blinded geometry truth. Report initial/final/failure denominators and complete API/rendering budgets. In Table4,67 Yes responses confirm image–CoT alignment,374 No responses identify misalignment and59 Unsure responses are classed as unhelpful;(67+374)/500=88.2% is the manually reviewed classification fraction. Independent evaluation should also check original user constraints,parameters,CapType references and post-edit compilability,and retain actual outcomes before/after VLM feedback.

## CAD-Tokenizer: Towards Text-Based CAD Prototyping via Modality-Specific Tokenization

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/ef770eff01386cd58f6c9712ba19f7d9-Abstract-Conference.html) · [PDF](https://proceedings.iclr.cc/paper_files/paper/2026/file/ef770eff01386cd58f6c9712ba19f7d9-Paper-Conference.pdf)

**Data, units and access conditions**

Data combine SkexGen-derived CADFusion/CAD-Editor formats. VQ uses half the training data,while the LLM also sees samples unseen by the VQ encoder. The authors merge task data without further deduplication because content differs. CAD-Editor follows original SkexGen splits;all CADFusion originates from its training pool,with200 additionally annotated test pairs. Pin source/family-level cross-deduplication,derivation maps,task denominators and test provenance;pair counts differ from independent objects. Retain original SkexGen/derived-dataset license conditions.

**Split, baseline and budget**

VQ encoder/decoder use5layers each,codebook2048/dimension512,lr3e-4,up to250epochs and early-stop25;alignment trains only2 adapters. LLaMA3-8B uses context1024/dimension4096,LoRA rank/alpha32 and20epochs/lr1e-4. VQ runs on1 A10080GB and LLM on4 A600048GB GPUs. Training has about100000pairs/testing1000,with editing/generation sampling5:1. The12-primitive cap is9loops+3extrusion slots,filtering about900/90000 sequences. Algorithm1 multiplies masks/logits before argmax;binary multiplication cannot hard-mask negative logits,so reproduction needs explicit invalid-to-negative-infinity semantics. Inspect the FSA candidate-token set separately from VQ primitive masked-max pooling. AppendixB.1 describes zero-mask multiplication before max,while Figure8 labels max over selected tokens. If features may be negative and max runs over the complete tensor,zero padding can exceed selected values. Specify selected indices,padding values and encoder ranges,then compare pooling outputs for the same primitive.

**Metrics and comparison conditions**

F1-sketch/extrusion measures sequences,CD paired geometry,COV/JSD/MMD distributions and IR invalidity;distribution values/CD are multiplied by100. VLM uses0–10 scores and HE lower-is-better mean rank.5 humans rank50 cases(40editing/10generation)without model identifiers;GPT4o is excluded from HE,so it is not a human success rate over1000 tests. Copying original CAD can score well distributionally,requiring instruction satisfaction,intended edits and preservation of untouched structure. Report FSA syntax,solid validity,dimensions and edit correctness separately.

## Seed3D 2.0: Advancing High-Fidelity Simulation-Ready 3D Content Generation

[Paper](https://arxiv.org/abs/2605.13862v1) · [PDF](https://arxiv.org/pdf/2605.13862v1)

**Data, units and access conditions**

Data pass format/geometry/UV cleansing,category-adaptive multiview deduplication,six-axis VLM scoring/captioning,pretraining/SFT curation with human checks,sharpness-preserving watertight remeshing and condition rendering. The report describes processes without total asset counts,source proportions,train/validation/test IDs or overlap audits. More than200 prompts and60/15 raters use different units;do not multiply them into independent objects or total votes. Official access is a model service/technical report,with access,pricing and asset rights governed by current author terms rather than one open data/weight license.

**Split, baseline and budget**

The v1 report has18pages. Geometry Stage1 grows from256latents/256image resolution to4096/512 before curated SFT;Stage2 initializes from Stage1 with coarse/voxel priors. Coarse meshes use sparse512³ grids,with pruned queries supporting1536³ extraction before QEM/UV processing. CFG distillation combines conditional/unconditional predictions,then progressively maps teacher2steps to student1step;this does not make the full pipeline single-step. The preference study recruits60 experienced3D raters,randomly assigning15 per comparison over more than200 image prompts,allowing better/same/inferior. Hardware,full training budgets and sampling-step counts remain incompletely specified. Re-encoded coarse-mesh latents complement the Stage2 occupancy prior from GPU voxelization/morphological dilation.1536³ denotes hierarchically pruned SDF extraction support,and1024³/15s describes the separate remeshing module. Stratify preferences by prompt,rater and opponent,preserving the same category and actual vote counts.

**Metrics and comparison conditions**

Blind paired preferences use shape-only and end-to-end textured settings,retaining a same option alongside reported win rates. Exact prompt/vote denominators,rater reuse across comparisons and uncertainty intervals are incompletely reported. Figures compare5 recent external models plus the in-house Seed1.0 baseline;keep external and all-comparison ranges distinct. Perceptual preference does not directly measure physical parameters,collisions or manipulation success. URDF export,VLM mass/friction estimates and IsaacSim examples require measured parameters/task protocols. The1024³/15second remeshing claim concerns that module only. Pair sparse-query routing,Stage2 refinement,MoE material generation and CFG/step distillation with their own budget and quality endpoints. Full-pipeline accounting includes mesh decoding,UVs,material completion,parts,video priors and joint-range fitting. Organize simulation evaluation around joint type/axis/range errors,collisions,task success and measured parameters.

## Interp3D: Correspondence-aware Interpolation for Generative Textured 3D Morphing

[Paper](https://proceedings.iclr.cc/paper_files/paper/2026/hash/f8ce25dcb2cb0eb8a24b492bf3e84695-Abstract-Conference.html) · [PDF](https://arxiv.org/pdf/2601.14103v1)

**Data, units and access conditions**

Interp3DData contains57 source–target pairs,with19 each at easy/medium/hard levels,collected from Objaverse-XL,TRELLIS repositories and Sketchfab. Geometry/topology differences and texture richness define levels across humans,objects,buildings and cartoons. Each pair produces7 states;pair,state and rendered-view counts use separate units. Object IDs establishing endpoint reuse across pairs are absent. This is an evaluation set for a frozen prior,with no new training split. Prior-training overlap,train/validation/test asset lists and grading agreement remain incompletely specified. Authors state research-use license compliance per asset;this does not establish one open license for the collection. Use the official project/paper entry and check individual asset rights before downloading or redistribution.

**Split, baseline and budget**

The read v1 has22pages. TRELLIS uses25 denoising steps separately for structure and SLAT generation,with grid N=64 and SLAT C=8. Maximum patch side length is4 and decreases during sampling. Beta(5,5) supplies nonuniform coefficients for7 states,on one NVIDIA RTX A5000. Training-free freezes the existing prior;complete inference still includes endpoint generation and two-stage sampling of intermediate states. Baselines are MorphFlow,DiffMorpher/FreeMorph followed by image-to-3D lifting,and AID-I/AID-O adapted to the 3D prior. Per-case full-pipeline timing,peak memory and repeated-seed budgets are unspecified. LN3Diff/3DTopia-XL transfers have qualitative examples. Preserve one-to-one correspondence indices,similarity thresholds and unmatched-position handling. If a retained match maps1→2 while unmatched2 falls back to2,two sources occupy one target. This conditional example shows that identity fallback also needs a global bijection constraint;inspect the actual implementation step by step.

**Metrics and comparison conditions**

FID compares source/target rendering distributions with2 randomly selected intermediate states and1000 renders per state. Main text averages PPL/LPIPS across64 views;the appendix also refers to64 intermediate frames and path accumulation,requiring an explicit camera-by-state nesting and sampling seed. PPL normalizes by endpoint perceptual distance;LPIPS measures adjacent frames. Low variation can reduce these metrics,so include endpoint retention and geometry/texture quality. Appendix P-KID uses PointNet shape distributions;CLIP-Dis/Sim assess adjacent-frame semantics. The survey has30 participants and15 cases each. Its54.12% overall preference cannot be recovered directly as a two-decimal fraction of450 unweighted single choices;raw choices,aggregation and missing-response rules are needed. Retain this as a reported percentage.

## LATO.2: Factorized 3D Mesh Generation with Vertex and Topology Flow

[Paper](https://arxiv.org/abs/2607.10623v2) · [PDF](https://arxiv.org/pdf/2607.10623v2)

**Data, units and access conditions**

Approximately 450K natural assets combine TRELLIS500K,Objaverse/Objaverse-XL,3D-FUTURE,Toys4K and ABO. Another 100K procedural meshes use cubes,cylinders,cones,spheres,subdivision,deformation,twisting and composition. Source assets and synthetic meshes are different units. Cross-source deduplication,source proportions,complete train/validation/test IDs,held-out test counts and category splits are unspecified;450K+100K does not establish unique independent objects. Ground-truth-vertex T-VAE reconstruction and V-Flow generation have different input assumptions. The author project/paper provides the method entry;check each original dataset license and access route separately. A unified redistribution license and training-overlap audit for the merged collection are not provided.

**Split, baseline and budget**

The read v2 has 18 pages. Each mesh supplies 819200 surface points,aggregated at 1024³ before compression to a 64³/32-channel vertex latent,with width 512/8 heads. V-Flow has 12 blocks;T-VAE uses 1024 vertex bins,width 768 and latent dimension 16. Trainable V-VAE/V-Flow/T-VAE/T-Flow parameters are approximately 320M/160M/180M/240M. VAE counts include encoder/decoder and exclude frozen conditioning encoders. AdamW uses learning rate 10^-4 on 8 H100 GPUs. The VAEs train for 4/1 days and flows for 7/2 days;V-Flow effective batch is 256 and T-Flow batches by vertex-token budget. A unified sampling-step/full-pipeline timing table is absent. Partwise generation requires per-part synthesis followed by one or more T-Flow passes. The vertex-count condition log2N passes through an MLP and enters adaLN with the time embedding. Random coarse-context dropout trains T-Flow to resample connectivity over given edited vertices;the sum of both ordered vertex-pair logits before sigmoid enforces edge symmetry.

**Metrics and comparison conditions**

CD(L2),CD(L1),HD and |NC| assess surface errors and normal consistency. A displayed 0.0000 does not imply exact zero error,closed surfaces or freedom from intersections. Vertex occupancy uses ACC/F1/Recall/IoU separately;offsets can improve continuous coordinates without changing voxel classification. Training candidates include positive edges,nearest-neighbor hard negatives and random easy negatives. Default inference scores all vertex pairs at O(N²);loop-based face recovery requires separate manifold,boundary and orientation checks. Table2 uses available checkpoints/released results at default resolutions without additional post-processing. Complete splits,point-sampling counts/seeds and normalization/alignment remain necessary. Full V-Flow/T-Flow HD/|NC| differ between Table2 and Table3;retain each table and match test protocols before cross-table rankings. GT adjacency enters T-VAE only through the encoder attention mask;compare reconstruction and generation separately for GT-Verts,V-VAE and V-Flow vertex sources. Preserve each Table2/Table3 full-pipeline CD(L2)/CD(L1)/HD/|NC| tuple,and establish a cross-table bridge after matching splits,sampled points,budgets and normalization.

## HI3D 3.0 (Twinkle3D): Object-specific 3D Asset Generation with High Resolution

[Paper](https://arxiv.org/abs/2610.11685v2) · [PDF](https://arxiv.org/pdf/2610.11685v2)

**Data, units and access conditions**

Keep 33 inputs,526 ground-truth inscription characters and 328 Q-Judger renderings as separate units. Training sources,sizes,splits and evaluation overlap are undisclosed. 2 views per system across 5 systems and 33 inputs nominally give 330 images;the 328-image selection/missingness map is unspecified. Normal scoring uses a high-confidence-pose subset requiring per-system IDs and thresholds. Metrics need not share a denominator. The technical report is the research entry;service,data,code and weight rights require separate checks.

**Split, baseline and budget**

The 18-page v2 compares 33 production-request images across Hi3D3.0/2.1,Meshy7,Tripo3.1 and RodinGen2.5 at their highest available geometry resolution. Approximately 10 minutes→10 seconds per training step,about 60×,is a thousand-GPU-scale report claim;complete hardware,batch and total budgets are unspecified. It does not measure single-GPU inference acceleration. Autoencoder comparisons use 2 objects and single-stage versus two-stage 512³ refinement uses 3 inputs,with qualitative examples and no budget-matched causal ablation. The2048³ surface representation,up to300K geometry tokens,thousand-GPU-scale training-step time and single-stage generation describe representation,capacity,training throughput and pipeline factorization. Record sampling steps,inference hardware and input/budget conditions of autoencoder/generator ablations separately.

**Metrics and comparison conditions**

Silhouette IoU fits each system pose under a 35° vertical FOV. Multiscale normal-bandpass richness penalizes both excess and missing detail;its envelope tolerates small misregistration. The reference is a monocular normal estimate,so this measures estimator agreement rather than true 3D error. Back-view VLM completeness lies in 0–1. Qwen-Image-Bench uses a 0/60/100 rubric and depends on appearance. PaddleOCR reads clay renderings. Human same-or-better shares include ties;participant/vote counts and confidence intervals are unspecified. OCR counts give432 correct characters from526 GT minus87 missed and7 wrong. Precision uses432/(432+7+1),with440 recognized characters;hallucination uses1/(526+1). Preserve IDs/denominators separately for the33-input high-confidence normal-pose subset,328 Q-Judger images and human judgments including ties before comparing metrics or strict preferences.

## SAM3D-Part: Interactive Part Selection and Generation from 3D Objects

[Paper](https://arxiv.org/abs/2609.15639v1) · [PDF](https://arxiv.org/pdf/2609.15639v1)

**Data, units and access conditions**

Objaverse/Objaverse-XL/ABO/3D-FUTURE/HSSD yield about 446k initial assets with 2–32 parts. Connectivity splitting,collision-proximity merging and manual removal of unsuitable decompositions leave 187k assets. Asset counts differ from parts/queries. A 500-asset test is separated from training,alongside PartObjaverse-Tiny and commercial-generator in-the-wild inputs without ground truth;the latter are qualitative. Complete split IDs,cross-source family deduplication and total part counts are unspecified. Original dataset rights remain separate;the paper CC BY4.0 license does not cover all data,code or weights.

**Split, baseline and budget**

The 12-page v1 samples 81920 mesh points:40960 uniform and 40960 curvature-weighted,yielding 4096 anchors. Stage1 uses a 24-block DiT with 16³ occupancy/XYZ latents decoded to 64³;Stage2 refines SLat. Training uses 8 H100 GPUs,60k/40k Stage1/2 iterations,global batch 128 and AdamW peak rate 5×10^-5. XYZ VAE adds 70k iterations at 1×10^-4,TV 0.01,KL 10^-3 and EMA 0.9999. Inference uses one H100 in fp16 with 25/12 steps. Profiling uses batch 1 and means over 10 runs after 2 warmups. Stage1 profiling fixes H100/fp16,batch1,25 steps and CFG,and averages10 runs after2 warm-ups. Count the full mesh encoder,12-step Stage2 and interactive cache updates separately. Preserve the9-person byline and its relationship to the author v1’s SIGGRAPH Asia2026 citation/DOI.

**Metrics and comparison conditions**

All methods receive the same 2D target mask. P3-SAM decomposition baselines select the component with maximal ground-truth-part BBox IoU,an oracle advantage retained in comparisons. CD/F1-0.05/F1-0.1 follow a ground-truth-bbox-to-[−0.5,0.5]³ convention;BBox IoU separately assesses alignment. Training retains SAM2 masks with IoU>0.6. Robustness uses 100 cases with 6 views/6 click seeds:view tests use ground-truth masks,and click tests use SAM2. Reported ± values describe variation under these settings,not population confidence intervals. Table5 profiles Stage1 sampling;complete encoding,Stage2 and interaction costs are separate. For centered corresponding voxel coordinates,Eq6 least squares gives s=Σ⟨local,global⟩/Σ‖local‖² when the local squared-norm sum is positive,and o=mean(global)−s·mean(local). Record fit residual,scale sign,local-coordinate spread and axis consistency before assessing source-frame placement.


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


**Official data entries and access:** [KITTI-360](https://www.cvlibs.net/datasets/kitti-360/) uses CCBY-NC-SA3.0 with registration/intended-use declaration;[Waymo Open Dataset](https://waymo.com/open/) uses its official Google-sign-in access route and dataset terms.Webpage access conditions checked2026-12-13.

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

## ActionBench: paired samples and tracked-point units

The author-linked [ActionBench card](https://huggingface.co/datasets/facebook/actionbench) defines128 paired video/animated-point-cloud evaluation samples:16 RGBA frames with alpha and100000 tracked surface points per frame, each with6 xyz/normal channels. It uses normalized[-1,1]^3 coordinates and Blender cameras, X_cam=X@R^T+T looking along-Z, with predictions/references organized by object uid. Access follows the [FAIR Noncommercial Research License](https://huggingface.co/datasets/facebook/actionbench/blob/main/LICENSE.txt) and its incorporated acceptable-use policy;2025-08-18 dates the v1 license text.

## Photo3D-MV: paper and release object counts

The author-linked [Photo3D-MV release card](https://huggingface.co/datasets/LaPetitRose/Photo3D-MV) lists10268 objects,52 tar parts and an approximate256GB README size; the platform separately displays274GB total file size. Preserve both display fields alongside the paper/project’s10K objects,373categories and four views per object. Per-ID directories contain realistic.png, rgb_grid.png, slat.npz, mesh.obj, meta.json and normal/position files; TRELLIS.1 decodes slat. Compare matched object IDs, cameras, geometry and re-edited-image versions, retaining separate source terms for generators/APIs, input assets and models.

## LATTICE: stage resources and submission-date fields

The [author project](https://lattice3d.github.io/) organizes coarse structure and detailed geometry as two stages, using a generator such as Hunyuan3D-2 for the former and LATTICE for the latter. Its model browser showcases Hunyuan3D2.5-generated assets; the paper’s LATTICE-Bench(R) reconstruction evaluation retains its own object membership and protocol. Compare coarse inputs, VoxSet/query settings, detail decoding and full-pipeline costs separately. The [arXiv v1 submission history](https://arxiv.org/abs/2512.03052v1) reports2025-11-24 03:22:19 UTC as the submission timestamp; first-public and formal CVPR read-version dates have separate fields.

## NaTex: common-image geometry and albedo display conditions

The [author project](https://natex-ldm.github.io/) uses a common input image and geometry for its occlusion, alignment and coherence illustrations. Its performance display groups commercial systems using their own geometry separately from other methods sharing Hunyuan3D2.5 geometry, with albedo-only rendering throughout. Compare textures under a common mesh, input image and rendering setup, then report own-geometry systems with their full input conditions. Material, five-step refinement and segmentation/part-texturing cases retain their input/task labels; interpret quantitative results under the MaterialMVP evaluation protocol.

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
