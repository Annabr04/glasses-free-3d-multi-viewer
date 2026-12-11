# Content Research Note — 2026-12-11

**Focus**: Content pipelines for multi-viewer glasses-free 3D — recent advances in 2D-to-3D conversion, crosstalk reduction, per-viewer rendering, and computational pre-correction.

## Research Summary

### 1. Phase-Aware Risk-Constrained Rendering for Eye-Tracked Autostereoscopic Displays (Koike & Yanagida, arXiv Dec 2026)
- **Key takeaway**: Separates predicted optical phase from residual eye-position uncertainty at photon time. Evaluates joint geometric crosstalk and intended-signal failure via finite-subpixel visibility under a conservative Gaussian risk budget. Saturating ramp attenuation of absolute predicted visibility increases minimum residual tolerance by ~0.8 mm and reduces phase-to-phase variation by ~0.6 mm versus hard attenuation (at 5% crosstalk / 5% failure / 0.50 signal floor).
- **Relevance**: Practical robustness for the computational pre-correction / crosstalk stage when eye tracking has latency or residual error. Complements simple linear matrices and semi-physical NNs.
- **Reference**: https://arxiv.org/abs/2612.06718

### 2. Glasses-Free 3D Content Generation Based on Gaussian Splatting and Off-Axis Camera Array (Zheng et al., Journal of the Society for Information Display, March 2026)
- **Key takeaway**: Reconstruct real-world scenes with Gaussian Splatting, then insert a virtual off-axis camera array to render multiview disparity images. These are synthesized into content for lenticular-lens + LCD glasses-free displays. Avoids expensive physical camera arrays and lengthy per-scene modeling.
- **Relevance**: Practical, lower-cost 2D/multi-view-to-3D content pipeline that produces display-ready disparity images. Integrates cleanly after sparse capture and before per-viewer selection / interleaving.
- **Reference**: https://doi.org/10.1002/jsid.70037

### 3. EyeReal: Glasses-free 3D display with ultrawide viewing range using deep learning (Ma et al., Nature, Nov 2025)
- **Key takeaway**: Desktop-scale full-parallax glasses-free 3D (>100° seamless viewing, >50 Hz, 1920×1080) by accurately modeling binocular geometry and using a lightweight CNN to generate optimal layered phase patterns only around tracked eyes. Exploits limited space-bandwidth product dynamically; stacked consumer LCDs + RGB-D tracking; delivers stereo, motion, and focal parallax.
- **Relevance**: Canonical example of computational per-viewer rendering. Content is optimized in real time for specific eye positions rather than dense broadcast views—directly compatible with our multi-viewer eye-position interface.
- **Reference**: https://www.nature.com/articles/s41586-025-09752-y

### 4. ETRI 3D spatial live streaming (ETRI, Siggraph Asia 2026 demonstration, Nov 2026)
- **Key takeaway**: Four-channel video (existing 2D infrastructure) reconstructs up to 50 viewpoints (roadmap to 72 at 8K >30 fps) in real time via AI-based feed-forward methods. No per-scene optimization; layered transmission reduces flicker. Targets glasses-free free-viewpoint service.
- **Relevance**: Real-time multi-view content generation from sparse capture that can feed the per-viewer selection stage. Useful for live or broadcast-style content without full camera arrays.
- **Reference**: ETRI announcement / Siggraph Asia 2026 (Herald Business, Nov 2026)

## Pseudocode Scaffold Note

Incremental extension for risk-aware pre-correction (inspired by Koike & Yanagida), to plug into the existing `precorrect` stage:

```python
def risk_aware_precorrect(
    left: np.ndarray,
    right: np.ndarray,
    residual_sigma_m: float = 0.005,   # residual eye-position std (meters)
    crosstalk_limit: float = 0.05,
    signal_floor: float = 0.50,
) -> tuple:
    """
    Stub: attenuate based on finite-subpixel visibility under residual uncertainty.
    Prefer saturating ramp over hard threshold for better residual tolerance.
    Returns corrected left, right images.
    """
    # phase = optical_phase_from_eyes(...)
    # vis_L, vis_R = finite_subpixel_visibility(phase, residual_sigma_m)
    # atten_L = saturating_ramp(vis_L, risk_budget=(crosstalk_limit, signal_floor))
    # atten_R = saturating_ramp(vis_R, risk_budget=(crosstalk_limit, signal_floor))
    # return left * atten_L, right * atten_R
    return left, right  # placeholder
```

This can replace or augment the simple linear crosstalk compensation in `content_pipeline_scaffold.py`.

## Next Steps

- Prototype risk-aware (ramp) attenuation in the pre-correction stage, conditioned on residual tracking uncertainty.
- Add optional 3DGS reconstruction + virtual off-axis camera array (Zheng-style) as a candidate-view generator.
- Keep per-viewer optimization interface limited to eye coordinates (EyeReal-inspired) so it stays decoupled from tracking and allocation.
- Continue isolating all content work to this directory.
