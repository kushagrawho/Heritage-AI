# 🏛️ Heritage AI – Image Restoration Using Deep Learning

**An AI-powered image restoration application that uses deep learning to detect and reconstruct damaged regions in images through crack masking and image inpainting.**

<p align="center">
  <a href="https://image-restoration-using-deeplearning.onrender.com/">
    <strong>🚀 Try the Live Application</strong>
  </a>
</p>

---

## 🌐 Live Demo

**Application:** https://image-restoration-using-deeplearning.onrender.com/

**GitHub Repository:** https://github.com/kushagrawho/Image-Restoration-using-encoder-gamdeep-learning

Heritage AI is a Flask-based web application that demonstrates how deep learning can be used to restore damaged images. It uses a custom U-Net-based generator with Partial Convolutions and Attention Mechanisms to reconstruct missing or damaged image regions.

---

## 📌 Project Overview

Old and damaged photographs often contain cracks, scratches, and missing regions that reduce their visual quality and historical value.

**Heritage AI** aims to address this problem using deep learning-based image inpainting.

The application generates synthetic crack masks, applies them to uploaded images, and uses a trained PyTorch deep learning model to reconstruct the damaged regions while preserving the original undamaged pixels.

The result is a restored image generated through an encoder-decoder architecture enhanced with attention mechanisms.

### ✨ Key Features

- **Image Upload:** Upload images directly through a simple web interface.
- **Automatic Crack Generation:** Generates synthetic crack masks using OpenCV.
- **Image Masking:** Simulates image damage by creating missing or corrupted regions.
- **Deep Learning Restoration:** Uses a trained U-Net Generator to reconstruct damaged areas.
- **Partial Convolutions:** Helps the network process valid image regions while ignoring masked pixels.
- **Attention Mechanisms:** Uses self-attention and attention gates to improve feature learning and reconstruction.
- **Pixel Preservation:** Retains original undamaged pixels while replacing damaged regions with model predictions.
- **Web Deployment:** Accessible through a Flask application deployed on Render.
  
## Architecture

The diagram below illustrates how data and requests flow through the project components:

![Project Architecture Diagram](./screenshots/architecture.png)
## 🖥️ Application Screenshots

### 1. Home Page

![Heritage AI Home Page](screenshots/home-page.png)

### 2. Image Restoration Results

The application displays the original, damaged, and AI-restored images.

![Image Restoration Results](screenshots/restoration-results.png)
---

## 🧠 Deep Learning Architecture

The core of Heritage AI is a custom **U-Net Generator** implemented using PyTorch.

The architecture combines multiple deep learning techniques to improve image reconstruction.

### 1. Partial Convolution (PConv)

Partial Convolution processes only valid image regions by applying a mask to the input.

It helps prevent missing or damaged pixels from negatively affecting feature extraction.

### 2. Encoder

The encoder progressively extracts image features at different resolutions.

| Layer | Input Channels | Output Channels |
|---|---:|---:|
| Down 1 | 4 | 64 |
| Down 2 | 64 | 128 |
| Down 3 | 128 | 256 |
| Bottleneck | 256 | 512 |

The input consists of a three-channel RGB image and a one-channel mask.

### 3. Self-Attention

The bottleneck contains a Self-Attention module that captures relationships between spatial features.

This helps the model understand broader image context when reconstructing missing regions.

### 4. Attention Gates

Attention Gates are applied to encoder skip connections in the decoder.

They help the network focus on relevant features during image reconstruction.

### 5. Decoder

The decoder progressively upsamples extracted features and combines them with attention-filtered encoder features.

| Layer | Output Channels |
|---|---:|
| Decoder 3 | 256 |
| Decoder 2 | 128 |
| Decoder 1 | 64 |

### 6. Output Layer

The final convolutional layers generate a three-channel RGB image.

A Tanh activation function produces output values in the range `[-1, 1]`.

The final restoration combines the generated pixels with the original valid pixels to preserve unaffected image regions.

---

## 🔄 How It Works

The application follows the workflow below:

1. **Upload Image:** The user uploads an image through the Flask web interface.
2. **Preprocessing:** The uploaded image is converted to RGB and resized to `128 × 128`.
3. **Crack Mask Generation:** OpenCV generates a synthetic mask containing three randomly positioned curved crack segments.
4. **Image Masking:** The generated mask is applied to the image to simulate damage.
5. **Deep Learning Inference:** The masked image and corresponding validity mask are passed to the trained U-Net Generator.
6. **Image Reconstruction:** The model predicts the missing or damaged regions.
7. **Pixel Compositing:** Original undamaged pixels are preserved, while damaged regions are replaced with generated pixels.
8. **Display Results:** The application displays the original, damaged, and restored images.

### Workflow Diagram

