# Lab 6: Real-ESRGAN (open-source code demo)

Paper: Real-ESRGAN: Training Real-World Blind Super-Resolution with Pure Synthetic Data (Wang, Xie, Dong, Shan), arXiv:2107.10833
Official code: https://github.com/xinntao/Real-ESRGAN

This repository contains the lab report notebook `Veronika_Hryb_FB-31_LR6.ipynb`: paper summary, code walkthrough, inference demo on CPU,
a synthetic experiment (Bicubic vs Real-ESRNet vs Real-ESRGAN, PSNR/SSIM), tile-mode check and ideas for improvement.

## Run
1. `pip install -r requirements.txt`
2. Open the notebook and run all cells. The first code cell clones Real-ESRGAN and BasicSR, patches two compatibility issues
   (missing version.py, renamed torchvision module) and downloads the weights from the official GitHub releases.
3. Results are saved to `demo_results/`.

The algorithm itself is not modified. Works on CPU (slow) and on GPU (e.g. Google Colab).
