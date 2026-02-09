# QR Code Generator

This project allows you to generate QR codes simply using Python.

## Installation

1. Ensure Python is installed.
2. Install the required libraries:

```bash
pip install -r requirements.txt
```

## Usage

Run the `generate_qr.py` file to generate a QR code:

```bash
python generate_qr.py
```

The URL to be encoded and the output filename are statically defined within the code.

To change them, open `generate_qr.py` and modify the following lines:

```python
data = "https://github.com/emrahyilm4z"
filename = "qrcode.png"
```

When run, the program generates and saves the QR code based on these settings.
