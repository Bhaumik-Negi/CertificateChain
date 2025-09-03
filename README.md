# CertificateChain – Blockchain-Based Certificate Verification

## Description
A Python-based system to issue and verify academic certificates using a simulated blockchain with OCR and hashing.

## Technologies
Python, Streamlit, Tesseract OCR, OpenCV, Pillow, SHA-256, JSON

## Features
- Secure certificate issuance with hash-based blockchain storage
- Certificate verification via uploaded image
- Interactive Streamlit UI with blockchain explorer
- Tamper-evident storage of certificate proofs

## Setup
1. Install Python 3.x
2. Install dependencies: `pip install -r requirements.txt`
3. Ensure Tesseract OCR is installed and in your PATH
4. Run the app: `streamlit run app.py`
5. Use sample data in `sample_data/` for testing

## Sample Data
- `sample_certificate.png` – Example certificate for testing
- `blockchain.json` – Sample blockchain data
