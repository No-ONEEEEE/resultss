# Experiment Visual Results

For a guided overview of the main metrics, architecture comparisons, lab examples,
alignment study, mapping prototype, and [before/after lab videos](../index.html#videos),
open the [results dashboard](../index.html).

This folder collects the generated images that are useful for reviewing the project experiments. It contains **338 images** (about **141 MB**) organized by experiment. It does not contain source videos, full extracted-frame sequences, raw model tensors, or training checkpoints; those remain in their original locations.

## Lab pair tests

The still-image tests cover the boxes and mannequin pairs at multiple input sizes and preprocessing settings. The video pair tests cover the earlier box/tray comparisons. The multi-model comparison folder contains the input pairs, reference masks, and prediction overlays for the tested checkpoints and architecture variants.

- [Two-pair multi-model contact sheet: pair 1](lab_pair_tests/multi_model_pair_comparison_2026-12-04/summaries/pair1_contact_sheet.jpg)
- [Two-pair multi-model contact sheet: pair 2](lab_pair_tests/multi_model_pair_comparison_2026-12-04/summaries/pair2_contact_sheet.jpg)
- [Still pairs: baseline and SceneDiff comparison](lab_pair_tests/scenediff_expanded_336_letterbox/lab_still_pair_comparison.jpg)
- [Earlier box/tray video comparison](lab_pair_tests/lab_video_boxes_tray_336_letterbox/video_box_tray_comparison.jpg)

Folder guide:

- `lab_pair_tests/changesim_224_stretched/` — earlier 224×224 stretched-input lab predictions.
- `lab_pair_tests/aspect_preserving_504x378/` — aspect-preserving still-image predictions.
- `lab_pair_tests/scenediff_expanded_336_letterbox/` — 336×336 letterboxed still-image predictions.
- `lab_pair_tests/multi_model_pair_comparison_2026-12-04/` — pair inputs, masks, per-model predictions, and contact sheets.
- `lab_pair_tests/lab_video_boxes_tray_baseline_finetuned/` and `lab_pair_tests/lab_video_boxes_tray_336_letterbox/` — box/tray video model outputs and overlays.

## SceneDiff experiments

These images show the 224×224 stretch and 336×336 letterbox evaluations, transfer evaluation examples, and pair-quality audit samples.

- [Pair-audit sample: expanded pairs](scenediff_experiments/pair_audit/expanded_sample.jpg)
- [Pair-audit sample: same-state video 1](scenediff_experiments/pair_audit/same_state_video1_to_video1.jpg)
- [Pair-audit sample: same-state video 2](scenediff_experiments/pair_audit/same_state_video2_to_video2.jpg)

See `scenediff_experiments/ablation_224_stretch/`, `scenediff_experiments/ablation_336_letterbox/`, and `scenediff_experiments/transfer_evaluation/` for prediction masks and overlays. The images illustrate qualitative output; they do not replace the experiment metrics or establish ground-truth accuracy for the lab examples.

## VGGT mapping and multi-view change results

The VGGT results are grouped by frame-sampling/alignment run. The 0.25-second run has the most detailed summary set; the strict-alignment folder shows the stricter pair-acceptance comparison. The map outputs are proposed change evidence and should be read as model predictions, not confirmed physical map edits.

- [0.25-second run: explained map changes](vggt_mapping/sampling_0p25s/refinement/multiview_results/summaries/map_change_explained.png)
- [0.25-second run: named-object predictions](vggt_mapping/sampling_0p25s/refinement/multiview_results/summaries/named_object_change_predictions.png)
- [0.25-second run: colored point-cloud map](vggt_mapping/sampling_0p25s/refinement/multiview_results/summaries/colored_point_cloud_map.png)
- [0.25-second run: proposed map with candidates](vggt_mapping/sampling_0p25s/refinement/multiview_results/summaries/proposed_map_with_change_candidates.png)
- [0.25-second run: aligned pair previews](vggt_mapping/sampling_0p25s/refinement/multiview_results/summaries/aligned_pair_change_previews/)
- [Strict alignment comparison](vggt_mapping/sampling_0p25s_strict_alignment/refinement/multiview_results/summaries/alignment_threshold_comparison.png)
- [0.5-second run: colored point-cloud map](vggt_mapping/sampling_0p5s/refinement/multiview_results/summaries/colored_point_cloud_map.png)
- [Initial alignment: pair-threshold sweep](vggt_mapping/initial_alignment_run/refinement/strict_pair_threshold_sweep.jpg)

`vggt_mapping/initial_alignment_run/`, `dense_sampling_2s/`, `sampling_0p5s/`, `sampling_0p25s/`, and `sampling_0p25s_strict_alignment/` preserve the comparison trail across the earlier and denser video-processing runs.
