# Tracking Research Note — 2026-12-14

**Focus**: Multi-person face/eye tracking, pose estimation, short-horizon prediction, and sensor fusion relevant to multi-viewer autostereoscopic (glasses-free 3D) displays.

This note stays strictly inside the Tracking Warden boundary. It supplies 3D eye (and head) positions, predicted positions, and residual uncertainty to the allocation and content layers.

## Research Summary (3 useful advances)

### 1. EyeReal: Glasses-Free 3D Display with Ultrawide Viewing Range via Deep Learning + Tracking (Nature, Nov 2025)
- **Key takeaways**: Realizes desktop-scale full-parallax autostereoscopic display (>100° seamless viewing, >50 Hz, 1920×1080) by dynamically concentrating the limited space-bandwidth product around the viewer’s eyes. Uses an RGB-D camera (e.g., Kinect V2) for real-time binocular pose / pupil position. Ocular geometric encoding converts 6D poses into normalized projections; a lightweight FCN generates multilayer LCD phase patterns in real time. Tracking primarily guides directional light-field delivery rather than driving virtual-content synthesis that is hypersensitive to noise. Full parallax (stereo + motion + focal) is achieved without specialized optics.
- **Relevance**: Demonstrates that reliable multi-person (or primary-viewer) 3D eye/head tracking enables large-area, wide-angle glasses-free 3D by allocating optical resources only where eyes are. The separation of tracking-guided delivery from content generation is useful for our multi-viewer allocation layer. Suggests RGB-D as a practical sensor for 3D eye centers in the 0.5–4 m range.
- **Reference**: Ma et al., *Glasses-free 3D display with ultrawide viewing range using deep learning*, Nature 648, 76–83 (2025). DOI: 10.1038/s41586-025-09752-y

### 2. Phase-Aware Risk-Constrained Rendering for Eye-Tracked Autostereoscopic Displays (arXiv, Dec 2025 / early 2026)
- **Key takeaways**: Explicitly separates predicted optical phase from residual eye-position uncertainty at photon time. Evaluates joint crosstalk + intended-signal failure under a conservative Gaussian risk budget (example: 5 % crosstalk, 5 % failure, 0.50 signal floor). Saturating ramp attenuation of absolute predicted visibility increases feasible residual standard deviation by ~0.8 mm vs. hard attenuation and reduces phase-to-phase variation. Finite-subpixel visibility is used for quantitative assessment.
- **Relevance**: Directly informs the prediction interface. Our short-horizon predictor should emit both mean 3D eye position and residual uncertainty (std). The allocation/rendering layer can then apply risk-aware attenuation to stay inside crosstalk budgets when tracking noise or latency is present. Complements constant-velocity or Kalman prediction already sketched in the scaffold.
- **Reference**: Koike & Yanagida, *Phase-Aware Risk-Constrained Rendering for Eye-Tracked Autostereoscopic Displays*, arXiv:2612.06718 (2025/2026).

### 3. Multi-View Real-Time 3D Human Pose Estimation for Occlusion Handling (Machine Vision and Applications, Feb 2026)
- **Key takeaways**: Multi-view 3D pose pipeline with attention mechanisms and optional 2D trackers. Fiducial markers periodically fused with IMU for accurate head orientation. Intermediate layer associates 3D poses across views; attention focuses on relevant features, reducing 3D joint error under solid-object or multi-person occlusions. Real-time projection of skeletal poses onto AR glasses.
- **Relevance**: For multi-viewer scenes around a large display, multi-camera RGB (or RGB-D) fusion plus simple attention/association improves robustness when viewers occlude one another. Head-orientation fusion (IMU or face-pose) can refine eye-center estimates. Lightweight multi-view triangulation + association is preferable to heavy mesh recovery when only eye positions are required.
- **Reference**: *Overcoming occlusions in AR, via multi-view, real-time 3D human pose estimation*, Machine Vision and Applications 37, Article 31 (2026). DOI: 10.1007/s00138-025-01783-9

### 4. Recent Progress on Eye-Tracking and Gaze Estimation for AR/VR (Electronics review, Aug 2025)
- **Key takeaways**: Summarizes impacts of head posture, illumination, occlusion, blur, and inter-subject variability. Highlights multi-feature fusion (face + eye, group convolution + attention), event-based (DVS) calibration-free systems, and prospects for unsupervised / self-supervised / meta-learning to reduce per-user calibration.
- **Relevance**: Practical guidance for our face/eye detector under real viewing conditions (lighting changes, partial occlusion, head motion). Suggests attention-based fusion and calibration-light methods that can be layered on top of MediaPipe or YOLO backbones already used in the scaffold.
- **Reference**: Review in *Electronics* 14(17), 3352 (2025). DOI: 10.3390/electronics14173352

## Code Scaffold / Pseudocode Note

The existing `multi_viewer_tracker_scaffold.py` already performs multi-face detection (MediaPipe Face Mesh), nearest-neighbor association, and constant-velocity prediction. A useful incremental addition (aligned with the phase-aware risk work) is residual-uncertainty output.

**Uncertainty-aware short-horizon prediction (Python sketch):**
```python
import numpy as np

def predict_with_uncertainty(current_pos: np.ndarray,
                             vel: np.ndarray,
                             dt_ms: float = 50.0,
                             process_noise: float = 0.002,
                             base_std: float = 0.005) -> tuple:
    """Constant-velocity prediction + simple uncertainty growth.
    Returns (predicted_position, residual_std) in meters.
    Replace process_noise / base_std with Kalman covariance in production.
    """
    dt = dt_ms / 1000.0
    predicted = current_pos + vel * dt
    residual_std = np.sqrt(process_noise * dt) + base_std  # ~5 mm base + growth
    return predicted, residual_std

# Inside tracker after association:
# pred_pos, unc = predict_with_uncertainty(position_3d, vel)
# viewer.predicted_position_3d = pred_pos
# viewer.uncertainty = unc   # hand to allocation for risk-aware view generation
```

**Multi-view fusion note (pseudocode):**
- Calibrate two or more RGB(-D) cameras to a common display coordinate frame.
- Detect eye centers (or face landmarks) independently per view.
- Triangulate matched detections (or average RGB-D depths after extrinsic transform).
- Fuse with a lightweight Kalman update that also carries covariance for the residual-std interface.

## Next Steps (tracking only)

- Add residual-std (or covariance) field to `ViewerState` and the predictor in the scaffold; document the interface expected by the allocation layer.
- Prototype RGB-D (or dual RGB) 3D eye-center estimation and measure positioning error / FPS for 2–4 viewers.
- Evaluate occlusion robustness with the multi-view association sketch against a simple single-camera baseline.
- Keep all changes inside `software/tracking/`.

No changes outside the tracking component.
