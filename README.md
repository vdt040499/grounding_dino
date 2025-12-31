# Grounding DINO - Gradio Demo

Grounding DINO is an open-set object detection model that can detect any object based on natural language descriptions.

## System Requirements

- Python 3.7+
- CUDA (optional, for GPU acceleration) or can run on CPU
- pip installed

## Installation

### Step 1: Install dependencies

```bash
pip install -e .
```

This command will automatically install all required libraries from `requirements.txt` and `setup.py`.

**Note:** If you have CUDA and want to use GPU, make sure the `CUDA_HOME` environment variable is set:

```bash
# Check CUDA_HOME
echo $CUDA_HOME

# If not set, configure it (replace /path/to/cuda with your actual path)
export CUDA_HOME=/usr/local/cuda
```

### Step 2: Download model weights (optional)

Model weights will be automatically downloaded from HuggingFace on first run. If you want to download them beforehand:

```bash
mkdir -p weights
cd weights
wget -q https://github.com/IDEA-Research/GroundingDINO/releases/download/v0.1.0-alpha/groundingdino_swint_ogc.pth
cd ..
```

## Running the Gradio Demo

After installation, run the Gradio demo with:

```bash
python demo/gradio_app.py
```

### Options:

- `--share`: Create a public shareable link (using Gradio share)
- `--debug`: Run in debug mode

**Examples:**

```bash
# Run normally
python demo/gradio_app.py

# Run with public shareable link
python demo/gradio_app.py --share

# Run in debug mode
python demo/gradio_app.py --debug
```

After running, open your browser and navigate to the displayed address (usually `http://127.0.0.1:7579` or `http://0.0.0.0:7579`).

## Usage Guide

1. **Upload Image**: Click on the "Upload Image" box and select the image you want to detect objects in
2. **Enter Description**: Enter the objects you want to detect, separated by periods (`.`)
   - Example: `cat . dog . person .`
   - Example: `chair . table .`
3. **Adjust Thresholds** (optional): Open "Advanced options" to adjust:
   - **Box Threshold**: Threshold for filtering bounding boxes (default: 0.25)
   - **Text Threshold**: Threshold for filtering text labels (default: 0.25)
4. **Run**: Click the "Run" button to start detection
5. **View Results**: Results will be displayed in the right column with bounding boxes and labels

## 🔧 Troubleshooting

### Error: `NameError: name '_C' is not defined`

If you encounter this error:
1. Delete the `groundingdino.egg-info` directory if it exists
2. Run `pip install -e .` again
3. Make sure `CUDA_HOME` is set correctly (if using GPU)

### Model automatically downloads from HuggingFace

If the weights file is not in the `weights/` directory, the program will automatically download it from HuggingFace on first run. Make sure you have an internet connection.

## References

- [Original Paper](https://arxiv.org/abs/2303.05499)
- [Official GitHub Repository](https://github.com/IDEA-Research/GroundingDINO)
- [HuggingFace Demo](https://huggingface.co/spaces/ShilongLiu/Grounding_DINO_demo)
