
## Student Information
- **Student ID**: 0001139610
- **Name**: Andrea Fossà
- **Email**: andrea.fossa@studio.unibo.it


## Project Structure
```
.
├── main.ipynb                          # Main notebook runnuble on COLAB with all the code
├── README.md                           # This file
├── requirements.txt                    # Python dependencies
├── checkpoints/                        # Model weights (see OneDrive links below)
│   ├── resnet/
│   │   └── resnet_w.ckpt
│   ├── seg/
│   │   └── segformer_T_w.ckpt
│   ├── seg_full/
│   │   └── segformer_full_w.ckpt
│   ├── seg_oe/
│   │   └── seg_oe_w.ckpt
│   ├── sml_stats.pt
│   └── sml_stats_SegFormer_OE.pt
├── fullset.ipynb                      # Notebbok runned on GPU with the right printed output
```

## Requirements

### Platform
**This notebook is designed to run on Google Colab with GPU support.**

### Model Weights
Due to file size limitations (>20MB), model weights are hosted on OneDrive:

**OneDrive Link**: https://liveunibo-my.sharepoint.com/:f:/g/personal/andrea_fossa_studio_unibo_it/IgBuD4mX3LuITLnllboxuOP-ASPi7GDEZMubMB6C29mTvqc?e=nrcA9T

The checkpoint folder structure in OneDrive:
- `checkpoints/resnet/resnet_w.ckpt`
- `checkpoints/seg/segformer_T_w.ckpt`
- `checkpoints/seg_full/segformer_full_w.ckpt`
- `checkpoints/seg_oe/seg_oe_w.ckpt`
- `checkpoints/sml_stats.pt`
- `checkpoints/sml_stats_SegFormer_OE.pt`

## Dataset Structure

If you're using the dataset from DRIVE:

### Required Directory Structure
```
extracted_dataset_train/
└── train/                                  # This comes from the tar extraction
    ├── train.odgt                          # Training metadata file
    ├── validation.odgt                     # Validation metadata file
    ├── README.txt
    ├── images/
    │   ├── training/
    │   │   └── t1-3/                      # Training images (single folder)
    │   └── validation/
    │       └── t4/                        # Validation images folder
    └── annotations/
        ├── training/
        │   └── t1-3/                      # Training annotations (single folder)
        └── validation/
            └── t4/                        # Validation annotations folder

extracted_dataset_test/
└── test/                                   # This comes from the tar extraction
    ├── test.odgt                          # Test metadata file
    ├── README.txt
    ├── images/
    │   └── test/
    │       ├── t5/                        # Test images folder 1
    │       └── t6/                        # Test images folder 2
    └── annotations/
        └── test/
            ├── t5/                        # Test annotations folder 1
            └── t6/                        # Test annotations folder 2
```

### How to Obtain This Structure

This is the **exact structure** you get by extracting the files from the assignment link description:
- train: https://people.eecs.berkeley.edu/~hendrycks/streethazards_train.tar
- test: https://people.eecs.berkeley.edu/~hendrycks/streethazards_test.tar


**Dataset Location Options:**
1. **Google Drive (as I have done)**
2. **Direct download** is also possible by putting true DOWNLOAD_DATASET (DOWNLOAD_DATASET = True)

## How to Run

### Step 1: Setup Google Colab
1. Open the `main.ipynb` notebook in Google Colab
2. Enable GPU
3. Mount your Google Drive

### Step 2: Prepare Model Weights
1. Download the `checkpoints` folder from the OneDrive link above
2. Upload it to your Google Drive at: `/MyDrive/MLCV/checkpoints/`
my DRIVE_ROOT is: /content/drive/MyDrive/MLCV

### Step 3: Prepare Dataset
**Option A (Recommended): Use Google Drive**
1. Upload the StreetHazards dataset to your Google Drive
2. Update the dataset path in the notebook:
DATASET_BASE = "/content/drive/MyDrive/MLCV"
TRAIN_DIR = "extracted_dataset_train" 
TEST_DIR = "extracted_dataset_test"

### Step 4: Install Dependencies
Run the first code cells of the notebook to install all required packages:
```bash
!pip install torch torchvision torchmetrics lightning transformers scikit-learn scikit-image scipy pandas numpy matplotlib opencv-python tqdm Pillow
```

## Important Note on Inference Configuration

**Quick Inference Mode (Default)**:  
The notebook is configured with `BATCHES_LIM = 10` to enable fast execution and visualization on Google Colab's free tier. This allows reviewers to quickly run the entire notebook and verify all visualizations, typically completing in few minutes.

**Complete Results**:  
The performance metrics and quantitative results reported in the markdown cells throughout the notebook were obtained by running inference on the **entire test set** (without limitations). Due to Colab's session time constraints and resource limitations, running the full inference directly in Colab was not feasible.

To document the correctness of the reported metrics, I've includee a separate notebook (`fullset.ipynb`) showing the complete inference run performed on Vast.ai infrastructure. Note that results obtained with `BATCHES_LIM = 10` may slightly diverge from the full results reported in the markdown cells, though differences are typically minor and the qualitative behavior remains consistent.


## Notes
- All training code is disabled in the submission notebook
- The notebook only loads pre-trained weights and runs inference
- Results are reproducible with fixed random seed (SEED=42)
- The notebook includes markdown documentation explaining the steps

