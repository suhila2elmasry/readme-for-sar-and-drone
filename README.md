# 🌌 Synthetic Aperture Radar (SAR) Analyzer — Flask Web App

This project is an interactive Flask-based web application for analyzing SAR (Synthetic Aperture Radar) .tif or .tiff datasets.
It allows users to upload SAR image files, visualize them in grayscale, inspect metadata, plot center line signal profiles, and compute their FFT spectrum to reveal dominant frequency components — all in a sleek, web-based dashboard.

## # 🚀 Features

✅ Upload & Process TIFF Files

Supports .tif and .tiff SAR datasets.

Automatically reads large files efficiently using tifffile with memory mapping.

✅ Visualization Dashboard

Displays grayscale SAR image (log-scaled intensity).

Plots the center-line signal (1D slice of pixel amplitude).

Generates and visualizes the FFT spectrum (frequency domain).

✅ Metadata Extraction

Displays key TIFF metadata (dimensions, tags, and geotags).

Summarized neatly in a responsive table.

✅ Interactive Front-End

Built using HTML, Bootstrap, and JavaScript (with fetch() for live communication).

Real-time loading indicators and dynamic visualization rendering.

✅ Error Handling

Catches TIFF read errors, invalid file formats, and dimensional inconsistencies.

Provides detailed debug logs for developers. 
## 🧠 How It Works

User Uploads a .tif/.tiff SAR dataset.

Flask Backend saves and parses it using tifffile.

The app extracts metadata and reads image intensity values.

A center line (horizontal slice) is taken for signal analysis.

The FFT (Fast Fourier Transform) is computed using scipy.fft.

All visualizations are generated with Matplotlib, converted to Base64, and rendered dynamically on the web interface. 

![alt](https://github.com/suhila2elmasry/readme-for-sar-and-drone/raw/main/sar%20upload.png
)


## # 📊 Example Outputs
🛰️ SAR Image (Gray Intensity)

Shows radar backscatter intensity in decibels (dB).

📈 Center Line Signal

1D amplitude profile extracted from the middle row of the SAR image.

🔊 FFT Spectrum

Frequency-domain representation with detected dominant frequency displayed.

![alt](https://github.com/suhila2elmasry/readme-for-sar-and-drone/raw/main/sar%20output.png)






# 🚁 Drone Sound Detector (YAMNet Model)

This project is a **Flask-based web application** that detects and classifies drone sounds using **Google’s YAMNet model**, a pre-trained deep learning audio classifier developed by Google Research.

It provides an **interactive dashboard** that allows users to upload an audio file and visualize detection results in real-time — identifying sounds as **Drone**, **Bird**, or **Noise** categories with confidence scores and class breakdowns.

---

## 🧠 Project Overview

The app uses **YAMNet**, a TensorFlow model trained on AudioSet, to analyze sound events and classify them into 521 audio classes.  
For this project, the focus is narrowed to three main categories relevant to aerial and environmental sound detection:

- 🛩️ **Drone**
- 🐦 **Bird**
- 🔇 **Noise**

---
## 🖥️ Features

✅ Real **YAMNet-based sound classification**  
✅ Flask backend for model inference  
✅ Frontend dashboard with Bootstrap styling   
✅ Real-time confidence visualization  
✅ Category and sub-class score breakdowns  
✅ Responsive and modern interface 

## ⚙️ How It Works

1. **Upload an audio file** from the web interface.  
2. The Flask backend:
   - Loads the **YAMNet model**.
   - Preprocesses the audio file (resampling, waveform extraction, normalization).
   - Runs the model to obtain embeddings and class scores.
   - Aggregates class scores into:
     - **Drone-related** sounds
     - **Bird-related** sounds
     - **Noise/background** sounds
3. The frontend displays:
   - Category confidence bars
   - Individual class probabilities
   - Top YAMNet detections
   - File information (type, size, analysis time)

![alt](https://github.com/suhila2elmasry/readme-for-sar-and-drone/raw/main/audio%20upload.png)

 ## # 📊 Example Outputs

![alt](https://github.com/suhila2elmasry/readme-for-sar-and-drone/raw/main/drone%20detection.png)
![alt](https://github.com/suhila2elmasry/readme-for-sar-and-drone/raw/main/not%20drone%20detection.png)
