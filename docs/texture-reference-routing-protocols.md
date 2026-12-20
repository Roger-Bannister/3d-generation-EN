# Texture reference routing and evaluation conditions

## Match the reference interface before comparing appearance

[CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) optimizes a scene texture from references assigned to individual instances. [MV2UV](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html) uses generated multiview images as semantic prompts for UV diffusion. [CaliTex](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html) routes reference information through geometry and part groups during its multiview stage. References, assignment information and geometric conditions define different control interfaces.

| Work | Supplied structure and reference | Evaluation population and cost |
| --- | --- | --- |
| CustomTex | UV-unwrapped multi-instance scene; one assigned image per instance; random-view RGB/depth/masks |10 scenes,5000 presampled cameras,30000 optimization iterations and approximately48 hours per scene on one A800;4096-square texture output. |
| MV2UV | Known mesh/UV and one image; MV-Adapter generates six semantic prompt views |200 GSO/200 DTC objects for end-to-end tests; rendered-view reconstruction/conflict tests and10 occlusion cases are separate. Six768-square views and1024-square UV maps. |
| CaliTex | Mesh geometry/PartField groups and a reference, including pose mismatch cases |80K training objects, six768-square training views,32 albedo test views per mesh; rank16 LoRA, about600 GPU-hours;25 participants score1–5. Total test-object count is unspecified in the main setup. |

Use the linked proceedings papers for the curated subsets and upstream assets. Retain mesh/scene IDs, source-specific rights, UV preparation, held-out membership and render counts. A scene, an object, a view and a human rating are separate evaluation units. Match conditioning assignments and observation budgets alongside model architecture.

## Compare the level at which reference information is routed

CustomTex applies instance masks inside cross-attention, then alternates texture and LoRA updates. Its “without feature mask” variant moves masking to predicted-noise space; the masks are still present. Its “without multi-reference” variant supplies a composite image; visual information is still present while assignment is less explicit. These are useful changes of interface, distinct from deleting all masks or references.

The full image-reference CLIP-I/CLIP-FID is0.797/106.229, versus0.743/111.205 for noise-level masking and0.757/109.243 for composite references. External image baselines also receive stitched references. For a new experiment, keep the assigned-instance interface fixed when testing feature routing; separately test how much explicit assignment improves controllability.

MV2UV adds coordinate/normal position features to attention queries and keys. This supplies a learned geometric bias across view and UV tokens, including disconnected UV islands. CaliTex instead groups cross-view tokens by20 PartField parts; boundary tokens can enter multiple groups, and intra-view full attention remains. Compare these mechanisms at the granularity they expose: learned position relationships, part membership and exact visible-point correspondence.

## Preserve the stage on which a constraint acts

CaliTex's single-view network first allows full reference/condition/noise attention. Condition-Routed Attention is applied in the subsequent multiview stage through condition-reference and noise-condition groups. The multiview restriction is a concrete architectural choice; a claim of globally isolated reference/noise paths would also require examining the earlier stage and repeated block updates. Record overlap merging and token-group membership when implementing its attention interface.

CustomTex's super-resolution prior is frozen while its gradients update the texture. The SR contribution is disabled for5000 iterations and then weighted1.2. Removing it changes CLIP-I/CLIP-FID0.797/106.229→0.736/118.247. Include per-scene texture optimization, alternating LoRA updates and reference construction in its48-hour budget. Its text comparison uses an additional route to construct reference-image prompts; record that route without assuming a standalone component's pixel-generation behavior.

## Separate rendered-condition reconstruction from generated-condition testing

MV2UV's end-to-end GSO FID24.4 versus MV-Adapter24.7 and DTC26.4 versus28.4 use generated multiview inputs. Its reconstruction/conflict tables use six rendered views. In the latter GSO setting, replacing a back view with an MV-Adapter redraw changes PSNR25.7→25.5 and FID3.32→4.03. The FID values3.32 and24.4 refer to different conditioning difficulty and populations.

The rendered-condition ablation gives GSO PSNR13.6 without positional encoding,18.9 without reference attention,21.5 without UV attention and25.7 for the full model. The10-case occlusion FID67.5 versus123.6 is a targeted small-population result. Retain exact object/region selection and estimate uncertainty at object level when extending that test.

## Measure consistency together with fidelity and material scope

CaliTex's MV-MSE0.0384 compares with0.0415 without part grouping and0.0403 without condition routing. Preserve the projected-pixel validity threshold, visibility rules, eligible-pair handling and pixel/pair aggregation. A constant-color result can agree across views while losing reference detail, so pair consistency with LPIPS, reference alignment and surface/UV seam tests.

CustomTex's Q-Align scores are learned image-quality/aesthetic assessments; CaliTex's25-person ratings are a different measurement. MV2UV reconstruction scores, CustomTex scene-reference similarity and CaliTex32-view albedo fidelity likewise belong to different populations. These studies primarily evaluate RGB/albedo appearance. PBR roughness/metallic/normal accuracy and novel-light behavior need explicit channel/illumination protocols.

The common development is increasingly explicit assignment: instance-to-reference, view-to-UV position and cross-view part membership. Fix assignment information and geometric inputs, vary the routing mechanism, and report reference fidelity, occlusion behavior, consistency and complete asset cost as separate outcomes.

## Cross-frame garment conditioning and error-guided views

