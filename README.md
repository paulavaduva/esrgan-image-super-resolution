# Image Super-Resolution Using ESRGAN

4× single-image super-resolution with a pre-trained **ESRGAN** (Enhanced Super-Resolution Generative Adversarial Network), compared with **bilinear** and **bicubic** interpolation on the DIV2K validation set.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/paulavaduva/esrgan-image-super-resolution/blob/main/ESRGAN_Image_Super_Resolution.ipynb)

## Results

Mean ± standard deviation over the 100 DIV2K validation images (NVIDIA T4 GPU):

| Method   | PSNR (dB)        | SSIM                | Time per image (s) |
|----------|------------------|---------------------|--------------------|
| Bilinear | 27.53 ± 4.05     | 0.7566 ± 0.1180     | 0.020 ± 0.009      |
| Bicubic  | 28.11 ± 4.20     | 0.7745 ± 0.1122     | 0.055 ± 0.020      |
| ESRGAN   | **29.59** ± 4.60 | **0.8203** ± 0.0962 | 1.558 ± 1.721      |

PSNR and SSIM are computed on the Y (luminance) channel, after rounding to 8-bit values and cropping a 4-pixel border.

## Model and dataset

- **Model:** [`captain-pool/esrgan-tf2`, version 1](https://tfhub.dev/captain-pool/esrgan-tf2/1) from TensorFlow Hub. It is used for inference only (no training or fine-tuning).
- **Dataset:** [DIV2K](https://data.vision.ee.ethz.ch/cvl/DIV2K/), high-resolution validation set (`DIV2K_valid_HR`, images 0801–0900).
- **Low-resolution inputs:** generated from the HR images by 4× anti-aliased bicubic downsampling.
- **Starting point:** TensorFlow tutorial [Image Super Resolution using ESRGAN](https://www.tensorflow.org/hub/tutorials/image_enhancing).

## Requirements

- A Google account (for Google Colab and Google Drive)
- Colab runtime with a T4 GPU
- Python libraries, installed by the notebook: TensorFlow, TensorFlow Hub, TensorFlow Datasets, NumPy, Pillow, Matplotlib, scikit-image

The reported results were obtained with TensorFlow 2.22.0 and TensorFlow Hub 0.16.1.

## How to run

1. Open `ESRGAN_Image_Super_Resolution.ipynb` in Google Colab (use the badge above).
2. Select **Runtime → Change runtime type → T4 GPU**.
3. Run the cells of **Steps 1–5** in order. When asked, allow access to Google Drive.
4. On the first run, the notebook downloads `DIV2K_valid_HR.zip` into `MyDrive/DIV2K`. Later runs reuse this file.
5. The results table and the PSNR/SSIM plots appear at the end of **Step 5**.
6. Optional: run **Step 6** and upload your own JPG or PNG images. The notebook shows the three methods side by side and downloads the ESRGAN result.

To run a quicker test, lower `NUM_EVAL_IMAGES` (default: 100) in the dataset cell. The reported results use all 100 images.

## Notebook structure

| Step | Content |
|------|---------|
| 1 | Environment setup and GPU check |
| 2 | DIV2K download and (LR, HR) pair generation |
| 3 | Bilinear and bicubic baselines |
| 4 | ESRGAN loading and inference |
| 5 | PSNR, SSIM and timing evaluation |
| 6 | Testing on custom photographs |

## Limitations

- Only 4× upscaling and one degradation type (bicubic downsampling) were evaluated.
- PSNR and SSIM do not measure perceptual quality, which was judged only visually.
- ESRGAN generates plausible textures that may differ from the real details.
- Custom images are limited to 512 px on the longest side to avoid running out of memory.
- Measured times vary between runs.

## References

- X. Wang et al., *ESRGAN: Enhanced Super-Resolution Generative Adversarial Networks*, ECCV Workshops, 2018.
- E. Agustsson and R. Timofte, *NTIRE 2017 Challenge on Single Image Super-Resolution: Dataset and Study*, CVPR Workshops, 2017.
