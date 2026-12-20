# Geometry blocks, one-step transport and inverse CAD

## Match the output and input conditions

[CG-MLLM](https://proceedings.mlr.press/v306/huang26be.html) unifies sequential text with parallel geometry-latent blocks. [3D MeanFlow](https://proceedings.mlr.press/v306/zhong26b.html) learns a transport operator for unordered point sets. [CADFit](https://proceedings.mlr.press/v306/nehme26a.html) recovers executable construction programs from supplied mesh geometry. Compare shape creation, completion and program recovery using the downstream output requirements: surfaces/materials, completed points or editable CAD operations.

## Token budgets and material generation

CG-MLLM freezes the Hunyuan3D-2.1 SpatialVAE and uses a separate material generator after geometry synthesis. Its 512-to-4096 token ablation changes both representation capacity and batch size under a fixed token budget. Record per-object geometry tokens, batch size, sampling steps and the material stage before interpreting memory or system latency. The p-FID result 12.55 versus TRELLIS 7.36 preserves the gap to a specialist model; caption comparisons also preserve image-input versus geometry-input conditions.

## Completion quality and full detector latency

3D MeanFlow produces 2048 points from 200 observed points. Twenty partial views of the same test shape are correlated measurements; report the number of unique shapes as well as partials. Its one-step Airplane CD 0.639 and five-step CD 0.369 use different compute budgets. PointPlug selects up to two car proposals, updates boxes/scores and leaves the scene point cloud unchanged. Evaluate proposal recall, official 0-50 m metrics and diagnostic 50 m+ results separately. FSHNet changes from 123 to 129 ms per frame; K=3 reduces mAP to 67.9, so completing more proposals requires a quality/latency check.

## Reconstruction accuracy and program usability

CADFit uses planar/sliced profiles, CAD-kernel rejection and residual UNION/CUT refinement. Its DINO sketch filter changes the candidate search budget; the no-prior comparison samples 100 loops. On ABC Hard, the prior reduces fitting time from 903.7 to 311.8 seconds, while Easy IoU changes by -0.0033. Keep program length, kernel validity and runtime alongside geometry error. Rigid/global-scale alignment before CD/IoU evaluates shape fit; preserve a separate absolute dimension/pose test for engineering use. Include upstream image-to-mesh generation and watertight preprocessing when budgeting image-to-CAD.

## Dates and resource conditions

The three PMLR records give 29 September 2026 as publication date and 6-11 July as conference dates. The catalogue preserves these fields separately and leaves unknown first-submission dates empty. CADFit's fixed source revision uses CC-BY-NC-4.0. Its selected files cover geometric fitting and orchestration; additional learned-prior and upstream model components need their own setup.

## Protocols for component generation and target-program fitting

[MoCA](https://neurips.cc/virtual/2026/poster/153055)

MoCA jointly generates component vecset latents with rectified flow and decodes them separately with a frozen decoder. In local blocks, shape tokens use self-attention, compressed tokens see shape/compressed tokens, and the anchor sees all tokens of its component. Global blocks route full tokens from 25% of relevant components per head and retain context compressed 8-fold from other components; sigmoid anchor scores multiply keys. Training samples components from normalized scores; testing uses deterministic top-k. Random ID embeddings distinguish components.

PartObjaverse CD is 0.1010 versus PartPacker 0.1105, but Self-IoU is 0.0125 versus 0.0120. ABO CD is 0.1027 versus 0.1094, with Self-IoU 0.0116 versus 0.0119. Scene CD is 0.1201 versus MIDI 0.1548, and object CD is 0.1163 versus 0.1442. At 32 components, one forward takes 1894ms versus 2018; global attention takes 79ms versus 142 and routing takes 36ms. At 4 components, total time is 180ms versus 146. Trellis-500K ablation CD is 0.1969 without full-token routing, 0.1523 without compressed context, 0.1519 with value instead of key gating, and 0.1180 for the complete model. Single-forward timing and complete generation budgets remain separate.

Fused geometry and part overlap are separate endpoints; semantic correspondence, articulation and physical interactions require additional annotations/measurements. Extra scene instance masks, front/random object views and professional training sources affect comparability. Sigmoid key scaling changes signed logits: reducing a key with a negative dot product can increase its softmax probability, so measure allocation with actual scores/context. The frozen VAE can limit tiny-component detail; qualitative demonstrations beyond 16 instances remain separate from quantitative tests. Complete latency includes repeated forwards, routing, decoding and condition preparation.

[CADFit / Residual Program Fitting](https://proceedings.mlr.press/v306/nehme26a.html)

CADFit recovers an executable CadQuery program for a supplied mesh. Planar clusters/axis-aligned slices produce sketches fitted with lines/arcs/circles; DINO plus a 3-layer MLP estimates sketch compatibility. Bounded extrude/revolve parameter sweeps use one-sided CD to form candidates, followed by volumetric-IoU greedy addition and backward pruning. UNION fills underfit residuals, CUT removes overfit residuals, and fillet/chamfer operations refine features; the CAD kernel rejects execution failures. The learned prior filters candidates while geometry optimization recovers the target program.

ABC Hard mesh-to-CAD IoU is 0.662 versus Cadrille 0.438, CD 0.032 versus 0.040, and IR 0.000 versus 0.013. Image-to-CAD Hard IoU is 0.380 versus CAD-Recode 0.237, with CD 0.041 versus 0.074. The prior changes Hard runtime from 903.7 to 311.8s and IoU by +0.2285; Easy runtime changes from 303.0 to 213.3s and IoU by -0.0033. In complex DeepCAD Table3, 69.8% win both IoU and length, 25.3% win only IoU, 3.9% win only length and 1.1% win neither; retain the table-rounded percentages.

Supplied target geometry determines the optimization objective/residuals, supporting editable program recovery and inverse modeling; the image task inherits its shape prior from an upstream generator. The bounded operation set, sketch extractability and watertight Boolean assumptions constrain recovery. Design intent, globally shortest programs and manufacturing constraints require separate tests. Record paper probabilistic selection, table-ranked wording and concrete release filtering/search profiles separately. Fix candidate count, prior switch and search strategy when timing; report aligned scores and upstream-generation latency separately.

