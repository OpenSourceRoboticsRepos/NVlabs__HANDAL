# CLAUDE.md

## What this is

HANDAL (Guo, Wen, Yuan, Tremblay, Tyree, Smith, Birchfield, "HANDAL: A Dataset of Real-World Manipulable Object
Categories with Pose Annotations, Affordances, and Reconstructions", IROS 2023): a category-level object pose /
affordance dataset (212 objects, 17 categories, 2.2k videos, 308k annotated frames, BOP format, CC BY-NC-SA 4.0)
plus the **HANDAL toolkit**, the semi-automatic pipeline that annotates a static scene from a single phone video:
sharpest-frame selection, COLMAP camera poses, Instant-NGP reconstructions of the scene and of the masked object,
marching-cubes mesh, NeRF depth, textured mesh, interactive canonical pose / scale / alignment to a reference scan,
and final BOP annotations (poses, cameras, full and visible masks). Code under the NVIDIA Source Code License
(`LICENSE.txt`).

## Layout

- `run.sh` - the whole pipeline for one scene directory (`bash run.sh <scene> [--interactive]`); every stage is
  skipped when its outputs exist. Logs to `<scene>/logs/`.
- `config/default_config.sh` - `CONFIG_*` defaults (frame count 125, NGP steps 5000, `CONFIG_NGP_PATH`, mask dir
  `input_masks`, visibility tolerance 25 mm, reference flags); a scene's `config.sh` overrides them.
- `scripts/`
  - `extract_sharpest_frames.py` (decord; keeps the sharpest frame, variance of Laplacian, per window of
    `ceil(n_video / max_frames)` frames), `edit_transforms_file.py` (NeRF `transforms.json` edits),
    `mask_images.py` (RGBA masked images + standardized masks),
  - `export_depth.py` (Instant-NGP python bindings), `clean_mesh.py`, `o3d_mesh_pipeline.py` (Open3D texturing),
  - `manual_align.py`, `manual_scale.py` (Open3D GUI, interactive), `apply_canonical_pose_and_scale.py`,
  - `generate_gt_bop.py` (scene_gt / scene_camera from COLMAP transforms), `generate_bop_masks.py` (adapted from
    bop_toolkit `calc_gt_masks.py`; vispy EGL renderer), `utils.sh` (logging helpers).
- `example/README.md` - the three example scenes (drill reference + two scenes) are on the authors' Google Drive.
- External: Instant-NGP (`$CONFIG_NGP_PATH`, for `scripts/colmap2nerf.py` and `scripts/run.py`), COLMAP, a video
  segmenter (Cutie/XMem) for `input_masks/`.

## Build / run (upstream)

```bash
pip install -r requirements.txt          # Python >= 3.10; bop_toolkit from git
# build Instant-NGP + python bindings into submodules/instant-ngp (CUDA GPU required)
bash run.sh example/drill_reference                 # automatic part
bash run.sh example/drill_reference --interactive   # canonical pose / scale GUI
```

## Docker (replication)

- `Dockerfile` (`ubuntu:22.04`, CPU only, no CUDA): Ubuntu COLMAP 3.7, Python deps pinned to early 2024
  (`numpy<2`, open3d 0.18, decord 0.6, opencv-headless 4.9), bop_toolkit pinned at `2fe516b` installed `--no-deps`
  with PyOpenGL 3.1.7 + vispy 0.14 (EGL surfaceless, Mesa llvmpipe), instant-ngp's `colmap2nerf.py` pinned at
  `cc74914` in `/opt/ngp_scripts`. Repo copied to `/opt/handal`. Non-root user `handal`.
- `docker/colmap_cpu.sh` -> `/usr/local/bin/colmap`: adds `--SiftExtraction.use_gpu 0` / `--SiftMatching.use_gpu 0`
  and 3 threads (Ubuntu's COLMAP has no CUDA and its OpenGL SiftGPU needs a display).
- `docker/demo/run_demo.sh` (default CMD): stages from `DEMO_STAGES` (default `table2 masks frontend`), outputs in
  `$HANDAL_OUT` (default a temp dir), final line `[demo] RESULT: PASS|FAIL (...)`.
  - `table2_stats.py` - reads only the ZIP central directories of the 17 `*_with_depth.zip` archives
    (`remote_zip.py`, HTTP range requests) and recounts instances / videos (train+test+dynamic) / rgb frames
    against Table II.
  - `mask_check.py` - fetches two released test scenes (whisks `test/032007`, power drills `test/001002`: scene
    JSONs, `depth_nerf/`, `mask/`, `mask_visib/`, model), runs the unmodified `scripts/generate_bop_masks.py` on
    the released poses / NeRF depth / mesh and reports IoU with the released masks. Writes a copy of
    `scene_camera.json` with the `resolution` key the script expects (the release stores `width`/`height`).
  - `frontend.sh` + `frontend_summary.py` - the non-neural stages of `run.sh` on `drill_reference`: frame
    selection, COLMAP via `colmap2nerf.py` (sequential matcher), run.sh's 90 % registration check, masking,
    `generate_gt_bop.py`. Stops before the Instant-NGP training stages.

```bash
docker build -t osrr/nvlabs__handal:demo .
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void osrr/nvlabs__handal:demo
docker run --rm --cpus=3 -e NVIDIA_VISIBLE_DEVICES=void -v <out>:/data -e HANDAL_OUT=/data \
    -e DEMO_STAGES=masks osrr/nvlabs__handal:demo
```

Not covered: Instant-NGP reconstruction / depth / mesh export (per-scene neural field training, needs a CUDA
build), Open3D texturing on NeRF outputs, and the interactive GUI steps (canonical pose, scale, alignment).
