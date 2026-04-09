# The Journey

An interactive visual experience built around 86,352 Midjourney generations (84,143 images + 2,209 video clips) spanning April 2023 to March 2026. Available as a desktop application (Windows) and a standalone VR package (Meta Quest 3).

## Environments

- **The Room** -- Thousands of image tiles drifting across an infinity room. Music and voice reactive. 6DOF movement.
- **The Spectrum** -- Two personal video pieces watched from inside a 1930s train cabin, interpolated to 120fps, sorted by luminance.
- **The Cellar** -- 150 curated images across three connected spaces. Walk through, approach, inspect.
- **The Data** -- Every number, every pattern, every decision surfaced as an editorial data piece. Not a dashboard.

Desktop includes all four. VR includes The Room, The Spectrum, and The Cellar.

## Architecture

```
Desktop:  React 18 · TypeScript · Vite · Three.js · D3.js · Framer Motion · Tauri v2
VR:       Godot 4.6 · OpenXR · godot-xr-tools · OGV Theora · Quest 3 standalone APK
Pipeline: Python · CSD ViT-L · KMeans · UMAP · FFmpeg
```

## Pipeline

| Step | Script | Output |
|------|--------|--------|
| Extract | `mj_extractor.py` | `MJ Gallery/` (year/month structure) + `MJ Flat/` (flat, timestamp-named) |
| Metadata | `mj_descriptions.py` | `mj_image_prompts.json` + `.md` |
| Statistics | `mj_stats.py` | `mj_stats.json` + `mj_report.html` |
| Embed | `mj_clip.py` | `embeddings.npy` + `filenames.json` + `clusters.json` + `umap.json` |
| Label | `mj_label_clusters.py` | `cluster_labels.json` |
| Vocab | `mj_build_vocab.py` | `vocab.json` |
| LoRA sort | `mj_lora_sort.py` | `MJ LoRA/cluster_XXX_Label/` |
| Video meta | `mj_video_meta.py` | `mj_video_prompts.json` + `.md` |
| Video embed | `mj_clip_video.py` | `embeddings_video/` |
| FFmpeg (chrono) | `mj_ffmpeg_flat.py` | Sequential render script + frame map |
| FFmpeg (luminance) | `mj_ffmpeg_spectrum.py` | Luminance-sorted render script + frame map |

All scripts are standalone Python with `argparse`. Default paths under `D:/The Journey/`.

## Style Clustering

Images are embedded using [CSD (Contrastive Style Descriptor)](https://arxiv.org/abs/2404.01292) -- a ViT-L model that captures visual style independent of content. Not CLIP (semantic), not DINOv2 (structural). CSD disentangles style from subject matter: a portrait on Kodak Ektachrome and a portrait rendered as anime land in different clusters. 500 clusters via KMeans, auto-labelled via CLIP text similarity against a vocabulary extracted from the prompt corpus.

These were used during the pipeline build phase, not at runtime. The distributed application has no Python or model dependencies.


## Install

### Desktop

Download the installer from releases. On first launch, the app downloads the asset pack (~2GB) from HuggingFace.

### VR (Meta Quest 3)

```bash
adb install -r journey.apk
```

Find it in Unknown Sources. Theoretically compatible with Quest 2 -- the Room's 5,500 tiles may need reducing due to Quest 2's GPU.

## Credits

**Created by** [Mattia Veltri](https://mattiaveltri.com)

**3D Assets (Sketchfab)**
- Train cabin (1930s) -- [thomas.rynne](https://sketchfab.com/thomas.rynne)
- Warehouse -- [Nicholas01](https://sketchfab.com/Nicholas01)
- Original Backrooms -- [rjh41](https://sketchfab.com/rjh41)
- Liminal Hall -- [Schmoldt5000](https://sketchfab.com/Schmoldt5000)
- The House Lost at Sea -- [mdonze](https://sketchfab.com/mdonze)

**Inspirations:** [Refik Anadol](https://refikanadol.com/) (data as spatial material), [The Pudding](https://pudding.cool/) (editorial data storytelling), [Shirley Wu](https://shirleywu.studio/) (bespoke interactive graphics), [Nadieh Bremer](https://www.visualcinnamon.com/) (generative data art), [Giorgia Lupi](https://giorgialupi.com/) (data humanism)

**Midjourney:** [@atmrmattv](https://www.midjourney.com/@atmrmattv)

---

[mattiaveltri.com](https://mattiaveltri.com) · [iammattia.com](https://iammattia.com) · [HuggingFace](https://huggingface.co/atMrMattV) · [GitHub](https://github.com/atMattV)

Copyright (c) 2026 Mattia Veltri. All rights reserved.
