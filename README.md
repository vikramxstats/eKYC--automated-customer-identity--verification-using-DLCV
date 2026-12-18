# eKYC: Automated Customer Identity Verification Using Deep Learning and Computer Vision

An eKYC prototype that combines **OpenCV, EasyOCR, DeepFace and FaceNet512** to automate key steps in customer identity verification using identity document images and uploaded photographs.

## Project Overview

Know Your Customer (KYC) is an important process used by financial institutions and other organisations to verify customer identities. Traditional KYC processes often involve manual document checking and identity verification.

This project explores how computer vision and deep learning can automate parts of this process.

The prototype processes an identity document image, extracts printed information using OCR, performs basic document validation, and compares the document photograph with a separately uploaded photograph using face verification.

## Objectives

- Preprocess identity document images to improve their readability.
- Extract printed information from documents using OCR.
- Validate extracted fields using predefined rules.
- Detect and extract face regions from document images.
- Compare two facial images using a pretrained FaceNet512 model.
- Generate basic verification results and flag potential issues for manual review.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| OpenCV | Image preprocessing, contour detection and face detection |
| NumPy | Numerical and image-array operations |
| Matplotlib | Image visualisation and histogram analysis |
| EasyOCR | Text detection and recognition |
| DeepFace | Face verification framework |
| FaceNet512 | Facial feature embedding model |
| Regular Expressions | Text extraction and field validation |

## Project Workflow

### 1. Image Input

The system takes two images:

- Identity document image.
- Separately uploaded customer photograph.

### 2. Image Preprocessing Using OpenCV

The document image is processed using different image-processing techniques:

- Colour-space conversion.
- Grayscale conversion.
- Mean filtering.
- Gaussian blurring.
- Histogram analysis.
- Binary thresholding.
- Otsu thresholding.
- Adaptive thresholding.
- Contour detection.

These operations help reduce image noise and identify important document regions.

### 3. Document Region Extraction

OpenCV's `findContours()` function identifies connected image boundaries.

The prototype selects the largest detected contour and extracts its bounding rectangular region for further processing.

### 4. Text Extraction Using EasyOCR

EasyOCR is used to detect and recognise printed English text from the extracted document region.

The OCR output includes:

- Recognised text.
- Text bounding boxes.
- Recognition confidence scores.

### 5. Document Validation

A Python-based validation module performs basic checks on the OCR output.

Implemented checks include:

- Text cleaning and normalisation.
- Extraction of fields such as name and ID number.
- Required-field validation.
- ID-number format checks.
- Date parsing and validation.
- OCR confidence checks.
- Bounding-box and layout checks.
- Masking sensitive values in displayed results.
- Verification summary generation.

The prototype supports configurable `student_id` and `generic_id` document profiles.

### 6. Face Detection

OpenCV's Haar Cascade classifier is used to detect faces in the extracted document region.

The implementation selects the largest detected face region and expands the crop to include additional facial context.

### 7. Face Verification Using DeepFace and FaceNet512

DeepFace provides an interface to the pretrained FaceNet512 model.

The two input images are compared using:

- Face detection.
- Facial feature representation.
- Face embedding comparison.
- Distance-based verification.

The model returns information including:

- Verification result.
- Distance score.
- Decision threshold.
- Model name.
- Face detector backend.

A smaller distance generally indicates more similar facial embeddings. The final decision depends on the model's configured threshold.

## Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/your-username/your-repository.git
cd your-repository
```

Replace the repository URL with your actual GitHub repository URL.

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it:

**Windows**

```bash
venv\Scripts\activate
```

**macOS / Linux**

```bash
source venv/bin/activate
```

### 3. Install dependencies

```bash
pip install opencv-python numpy matplotlib easyocr deepface jupyter
```

Depending on your Python environment and DeepFace version, additional compatible backend dependencies may be required.

### 4. Prepare input files

Place the required input images and Haar Cascade XML file in the appropriate working directory.

The notebook currently refers to these example files:

```text
student id.jpeg
avi photo.jpeg
haarcascade_frontalface_default.xml
```

Update the image paths in the notebook if your filenames or directory structure differ.

### 5. Run the notebook

```bash
jupyter notebook
```

Open:

`image_preprocessing_document_validation.ipynb`

Run the cells in sequence.

Note: EasyOCR and DeepFace may download pretrained model weights during their initial setup.

## Example Output

The prototype generates the following types of results:

- Preprocessed document images.
- Thresholded and contour-detected image regions.
- Extracted OCR text with confidence scores.
- Basic document-field validation results.
- OCR layout and confidence review information.
- Detected and extracted face regions.
- Face verification result and distance score.

## Model and Algorithm Details

### Image Processing

- Gaussian Blur: Reduces image noise and small intensity variations.
- Thresholding: Separates foreground and background.
- Otsu's Method: Automatically selects a global threshold.
- Adaptive Thresholding: Computes local thresholds.
- Contour Detection: Identifies boundaries of connected regions.

### OCR

EasyOCR performs text detection and recognition and provides bounding boxes and confidence scores for detected text.

### Face Verification

FaceNet512 generates a 512-dimensional facial embedding. DeepFace compares the facial representations and applies a distance threshold to produce a verification decision.

## Limitations

This project is an academic prototype and has several limitations:

- Selecting the largest contour does not guarantee correct document detection.
- OCR accuracy depends on image quality, lighting, orientation and text clarity.
- Field validation relies on predefined rules and regular expressions.
- Basic layout checks cannot establish document authenticity.
- Haar Cascade may struggle with rotated faces, poor lighting and difficult image conditions.
- Face verification does not establish whether the uploaded photograph belongs to a live person.
- The prototype does not independently verify document information against official issuer databases.
- The current implementation is not a complete production-ready eKYC system.

## Future Improvements

- Implement robust document boundary detection and perspective correction.
- Improve OCR accuracy through image-quality enhancement and document-specific processing.
- Integrate modern face detectors such as RetinaFace or MTCNN.
- Add facial landmark detection and alignment.
- Introduce presentation-attack detection and liveness verification.
- Evaluate face verification using FAR, FRR, ROC-AUC and EER.
- Add official document verification through authorised services where available.
- Develop a user-friendly web interface and secure document-processing pipeline.

## Applications

Potential application areas include:

- Digital banking and fintech.
- Customer onboarding.
- Educational institution identity verification.
- Digital service registration.
- Online account verification.

## Privacy and Security

Identity documents and facial photographs contain sensitive personal information. Real-world deployment should use appropriate consent, access controls, secure storage, encryption, data minimisation and applicable data-protection requirements.

Sample identity images should not be published in a public repository without appropriate permission and privacy safeguards.

## Conclusion

This project demonstrates how computer vision, OCR and deep learning can be combined to automate important stages of identity verification. It provides practical experience with image preprocessing, document text extraction, rule-based validation, face detection and deep-learning-based face verification.

**Developed using Python, OpenCV, EasyOCR, DeepFace and FaceNet512.**
