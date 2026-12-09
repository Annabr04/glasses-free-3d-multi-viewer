# Allocation Research Note — 2026-12-09

**Focus**: View allocation, light-field optimization, interleaving, and multi-viewer light distribution for autostereoscopic / light-field displays. Receives 3D eye positions (with residual uncertainty) from tracking; stays strictly within the allocation boundary. Issues remain quarantined.

## Research Summary (4 useful techniques)

### 1. Phase-Aware Risk-Constrained Rendering for Eye-Tracked Autostereoscopic Displays (arXiv, Dec 2026)
- **Key takeaway**: Separates predicted optical phase (from tracked eye position) from residual uncertainty at photon time. Evaluates joint geometric crosstalk and intended-signal failure via finite-subpixel visibility. Saturating ramp attenuation of absolute predicted visibility (vs hard thresholds) increases minimum feasible residual standard deviation by ~0.8 mm and reduces phase-to-phase variation under 5% crosstalk / 5% failure / 0.50 signal-floor budgets.
- **Relevance**: Allocation can use tracking confidence or residual σ to apply risk-aware soft attenuation or view blending instead of hard view assignment, improving robustness when eye positions are uncertain.
- **Reference**: Koike & Yanagida, arXiv:2612.06718 (2026). https://arxiv.org/abs/2612.06718

### 2. Triangular Periodicity Subpixel Arrangement (TPSA) + Adaptive Light-Field Encoding (ALE) with eye-tracking (Optics Communications, 2025)
- **Key takeaway**: TPSA on OLED matches non-orthogonal subpixels to tilted LLA for better phase symmetry. Static crosstalk ~4.3% (H) / 5.5% (V) over ±22° FOV. 90 fps eye-tracking + dynamic pupil mapping and subpixel luminance allocation extends effective FOV to ~100° while preserving SSIM ~0.90.
- **Relevance**: Software side of allocation can implement dynamic subpixel luminance / view remapping driven by tracked pupil coordinates, reallocating light for wider multi-viewer coverage without hardware redesign.
- **Reference**: OLED-based autostereoscopic display supporting horizontal and vertical parallax, Optics Communications 595, 132364 (2025). DOI related to ScienceDirect.

### 3. Polarization-dependent deflection metasurface + polarization switching for angular-resolution doubling (Optics Express, 2025)
- **Key takeaway**: Time-multiplexed architecture uses polarization-switchable metasurface pixel array so one pixel projects to two adjacent views. Achieves high deflection accuracy (<0.2° error) over 18 views / ~50° FOV; proof-of-concept shows 4 consecutive views from only 2 pixels per LCU.
- **Relevance**: Interleaving / allocation can treat polarization states as an extra multiplexing dimension, effectively doubling angular density by alternating or weighting two deflection states per tracked viewer zone.
- **Reference**: Angular-resolution-improved light field display architecture using polarization dependent deflection metasurface and polarization switching, Opt. Express 33(21), 43837–43856 (2025). DOI: 10.1364/OE.577171.

### 4. Multi-view image generation based on viewpoint illuminance distribution (Acta Optica Sinica, 2026)
- **Key takeaway**: Simulates practical light field from viewpoint illuminance on the viewing plane, then generates multi-view images by minimizing MSE between perceived and target light fields (gradient-based iterative optimization preferred over unstable analytical solution). Directional backlights support denser target positions.
- **Relevance**: Allocation can optimize view weights or synthetic image content according to measured or modeled illuminance at tracked eye locations rather than uniform ray mapping.
- **Reference**: Generation of Multi-View Image for Light Field Displays Based on Viewpoint Illuminance Distribution (Invited), Acta Optica Sinica (2026).

## Code Scaffold / Pseudocode Note

Lightweight risk-aware adjustment that can sit inside `SimpleViewAllocator` (or as an alternate path). Uses a simple residual uncertainty estimate to blend or attenuate neighboring views:

```python
# Pseudocode: risk-aware soft allocation (inspired by phase-aware risk work)
def allocate_risk_aware(self, viewers, residual_sigma_mm=1.0, crosstalk_budget=0.05):
    """
    Soft assignment with ramp-style attenuation based on residual uncertainty.
    residual_sigma_mm: tracking residual std (mm) — larger => more blending.
    """
    assignments = []
    for v in viewers:
        mid = (v.left_eye_3d + v.right_eye_3d) / 2.0
        angle_deg = np.degrees(np.arctan2(mid[0], mid[2])) if mid[2] != 0 else 0.0
        # Base indices as before
        left_idx = int(np.argmin(np.abs(self.view_angles - (angle_deg - 1.5))))
        right_idx = int(np.argmin(np.abs(self.view_angles - (angle_deg + 1.5))))

        # Simple ramp attenuation weight for neighbors (higher sigma => more mix)
        # Normalize sigma to view spacing (~ few degrees)
        mix_factor = np.clip(residual_sigma_mm / 5.0, 0.0, 0.6)  # 0..0.6
        # Could later compute finite-subpixel visibility proxy here

        assignments.append(ViewAssignment(
            viewer_id=v.viewer_id,
            left_view_index=left_idx,
            right_view_index=right_idx,
            interleave_offset=(v.viewer_id % self.interleave_period),
            zone_id=v.viewer_id,
            # Optional future field: soft_weights = [1-mix, mix, ...] for neighbors
        ))
    return assignments
```

Existing scaffold already supports `interleave_offset` and `zone_id`; the above can be added as an optional method that consumes tracking residual/confidence.

## Next Steps (allocation only)

- Prototype residual-aware ramp blending of adjacent views using tracking confidence or estimated σ.
- Experiment with dynamic subpixel luminance remapping driven by pupil coordinates (TPSA/ALE style).
- Explore treating polarization or time-multiplex states as an extra interleave dimension for denser angular allocation.
- Keep all new logic inside the allocation module; no changes outside this boundary.

*No new GitHub issue opened (quarantine maintained).*
