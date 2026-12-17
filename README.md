# Image Cartoonifier with OpenCV

Converts regular photos into cartoon-style images in Python using classical computer vision techniques (`OpenCV`, `NumPy`, `Matplotlib`) with support for `.HEIC` images via `pillow-heif`.

## How It Works
1. **Color & Resize:** Converts image channels (`BGR` to `RGB`) and resizes for consistent display.
2. **Grayscale & Blur:** Converts the image to grayscale and applies `cv2.medianBlur` to reduce noise.
3. **Edge Detection:** Uses `cv2.adaptiveThreshold` to extract bold cartoon outlines.
4. **Color Smoothing:** Applies `cv2.bilateralFilter` to smooth colors while preserving edges.
5. **Masking & Export:** Combines smoothed colors and detected edges with `cv2.bitwise_and`, displays a side-by-side comparison, and saves the output image.

## Requirements
```bash
pip install opencv-python numpy matplotlib pillow pillow-heif
