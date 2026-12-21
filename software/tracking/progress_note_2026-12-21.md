# Tracking Research Note — 2026-12-21

**Focus**: Multi-person face/eye tracking, pose estimation, short-horizon prediction, and sensor fusion relevant to multi-viewer autostereoscopic (glasses-free 3D) displays.

This note stays strictly inside the Tracking Warden boundary. It supplies 3D eye (and head) positions, predicted positions, and residual uncertainty to the allocation and content layers.

## Research Summary (4 useful advances)

### 1. High-Resolution Multi-Person Viewing Naked-Eye 3D Display via Eye Tracking + Spatiotemporal Multiplexing (SID 2025, TCL)
- **Key takeaways**: Combines multi-person eye tracking with dynamic collimation backlight, beam splitting, optical waveguide, and time-division multiplexing on a high-refresh-rate LCD. Tracking algorithm + mapping algorithm enable smooth 3D motion parallax for multiple viewers. Spatiotemporal multiplexing greatly improves spatial resolution by presenting viewpoint groups sequentially (e.g., high-Hz LCD refreshed N times per frame for N viewers, synchronized directional backlight).
- **Relevance**: Directly targets multi-viewer glasses-free 3D. Tracking must deliver accurate, low-latency eye positions for each viewer so the mapping and backlight direction can be updated per field. Emphasizes that tracking accuracy and association across frames are critical for seamless parallax without crosstalk when viewers move independently.
- **Reference**: Yuan et al., *High-Resolution Multi-Person Viewing Naked-Eye 3D Display System Based on Eye Tracking and Spatiotemporal Multiplexing Technology*, SID Symposium Digest 56(1), 1821–1823 (2025). DOI: 10.1002/sdtp.18564

### 2. Eye-Tracked 2-User Glasses-Free 3D Display (SID 2025, SUSTech)
- **Key takeaways**: System under development that provides glasses-free 3D to two users with good freedom of movement. Uses eye-position tracking to direct a single stereoscopic image pair to the two viewers’ eyes. Hardware is minimal: eye tracker + LCD panel + lenticular screen. Goal is multi-user 3D with simplest hardware and currently available content.
- **Relevance**: Practical proof-of-concept for dual-viewer tracking-driven view steering on a lenticular setup. Confirms that precise real-time eye localization (not full gaze) is sufficient to expand the effective viewing zone for a small number of viewers. Our multi-viewer tracker can feed this style of mapping layer.
- **Reference**: Xu, Surman, Sun et al., *Eye-tracked 2-user Glasses-free 3D Display*, SID Symposium Digest 56(S1), 1102–1106 (2025). DOI: 10.1002/sdtp.19009

### 3. Comprehensive Review of Real-Time Multi-View Multi-Person Markerless Motion Capture (ACM Computing Surveys, 2025)
- **Key takeaways**: Surveys real-time multi-view multi-person markerless systems (2020–2024). Neural network pose estimation enables ≥25 FPS with acceptable latency. Evaluates accuracy, end-to-end latency, and computational efficiency; architectural choices affect scalability with number of cameras and people. Challenges remain in simultaneous optimization of all three metrics.
- **Relevance**: For multi-viewer scenes, multi-camera RGB pipelines with modern bottom-up or top-down pose estimators can supply robust head/eye centers even under partial occlusion. Prefer lightweight association (re-ID or geometric) over full mesh recovery when only 3D eye positions are required. Useful baseline for scaling beyond single-camera MediaPipe.
- **Reference**: ACM Computing Surveys, Vol. 58, Issue 3, Article 75 (2025). DOI: 10.1145/3757733

### 4. Multi-User Gaze-Tracking for Personalized Rendering from a 3D Display (US Patent Application 2025)
- **Key takeaways**: Methods acquire face and eye-region images of multiple viewers, analyze for 3D eye positions, eye state, gaze angles, and point-of-regard. Compute per-viewer image projections for a single 3D display. Uses deep learning for face detection/identification and subsequent eye localization from head pose (6DOF) + eye data.
- **Relevance**: Reinforces the tracking-to-rendering interface: output stable viewer IDs, 3D eye positions, and optional gaze for personalized light-field or view generation. Suggests combining face detection with per-face eye/pose refinement, which aligns with running MediaPipe Face Mesh on detected ROIs.
- **Reference**: US Patent Application 20250337873 (published ~Oct 2025), Multi-User Gaze-Tracking for Personalized Rendering from a 3D Display.

## Code Scaffold / Pseudocode Note

The existing `multi_viewer_tracker_scaffold.py` already supports multi-face MediaPipe Face Mesh, nearest-neighbor association, and constant-velocity prediction. A useful incremental addition for the spatiotemporal / multi-user mapping style is explicit per-viewer field timing and simple occlusion handling via confidence.

**Extended prediction + confidence sketch (Python):**
```python
import numpy as np

def predict_for_field(current_pos: np.ndarray,
                      vel: np.ndarray,
                      field_index: int,
                      fields_per_frame: int = 2,
                      frame_period_ms: float = 16.7) -> np.ndarray:
    """Predict eye position for a specific temporal field (e.g., TDM for multi-user)."""
    dt = (field_index + 0.5) * frame_period_ms / 1000.0 / fields_per_frame
    return current_pos + vel * dt

# Inside tracker after association:
# for field in range(fields_per_frame):
#     pred = predict_for_field(position_3d, vel, field)
#     # hand predicted eye positions + viewer_id to allocation/mapping layer
```

**Association robustness note:**
- Prefer geometric nearest-neighbor (as in scaffold) or lightweight re-ID features for stable IDs when viewers cross.
- Drop low-confidence detections or inflate residual uncertainty when face size is small or landmarks are incomplete (partial occlusion).
- For dual-camera setups, triangulate matched eye centers after extrinsic calibration to obtain metric 3D positions.

## Next Steps (tracking only)

- Prototype multi-viewer eye-center extraction with MediaPipe (max_num_faces) and measure latency/association stability for 2–4 viewers on a single RGB camera.
- Add optional field-index prediction output to support spatiotemporal multiplexing experiments.
- Evaluate simple multi-camera triangulation sketch against single-camera depth approximation.
- Keep all changes inside `software/tracking/`.

No changes outside the tracking component.
