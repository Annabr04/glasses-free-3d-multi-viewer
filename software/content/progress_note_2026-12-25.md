# Content Research Note — 2026-12-25

**Focus**: Content pipelines for multi-viewer glasses-free 3D — recent advances in 2D-to-3D conversion, crosstalk reduction, per-viewer rendering, and computational pre-correction.

## Research Summary

### 1. EyeReal: Glasses-free 3D display with ultrawide viewing range using deep learning (Ma et al., Nature 2025)
- **Key takeaway**: Dynamically optimizes limited space-bandwidth product (SBP) by tracking eyes and generating optimal light-field outputs only around the current binocular viewing directions in real time. Uses a lightweight fully convolutional network with ocular geometric encoding + structured losses; multilayer LCD phase modulation follows Malus’s law. Achieves full-parallax (stereo + motion + focal), seamless viewing >100°, >50 Hz at 1920×1080 on low-cost LCD stacks with no specialized optics (lens arrays or SLMs). Prototype uses RGB-D tracking.
- **Relevance**: Directly informs per-viewer rendering and content adaptation. The “proactive SBP allocation around the eyes” pattern can be extended to multiple viewers by allocating independent light-field patches or candidate views per tracked pair. Complements fixed multi-view interleaving with real-time computational synthesis.
- **Reference**: Nature 648, 76–83 (2025). https://doi.org/10.1038/s41586-025-09752-y

### 2. Semi-physical neural-network-based pre-correction toward achromatic crosstalk-free vector light-field 3D display (Zhou et al., Advanced Photonics Nexus 2026)
- **Key takeaway**: Physics-informed + data-driven U-Net pre-corrects mixed-parallax images. Loss is optimized on modeled crosstalk and chromatic aberration mechanisms. No extra hardware; pure content-side adjustment. Prototype results: average crosstalk reduced 36.37% ± 3.44%, chromatism (ΔE) reduced 38.68% ± 4.24%. One-time calibration of the semi-physical model suffices.
- **Relevance**: Strong candidate for the computational pre-correction stage. Can replace or augment the simple linear crosstalk matrix in the scaffold with a learned, device-calibrated corrector that jointly handles crosstalk and color. Versatile across naked-eye / light-field systems.
- **Reference**: Advanced Photonics Nexus 5(6), 066005 (2026). https://doi.org/10.3788/APN.2026.5.6.066005 (or opticsjournal equivalent)

### 3. DreamStereo: Towards Real-Time Stereo Inpainting for HD Videos (arXiv 2026)
- **Key takeaway**: Gradient-Aware Parallax Warping + Parallax-Based Dual Projection produces clean occlusion masks without requiring stereo training video. Sparsity-aware DiT token pruning (~70% discard) yields ~10.7× speedup, enabling real-time HD (25 fps) stereo generation on a single A100. SOTA consistency vs. prior stereo inpainting / conversion methods.
- **Relevance**: High-quality, temporally consistent 2D-to-stereo conversion pipeline suitable as a source of candidate left/right views for per-viewer selection. Real-time aspect matches live multi-viewer use cases.
- **Reference**: arXiv:2604.12270

### 4. Real-time rendering super multiview (SMV) display compatible with universal game engines (2026)
- **Key takeaway**: Equates viewpoint creation with voxels; transforms a voxel-pixel LUT into a post-process texture/shader inside a standard engine (e.g., Unreal). Eye-tracking drives a virtual lens-shift that extends viewing angle beyond ±30° without crosstalk. Achieves 60 fps on 4K SMV prototype with RTX 4090 laptop; packaged as a universal plug-in.
- **Relevance**: Practical content-to-display pipeline for game-engine or real-time rendered sources. The LUT + eye-tracked shift pattern can feed the per-viewer selection and packaging stages of our scaffold.
- **Reference**: ScienceDirect (Optics and Lasers in Engineering or related, 2026)

## Pseudocode Scaffold Note

Optional extension inspired by EyeReal-style per-eye light-field optimization and Zhou-style semi-physical pre-correction. Can be added to `ContentPipeline`:

```python
def per_viewer_lightfield_precorrect(
    candidates: List[ViewImage],
    eye_positions: List[EyePosition],
    use_nn_precorrect: bool = False,
) -> List[np.ndarray]:
    """
    Stub: for each viewer, select or synthesize the optimal light-field
    patch around the tracked eyes (EyeReal-style), then apply either
    linear or semi-physical NN pre-correction (Zhou-style).
    """
    outputs = []
    for eyes in eye_positions:
        # 1. Project eyes → angular bins / select or warp best candidates
        left_v, right_v = select_or_synthesize_for_eyes(candidates, eyes)
        # 2. Optional learned pre-correction
        if use_nn_precorrect:
            corr_L, corr_R = nn_semi_physical_precorrect(left_v.image, right_v.image)
        else:
            corr_L, corr_R = linear_crosstalk_precorrect(left_v.image, right_v.image)
        outputs.append(np.stack([corr_L, corr_R], axis=0))
    return outputs
```

This keeps the existing linear path while providing a clear hook for a calibrated neural corrector and dynamic per-eye synthesis.

## Next Steps

- Prototype an EyeReal-inspired per-viewer light-field patch selector (using tracked eye poses) on top of the existing candidate-view stage.
- Evaluate a lightweight U-Net or physics-informed corrector (Zhou-style) as a drop-in replacement for the linear `precorrect` method; collect one-time calibration data from the target display.
- Test DreamStereo or similar real-time 2D-to-stereo as the candidate-view generator for video inputs.
- Continue isolating all content work to this directory.
