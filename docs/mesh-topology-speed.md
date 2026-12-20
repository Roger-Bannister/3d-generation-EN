# Mesh generation: topology and speed

## Representation and decoding

[MeshFlow](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html) represents adjacency through continuous embeddings and generates a compact latent sequence in parallel. Adjacency still needs a discrete threshold, triangle-cycle extraction and boundary repair. Test known connected and disconnected vertex pairs before assessing topology: the printed Eq. 2 uses d<=tau, while its positive-edge objective and fixed decoder select d>tau. With tau=0.6, d=0 and d=1 yield opposite edge labels under the two conventions. This scalar check identifies the convention difference; it does not measure trained-model error rates.

## Compression and connectivity

MeshFlow's fourfold downsampling gives edge F1 88.82%, compared with 92.65% for twofold downsampling. Its separate TokenMerge baseline gives 99.78%; keep that configuration distinct. Record edge precision/recall, boundary loops, nonmanifold edges, face orientation and connected components alongside surface CD/HD. The 1.29 reconstruction CD and 0.014 compression ratio quantify different trade-offs from generation CD 2.45.

## Speculation and model capacity

[FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html) uses draft heads, cached-context fusion and geometric correction before backbone verification. Its 1B-backbone configuration improves throughput from 98.6 to 180.4 TPS while expanding parameters from 1.1B to 1.6B. The 0.5B-backbone configuration loses quality: CD 0.137 to 0.140 and bbox IoU 0.852 to 0.843. Report quality and parameters for each acceleration configuration.

## Draft length and denominators

FlashMesh's 27/27 draft configuration reaches 114.4 TPS, below 180.4 for 18/15. Longer drafts raise parallelism and verification overhead simultaneously; tune accepted-token yield and wall-clock latency together. Table 3's 9/9 row gives 139.9 TPS against 98.6, a reconstructed ratio of about 1.42; the printed multiplier is 1.52. Keep raw TPS and the denominator explicit. Table 2's 95.5 baseline belongs to its own ablation.

## Comparable system budgets

MeshFlow reports 1.2 seconds using a multiple-object batch-average protocol. FlashMesh reports tokens per second on H20. Their time units, hardware specifications, output sizes, point-cloud inputs and data differ. A common comparison fixes the conditioning set, vertex/face budget, hardware and batch size, and reports median and tail single-object latency, batch throughput, model memory, decoding/repair cost and quality. Include the complete denoising trajectory for flow models and rejected drafts for speculative models. The mechanisms address complementary bottlenecks: latent sequence length and the number of serial decoding calls.

## Continuous vertices, triangle topology and Euler budgets