[NI-Tex](https://openaccess.thecvf.com/content/CVPR2026/html/Shan_NI-Tex_Non-isometric_Image-based_Garment_Texture_Generation_CVPR_2026_paper.html) takes an illuminated reference from another frame and, in Figure6, target-frame normal/position and PBR supervision. BEDLAM shares albedo across frames with synthetic roughness U[0,1] and metallic0; topology-edited images activate the appropriate channel supervision. UQ regresses SSIM-derived errors before view addition and weighted baking. Distinguish error prediction from probability calibration, and argmax view indices from quality metrics. KID0.0364/FID237.59 concerns10 objects/10 image prompts; multiview renderings and42 seed settings remain grouped by object.

## Constraint granularity,conditioning conflicts and refresh scope

- [CustomTex](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_CustomTex_High-fidelity_Indoor_Scene_Texturing_via_Multi-Reference_Customization_CVPR_2026_paper.html) masks assign references to instances;[MV2UV](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_MV2UV_Generating_High-quality_UV_Texture_Maps_with_Multiview_Prompts_CVPR_2026_paper.html) learns cross-island relationships from coordinates/normals;[CaliTex](https://openaccess.thecvf.com/content/CVPR2026/html/Liu_CaliTex_Geometry-Calibrated_Attention_for_View-Coherent_3D_Texture_Generation_CVPR_2026_paper.html) restricts cross-view interactions through20 model-derived parts. Fix the mesh and observation evidence,then test reference mismatch,back-view conflict and overlapping part boundaries separately. Report reference fidelity,projected correspondence error,UV seams and total cost to locate gains in supplied conditions,learned geometric bias or explicit interaction scope.

### CustomTex: settings and conditions

Use the10-scene3D-FRONT evaluation set inherited from SceneTex, with supplied geometry, UVs and instance assignments. Presample5000 camera viewpoints and optimize30000 iterations, reporting approximately48 hours on one A800 GPU for4096-by4096 textures. Disable the SR term for5000 iterations, then set its weight to1.2. External single-image baselines receive stitched references; the method receives separate instance references. The text comparison constructs reference-image prompts using the paper's GPT-4v route, an additional conditioning stage. Texture-field and LoRA learning rates are0.001/0.0001. The first5000 iterations sample t uniformly from[0.02,0.98],then progressively move to[0.02,0.5]. Preserve the paper description of the GPT-4v route as reference image prompts;the additional image-generation backend and prompt-construction cost belong with the experiment settings.

The reported48-hour per-scene optimization budget and supplied instance/UV structure belong to the method. Interface differences should accompany comparisons with stitched-image baselines. The text route includes reference-prompt construction and its additional prior/cost. RGB/albedo generation leaves full PBR-channel accuracy and relighting behavior to separate tests; 10 scenes and learned appearance metrics have a limited evaluation population.

### MV2UV: settings and conditions

Train on approximately80K MaterialAnything/Objaverse samples; merge object components and re-unwrap with xatlas. Use six768-square views and1024-square UV maps. Apply lighting and MV-Adapter redraw augmentation at the reported20% sampling probabilities. End-to-end testing uses200 GSO and200 DTC objects with generated multiview conditions. Reconstruction/conflict ablations instead use six rendered views and26 surrounding evaluation views, including a back-view replacement with MV-Adapter strength0.5. Occluded-region evaluation uses10 samples. Full hardware/step/runtime budgets are not enumerated in the main setup. MV-Adapter redraw strengths are[0.1,0.25,0.5]. Lighting augmentation and redraw each have a20% sampling probability;their joint sampling rule requires the concrete training configuration. Mark generated versus ground-truth-rendered conditions for each experiment,and retain the displayed KID unit×10^-4.

Rendered-condition reconstruction and generation from a single reference image belong to separate tests. The10-case FID comparison has a small object population and no reported uncertainty. Coordinate-aware attention encourages geometric relationships without guaranteeing exact alignment. The SDXL VAE can blur textual details. Include upstream view generation and UV preparation in end-to-end cost; RGB texture results do not establish full PBR recovery.

### CaliTex / PAA + CRA: settings and conditions

Train on80K Objaverse-XL/Texverse objects with six768-square views and a random reference view. Initialize FLUX.1-Kontext and use rank16 LoRA, 8 GPUs and about600 GPU-hours. Evaluate32 albedo views per mesh; game characters use a randomly posed reference and a canonical A-pose target mesh. Collect1–5 ratings from25 participants. The main text does not enumerate the total test-object count, complete generation sampling budget or a numeric correspondence threshold for MV-MSE.

The20 model-derived parts can over/under-segment objects and overlap at token boundaries. Part groups provide a coarser relation than exact point correspondence. Full single-view attention precedes the restricted multiview stage, so stage-specific routing does not imply global reference-noise isolation. Albedo rendering and human appearance ratings leave complete PBR-channel accuracy and relighting behavior to separate evaluation.

### Fast3Dcache / PCSC+SSC: settings and conditions

Use one RTX4090 with FlashAttention. Filter71 Toys4K objects and render12 fixed views per object, producing852 separately fed image conditions. Views from one object remain correlated. Normalize shapes to a unit cube, align with ICP and evaluate F-score at0.05. Timing covers the initial sparse-structure stage; SLAT, textures and the complete asset pipeline have separate costs. Preserve the table unit iter/s.

Approximate caching changes quality, and slope, refresh interval and late cache ratio require calibration. The formula and selected implementation use c_t for skipped/cached tokens. Lower FLOPs for DSO interval8 accompany slightly lower throughput than interval5. Stage acceleration and whole-asset acceleration require separate measurements. The pinned selector uses a per-token consecutive-cache counter with threshold3 and acceleration weight0.7. Phase3 has a separate default full-correction cycle every3 steps. Record the paper Phase2 global refresh everyτ=3/5/8 steps separately from per-token maximum stale age;map source parameters to each table configuration explicitly.

