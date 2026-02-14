# Dataset Setup Guide

This guide explains how to set up the HAM10000 dataset for this project.

## Download the Dataset

The HAM10000 dataset is **not included** in this repository due to size constraints (~5GB).

### Option 1: Harvard Dataverse (Recommended)

1. Visit the official dataset page:
   - **URL**: https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/DBW86T

2. Download the following files:
   - `HAM10000_images_part_1.zip` (~1.5GB)
   - `HAM10000_images_part_2.zip` (~1.5GB)
   - `HAM10000_metadata` (CSV file)

3. Extract the zip files

### Option 2: Kaggle

Alternatively, download from Kaggle:

- **URL**: https://www.kaggle.com/datasets/kmader/skin-cancer-mnist-ham10000

## Directory Structure

After downloading and extracting, your `cancer/` directory should look like this:

```
cancer/
├── HAM10000_images_part_1/
│   ├── ISIC_0024306.jpg
│   ├── ISIC_0024307.jpg
│   └── ... (5,000+ images)
│
├── HAM10000_images_part_2/
│   ├── ISIC_0034524.jpg
│   ├── ISIC_0034525.jpg
│   └── ... (5,000+ images)
│
└── HAM10000_metadata.csv
```

## Setup Steps

1. **Create the cancer directory** (if it doesn't exist):

   ```bash
   cd skin_cancer_project
   mkdir -p cancer
   ```

2. **Move downloaded files**:

   ```bash
   # Extract images
   unzip HAM10000_images_part_1.zip -d cancer/HAM10000_images_part_1/
   unzip HAM10000_images_part_2.zip -d cancer/HAM10000_images_part_2/

   # Copy metadata
   cp HAM10000_metadata.csv cancer/
   ```

3. **Verify the setup**:

   ```bash
   # Check image counts
   ls cancer/HAM10000_images_part_1/*.jpg | wc -l  # Should be ~5000
   ls cancer/HAM10000_images_part_2/*.jpg | wc -l  # Should be ~5000

   # Check metadata
   head cancer/HAM10000_metadata.csv
   ```

## Expected File Counts

- **Part 1**: ~5,000 images
- **Part 2**: ~5,000 images
- **Total**: ~10,015 images
- **Metadata rows**: 10,015 (one per image)

## Troubleshooting

### Issue: Images not found during training

**Symptom**: Error like `FileNotFoundError` or "No images found"

**Solution**:

1. Verify images are in correct folders
2. Check that folder names match exactly: `HAM10000_images_part_1` and `HAM10000_images_part_2`
3. Ensure images have `.jpg` extension

### Issue: Metadata mismatch

**Symptom**: Warning about missing images or fewer samples than expected

**Solution**:

1. Ensure metadata CSV is the correct file
2. Check that image_id column in CSV matches image filenames (without extension)

### Issue: Out of memory during training

**Solution**:

1. Reduce batch size in notebook (change `BATCH_SIZE = 32` to `16` or `8`)
2. Use smaller image size (change `IMG_SIZE = (224, 224)` to `(128, 128)`)
3. Close other applications to free RAM

## Dataset Statistics

After successful setup, you should have:

```
Total samples: 10,015
Classes: 7
├── nv (Melanocytic Nevi): 6,705 images
├── mel (Melanoma): 1,113 images
├── bkl (Benign Keratosis): 1,099 images
├── bcc (Basal Cell Carcinoma): 514 images
├── akiec (Actinic Keratoses): 327 images
├── vasc (Vascular Lesions): 142 images
└── df (Dermatofibroma): 115 images
```

## License and Citation

Please cite the original dataset authors when using HAM10000:

```bibtex
@article{tschandl2018ham10000,
  title={The HAM10000 dataset, a large collection of multi-source dermatoscopic images of common pigmented skin lesions},
  author={Tschandl, Philipp and Rosendahl, Cliff and Kittler, Harald},
  journal={Scientific data},
  volume={5},
  number={1},
  pages={1--9},
  year={2018},
  publisher={Nature Publishing Group}
}
```

## Ready to Train?

Once your dataset is set up correctly, you can proceed with training:

```bash
jupyter notebook Untitled.ipynb
```

Run all cells sequentially to:

1. Load and explore the data
2. Preprocess features
3. Train all three models (baseline, early fusion, attention fusion)
4. Evaluate and compare results

---

**Note**: The `preprocessed_metadata.csv` file will be automatically generated when you run the preprocessing cells in the notebook. You don't need to create it manually.
