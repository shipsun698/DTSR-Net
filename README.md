# DTSR-Net

Dataset split identifiers for [HRSID](HRSID/) and [SSDD](SSDD/).

## SSDD duplicate groups

`SSDD_Scene_xxxx` identifiers denote only the duplicate groups used to partition SSDD. Each group contains exact duplicates, near-duplicates, or a single image. The identifiers encode image similarity groups only, independently of actual satellite acquisitions or source-scene identities. All images in a group are assigned to the same split.

The legacy `scene_id` field in [`SSDD/ssdd_scenes_mapping.json`](SSDD/ssdd_scenes_mapping.json) maps each group identifier to its image filenames. The [`train_scenes.txt`](SSDD/train_scenes.txt), [`val_scenes.txt`](SSDD/val_scenes.txt), and [`test_scenes.txt`](SSDD/test_scenes.txt) files list the group identifiers for each split. These filenames and fields are retained for compatibility with existing split scripts.
