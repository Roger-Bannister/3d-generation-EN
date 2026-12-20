# Comparing compositional 3D generators

## Component communication

[MoCA](https://arxiv.org/abs/2512.07628) allocates full-token communication to important components and compressed communication to the rest. Its ablation compares CD 0.1969 without full-token routing, 0.1523 without compressed context and 0.1180 for the full model on the Trellis-500K training setup. Use the same part count, token count and training data when testing whether detailed local interaction and coarse global context contribute independently.

## Coordinate reuse and scaffold quality

[StructParts](https://arxiv.org/abs/2610.21850) alternates normalized part coordinates with shared object coordinates. Under GT-layout conditioning, part CD is 0.107, compared with 0.169 for matched-budget X-Part. Under predicted scaffolds, whole-shape CD is 0.045, compared with 0.043 for released X-Part. Preserve these conditions in comparisons: one tests layout-conditioned reconstruction and the other includes upstream scaffold errors. Its GT-layout ablation gives assembled CD 0.008; that value belongs to a different input condition from the 0.045 image-to-parts result.

## Metric populations

MoCA evaluates fused surface points because predicted and reference part correspondence is unavailable. StructParts evaluates corresponding parts under GT layouts and assembled shapes under predicted layouts. A useful shared evaluation reports fused geometry, semantic part correspondence, missing parts, inter-part intersections and edit locality separately. CD and F-score alone leave correspondence and physical usability unresolved. The ABO subsets also differ: MoCA uses 100 objects and StructParts uses 200, so their reported means require a common subset before direct ranking.

## Budget and robustness

MoCA's 32-component timing is 1894 ms versus 2018 ms for one forward; at 4 components the corresponding times are 180 ms versus 146 ms. Report the part count alongside latency, then add all denoising steps, surface extraction and upstream conditioning to obtain end-to-end cost. StructParts reports 768 H200-hours for finetuning; this allocation excludes the cost of creating the pretrained prior. Its shape F@0.05 changes from 0.63 to 0.51 under 5% scaffold geometry noise. Pair controlled perturbations with naturally failed scaffolds and part-label diagnostics when testing deployment robustness.

## Development

MoCA first appeared on 8 December 2025 and develops component routing for scalable interaction. StructParts first appeared on 15 October 2026 and develops coordinate reuse for part detail and global coherence. Both retain a 2026 accepted-conference record in this collection. Initial submission dates, the December conference month and the specific PDF read remain separate bibliographic fields.

## Generation endpoints for skeletons, OBBs, surfaces and renderings

[Muses / Skeleton-to-SLAT Composition](https://openaccess.thecvf.com/content/CVPR2026/html/Lu_Muses_Designing_Composing_Generating_Nonexistent_Fantasy_3D_Creatures_without_Training_CVPR_2026_paper.html)

TRELLIS generates source assets; Puppeteer supplies skeletons/skinning. Graph cleanup and root, orientation, symmetry and branching rules identify body/head/wings/legs/tail. Qwen-Plus plans rotation, translation, scaling and duplication. Normalized inverse-distance neighbors transfer skinning-region weights to SLATs; interpolation first uses a 16³ structure space, then merges overlapping weights/features in 64³ sparse latents. FLUX .1 Kontext edits a coarse rendering before detail latents are regenerated at the coarse voxel positions. Skeleton graphs, local latents and final decoded surfaces have separate preservation conditions.

Main CLIP .2878/VQA .9254 compare with OmniPart .2690/.8151; visual preference is 66.67% and text preference 85.40%. Removing LLM reasoning gives CLIP .2573/VQA 1 .6967, removing skinning .2664/.7090, and direct64³ interpolation .2695/.7326; full VQA 2 is .8496. Classification failures across easy/medium/hard are 5/5/8%, versus LLM4/7/11%, each with 100 cases per bin. These marginals do not uniquely determine an overall roughly10% failure rate. Under1 minute on a single A6000 is the reported condition, without a stagewise table fixing source assets/service latency.

Useful for creative composition when usable source assets and skeletons exist. Abstract unskeletonizable shapes, upstream generation failures and skeleton initialization limit coverage. Regenerated features still pass through a decoder at fixed SLAT coordinates, so test vertex/seam preservation and actual articulation independently. The 10-example preference study and 30 automatic examples support a finite comparison. Account separately for manual OmniPart assembly and other baselines’ inputs/manual work; adaptation-free inference, pretrained calls, source-asset generation and remote editing have separate budgets.

[M3DLayout / Text-to-Layout](https://openaccess.thecvf.com/content/CVPR2026/html/Zhang_M3DLayout_A_Multi-Source_Dataset_of_3D_Indoor_Layouts_and_Structured_CVPR_2026_paper.html)

The output is a set of 3D OBBs with semantic class, center, size and yaw. Rule templates describe3D-FRONT; global/local multiview renderings let GPT-4o describe Matterport3D/Infinigen, followed by sampled human review. Diffusion jointly denoises object attributes; AR predicts objects from text and preceding objects. Asset retrieval fills layouts before rendering. These models generate3D structural state directly; new textured object geometry belongs to the later asset stage. Distinguish the dataset contribution from generative baselines.

Inf-reference FID is DIFF 70.85/AR 57.90 versus DiffuScene 102.12; Matterport gives 87.89/107.58 versus 98.03;3D-FRONT gives 57.64/87.98 versus 29.47. Inf KID is 50.94/41.04 versus 75.49 under the same×0.001 scale. CLIP is DIFF .2001/AR .2026 versus .1982. Density examples with 8/26/41 boxes form one qualitative prompt family, not test-wide count accuracy. The paper describes most3D-FRONT scenes as5–12 objects and most generated scenes as>12; fixing object counts and retrieval helps interpret FID tradeoffs.

Useful for structured-text-conditioned indoor OBB layouts and small-object distributions. Rendered FID gains, an IoU-loss switch and physical feasibility need separate acceptance criteria. Original split IDs, cross-source duplicates and test statistics are not fully specified alongside the main table; complete budgets remain unknown. Release-level augmentation settings reach both train/validation loaders, including random small-object filtering and description sampling. Fix evaluation switches, seeds and valid-pair counts before comparing density/CLIP. Paper totals and repository scene/room/house inventories are distinct; code MIT does not grant all data/weight rights.


## Per-part resolution and global assembly

[FullPart](https://proceedings.iclr.cc/paper_files/paper/2026/hash/4c2092ec0b1370cce3fb5965ab255fae-Abstract-Conference.html)

Three stages use conditional flow matching. TripoSG vecsets encode each box as an 8-vertex/12-triangle mesh latent; TRELLIS-style explicit voxels generate part structure and refine textured meshes. Each part is normalized to[-1,1]³ with its own64³ grid. A global branch/part IDs preserve holistic context while intra/inter-part attention alternate. Centers and 8 corners map to 2048³ global addresses;9 positional embeddings plus the part ID encode physical voxel extent. The 2048 address scale is distinct from each local64³ geometry grid.

On 100 objects, FullPart gives F-score .81/CD .11/Part-CD .36/ULIP .24 versus OmniPart .77/.15/.42/.22. TRELLIS gives global .71/.16/ULIP .21, without applicable Part-CD. Center-only encoding, raw-metadata parts and a shared global grid receive same-budget qualitative ablations without a numerical table. Adding/deleting/stretching boxes fixes clean/noised latents for unchanged parts; visual examples support local detail preservation without a population-wide zero-drift or physical-part success rate.

Useful for native image/text-conditioned part-aware3D assets. A fixed grid per part improves small-part capacity, while training retains only the 30 largest boxes: report coverage alongside detail accuracy. Multiround extension also needs duplicate-part/layout-stability checks. The 100 manually selected tests and box-matched Part-CD constrain generalization. Frozen part latents and invariant world-coordinate meshes/interfaces require separate verification; textured meshes do not alone establish articulation or physical usability. The methods and experimental values above correspond to the15-page arXiv2510.26140v1 dated2025-10-30. The ICLR2026 proceedings record spans45856–45876, totaling21 pages, and supplies the formal conference identity. Match content between the two versions against their respective bodies.


## Comparison conditions for part layouts, connectivity fields and geometry references

[StructParts](https://neurips.cc/virtual/2026/poster/153133)

StructParts obtains a coarse Hunyuan3D mesh and P3-SAM part labels, then assigns each part latent both normalized local 128³ coordinates and shared global 512³ coordinates. A 21-layer DiT interleaves intra-part and inter-part attention with DINOv2 image conditioning. Flow matching finetunes the holistic shape prior to retain local detail and global layout. Editing merges/splits scaffold labels and resamples selected part latents while holding unselected tokens fixed.

The GT-layout table reports part CD 0.107 versus matched-budget X-Part 0.169 and released X-Part 0.114; F@0.05/0.10 is 0.67/0.77, 0.55/0.69 and 0.63/0.75 respectively. Predicted-scaffold whole-shape CD is 0.045 versus released X-Part 0.043, F@0.05 is 0.63 versus 0.65, and both F@0.10 values are 0.83. The GT-layout assembled ablation gives CD 0.008 versus local-only RoPE 0.054; interpret it separately from predicted-scaffold CD 0.045. Geometry noise of 5% reduces whole-shape F@0.05 from 0.63 to 0.51; boundary-label corruption of 20% reduces part F@0.05 from 0.67 to 0.58.

Outputs depend on upstream mesh and segmentation quality. Local geometry noise and boundary-label changes cover specific error distributions; missing parts and natural topology failures require separate evaluation. Editing with fixed unselected latents should be assessed using displacement of unedited surfaces, seams and collisions to establish asset-level preservation. GT-layout parts, GT-layout assemblies and predicted-scaffold whole shapes have separate endpoints. Allocated training compute excludes upstream-prior pretraining; system latency includes coarse generation, segmentation, sampling and decoding.

[Mesh BDF](https://neurips.cc/virtual/2026/poster/154136)

Mesh BDF defines the maximum barycentric coordinate per triangular face in [1/3,1], continuous across shared edges. Continuity/Lipschitz properties on a finite nondegenerate surface are separate from discrete codec accuracy. A 3-channel BDF is sampled at dual-contouring edge intersections; NMS finds vertices, BDF-guided flood fronts recover edges, and 3/4-edge cycles form faces. A separate BDF VAE and image/shape-latent-conditioned flow are trained while existing shape/material VAEs and flows are frozen. New connectivity combines with inherited geometry/PBR materials to form an asset.

For the 0–40K-face group, displayed CD is 0.123 versus MeshRipple 15.584, HD 0.051 versus 0.299, and normal consistency 0.884 versus 0.818. At matched face counts, 1024-cascade CD is 0.075 versus Open3D 0.112; the 512 setting gives 0.082 and dense self-comparison 0.052. Vertex F1 at 0.5 voxel is 0.599 for decoupled BCE, 0.493 for decoupled MSE and 0.368 for joint VAE, with CD 0.006/0.008/0.032. These tables respectively evaluate generated-dense geometry retention, complexity matching and autoencoder vertex reconstruction, retaining their display multipliers and tolerances.

The main geometry reference is the TRELLIS.2 generated dense surface, so the values quantify retention of that geometry; original-object accuracy needs an independent reference. Control the different information interfaces of AR surface points and the additional BDF shape latent separately. Small faces without grid-edge intersections can disappear, self-intersections can disrupt flood propagation, and finite resolution affects connectivity recovery. Total costs include frozen shape/material modules and the new BDF model. Public implementation entry points provide a codec; generative VAE/flow training and complete inference have separate resource requirements. Report the decoding manifold-check profile alongside output topology statistics.

