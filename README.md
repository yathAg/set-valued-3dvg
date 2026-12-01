# Resolving Set-Valued 3D Visual Grounding in 2D with One Vision-Language Model Call

**Code coming soon.**

![Pipeline overview](assets/pipeline.png)

*Pipeline overview. (a) Grounding: a LoRA-tuned Qwen3-VL-4B maps the query and 16 context frames to names, a mode, and a
point per intended instance. (b) Tracking: SAM3 tracks each name with several hypotheses. (c) Lifting: ray-cast voting,
exposure-normalized pooling, and component cleanup map each track onto the mesh. (d) Assembly: the mode and points choose
among the merged tracks.*

## Abstract

Name-free 3D visual grounding identifies objects from descriptions of their function, spatial relations, or viewpoint
without explicitly naming their categories. Unlike conventional single-object grounding, a description may refer either
to all instances of a kind or to specific instances among others of the same kind. Most existing methods predict a single
object and rely on scarce 3D–language supervision. We show that set-valued grounding can instead be resolved in 2D,
without learning in 3D. Our framework uses a single call to a LoRA-adapted vision-language model to produce a structured
grounding record containing free-text object names, a selection mode (one instance, several specific instances, or all
instances of the named kinds), and image points identifying the intended instances. The model learns from image-space
targets derived from 3D annotations, without a 3D loss or access to the scene's category list. A frozen video segmenter,
SAM3, tracks the named objects across views, while fixed multi-view geometry lifts their masks onto the scene mesh. The
predicted mode and points then determine the final set of instances. On SURPRISE3D, our framework achieves 36.85 A25,
22.85 A50, and 23.80 mIoU, establishing the highest reported results across all three metrics and exceeding the best
published A25 by 12.87 points. It also outperforms an end-to-end baseline using the same two models by 7.98 A25 points.
An oracle analysis identifies 2D segmentation as the dominant remaining bottleneck and shows that, given correct upstream
predictions and masks, the fixed 3D stage recovers almost every target.
