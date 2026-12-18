# PAN card tampering detection

Flask application that compares an image of a PAN card (Indian tax ID card) with a reference image and highlights the differences.

Learning project based on a Pianalytix tutorial.

## How it works

1. Both images are resized to the same size and converted to grayscale.
2. Their structural similarity (SSIM) is computed with scikit-image.
3. Differing areas are outlined with OpenCV, and the application displays the similarity percentage.

## Run the application

Original project versions: Python 3.6 to 3.8.

```bash
pip install -r requirements.txt
python app.py
```

Open http://127.0.0.1:5000 and upload an image from the `sample_data/` folder.

## Limitations

- The comparison uses a single reference image: it is not an authenticity check.
- The values in `config.py` are examples from the tutorial; do not use them in production.
