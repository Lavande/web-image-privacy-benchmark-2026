# 2026 Web Image Format Compression & Online Tool Privacy Audit

Two reproducible 2026 datasets and a runnable Jupyter/Colab notebook measuring browser-local vs. cloud online photo mergers and modern image compression formats.

## Included Files
- `photo_merger_privacy_audit_2026.csv` — December 19, 2026 Chrome DevTools Network audit of 6 popular online photo mergers (plus Photopea reference) tested in a clean signed-out Chrome profile with two 3.79 MB JPGs (~7.6 MB) and a raw Apple `.heic` file.
- `image_format_compression_benchmark_2026.csv` — Real measured file sizes across 8 visual assets encoded to PNG (lossless), JPG (q90 & q80), WebP (q85 via `cwebp`), and HEIC (q85 via macOS `sips`). WebP averaged **-66.1%** savings and HEIC averaged **-55.2%** vs. JPG q90.
- `inspect_strip_image_metadata_2026.ipynb` — Runnable Python notebook demonstrating EXIF GPS & AI prompt PNG `tEXt` inspection, lossless stripping, and benchmark visualization.

## Methodology & Companion Tools
- Full DevTools lab write-up: [Free Online Photo Merger Comparison (Dec 2026)](https://photomerge.app/free-online-photo-merger-comparison/)
- Browser-local HEIC/WebP converter: [PhotoMerge HEIC to JPG](https://photomerge.app/heic-to-jpg/)
- Browser-local metadata inspector/stripper: [PhotoMerge Remove Photo Metadata](https://photomerge.app/remove-photo-metadata/)
