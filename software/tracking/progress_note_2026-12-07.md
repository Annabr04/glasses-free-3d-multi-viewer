# Tracking Research Note — 2026-12-07

**Focus**: Multi-person face/eye tracking, pose estimation, short-horizon prediction, and sensor fusion relevant to multi-viewer autostereoscopic (glasses-free 3D) displays.

This note stays strictly inside the Tracking Warden boundary. It supplies 3D eye positions (and predicted positions with uncertainty) to the allocation and content layers.

## Research Summary (2–4 useful advances)

### 1. High-Resolution Multi-Person Naked-Eye 3D via Eye Tracking + Spatiotemporal Multiplexing (Yuan et al., SID 2025)
- **Key takeaways**: Combines dynamic collimated backlight (with optical waveguide and beam splitting for time-division multiplexing), multi-person eye tracking, and a mapping algorithm on a high-refresh-rate LCD. Achieves higher spatial resolution for multi-viewer 3D by directing light only to tracked eye positions rather than dense static viewpoints. Smooth motion parallax is maintained via the tracking + mapping pipeline.
- **Relevance**: Directly targets multi-person autostereoscopic systems. Demonstrates that accurate multi-eye tracking enables resolution gains through spatiotemporal multiplexing instead of pure spatial light-field density. Tracking unit is a modular component (FPGA/PC) that feeds position data to the backlight and drive scheme.
- **Reference**: Yuan et al., *High-Resolution Multi-Person Viewing Naked-Eye 3D Display System Based on Eye Tracking and Spatiotemporal Multiplexing Technology*, SID Symposium Digest 56(1):1821–1823 (2025). DOI: 10.1002/sdtp.18564

### 2. Phase-Aware Risk-Constrained Rendering for Eye-Tracked Autostereoscopic Displays (Koike & Yanagida, arXiv 2025)
- **Key takeaways**: Separates predicted optical phase from residual eye-position uncertainty. Evaluates joint geometric crosstalk and intended-signal failure under a conservative Gaussian risk budget (e.g., 5% crosstalk limit, 5% failure budget). Saturating ramp attenuation of absolute visibility improves the feasible residual standard deviation by ~0.8 mm compared with hard attenuation while reducing range of maxima. Provides design guidance for safe rendering under tracking noise.
- **Relevance**: Practical for the prediction stage. Short-horizon predictors (Kalman or constant-velocity) should output not only mean position but also uncertainty; the rendering/allocation layer can then apply risk-aware attenuation to stay within crosstalk budgets. Complements the existing scaffold’s prediction horizon.
- **Reference**: Koike & Yanagida, *Phase-Aware Risk-Constrained Rendering for Eye-Tracked Autostereoscopic Displays*, arXiv:2612.06718 (2025).

### 3. Eye-Tracked 2-User Glasses-Free 3D Display (Xu et al., SID 2025)
- **Key takeaways**: Hardware consists of an eye tracker, LCD panel, and lenticular screen. Directs a single stereoscopic image pair to the eyes of two viewers who retain good freedom of movement. Emphasizes simplest hardware while supporting currently available content; the multi-user eye tracker is a core developed component.
- **Relevance**: Confirms feasibility of dual-viewer eye tracking for lenticular autostereoscopic displays. Provides a concrete target (2 users with motion freedom) that the multi-person tracker should meet before scaling further. Useful calibration and freedom-of-movement metrics for evaluation.
- **Reference**: Xu et al., *P-5.20: Eye-tracked 2-user Glasses-free 3D Display*, SID Symposium Digest 56(S1):1102–1106 (2025). DOI: 10.1002/sdtp.19009

### 4. Real-Time Multi-View Multi-Person Markerless Motion Capture Review (ACM Computing Surveys 2025)
- **Key takeaways**: Surveys 2020–2024 systems. Neural pose estimators now routinely achieve ≥25 FPS multi-person multi-view with low latency. Key metrics: pose accuracy (MPJPE), end-to-end latency, and computational efficiency. Scalability is dominated by architectural choices (top-down vs. bottom-up, epipolar geometry, re-ID). Multi-view fusion reduces occlusion errors; typical 3D positioning errors reported in related markerless multi-user head trackers are <18 mm.
- **Relevance**: Guides selection of the detection backbone for head/eye tracking. Multi-view RGB or RGB-D fusion is mature enough for stable 3D eye positions around a large display. Prefer lightweight detectors (YOLO-style or MediaPipe) + multi-view triangulation / Kalman over heavy mesh recovery when only eye centers are required.
- **Reference**: Comprehensive review, *A Comprehensive Review of Real-Time Multi-View Multi-Person Markerless Motion Capture*, ACM Computing Surveys 58(3) (2025). DOI: 10.1145/3757733

## Code Scaffold / Pseudocode Note

The existing `multi_viewer_tracker_scaffold.py` already performs multi-face detection (MediaPipe), nearest-neighbor association, and constant-velocity prediction. A useful incremental addition is uncertainty-aware prediction (inspired by the risk-constrained rendering work) and optional multi-view fusion notes.

**Uncertainty-aware short-horizon prediction sketch (Python):**
```python
import numpy as np

def predict_with_uncertainty(current_pos, vel, dt_ms=50.0, process_noise=0.002):
    """Constant-velocity prediction + simple uncertainty growth.
    Returns predicted position and residual std (meters).
    """
    dt = dt_ms / 1000.0
    predicted = current_pos + vel * dt
    # Uncertainty grows with time and process noise (placeholder; replace with Kalman covariance)
    residual_std = np.sqrt(process_noise * dt) + 0.005  # ~5 mm base + growth
    return predicted, residual_std

# Usage inside tracker:
# pred_pos, unc = predict_with_uncertainty(pos3d, vel)
# viewer.predicted_position_3d = pred_pos
# viewer.uncertainty = unc  # pass to allocation for risk-aware view generation
```

For multi-view: triangulate corresponding eye detections across calibrated cameras before association; fuse with a simple average or Kalman update.

## Next Steps (tracking only)

- Add residual-std output to the existing predictor and document the interface for the allocation layer.
- Prototype dual-camera (or RGB-D) fusion for 3D eye centers and measure positioning error against a ground-truth setup.
- Evaluate multi-person tracking accuracy and FPS for 2–4 simultaneous viewers using the current scaffold + lightweight YOLO alternative.
- Keep all changes inside `software/tracking/`.

No changes outside the tracking component.
