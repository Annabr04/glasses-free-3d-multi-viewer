# Content Research Note — 2026-12-18

**Focus**: Content pipelines for multi-viewer glasses-free 3D — recent advances in 2D-to-3D conversion, crosstalk reduction, per-viewer rendering, and computational pre-correction.

## Research Summary

### 1. Forward-model-based non-imaging optimization for lenticular lenses in light field displays (Liu et al., Chinese Optics Letters, 2026)
- **Key takeaway**: Conventional imaging-based lens design ignores subpixel emission size and characteristics. The forward-model non-imaging method directly controls viewpoint width and evaluates binocular crosstalk at the subpixel level. Achieves 78.75% crosstalk reduction at maximum viewing angle versus imaging optimization, with directional backlight.
- **Relevance**: Hardware-aware crosstalk reduction that informs the computational pre-correction stage (better optical model → tighter residual crosstalk matrix). Useful when the display uses lenticular optics.
- **Reference**: https://doi.org/10.3788/COL202624.023301

### 2. DreamStereo: Towards Real-Time Stereo Inpainting for HD Videos (arXiv 2026)
- **Key takeaway**: Addresses forward-warping holes with Gradient-Aware Parallax Warping (GAPW) + Parallax-Based Dual Projection for clean occlusion masks. Sparsity-aware DiT token selection yields ~10.7× speedup, enabling real-time HD (25 fps) stereo inpainting on a single A100. Outperforms StereoCrafter and commercial converters on consistency metrics.
- **Relevance**: High-quality, temporally consistent 2D-to-stereo conversion pipeline suitable for feeding candidate views into per-viewer selection. Real-time aspect matches live multi-viewer use.
- **Reference**: arXiv:2604.12270

### 3. AnySplat / pose-free feed-forward 3D Gaussian Splatting family (Hong et al. / recent variants, 2025–2026)
- **Key takeaway**: Feed-forward networks predict 3D Gaussians + camera poses from sparse/unposed images in one pass (no SfM, no per-scene optimization). Strong zero-shot novel-view synthesis even with limited overlap. Related work (PF3plat, NoPoSplat, sparse-view SfM-free 3DGS) shows 2–3 dB gains under extreme sparsity.
- **Relevance**: Practical content generator for multi-view disparity images from casual capture. Virtual off-axis cameras can then be rendered from the resulting Gaussians for lenticular or light-field packaging, complementing the Zheng-style pipeline.
- **Reference**: https://doi.org/10.1145/3763326 (AnySplat); related arXiv 2410.22128, 2508.15457

### 4. Efficient calibration of slanted lenticular displays via asymmetric sampling (Optics Letters, 2025)
- **Key takeaway**: Uses vertical spatial analysis + horizontal beat-frequency analysis of undersampled patterns to recover lens pitch and slant with sub-pixel / 0.004° accuracy on a commercial 4K multi-view panel. No iterative optimization required; reduces reconstructed crosstalk.
- **Relevance**: Accurate optical calibration is a prerequisite for reliable computational pre-correction and view allocation. Can be run once and stored as a fixed crosstalk model for the content stage.
- **Reference**: Optics Letters Vol. 50, Issue 24, pp. 7528-7531 (2025)

## Pseudocode Scaffold Note

Optional extension for subpixel-aware crosstalk evaluation (inspired by Liu et al. forward model), to plug into the existing `precorrect` stage:

```python
def subpixel_crosstalk_precorrect(
    left: np.ndarray,
    right: np.ndarray,
    viewpoint_width_factor: float = 1.0,
    max_angle_crosstalk_reduction: float = 0.7875,
) -> tuple:
    """
    Stub: apply a viewpoint-width-controlled compensation derived from
    non-imaging forward model of subpixel emission.
    Returns corrected left, right images.
    """
    # intensity_tables = forward_model_subpixels(viewpoint_width_factor)
    # ct_map = min(IR, IL) / max(IR, IL)   # per-subpixel crosstalk
    # atten = 1.0 - max_angle_crosstalk_reduction * ct_map
    # return left * atten, right * atten
    return left, right  # placeholder
```

This can augment the simple linear matrix already present in `content_pipeline_scaffold.py` when a measured or simulated subpixel emission model is available.

## Next Steps

- Prototype a viewpoint-width / subpixel emission lookup for the pre-correction stage.
- Evaluate DreamStereo-style real-time stereo inpainting as a candidate-view source for 2D video input.
- Add a one-time slanted-lenticular calibration routine that outputs a fixed crosstalk model for content pre-correction.
- Continue isolating all content work to this directory.
