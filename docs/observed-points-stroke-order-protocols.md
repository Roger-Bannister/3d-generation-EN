# Observed points, drawing order and conditioning fidelity

## Contents

- [Two geometric condition interfaces](#two-geometric-condition-interfaces)
- [What is actually observed](#what-is-actually-observed)
- [Populations and metrics](#populations-and-metrics)
- [Controlled comparisons](#controlled-comparisons)
- [Resource and development routes](#resource-and-development-routes)

## Two geometric condition interfaces

[Points-to-3D](https://openaccess.thecvf.com/content/CVPR2026/html/Xia_Points-to-3D_Structure-Aware_3D_Generation_with_Point_Cloud_Priors_CVPR_2026_paper.html) encodes partial occupied points with the TRELLIS structure VAE. A downsampled occupancy mask separates observed latent support from noisy regions. The structure flow sees both the combined latent and mask; later SLAT generation and decoding produce the asset. The condition contains geometric observations whose precision depends on how the point cloud was obtained.

[VRSketch2Shape](https://openaccess.thecvf.com/content/CVPR2026/html/Chen_Order_Matters_3D_Shape_Generation_from_Sequential_VR_Sketches_CVPR_2026_paper.html) represents design input through ordered strokes and points. Spatial Fourier features and explicit stroke/point indices condition a latent shape generator. The order ablation removes those index embeddings while retaining spatial point tokens. On zero-shot real chairs this changes F-score/CD56.8/5.1 to48.9/7.1. The observation is specific to that ablation, its generator and its synthetic-to-real setting.

## What is actually observed

Points-to-3D's accurate partial clouds are sampled from target meshes and selected using rendered depth. VGGT instead predicts a cloud from the condition image. On Toys4K the resulting CD/F-score are0.013/0.964 and0.024/0.881, respectively, versus image-conditioned TRELLIS0.034/0.832. Accurate target-derived geometry and inferred image geometry provide different information. Compare models under the same prior source before attributing the entire difference to architecture.

The occupancy mask comes from observed points, so it identifies occupied support rather than a complete sensor free-space map. VAE compression and mask downsampling change its spatial footprint. After25 inpainting steps, the model uses25 steps with an all-ones mask to refine the full latent. This can improve boundaries while allowing observed geometry to move. Visible-region CD0.007/F0.998 measures strong thresholded agreement; pointwise fidelity and collision-free completion require their own tests.

VRSketch2Shape's900 benchmark sketches are drawn over reference shapes with surface snapping. Its additional free-hand study contains20 free-hand sketches without target shapes and20 reference-guided sketches. The main quantitative benchmark also aligns predictions using target bounding-box translation/scale. Preserve both collection assistance and evaluation alignment. Free-hand correspondence ratings3.60±1.01 versus Luo2.02±0.89 describe a small separate population, distinct from target-based geometric error.

## Populations and metrics

| Protocol | Units and split | Condition quality | Evaluation |
| --- | --- | --- | --- |
| Points-to-3D |24 rendered views and50000 sampled points/object for training; Toys4K objects and3D-FRONT scenes | Accurate visible points versus single-image VGGT estimates; Pix3D real examples qualitative | RGB/normal render scores and full/visible geometry; exact main-text test counts and F threshold unspecified |
| VRSketch2Shape main |20838 synthetic pairs;500 real fine-tuning/400 real test pairs;3DVRChair803/202 separately | Reference-surface snapping; explicit stroke/point indices |4096 surface points, paper F@0.02 and CD×1000 after target-box alignment |
| VRSketch2Shape human study |40 sketches,100 sketch-shape pairs,38 raters,1900 ratings |20 free-hand and20 reference-guided inputs |1–5 correspondence preference; no free-hand target-geometry score |

Keep asset IDs, collector/object/source-family splits and licenses with the data. Repeated views and points from one object are correlated measurements. Synthetic sketch production takes about ten workstation hours; reported model training/fine-tuning takes about50/10 hours, describing different activities. The main shape-generation runtime is6.61±1.18 seconds on RTX4090, including about0.026 encoding,6.55 denoising and0.031 decoding/extraction.

Points-to-3D Table4 holds50 structure steps fixed: all-inpainting normal PSNR25.88/F0.960 compares with25+25 refinement27.10/0.963. Its main table reports F0.964, retained under that table's context. Render quality, boundary repair and observed-region preservation should remain distinct endpoints. Preserve the table's downward DINO(%) convention alongside its exact implementation when available.

## Controlled comparisons

1. Fix objects and separate target-derived, sensor-measured, image-estimated and free-hand conditions. Match density, uncertainty, coordinate frame and upstream model cost.
2. Measure observed-support error, unseen-region completion and boundary quality separately. For sensors, add outliers, missing regions, calibration error and free-space violations.
3. For sketches, retain snapping status and compare explicit order indices, augmented order and spatial-only tokens under the same training pool. Separate synthetic pretraining from real adaptation.
4. Specify normalization range, Euclidean/squared distance, thresholds and target-assisted alignment before comparing released evaluation entry points. A numerical threshold changes meaning with coordinate scale.
5. Report object-level uncertainty and complete inference time, including point estimation or sketch preprocessing, latent sampling and asset decoding. Separate human raters, sketches and generated samples.

## Resource and development routes

Explicit occupied support anchors completion to observations; drawing order adds design-process information to spatial strokes. These are complementary ways to condition3D generation, with their value determined by the supplied information and the evaluation contract. Follow the [Points-to-3D author project](https://jiatongxia.github.io/points2-3D/) for its method and the [VRSketch2Shape author repository](https://github.com/chenyizi086/VRSketch2Shape) for switchable index encoding, inference and mesh-evaluation interfaces. Pretrained shape encoders and source data retain separate configuration and access conditions.
