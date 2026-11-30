# Tracking Research Note — 2026-11-30

**Focus**: Multi-person face/eye tracking, pose estimation, short-horizon prediction, and sensor fusion relevant to multi-viewer autostereoscopic (glasses-free 3D) displays.

This note stays strictly inside the Tracking Warden boundary. It supplies 3D eye positions (and predicted positions) to the allocation and content layers.

## Research Summary (2–4 useful advances)

### 1. IGM-MELv2 — Infrared-guided multi-user eye localization on embedded ARM (Zhu et al., IEEE TCSVT 2024)
- **Key takeaways**: System-level design that decomposes multi-user eye localization into thermal-infrared (TIR) face detection followed by face-region-based visible-light eye localization. Uses lightweight YOLO-Fastest variants (Yolo-Fastest-TF ~21 MFLOPs, Yolo-Fastest-VE ~37 MFLOPs). Runs at 44.86 FPS on Raspberry Pi 4B; locates 97.4% of eyes on the RGBT-MLEL test set. Robust to ambient light and pseudo-faces via thermal guidance. Collected dedicated RGB-thermal multi-user low-resolution dataset.
- **Relevance**: Excellent candidate for practical multi-viewer tracking on constrained hardware co-located with the display. Thermal guidance reduces search space and improves robustness, which is valuable when several viewers move in front of a large panel. Easy to pair with a simple 3D position estimator (stereo or RGB-D).
- **Reference**: Zhu et al., *IGM-MELv2: Infrared Guiding Modal Multiuser Eye Localization System on ARM CPU for Autostereoscopic Displays*, IEEE Trans. Circuits Syst. Video Technol. 34(9):8135–8147 (2024). DOI: 10.1109/TCSVT.2024.3387458

### 2. EyeReal — Real-time binocular eye tracking for dynamic light-field optimization (Ma et al., Nature 2025)
- **Key takeaways**: Desktop-scale full-parallax glasses-free 3D with seamless viewing beyond 100° at >50 Hz / 1080p on stacked ordinary LCDs. An RGB-D camera tracks pupils/eyes in real time; a lightweight fully-convolutional network with ocular geometric encoding generates optimal layered phase patterns only around the current binocular positions, exploiting the limited space-bandwidth product. Supports stereo, motion, and focal parallax.
- **Relevance**: Reinforces that low-latency, accurate 3D eye (pupil) positions are the critical control signal for computational light-field delivery. For multi-viewer extension, the same tracking interface can feed per-viewer regions of interest into allocation. Demonstrates that consumer RGB-D is sufficient when paired with predictive compensation.
- **Reference**: Ma et al., *Glasses-free 3D display with ultrawide viewing range using deep learning*, Nature 648:76–83 (2025). DOI: 10.1038/s41586-025-09752-y. Code: https://github.com/WeijieMax/EyeReal

### 3. Multi-view Gaze Target Estimation (Miao et al., ICCV 2025)
- **Key takeaways**: First multi-view model for gaze-target estimation. Processes pairs of calibrated camera views with a Head Information Aggregation (HIA) module, Uncertainty-based Gaze Selection (UGS), and Epipolar-based Scene Attention (ESA). Significantly outperforms single-view baselines, especially under occlusion or when one view has a clear face. Can estimate the gaze target in one view using only the person image from another view. Introduces the MVGT dataset (13k+ images, 28 subjects, 6 cameras, laser-pointer annotations).
- **Relevance**: Multi-camera sensor fusion improves robustness for multi-person scenes around a large display (partial occlusions, extreme angles). Useful architectural pattern when fusing several RGB or RGB-D cameras for stable 3D eye/head positions. Code and data available.
- **Reference**: Miao et al., *Multi-view Gaze Target Estimation*, ICCV 2025. arXiv:2508.05857. Project: https://www3.cs.stonybrook.edu/~cvl/multiview_gte.html. Code: https://github.com/cvlab-stonybrook/multi-view-gte

### 4. Hybrid classical + neural prediction for latency compensation (building on prior hybrid trackers)
- **Key takeaways**: Recent systems (including the hybrid neural detection + optical flow + Kalman pipelines surveyed earlier) show that pure neural detectors alone often exceed motion-to-photon budgets. Adding constant-velocity or Kalman prediction (20–50 ms horizon) plus simple multi-modal fusion (RGB + thermal or RGB-D) keeps end-to-end latency low while preserving accuracy. Multi-view markerless motion-capture surveys confirm that neural pose estimators now routinely exceed 25 FPS multi-person, but architectural choices (top-down vs. bottom-up) dominate scalability.
- **Relevance**: Directly actionable for the existing scaffold: keep MediaPipe / YOLO detection, add per-track Kalman filtering, and optionally fuse a second modality for depth or robustness. Prediction compensates display and allocation latency without requiring heavier models.

## Code Scaffold / Pseudocode Note

The existing `multi_viewer_tracker_scaffold.py` already supports multi-face detection, simple nearest-neighbor association, and constant-velocity prediction. A useful incremental addition is infrared-guided candidate selection (inspired by IGM-MELv2) or a per-track Kalman filter (as sketched in the 2026-11-16 note).

**Lightweight infrared-guided face ROI sketch (Python pseudocode):**
```python
# Assume thermal_frame and rgb_frame are aligned (or stereo-calibrated)
def guided_detect(thermal_frame, rgb_frame, thermal_detector, eye_localizer):
    # Stage 1: fast thermal face detection (lightweight YOLO-style)
    thermal_faces = thermal_detector(thermal_frame)  # list of bboxes
    viewers = []
    for t_bbox in thermal_faces:
        # Map thermal bbox to RGB region (homography or calibrated projection)
        rgb_roi = map_thermal_to_rgb(t_bbox)
        # Stage 2: precise eye localization only inside the guided ROI
        eyes = eye_localizer(rgb_frame, rgb_roi)  # returns left/right centers + confidence
        if eyes:
            # Convert to 3D (placeholder: monocular or stereo triangulation)
            pos3d = estimate_3d(eyes, depth=None)
            viewers.append({"eyes": eyes, "pos3d": pos3d})
    return viewers
```

Integrate the returned 3D positions into the existing association / prediction loop. For production, replace the placeholder depth with RGB-D or multi-view triangulation.

## Next Steps (tracking only)

- Prototype thermal-guided ROI cropping on top of the existing MediaPipe scaffold and measure multi-person FPS vs. accuracy.
- Add a per-ID Kalman filter (constant-velocity) for 20–50 ms prediction and evaluate latency compensation.
- Explore multi-view fusion (e.g., two RGB cameras or RGB + thermal) for more stable 3D eye positions.
- Keep all changes inside `software/tracking/`.

No changes outside the tracking component.
