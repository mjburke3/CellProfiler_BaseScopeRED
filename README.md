# CellProfiler_BaseScopeRED

Automated histology analysis pipelines for BaseScope/RNAscope RED chromogen signal detection in hematoxylin-counterstained brightfield sections of liver and skeletal muscle.

> **Citation:** Burke MJ, Yue Y, Han J, et al. Manuscript under review.
> **Archived release (DOI):** https://doi.org/10.5281/zenodo.25732393 (v1.0)
> **Nuclei segmentation models:** https://github.com/mjburke3/Cellpose-3-models (archived version: https://doi.org/10.5281/zenodo.25732059). Each model has a model card in that repository (`model_cards/`) describing its training, evaluation and the settings used here.

---

## Pipelines

| Pipeline | Tissue | Magnification | Nuclei segmentation |
|---|---|---|---|
| `40X_BaseScopeRed_Liver_Analysis_V6.cppipe` | Liver | 40X | `40X_Liver_Nuclei_UnmixColors_V20` applied to the unmixed, noise-reduced hematoxylin channel |
| `40X_BaseScopeRed_Muscle_Analysis_V20.cppipe` | Skeletal muscle | 40X | Two models, results combined: `20X_HE_Muscle_Nuc_V27` applied to the greyscale brightfield image, and `10X_DAPI_Muscle_Nuc_V10` applied to the unmixed, noise-reduced hematoxylin channel |

Analyses were run in CellProfiler 4.2.6 (the copies here were re-exported from CellProfiler 4.2.7 without changing any settings) and require the [RunCellpose plugin](https://plugins.cellprofiler.org/runcellpose.html). The exact plugin file used is included as `runcellpose.py`: it is identical to CellProfiler-plugins commit [`2a17dff`](https://github.com/CellProfiler/CellProfiler-plugins/commit/2a17dff) (18 Dec 2025, RunCellpose module revision 7). Newer plugin versions upgrade these pipelines automatically on loading.

---

## Preprocessing before segmentation

**Color unmixing (UnmixColors, both pipelines).** Three stains are unmixed from the RGB brightfield image:

| Output | Stain setting | R | G | B |
|---|---|---|---|---|
| RedISH | Custom | 0.05 | 1 | 1 |
| Exclusion (black/brown artifacts) | Custom | 1 | 1 | 1 |
| Hematoxylin | Preset "Hematoxylin and PAS" | – | – | – |

UnmixColors outputs each stain as a greyscale image with signal bright on a dark background, so the hematoxylin channel resembles a fluorescence nuclear image. No further inversion is applied.

**Noise reduction (ReduceNoise) of the hematoxylin channel:**
- Liver: median filter, then ReduceNoise (size 3, distance 5, cut-off 0.025).
- Muscle: ReduceNoise (size 5, distance 10, cut-off 0.05).

**Greyscale conversion (muscle only):** ColorToGray (Combine, equal RGB weights) produces the brightfield greyscale image used by the H&E-trained model.

---

## Nuclei segmentation (RunCellpose)

| Setting | Liver | Muscle: brightfield model (module 8) | Muscle: unmixed model (module 9) |
|---|---|---|---|
| Input image | HematoxylinReducedNoise | RawdataGray | HematoxylinReducedNoise |
| Model | `liver_gil1hematox_v20` | `20X_HE_CP3_nuc_v27` | `Nuclei_V10` |
| Cellpose version / Docker image | v2 / `cellprofiler/runcellpose_with_pretrained:2.3.2` | same | same |
| Expected object diameter (px) | 50 | 35 | 35 |
| Flow threshold | 0.4 | 0.7 | 0.7 |
| Cell probability threshold | 0.0 | 0.0 | 0.0 |
| Rescale images | Yes | Yes | Yes |
| Minimum size (px) | 15 | 15 | 15 |
| Use GPU | No | Yes | Yes |

The muscle objects are combined by **union**: CombineObjects ("Merge") keeps every nucleus found by either model (brightfield-model objects only if they pass the hematoxylin QC), and merges overlapping objects into one. The final nuclei object in both pipelines is `NucleiTotalQCFinal` (ISH-positive plus ISH-negative nuclei after all QC). It is the denominator for percent positive nuclei.

Note: model file names inside the pipelines are the files' internal names. The repository file names are `40X_Liver_Nuclei_UnmixColors_V20`, `20X_HE_Muscle_Nuc_V27` and `10X_DAPI_Muscle_Nuc_V10`. In RunCellpose, set **Location of the pre-trained model file** to the folder that holds the downloaded models.

The muscle models were trained at 10X (DAPI model; mean training-label diameter 9.2 px = 6.3 µm, i.e. 36 px at 40X) and 20X (H&E model; 12.3 px = 4.3 µm, i.e. 25 px at 40X) and are applied to 40X images with an expected diameter of 35 px. All images were acquired on a Nikon E800 microscope (0.685, 0.351 and 0.175 µm/px at 10X, 20X and 40X). Cellpose rescales each image from the expected diameter to the model's reference size, which is how the magnification difference is handled.

**Quality control after segmentation:**
- Muscle: brightfield-model objects are kept only when their mean hematoxylin intensity is above 0.2, which removes brown, black and grey artifacts. The two models' objects are then combined (CombineObjects).
- Both pipelines: small objects are checked so that large RED ISH signals are not counted as nuclei.

---

## Usage

1. Install CellProfiler 4.2.6 or later 4.2.x, copy the included `runcellpose.py` into your CellProfiler plugins folder (File > Preferences > CellProfiler plugins directory), and make sure Docker is available.
2. Download the models from [Cellpose-3-models](https://github.com/mjburke3/Cellpose-3-models).
3. Open the `.cppipe` file in CellProfiler, point RunCellpose to the model folder, and add your images.
4. Output: per-object and per-image measurements (ExportToSpreadsheet), plus overlay images for visual QC (SaveImages).

---

## Author

Pipelines developed by Matthew J. Burke ([ORCID](https://orcid.org/0000-0002-9112-5452); Department of Molecular Microbiology and Immunology, School of Medicine, University of Missouri, Columbia, MO).

## License

MIT License (see `LICENSE`). The included `runcellpose.py` is from CellProfiler-plugins and keeps its original BSD 3-Clause license.

## References

- Stirling DR et al. *CellProfiler 4: improvements in speed, utility and usability.* BMC Bioinformatics 22, 433 (2021). https://doi.org/10.1186/s12859-021-04344-9
- Stringer C, Pachitariu M. *Cellpose3: one-click image restoration for improved cellular segmentation.* Nature Methods, 2025. https://doi.org/10.1038/s41592-025-02595-5
- Pachitariu M, Stringer C. *Cellpose 2.0: how to train your own model.* Nature Methods, 2022. https://doi.org/10.1038/s41592-022-01663-4
