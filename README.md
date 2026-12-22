# dummy_bucket

Static file hosting for [aves-disease-prediction](https://github.com/fadhelhdz/aves-disease-prediction), which downloads the archive in its `data_ingestion` stage:

```
https://github.com/fadhelhdz/dummy_bucket/raw/refs/heads/main/Chicken-fecal-images.zip
```

## Chicken-fecal-images.zip

- 390 JPEG images of chicken droppings in two folders: `Coccidiosis` (195) and `Healthy` (195)
- all images are 224×224 pixels
- MD5: `bb6a3a82d4f888efb31eb0698bed0fc9`

This file is an unmodified copy of the archive distributed with the guided exercise [entbappy/Branching-tutorial](https://github.com/entbappy/Branching-tutorial). The images and their file names (`cocci.N.jpg`, `healthy.N.jpg`) match the following dataset:

> Machuve, D., Nwankwo, E., Mduma, N., Mbelwa, H., Maguo, E., & Munisi, C. (2021). *Machine Learning Dataset for Poultry Diseases Diagnostics* (Version 2) [Data set]. Zenodo. https://doi.org/10.5281/zenodo.4628934

The original dataset is licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Changes from the original:
- the archive includes only a subset of the coccidiosis and healthy images
- the images are resized to 224×224

These changes come from the copy distributed with the exercise. I have not traced which original images were selected. The archive is redistributed here under the same CC BY 4.0 license.
