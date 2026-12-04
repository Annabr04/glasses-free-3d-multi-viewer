# Content Research Note — 2026-12-04

**Focus**: Content pipelines for multi-viewer glasses-free 3D — recent advances in 2D-to-3D conversion, crosstalk reduction, per-viewer rendering, and computational pre-correction.

## Research Summary

### 1. Glasses-Free 3D Content Generation Based on Gaussian Splatting and Off-Axis Camera Array (Zheng et al., Journal of the Society for Information Display, March 2026)
- **Key takeaway**: Reconstructs real-world scenes with Gaussian Splatting, then inserts a virtual off-axis camera array to render multiview disparity images. These are synthesized into content for lenticular-lens + LCD glasses-free displays. Avoids expensive physical camera arrays and lengthy per-scene modeling.
- **Relevance**: Practical, lower-cost 2D/multi-view-to-3D content pipeline that produces display-ready disparity images. Integrates cleanly after a monocular or sparse-view capture stage and before per-viewer selection / interleaving.
- **Reference**: https://doi.org/10.1002/jsid.70037

### 2. Semi-physical neural-network-based pre-correction toward achromatic crosstalk-free vector light-field 3D display (Zhou, Liu et al., Advanced Photonics Nexus, 2026)
- **Key takeaway**: Physics-informed + data-driven neural pre-correction adjusts display content to suppress both crosstalk and chromatism. No extra hardware. Prototype results show average crosstalk reduced by 36.37% ± 3.44% and chromatism by 38.68% ± 4.24% across viewpoints.
- **Relevance**: Strong computational pre-correction stage that can sit after view selection / interleaving. Complements measured-crosstalk linear methods and is adaptable via one-time calibration to different optical designs.
- **Reference**: Advanced Photonics Nexus 5(6):066005 (2026)

### 3. EyeReal: Per-viewer real-time light-field optimization with deep learning (Ma et al., Nature, Nov 2025; still foundational)
- **Key takeaway**: Desktop-scale full-parallax glasses-free 3D (>100° seamless viewing, >50 Hz, 1920×1080) by accurately modeling binocular geometry and using a lightweight CNN to generate optimal layered phase patterns only around tracked eyes. Exploits limited space-bandwidth product; stacked consumer LCDs + RGB-D tracking; delivers stereo, motion, and focal parallax.
- **Relevance**: Canonical example of computational per-viewer rendering. Content is optimized in real time for specific eye positions rather than dense broadcast views—directly compatible with our multi-viewer eye-position interface.
- **Reference**: https://www.nature.com/articles/s41586-025-09752-y

### 4. ETRI 3D spatial live streaming (ETRI, Siggraph Asia 2026 demonstration, Nov 2026)
- **Key takeaway**: Four-channel video (existing 2D infrastructure) reconstructs up to 50 viewpoints (roadmap to 72 at 8K >30 fps) in real time via AI-based feed-forward methods. No per-scene optimization; layered transmission reduces flicker. Targets glasses-free free-viewpoint service.
- **Relevance**: Real-time multi-view content generation from sparse capture that can feed the per-viewer selection stage. Useful for live or broadcast-style content without full camera arrays.
- **Reference**: ETRI announcement / Siggraph Asia 2026 (Herald Business, Nov 2026)

## Pseudocode Scaffold Note

Incremental extension for 3DGS-style multi-view generation followed by pre-correction (inspired by Zheng + Zhou):

```python
def generate_precorrected_views(
    source_images: list,          # sparse RGB captures or single image
    gs_model=None,                # optional reconstructed 3DGS
    virtual_baseline: float = 0.065,
    num_views: int = 9,
    precorrect_model=None,        # semi-physical NN or linear matrix
) -> list:
    """
    Stub: 3DGS (or depth) reconstruction → virtual off-axis cameras →
    disparity images → computational pre-correction.
    Returns list of corrected ViewImages ready for per-viewer selection.
    """
    # if gs_model is None:
    #     gs_model = reconstruct_gs(source_images)
    # cameras = make_off_axis_array(virtual_baseline, num_views)
    # views = [render_gs(gs_model, cam) for cam in cameras]
    # if precorrect_model:
    #     views = [precorrect_model(v) for v in views]
    # return views
    return []  # placeholder
```

This can replace or augment the simple warp stage in the existing content pipeline scaffold.

## Next Steps

- Prototype 3DGS or feed-forward multi-view generation (Zheng-style or ETRI-style) as the 2D-to-3D / candidate-view stage.
- Add a pluggable pre-correction module (Zhou semi-physical NN or measured matrix) after view selection.
- Keep per-viewer optimization interface limited to eye coordinates (EyeReal-inspired) so it stays decoupled from tracking and allocation.
- Continue isolating all content work to this directory.