```text
             Upload Image
                   |
                   v
          Image Preprocessing
             (128 x 128)
                   |
                   v
          Generate Crack Mask
                   |
                   v
            Apply Mask
                   |
                   v
          Masked/Damaged Image
                   |
                   v
          U-Net Generator
                   |
          +--------+--------+
          |                 |
          v                 v
     Encoder             Attention
          |                 |
          +--------+--------+
                   |
                   v
                Decoder
                   |
                   v
          Reconstructed Image
                   |
                   v
         Preserve Valid Pixels
                   |
                   v
           Restored Image
```

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Flask | Web application framework |
| PyTorch | Deep learning model development and inference |
| Torchvision | Image transformation utilities |
| NumPy | Numerical operations and image processing |
| OpenCV | Synthetic crack mask generation |
| Pillow (PIL) | Image loading, resizing, and saving |
| Scikit-image | PSNR and SSIM image quality metrics |
| Gunicorn | Production WSGI server |
| Render | Cloud deployment |

---

## 📂 Project Structure

```text
Image-Restoration-using-encoder-gamdeep-learning/
│
├── .github/
│   └── workflows/
│       └── static.yml
│
├── static/
│   └── uploads/
│       ├── orig_<filename>
│       ├── masked_<filename>
│       └── restored_<filename>
│
├── templates/
│   └── index.html
│
├── app.py
├── inference.py
├── generator.pth
├── Procfile
├── requirements.txt
└── README.md
```

### Important Files

| File | Description |
|---|---|
| `app.py` | Flask application responsible for handling image uploads and displaying restoration results. |
| `inference.py` | Contains the deep learning architecture, mask generation, preprocessing, and inference functions. |
| `generator.pth` | Trained PyTorch generator model weights. |
| `templates/index.html` | Frontend template for uploading and displaying images. |
| `requirements.txt` | Python dependencies required to run the project. |
| `Procfile` | Defines the application startup command for deployment platforms such as Render. |
| `static/uploads/` | Stores uploaded, masked, and restored images. |

---

## ⚙️ Installation and Setup

Follow these instructions to run Heritage AI locally.

### 1. Clone the Repository

```bash
git clone https://github.com/kushagrawho/Image-Restoration-using-encoder-gamdeep-learning.git
```

Navigate to the project directory:

```bash
cd Image-Restoration-using-encoder-gamdeep-learning
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment.

**Windows:**

```bash
venv\Scripts\activate
```

**macOS/Linux:**

```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Verify Model Weights

Ensure that the trained model file `generator.pth` is available in the project's root directory.

The application loads these weights during initialization.

### 5. Run the Application

```bash
python app.py
```

### 6. Open in Browser

Visit:

```text
http://127.0.0.1:5000
```

Upload an image and let Heritage AI generate its restored version.

---

## 📦 Dependencies

The project uses the following Python libraries:

```text
Flask==3.1.2
Flask-SocketIO==5.6.1
gunicorn==23.0.0
torch==2.8.0
torchvision==0.23.0
numpy==2.3.2
pillow==11.3.0
opencv-python==4.13.0.90
scikit-image==0.26.0
```

All dependencies can be installed using:

```bash
pip install -r requirements.txt
```

---

## 📊 Image Quality Evaluation

The project also includes a `calculate_metrics()` function in `inference.py` for evaluating restoration quality.

It supports two commonly used image quality metrics:

### Peak Signal-to-Noise Ratio (PSNR)

PSNR measures the difference between the original and restored images. A higher PSNR generally indicates lower reconstruction error.

### Structural Similarity Index (SSIM)

SSIM evaluates structural similarity between two images based on luminance, contrast, and structural information.

**Note:** These evaluation functions are implemented in the inference module but are not currently integrated into the Flask web interface.

---

## 🚀 Deployment

Heritage AI is deployed using **Render**, making the application accessible through a public URL.

**Live Application:** https://image-restoration-using-deeplearning.onrender.com/

The project uses Gunicorn as its production WSGI server through the `Procfile`.

The deployment includes the Flask application, trained PyTorch model, and required Python dependencies.

---

## 🔮 Future Improvements

Some potential improvements for future versions include:

- Support for higher-resolution image restoration.
- Train the model on real-world historical photographs and damaged image datasets.
- Improve crack detection using automatically generated or user-provided masks.
- Integrate PSNR and SSIM metrics into the web interface.
- Add downloadable restored images.
- Introduce GPU acceleration for faster inference.
- Add support for multiple image formats and batch restoration.
- Implement image enhancement, denoising, and colorization.
- Improve reconstruction quality using larger datasets and advanced inpainting architectures.

---

## ⚠️ Current Limitations

- Images are resized to `128 × 128` before inference, which limits restoration resolution.
- Crack masks are generated synthetically using random line segments.
- Restoration quality depends on the trained generator weights.
- PSNR and SSIM evaluation functions are not currently exposed through the web application.
- The current implementation uses CPU inference when loading the model.
- Uploaded and generated images are stored in the application's static upload directory.

---

## 👨‍💻 Author

**Kushagra**

GitHub: [@kushagrawho](https://github.com/kushagrawho)

Project Repository: [Image Restoration Using Deep Learning](https://github.com/kushagrawho/Image-Restoration-using-encoder-gamdeep-learning)

---

## ⭐ Support

If you find this project interesting or useful, consider giving the repository a ⭐ on GitHub!

Your support and feedback are appreciated.

---

**Heritage AI – Bringing Damaged Images Back to Life with Deep Learning.** 🏛️
