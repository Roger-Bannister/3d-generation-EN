# Part geometry, correspondence and articulation

## Choose the output structure before choosing the part metric

[UniPart](https://openaccess.thecvf.com/content/CVPR2026/html/He_UniPart_Part-Level_3D_Generation_with_Unified_3D_Geom-Seg_Latents_CVPR_2026_paper.html) generates an object's geometry and latent part masks from an image, then refines and assembles individual parts. [PartDiffuser](https://openaccess.thecvf.com/content/CVPR2026/html/Yang_PartDiffuser_Part-wise_3D_Mesh_Generation_via_Discrete_Diffusion_CVPR_2026_paper.html) uses a segmented point/mesh interface to generate discrete mesh blocks. [Particulate](https://openaccess.thecvf.com/content/CVPR2026/html/Li_Particulate_Feed-Forward_3D_Object_Articulation_CVPR_2026_paper.html) infers rigid articulated parts, a motion tree and joint parameters from an existing static mesh. A semantic region, a connected mesh component and a rigid moving link can have different boundaries. Define which structure the task requires, then measure its geometry, correspondence and behavior.

| Work | Input and output interface | Data and protocol units |
| --- | --- | --- |
| UniPart | Image → whole geometry/part latents → separately decoded part meshes |300K objects from ABO/Objaverse/Objaverse-XL; connectivity/exploded-view labels, winding-number repair and transferred face labels. Main evaluation merges parts and takes the best of four quarter-turn poses; its exact object count is unspecified. |
| PartDiffuser | PartField-segmented geometry/points → sequential part blocks, with discrete diffusion inside each block | About81K filtered training samples; any part over1024 tokens excludes its sample. Tests contain300 objects per source across Objaverse/HSSD/3DFront. Mesh, part, block and diffusion step are separate units. |
| Particulate | Static mesh with normal/PartField features → face assignments, tree, motion types/axes/ranges |3800 training objects/50 categories; at most16 parts. PartNet-Mobility seven-category test split and243 Lightwheel objects/14 categories are separate. Training/inference point counts are2048/102400. |

Use the proceedings papers for the curated-set definitions and linked upstream assets. Preserve asset-specific rights and access conditions; the Lightwheel benchmark is described as CC-BY-NC, without an exact license version in the main text. A software repository's license does not determine dataset permissions. Reconstruct train/test splits from member IDs, including duplicates across source collections, and record preprocessing changes to openings and thin surfaces.

## Separate latent size from complete production cost

UniPart keeps the whole-object VAE's L-by-d latent size when adding segmentation. Its part model jointly predicts L-by-2d global/canonical latents, and runs after a whole-object generation stage. Global-space geometry supplies assembly scale/position; canonical-space geometry allocates resolution to each part. Record whole generation, mask prompting/FPS/NMS, per-part denoising, two geometry decodes and assembly in a complete cost budget. Test boundary continuity and small-part recall alongside merged geometry.

PartDiffuser makes token prediction parallel inside a block while parts remain sequential. Its default1024 steps per block gives63.8 seconds per mesh and displayed CD17.813. Reducing to512 steps gives33.7 seconds/CD27.657;256 gives17.1 seconds/CD44.720. Hold part count, eligible meshes, segmentation and feature extraction constant when measuring this quality/time tradeoff. A statement about within-block parallelism leaves the total number of denoising calls to be counted.

## Keep merged-object and matched-part measurements distinct

UniPart merges generated parts because reliable part correspondences are unavailable. Its displayed CD0.72 and F1@0.1 score92.21 improve on XPart0.82/88.90, while IoU21.99 is below XPart31.95 and OmniPart27.94. The VAE comparison uses a different scale/threshold: CD1.30 versus Hunyuan3D-2.1's1.29, and F1@0.01 score80.89 versus80.85. Report both fixed-pose and best-quarter-turn scores for orientation-sensitive uses. Merged-object surface quality can coexist with incorrect part boundaries.

PartDiffuser explicitly defines squared-distance CD and displays it at ×10^3. It reports Objaverse CD17.813 versus MeshAnythingV2's24.402, HSSD CD5.364 versus TreeMeshGPT's4.522, and3DFront F1 0.453 versus0.462. Preserve each population and its favorable/unfavorable endpoints. Its condition-removal variants adapt from the full model for an extra30% training steps, so those comparisons measure removal plus adaptation under that history.

For articulated parts, Particulate matches centroids with Hungarian assignment, averages over both predicted and target sets, and gives unmatched parts explicit penalties: gIoU=-1, mIoU=0 and part Chamfer equal to half the object's bounding-box diagonal. This keeps missing small parts in the denominator. Record GT part-count and point-prompt assistance for segmentation baselines, best-of-ten sampling for SINGAPO, and GT motion ranges supplied to Articulate AnyMesh.

## Evaluate the motion endpoint and the full path separately

Particulate's connectivity refinement improves Lightwheel mIoU/gIoU to0.576/0.332, but PartField has lower part Chamfer0.106 versus0.168. At maximum articulation, its whole-object CD is0.009 with refinement versus0.008 without. Part grouping and articulated geometry respond differently to the same refinement. The paper's maximum-extent comparison tests a specific endpoint; add intermediate-state collision, joint-limit compliance and downstream manipulation success for simulator use. Internal geometry visible in a complete mesh is a different observation condition from an external single image.

## Preserve implementation and evaluation interfaces

The [Particulate author implementation](https://github.com/RuiningLi/particulate/tree/dee37a75c449f324d9989993461ee09eaccc1686) reconnects surviving ancestors to surviving descendants through removed query nodes in its evaluation-export path. For a tree0→1→2 with active nodes0 and2, that operation gives0→2. It differs from merely deleting node1 and its incident edges. Keep the exported tree construction with the motion metric version.

The same source's DATA.md recipe specifies100K cached evaluation points; the paper specifies one million points for its reported comparisons. Label the cache size actually used by a run, alongside the published benchmark setting. Recipe text alone does not identify every evaluation run's point count. The approximately10-second inference description in the repository also needs its input size, feature preparation and hardware context when used in a speed comparison.

These methods expose three useful comparison interfaces: the part label/latent, the generated part geometry, and the kinematic state. Vary one interface at a time on matched inputs, retain unmatched parts in evaluation, and carry geometry quality, correspondence, editability and motion feasibility as separate outcomes.

## From articulation blueprints to synthesized parts

[ArtLLM](https://openaccess.thecvf.com/content/CVPR2026/html/Wang_ArtLLM_Generating_Articulated_Assets_via_3D_LLM_CVPR_2026_paper.html) feeds 32768 points and normals from a complete mesh to a 3D language model, which predicts part boxes and joints. Box expansion captures uncovered points before XPart synthesizes geometry. Compare this interface with UniPart's joint geometry/segmentation latent and Particulate's articulation inference over an existing mesh. Fix the upstream mesh and evaluate layout, part geometry, kinematic relations and behavior separately. GT layouts condition an auxiliary training task; end-to-end evaluation uses predicted layouts.

The 20673 objects span 43 merged categories, with source counts 2168/7672/10833. Main evaluation uses 77 objects/7 categories with category macro-averages; the 144-object ablation is separate. Member IDs are needed for exact split and cross-source duplicate controls. Main mIoU is 0.6884 and CD 0.028; joint-range IoU 0.7398 trails ArtAny 0.8653. Retrained Singapo type accuracy 0.9065 is close to ArtLLM 0.9084, so also inspect axes, pivots and graph structure.

Range refinement moves one joint against other static parts, samples collision-volume changes and hierarchically searches contact angles. Evaluate intermediate states, coupled joint motion and dynamic properties separately. Three real trajectories replayed in simulation have explicit task conditions. Preserve the 19-second timing boundary alongside upstream mesh generation, part synthesis and refinement; measure complete latency with matching hardware and stages.

## Stroke3D: Given joint graphs and generation interfaces

[Stroke3D: Lifting 2D strokes into rigged 3D model via latent diffusion models](https://proceedings.iclr.cc/paper_files/paper/2026/hash/3a4e2c6a07ede771fbe53201d31df1e9-Abstract-Conference.html)

Convert canvas-clicked 2D joints,edges E and text into a 3D skeleton,then use skeleton-conditioned multi-view generation and mesh reconstruction to obtain textured assets,followed by external Blender auto-skinning. Sk-VAE encodes joint graphs with GCN/TransformerConv and reconstructs XYZ;Sk-DiT denoises over graph adjacency,concatenates 2D coordinate conditions and cross-attends to CLIP text. Input E also specifies the target skeleton connectivity.

Skeleton metrics are CD-J2J,CD-J2B and CD-B2B;mesh metrics are MeanInst/MeanClass SKA.SKA also selects preference pairs.Compare complete-mesh rigging baselines and projected-2D inputs in separate input groups,treating seeds and views as repeated measurements of each instance.Use separate endpoints for independent geometry,skinning deformation,joint ranges and collisions.

Table1 overall CD:0.048/0.039/0.034;MagicArticulate:0.052/0.041/0.034.Character J2J is0.039 versus0.032;retain category results.Table2 SKA MeanInst/MeanClass changes from SKDream80.43/74.38 to+TextuRig82.37/76.84,+SKA-DPO85.57/81.12,and both87.83/84.36.Table3 preference-score margins0.10and0.15 yield87.83/84.36and87.84/84.21,respectively,with different instance/class tradeoffs.

Useful for sketch-guided character/animal/plant assets with user-specified topology.Match joint graphs,2D projection noise,captions and seeds when comparing depth completion,mesh synthesis and external auto-skinning.Tune the0.10preference-score margin separately from DPO weightβ.Interpret minor-joint-drop robustness and1/5-sample overfitting/convergence experiments under their respective tasks.Use the reported animations for qualitative inspection and independent evaluators for geometry/physical endpoints.
