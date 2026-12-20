# Sampling, adaptation and deformation budgets

## Token acceleration and accepted quality

[XSpecMesh](https://proceedings.mlr.press/v306/chen26dn.html) combines condition-aware token heads, LoRA and backbone threshold verification. Report both accepted-token yield and verification overhead: SCR2.021 accompanies40.51-to47.83 ms step latency. Complete sequence timing257.6/151.4 gives about1.70x, while the step-derived estimate is about1.71x. Retain both measurement definitions. The test references are upstream-generated meshes from repository example images; geometric fidelity to these references is separate from real scanned-asset accuracy.

## Surface error and usable topology

XSpecMesh CD0.1168 and HD0.2261 accompany watertight and two-manifold ratios0.04. Pair CD/HD with validity ratios and edge defects when evaluating printing, simulation or geometry processing. More draft heads can increase accepted-token yield while increasing step cost. Threshold acceptance and LoRA provide empirical speed/quality trade-offs; equality of the original sampling law requires a separate acceptance-correction argument.

## Face adaptation and controlled texturing

[SAMT](https://proceedings.mlr.press/v306/wang26bf.html) jointly trains the DiT and rank32 LoRA, with backbone/adapter learning rates5e-6/2e-4. Compare the joint CD0.105 against frozen-DiT LoRA0.116 under the stated training conditions. The texture study fixes the mesh and image, so its alignment-only ArcFace0.324, prior-only0.319 and full0.316 isolate components more directly than comparisons in which geometry also changes. Match generated face views to rendered geometry, then report alignment, texture synthesis and UV-baking costs separately.

## Projection into a coherent mesh

[TextMesh4D](https://proceedings.mlr.press/v306/dai26h.html) optimizes per-face Jacobians, then recovers vertices by minimizing area-weighted gradient residuals through a Poisson solve. A connected surface and smooth motion leave self-intersection, contact and dynamics as separate tests. Its global regularizer penalizes dynamic/canonical Jacobian deviation with e^r*r, and its local regularizer uses ARAP. Preserve this geometric mechanism when interpreting the term semantic regularizer.

## Populations, metrics and budgets

| Method | Evaluation units | Conditioning and reference | Budget boundary |
| --- | --- | --- | --- |
| XSpecMesh | 200 meshes;70 participants with20 cases each | Point clouds from upstream-generated reference assets;1024 points per surface | Two A800 GPUs for about8h training; RTX3090 mesh-sequence inference |
| SAMT | 35K training heads,1300+ identities;50 similarity cases; separate RenderMe-360 geometry cases | Input portrait and generated six-view prior; fixed mesh for texture study | Joint backbone/LoRA training plus view generation/alignment/texturing; full timing unspecified |
| TextMesh4D | 31 participants,48 prompts; multiple views/frames | Pretrained image/video priors; fixed canonical connectivity and texture | About1.5h per prompt on24GB A5000; separate from baseline dataset training |

Keep identities, shapes, prompts, views and ratings as separate sample units. Report asset/identity overlap, split versions, access and license conditions explicitly when reusing data. The selected descriptions leave some of these fields unspecified. TextMesh4D's43.19% main GPT-4V overall selection and77.3% ablation selection belong to different choice sets; human4.5 is a1–5 rating.

## Development comparison

Speculative heads change serial token cost. Domain-specific adaptation changes the learned geometry prior. Jacobian optimization changes how prior gradients become coherent surface motion. Compare each at its intervention point, then include upstream generation, geometry extraction, texturing and per-instance optimization in the intended asset budget.

## Style adaptation, coarse structure and local gradients

[Image-Guided Geometric Stylization](https://openaccess.thecvf.com/content/CVPR2026/html/Choi_Image-Guided_Geometric_Stylization_of_3D_Meshes_CVPR_2026_paper.html), first submitted 2026-04-09, optimizes Jacobians on a source mesh; PartField part OBBs and auxiliary spheres supply larger coarse changes. Its λ6(1−0.99t/N1) reaches 1% of the initial cage weight at the end of coarse optimization, then the fine stage removes this term. Distinguish annealed soft coupling from the subsequent uncoupled refinement stage.

Rank-16 LoRA on 4–12 images and the 4×4 color map fitted to 500 render–latent pairs have separate adaptation budgets. Native-VAE versus affine-encoder deformation is qualitative. Match style/source meshes and separately measure approximation errors, deformation magnitude, face flips/self-intersections and wall-clock cost. The 32 participants ranking 8 tasks/6 methods provide repeated geometry/content/aesthetic measurements; preserve participant and task grouping.

Local editing backpropagates only through selected-face Jacobians before a global Poisson solve. Outside-region displacement and boundary connectivity test edit isolation. Symmetry Equation 10 aligns pair directions with the normal, while a separate term makes midpoints coplanar. Disable this prior when the target needs asymmetric deformation.

## Inflated priors, noise anchors and preservation endpoints

[REVIVE 3D](https://openaccess.thecvf.com/content/CVPR2026/html/Lee_REVIVE_3D_Refinement_via_Encoded_Voluminous_Inflated_prior_for_Volume_CVPR_2026_paper.html)

Triangulate the silhouette and solve a cotangent Poisson equation with zero contour boundary, followed by a signed square-root height mapping, to form Base 3D. SAM2 part masks are filtered by margin, overlap, area and thinness, inflated and added to front-side heights. Encode this Inflated Prior with Hunyuan3D-2.1 or Direct3D, initialize z(t0)=a(t0)z0+b(t0)ε, denoise under the input image, then decode/extract a mesh with MC. Increasing t0 releases the convex-only prior to recover concavities/back-facing details while reducing retained volume; compare shape and semantic alignment around 0.7–0.8.

Main-table Hunyuan branch: Uni3D 0.3043/ULIP 0.1265/C 0.2179/NA 0.0767 versus backbone 0.2759/0.1193/0.1408/0.1347. The Direct3D branch gives 0.3097/0.1375/0.2178/0.0908 versus 0.2796/0.1315/0.2012/0.1019. On Art3D with c=1.5, t0=0.6 gives C 0.4296/NA 0.0511/Uni3D 0.3043/ULIP 0.0979; t0=0.8 gives 0.2691/0.0610/0.3382/0.1153, trading volume proxies for semantic alignment. Qualitative ablations support local parts and image-specific priors over silhouette-only or spherical priors; complete significance intervals for a shared population are absent.

Silhouettes, part masks and backbone priors jointly determine output; hidden/concave geometry is plausibly generated. The 2,232 images lack paired 3D GT and are deliberately challenging, limiting population extrapolation. Voxel repair/largest-component selection changes the measured object: report holes, components and thin-structure survival before and after repair. Low NA does not establish correct local structure. Pretraining can pull cartoons toward photorealistic styles. Three minutes and 50 steps describe the specified workflow/hardware; backbone, masks and data rights need separate checks. Qualitative editing examples have a separate evidence boundary from quantitative 100-sample editing benchmarks.

[AnchorFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Zhou_AnchorFlow_Training-Free_3D_Editing_via_Latent_Anchor-Aligned_Flows_CVPR_2026_paper.html)

Encode the source mesh with Hunyuan3D-2.1 ShapeVAE. Gemini-2.5-Flash selects one of 8 source views, and an image editor generates the instructed target condition. Source/target share a noising reference. Ft(X)=X+(1−t)vθ approximates a noise-end anchor; Algorithm 1 updates the editing latent with (2−t)(Ftarget−Fsource). The exact reduced global-anchor objective contains per-time pairwise differences plus temporal midpoint variance. The implemented relaxed loss keeps only the first, a lower bound, so separately measure temporal midpoint drift. A shared conditional 3D flow and latent decoder enable action, addition/removal, replacement and style edits without new training or explicit 3D masks.

Table 1 overall CLIPimg 0.7173/CLIPtxt 0.4866 versus FlowEdit-style inversion-free 0.7106/0.4705, gains 0.0067/0.0161; editing-by-inversion gives 0.7119/0.4737. For removal, AnchorFlow gives 0.7167/0.4735 versus inversion-free 0.7293/0.4884, a category-specific regression. Table 2 reports 26.71 seconds versus inversion-free 25.77, inversion 34.86 and direct 21.01; condition construction is a separate whole-system cost. Larger nmax/target guidance generally strengthens edits; removal/style favor smaller settings and action favors stronger ones. Averaging noisy directions improves stability at additional model-call cost.

One-step noise-anchor estimation and scalar Jacobian approximation define the practical mechanism. The per-time alignment lower bound leaves temporal midpoint variance unconstrained; measure anchor drift with semantics and geometric preservation. VAE reconstruction already loses high-frequency facial/clothing features: use reconstructed-source controls to separate encoding and editing loss. Frontal views, edited targets and CLIP share semantic biases; 6-view scores do not verify unchanged-region correspondence or new physical geometry. Fix the exact sampling convention when comparing the time factor in the displayed update and Algorithm 1. Preserve parameter sensitivity, removal regressions and the 26.71/25.77-second cost difference across categories.