[Meshy T2](https://arxiv.org/abs/2607.28675)

The mesh VAE retains one32-dimensional continuous token per vertex, leaving coordinates unquantized and coincident vertices separate. A256³ sparse-voxel surface/normal context supports graph/self-attention encoding. The decoder predicts edges with positive time²−space² logits and oriented faces through root/prev/next embeddings,10 Sinkhorn iterations and single-fan linear assignment. NULL transitions support open boundaries; training non-manifold inputs are repaired by splitting edges/vertices. A64³ occupancy-scaffold flow supplies coarse structure, followed by a mesh flow conditioned on DINOv3 images, scaffold and vertex-slot budget. Sobol optimal transport assigns RoPE positions; an existence channel removes pads.

Retopology reaches CD.020/HD.044/NC.860, mean non-manifold edges.14, tri-to-quad70.1% and median3s/100% success. MeshAnythingV2 has CD.037/HD.151 but tri-to-quad75.0%, exposing geometric versus quad-conversion tradeoffs. Image-only generation takes median6s/100% success versus TripoP1 at12s. DINO FD2312.01 improves on Tripo2442.27 and MeshFlow2577.00, while Inception255.77 slightly exceeds Tripo255.76 and MeshFlow254.06. SobolOT ablations report CD.0070 versus indexPE.0127, HD.0225 versus.0783 and non-manifold ratio.0043 versus.0102, all VAE-validation endpoints.

Useful for compact image-to-mesh generation and high-poly-conditioned retopology. Same-provider generated references can influence geometric preferences. Continuous/unwelded coordinates and VAE representational capacity require separate validation from sampled-mesh topology. F=2V−4 assumes a closed connected genus0 triangulation; generally F=2V−2χ−B, with B boundary edges, so multiple components, handles and open boundaries alter budgets. Connected components and editable semantic parts/assembly interfaces have distinct definitions. Cross-method speed comparisons need matching success cutoffs, timing scopes and success-conditioned statistics. Preserve T2’s own3s/6s protocol without a universal input/hardware speed guarantee.

[Nexus](https://doi.org/10.1145/3811344)

Vertex probabilities factor across octree depths. A shared flow predicts8 child occupancies per occupied parent, conditioned on depth embeddings/3D RoPE and point-VecSet or image-DINOv3 features. Leaf centers yield9-bit quantized vertices. A topology VAE encodes a vertex–face incidence graph with interleaved SAGEConv/Transformers and separate edge/face embeddings. Edges use space²−time²>0; faces use positive differences between spatial/temporal squared triangle areas. A vertex-conditioned latent flow generates topology, recovering edges before closed3-cycle enumeration and face validation. Faces require previously confirmed edges, avoiding enumeration of every triplet.

Point-conditioned Toys CD.027/HD.071 improve on BPT.037/.091; Objaverse.031/.104 compare with BPT.043/.126. Image-conditioned CD.0681/HD.2309 improve on TRELLIS.0802/.2503, and ULIP.1438/Uni3D.2738 compare with.1317/.2510. At50K AE steps, face F1.99994 and edge1.00000 are reconstruction scores. The8K ablation gives full face.99985 versus no-split.98016 and Euclidean.85948. Increasing density512→16384 changes CD.0355→.0231; noiseσ.003 changes.0233→.0256 in normalized coordinates. Human Elo1440.4/preference93.0% use1221 comparisons; participant count is unspecified.

Useful for native triangle-mesh generation under point/image conditions. Vertices remain9-bit quantized; wrong edges can remove downstream face candidates. Validate face-edge consistency separately from manifoldness, closure and normal orientation. Face normals are not predicted, so orientation correction remains postprocessing. NC’s dot definition, direction and range require calibration;1.5441 does not support a normal-quality ranking. Image semantics, point-conditioned retopology and high-F1 AE reconstruction have distinct conditions. Sparse candidate graphs reduce practical work while worst-case triangle enumeration still depends on graph density;60s is not a fixed latency for every budget.


## Budgets for explicit connectivity, grammar and repair

[LATO](https://proceedings.mlr.press/v306/zhao26bw.html)

VDF records each surface point’s displacements to its triangle’s3 vertices, alongside normals/coordinates. PointNet mean pooling and sparse Transformers compress these into 128³ T-Voxels with 16 channels. Hierarchical subdivision/pruning locates vertices; an order-symmetrized pair-feature MLP predicts connectivity, exhaustively scoring all vertex pairs at inference. Two flows sample structure and then topology latents conditioned on log(vertex count). The author release converts predicted-edge3-cliques into triangles, with optional hole filling, elongated-face removal and normal repair. Evaluate edge information separately from the complete face set.

Geometry-conditioned dense/artistic generation reports CD-L2 .043/.044, HD .084/.081 and absolute NC .832/.835, versus DeepMesh .051/.046, .092/.089 and .828/.827. AE CD-L2 .042/.040 ties MeshGPT’s dense .042 and compares with its artistic .050; this is not strict improvement in every cell. Full VDF ablation gives CD .039/HD .075 versus .043/.092 without displacements. H100 timing examples include 5.031s/2702faces and 9.873s/14809faces. FastMesh5.289s/4001faces uses a different output size, so these points do not establish one universal pipeline speedup.

Useful for conditional generation of explicit vertex/edge structures. The author release conditions on an input mesh’s128³ occupancy and a512-output configuration; image-to-structure processing remains upstream. The printed ASL positive term is log(p); its sign under minimization needs an actual training-implementation bridge, which inference snippets do not establish. A3-clique decoder fills4 triangles on a K4 edge graph while an open tetrahedral surface may require only 3 faces. Preserving open faces needs additional decisions. Hole filling, isolated-vertex rescue, elongated-face removal and normal repair each affect the final structure; report their input/postprocessing conditions separately.

[Mesh Silksong](https://arxiv.org/html/2507.02477v3)

A coordinate-selected halfedge initializes BFS layers in each component; previous-layer halfedge order determines vertex order. Within-layer symmetric matrices use a W=8 window with COO fallback; between-layer matrices use run-length/stars-and-bars coding. A vertex usually uses 4 tokens: block/offset coordinates and two topology tokens, with C/U/E marking component/layer/end. A Michelangelo point encoder trains jointly with the cross/self-attention AR model. Source code builds layer faces and removes duplicates; the manifix option separately removes non-manifold faces and fills boundaries. Distinguish grammar output from repaired meshes.

Main CD .025/HD .087/NC .792/absoluteNC .924 compare with BPT .027/.094/.770/.909. Bits-per-face26.652 improve on 28.478, and compression .22 on .26, while TreeMeshGPT also reaches .22. Resampling changes CD .032→.025, HD .103→.087 and NC .700→.792. Separate fine-tuning with manifold+non-manifold data gives CD .022/HD .080 versus manifold-only .027/.090 under different training-set sizes. The m=200 width cap covers approximately 99.3% of data .7-bit detail and 10K-token complexity limits remain; this main table does not quantify complete-mesh latency.

Useful for point-conditioned low-poly generation and geometric retopology. Measure valid layer encoding, post-quantization fidelity, sampled-token validity and repaired topology separately; adjacent-BFS-layer edges alone do not establish manifold validity. Source manifix=true returns raw/fixed faces, deleting faces and filling holes; repair exceptions fall back to raw faces. Fix this option and failure handling in comparisons. The release README’s100K lite checkpoint is separate from the original training/upstream-model conditions. Component tokens help represent small structures; semantic-part editability and physical articulation/assembly interfaces need independent evaluation.


## Full costs of mesh speculation, connectivity recovery and repair

[FlashMesh](https://openaccess.thecvf.com/content/CVPR2026/html/Shen_FlashMesh_Faster_and_Better_Autoregressive_Mesh_Synthesis_via_Structured_Speculation_CVPR_2026_paper.html)

SP-Blocks predict future tokens in parallel; HF-Blocks combine coarse drafts with lower-level KV caches. Point labels distinguish historical, new and within-batch shared vertices. Only drafts are corrected by copying shared neighbors and reordering z-y-x. A causal backbone pass verifies subsequent tokens and accepts the matching segment. Coordinate/label cross-entropies are jointly trained with label weight 0.3. Hierarchical correlations reduce sequential passes; joint training, geometric correction and verification still need separate distributional analysis.

Meshtron1B improves98.6→180.4 TPS, roughly 1.83-fold, with CD0.121→0.120 and parameters 1.1→1.6B. The 2B setting gives 67.3→136.6 TPS, roughly 2.03-fold, with parameters 2.3→3.4B. The small model regresses from CD0.137→0.140 and bboxIoU0.852→0.843. Table2 SP/HF/Correction throughput is 109.7/176.5/180.4, using its95.5 baseline. Table3 has 114.4 TPS for 27-27 versus 180.4 for 18-15;9-9 gives 139.9/98.6≈1.42 despite printed1.52. Use actual TPS for a shared-denominator ranking.

Useful for native mesh acceleration with compatible hourglass token hierarchies. Increased parameters and joint training interact with drafting; small-backbone quality regressions and long-draft slowdowns motivate capacity-specific tuning. Geometric correction and causal verification are useful mechanisms, while exact preservation of the original backbone distribution requires complete accept/reject and sampling rules. Box/CD/HD scores need separate connectivity, orientation and semantic-editability tests. Match output size before comparing complete costs.

[MeshFlow / MeshVAE](https://openaccess.thecvf.com/content/CVPR2026/html/Li_MeshFlow_Efficient_Artistic_Mesh_Generation_via_MeshVAE_and_Flow-based_Diffusion_CVPR_2026_paper.html)

Continuous positions, normals and adjacency embeddings represent each triangular mesh vertex. TokenMerge/TokenSplit and cross-attention compress roughly 4-fold; masks remove padding. Thresholding space-time embedding scores recovers edges, three-edge loops recover faces and averaged vertex normals orient them. Conditional RF denoises all vertices/connectivity with point-cloud and vertex-count conditions. Late training uses logit-normal parameters 1.0/0.5 to emphasize detail. Validate native connectivity supervision, surface geometry and recovered topology separately.

Toys4K generation gives CD2.45/HD6.40/1.2 seconds versus FastMeshV4K4.05/10.22/6.60 seconds, with 710.8 versus 1040.6 average output vertices. The 5.5 ratio is own arithmetic under batch timing. AE reconstruction CD1.29 trails EdgeRunner1.21, with compression0.014 versus 0.47. Edge F1 is 88.82%=0.8882 at 4-fold compression and 92.65%=0.9265 at 2-fold; the text approximates this as 0.89. TokenMerge/FPS/Q-former edge F1 is 99.78/60.18/49.47; keep query initialization and compression settings separate.

Useful for point-cloud-conditioned artist-like triangular mesh generation and continuous autoencoding. Recovering faces from three-edge loops assumes the input excludes non-face triangle loops; hole filling and normal-based orientation alter outputs. Surface distances and compact latents require separate full-topology evaluation. Preserve the existing adjacency-direction discrepancy and compare explicit thresholds with raw/repair settings. Main-table timing, per-object Figure7 examples and abstract multipliers have distinct endpoints; they do not support a unified speed ranking. Model/configuration and private-data constraints limit independent reproduction.

