# Quick Start Guide

Get up and running with the Multimodal Skin Lesion Classification project in minutes.

## Prerequisites Checklist

- [ ] Python 3.8 or higher installed
- [ ] Git installed
- [ ] 16GB+ RAM (recommended)
- [ ] GPU with CUDA support or Apple Silicon (optional but recommended)
- [ ] ~5GB free disk space for dataset

## 5-Minute Setup

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/skin-cancer-multimodal.git
cd skin-cancer-multimodal
```

### 2. Create Virtual Environment

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Download Dataset

**Option A: Quick Download (Kaggle)**

```bash
# If you have kaggle CLI installed
kaggle datasets download -d kmader/skin-cancer-mnist-ham10000
unzip skin-cancer-mnist-ham10000.zip -d cancer/
```

**Option B: Manual Download**

1. Visit [Harvard Dataverse](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/DBW86T)
2. Download image files and metadata
3. See [DATA_SETUP.md](DATA_SETUP.md) for detailed instructions

### 5. Launch Jupyter Notebook

```bash
jupyter notebook Untitled.ipynb
```

### 6. Run Experiments

Execute notebook cells sequentially:

1. **Data Loading** → Loads and explores HAM10000 dataset
2. **Preprocessing** → Encodes features and balances classes
3. **Training** → Trains all three models (baseline, early fusion, attention fusion)
4. **Evaluation** → Compares performance and generates visualizations

**Expected Runtime**:

- On GPU: ~2-3 hours for all experiments
- On CPU: ~8-12 hours for all experiments
- On Apple Silicon (MPS): ~3-5 hours for all experiments

## Quick Commands

### Check Python Version

```bash
python --version  # Should be 3.8+
```

### Test PyTorch Installation

```bash
python -c "import torch; print(f'PyTorch {torch.__version__}'); print(f'CUDA available: {torch.cuda.is_available()}'); print(f'MPS available: {torch.backends.mps.is_available()}')"
```

### Verify Dataset Setup

```bash
ls cancer/HAM10000_images_part_1/*.jpg | wc -l  # Should output ~5000
ls cancer/HAM10000_images_part_2/*.jpg | wc -l  # Should output ~5000
```

## What to Expect

### Training Progress

Each model training will show progress bars:

```
Training: 100%|████████| 163/163 [05:23<00:00, 0.50batch/s, loss=0.234, acc=89.2]
Evaluating: 100%|███████| 41/41 [00:42<00:00, 0.97batch/s]
Epoch 1/15
Train Loss: 0.2341 | Train Acc: 89.24%
Val Loss: 0.1987 | Val Acc: 91.12%
✓ Saved best model (Val Acc: 91.12%)
```

### Output Files Generated

After running the notebook, you'll have:

- `cancer/preprocessed_metadata.csv` - Processed features
- Updated model files (if training improves on loaded models)
- Confusion matrices and performance plots (displayed inline)

## Common Issues & Quick Fixes

### Issue: "CUDA out of memory"

```python
# In notebook, change:
BATCH_SIZE = 16  # or 8
```

### Issue: "Module not found"

```bash
pip install --upgrade -r requirements.txt
```

### Issue: Training too slow on CPU

```python
# Use smaller subset for testing
train_df = train_df.sample(frac=0.1, random_state=42)
```

### Issue: Dataset not found

```bash
# Verify dataset structure
ls -lh cancer/
# Should show both HAM10000_images_part_1/ and HAM10000_images_part_2/
```

## Next Steps

After successfully running the experiments:

1. **Review Results**: Check [RESULTS.md](RESULTS.md) and fill in your performance metrics
2. **Analyze Findings**: Study the confusion matrices and per-class performance
3. **Experiment Further**: Try different hyperparameters or architectures
4. **Deploy Models**: Use trained `.pth` files for inference

## Quick Inference Example

```python
import torch
from torchvision import transforms
from PIL import Image

# Load model
model = AttentionFusionModel(num_classes=7, metadata_dim=17)
model.load_state_dict(torch.load('best_attention_fusion_model.pth'))
model.eval()

# Prepare image
transform = transforms.Compose([
    transforms.Resize((224, 224)),
    transforms.ToTensor(),
    transforms.Normalize([0.485, 0.456, 0.406], [0.229, 0.224, 0.225])
])

image = Image.open('path/to/lesion.jpg').convert('RGB')
image_tensor = transform(image).unsqueeze(0)

# Prepare metadata (example)
metadata = torch.tensor([[45.0, 1.0, 0, 1, 0, ...]])  # age, sex, location dummies

# Predict
with torch.no_grad():
    output = model(image_tensor, metadata)
    prediction = output.argmax(dim=1).item()

classes = ['akiec', 'bcc', 'bkl', 'df', 'mel', 'nv', 'vasc']
print(f"Predicted class: {classes[prediction]}")
```

## Getting Help

- **Dataset Issues**: See [DATA_SETUP.md](DATA_SETUP.md)
- **Technical Details**: See [README.md](README.md)
- **Results Template**: See [RESULTS.md](RESULTS.md)

## Project Timeline

- **Setup**: 30 minutes
- **Training Baseline**: 30-60 minutes
- **Training Early Fusion**: 30-60 minutes
- **Training Attention Fusion**: 30-60 minutes
- **Evaluation & Analysis**: 30 minutes
- **Total**: 2-4 hours (depending on hardware)

---

**Ready to start?** Just run `jupyter notebook Untitled.ipynb` and follow along! 🚀

_Last Updated: February 2026_
