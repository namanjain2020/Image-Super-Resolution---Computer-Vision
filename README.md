# Image Super-Resolution Project  
### *Computer Vision Course – Fall 2025, IIT Jodhpur*  

## Contributors
- **Naman Jain** — SwinIR-Lite, SRGAN  
- **Shubham Kumar** — DDPM  
- **Aatif Ahmad** — SRCNN  

---

## Project Overview

This repository contains implementations of four major **Single Image Super-Resolution (SISR)** models:

| Model | Type | Notes |
|-------|------|-------|
| **SRCNN** | CNN | Modified with deeper mapping + skip connections |
| **SRGAN** | GAN | Custom generator & discriminator, perceptual loss |
| **SwinIR-Lite** | Transformer | Fully custom lightweight SwinIR |
| **DDPM** | Diffusion | Simplified SR3-inspired diffusion model |

All models perform **4× super-resolution** and are trained under a uniform configuration.

---

## Quantitative Results

| Model | PSNR (dB) | SSIM |
|-------|-----------|-------|
| **SRCNN** | 26.60 | 0.7061 |
| **DDPM** | **28.75** | **0.8421** |
| **SwinIR-Lite** | 26.03 | 0.7982 |
| **SRGAN** | 21.67 | 0.5025 |

> **DDPM achieved the strongest numerical performance** among all models.

---

## Model-by-Model Differences

---

### 1. SRCNN — Original vs Custom Implementation

#### ✔ Improvements
- Added **extra mapping layer**  
- Added **skip connections**  
- Switched from ReLU → **Tanh** activation  
- Slightly deeper network (~75K params)

#### ✔ Outcome  
A more expressive and stable SRCNN compared to the original 2014 model.

---

### 2. SRGAN — Original vs Custom Implementation

#### ✔ Improvements  
- Cleaner **PixelShuffle** upsampling  
- Modified Residual Blocks with **PReLU**  
- Stronger/stabler **discriminator**  
- Simpler training pipeline (no WGAN/advanced feature matching)

#### ✔ Outcome  
Produces sharper textures with simplified training.

---

### 3. SwinIR-Lite — Original vs Custom Implementation

Your implementation is a significantly lighter version of the official SwinIR.

#### ✔ Innovations  
- **Embed dimension: 180 → 60** (3× lighter)  
- Only **1 RSTB** (original uses 6–12)  
- Removed **hierarchical patch merging**  
- Fully custom-coded **WindowAttention** and **SwinBlock**  
- Optimized for **32×32 feature maps**  
- Training uses only **L1 loss**

#### ✔ Outcome  
A compact, hardware-friendly SwinIR variant that maintains strong performance.

---

### 4. DDPM — Original SR3 vs Custom Implementation

#### ✔ Differences  
- Lightweight U-Net (vs SR3’s >50M params)  
- Reduced timesteps (**100–250** vs 1000)  
- LR conditioning only in selective layers  
- Simplified variance schedule  
- Only **L1/MSE noise prediction loss**  
- Customized for **4× upscaling** (not multi-stage cascades)

#### ✔ Outcome  
Fast diffusion-based SR achieving the **highest PSNR and SSIM**.

---

## Visual Comparison

| LR Input | HR Ground Truth |
|----------|------------------|
| `lr.png` | `hr.png` |

## Conclusion

This project provides a complete exploration of key super-resolution paradigms:

- **SRCNN** → classical CNN baseline  
- **SRGAN** → perceptual enhancement  
- **SwinIR-Lite** → efficient Transformer SR  
- **DDPM** → state-of-the-art diffusion SR

