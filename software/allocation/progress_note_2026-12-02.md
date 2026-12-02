# Allocation Research Note — 2026-12-02

**Focus**: View allocation, light-field optimization, interleaving, and multi-viewer light distribution for autostereoscopic / light-field displays. Receives 3D eye positions from tracking; stays strictly within the allocation boundary. Issues remain quarantined.

## Research Summary (4 useful techniques)

### 1. Subpixel-demultiplexing viewpoint-interleaving encoding (SVE) + full-field dual-plane lens optimization (PhotoniX, 2026)
- **Key takeaway**: SVE pre-encodes light-field images with dual assignment strategies (including odd–even vertical viewpoint interleaving) to produce an aliasing-free high-density subpixel array (effective 1612 SPI horizontal). Combined with FDLO, a 5.5-inch prototype reaches 2.67 lp/mm (H) / 2.99 lp/mm (V) spatial resolution and 1.45 VIPD angular resolution with smooth parallax.
- **Relevance**: Direct software interleaving pattern for allocation. Vertical odd/even interleaving and demultiplexing can be applied on-the-fly from tracked positions to raise effective view density and reduce aliasing without extra panel pixels.
- **Reference**: Zhao et al., PhotoniX 7, 73 (2026). DOI: 10.1186/s43074-026-00292-w (open access).

### 2. Freeform directional backlight for large-screen multi-viewer autostereoscopy (Displays, 2026)
- **Key takeaway**: Continuous freeform backlight eliminates spliced-module aberrations and delivers precise light-field convergence. 27-inch prototype: 44° FOV, full native resolution, average crosstalk 7.1% (single-viewer margin) / <8.8% (three-viewer). Eye-tracking enables simultaneous high-fidelity viewing for multiple users.
- **Relevance**: Hardware-assisted multi-viewer light distribution. Allocation can map tracked eye pairs to independent directional zones produced by the freeform module, assigning stereo pairs only where light is steered.
- **Reference**: Li et al., Displays 95, 103581 (2026). DOI: 10.1016/j.displa.2026.103581.

### 3. Adjustable viewpoint allocation via forward + backward ray tracing (Optics Letters, 2024)
- **Key takeaway**: Synthetic image computed by backward ray tracing from viewing distance and viewpoint interval; forward tracing then corrects actual-vs-ideal viewpoint positions. Suppresses crosstalk, removes adjacent-zone artifacts, expands usable viewing angle, and allows variable information density across views.
- **Relevance**: Core allocation algorithm. Can reallocate view indices and density dynamically from tracked 3D positions, improving angular coverage and crosstalk control for super multi-view systems.
- **Reference**: Li, Ma, Sun, Liu, Opt. Lett. 49(21), 6133–6136 (2024). DOI: 10.1364/OL.537865.

### 4. Gaze-aware inverse light-field mapping (Journal of Russian Laser Research, 2026)
- **Key takeaway**: Decouples real-time gaze tracking (depth-camera + DNN for 3D eye coordinates) from inverse mapping of elemental images. Parallel threads eliminate pixel holes at depth discontinuities; speedup 1.15–1.20× when scene resolution doubles.
- **Relevance**: Efficient allocation of computational effort to only the rays needed by tracked eyes. Inverse mapping can generate per-viewer elemental content directly from gaze, reducing full light-field synthesis cost.
- **Reference**: Su et al., J. Russ. Laser Res. 47, 250–263 (2026). DOI: 10.1007/s10946-026-10297-2.

## Code Scaffold / Pseudocode Note

Minimal extension illustrating ray-tracing-inspired adjustable allocation (inspired by technique 3) plus simple SVE-style interleaving (technique 1):

```python
# Pseudocode addition / refinement inside SimpleViewAllocator
def allocate_with_raytrace_adjustment(self, viewers, viewing_distance=0.65):
    """
    Backward-style ideal assignment followed by a simple forward correction.
    """
    assignments = []
    for v in viewers:
        mid = (v.left_eye_3d + v.right_eye_3d) / 2.0
        # Ideal angle from midpoint (backward ray idea)
        ideal_angle = np.degrees(np.arctan2(mid[0], viewing_distance))
        base_idx = int(np.argmin(np.abs(self.view_angles - ideal_angle)))

        # Simple forward correction: expand or contract spacing based on distance
        scale = 0.65 / max(viewing_distance, 0.3)
        left_idx = max(0, base_idx - int(1.5 * scale))
        right_idx = min(self.num_views - 1, base_idx + int(1.5 * scale))

        # SVE-inspired vertical interleave offset
        offset = v.viewer_id % 2

        assignments.append(ViewAssignment(
            viewer_id=v.viewer_id,
            left_view_index=left_idx,
            right_view_index=right_idx,
            interleave_offset=offset,
            zone_id=int((ideal_angle + 30) // 8),  # coarse multi-viewer zone
        ))
    return assignments
```

Existing scaffold already carries `interleave_offset` and `zone_id`; the above can be dropped in as an alternate `allocate` path for testing ray-trace-style density adjustment and odd/even interleaving.

## Next Steps (allocation only)

- Prototype SVE odd–even vertical interleaving matrix generation from tracked eye angles.
- Add a lightweight crosstalk cost into the ray-trace adjustment loop.
- Map freeform-backlight zone IDs to allocation decisions when directional hardware is available.
- Keep all new logic inside the allocation module; no changes outside this boundary.

*No new GitHub issue opened (quarantine maintained).*
