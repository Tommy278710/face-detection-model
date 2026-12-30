# Face Detection with OpenCV

A small computer vision project that detects frontal faces in images using OpenCV's Haar cascade classifier.

## Method

The notebook loads an image, converts it to grayscale and applies a pre-trained frontal-face cascade. Detected regions are marked on a copy of the original image.

## Run the Notebook

Open [face_detection_haar_cascade.ipynb](face_detection_haar_cascade.ipynb) in Google Colab or Jupyter.

For a local environment, install the dependencies:

```bash
pip install -r requirements.txt
```

The notebook uses Google Colab's upload interface. For local Jupyter use, replace the upload cell with a local image path.

## Limitations

Haar cascade detection is most reliable on clear, front-facing images. Results can be affected by lighting, face angle, image resolution and partial obstruction. This project detects face regions; it does not identify people.

## Repository

[View source code](https://github.com/Tommy278710/face-detection-model)
