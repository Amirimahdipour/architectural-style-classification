# architectural-style-classification
An AI course project for architectural style recognition using images.
# Architectural Style Classification

An AI course project for classifying architectural styles from images using TensorFlow/Keras.

## Classes
- modern
- gothic
- classical
- renaissance
- iranian_traditional

## Dataset Structure
Place images in this folder structure:

data/
  train/
    modern/
    gothic/
    classical/
    renaissance/
    iranian_traditional/
  val/
    modern/
    gothic/
    classical/
    renaissance/
    iranian_traditional/
  test/
    modern/
    gothic/
    classical/
    renaissance/
    iranian_traditional/

## Setup (Windows)
```bash
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
