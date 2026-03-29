# PROJECT: Speech Emotion Recognition  
**BY:** [Your Name]  
**VERSION:** V11 (Robust Multi-Dataset Model)

---

## FINAL MODEL ACCURACY
**Test Accuracy:** 85.75%

---

## 1. PROJECT OVERVIEW
This project is a robust, 6-emotion classifier (angry, disgust, fearful, happy, neutral, sad)
that was trained on a massive, diverse, and augmented dataset of over 31,000 samples.

The model was built to solve the "Domain Mismatch" problem, where a model trained
on one clean dataset (like RAVDESS) fails to perform in the real world (like on
a different dataset or a live microphone).

This "V11" model is a "generalist" trained on four major datasets:

- RAVDESS  
- TESS  
- SAVEE  
- CREMA-D  

To make the datasets compatible, the 'calm' and 'surprised' emotions were
intentionally removed, turning this into a 6-emotion classifier.

---

## 2. FILES IN THIS ZIP

- **train_cnn_v11_final.py** – The "factory" script. This is my "proof of work" that shows
  how I built the data pipeline, parsed all 4 datasets, and trained the final model.

- **test_file_v11_final.py** – My "Proof of Accuracy" script. Use this to validate the 85.75% accuracy.

- **live_demo_v11_final.py** – The "Live Demo" script that uses the microphone.

- **emotion_cnn_model_v11_final.keras** – The final, trained 85.75% accurate model "brain".

- **cnn_scaler_v11_final.pkl** – The scaler tool, required by the demo scripts.

- **cnn_label_encoder_v11_final.npy** – The label "answer key," required by the demo scripts.

- **requirements.txt** – A list of all libraries needed to run the project.

- **README.txt** – This file.

---

## 3. HOW TO RUN

### Install Dependencies:
```bash
pip install -r requirements.txt
```

### Run the "Proof of Accuracy" (Recommended First Step):
This test runs the V11 model against clean audio files from the RAVDESS dataset.
It proves the model's 85.75% accuracy is real.

```bash
python test_file_v11_final.py
```

### Run the "Live Demo":
This script loads the same 85.75% model and uses your microphone.

```bash
python live_demo_v11_final.py
```
(Press **ENTER** to record)

---

## 4. FINAL PROJECT FINDINGS
The final V11 model is 85.75% accurate on its held-out test data.

This was a major success, as it proves that combining diverse datasets and
using augmentation (noise + pitch shift) is the correct way to build a robust model.

The live demo (live_demo_v11_final.py) will show "Domain Mismatch." My voice
and microphone are a "new domain" the model wasn't trained on. It will
often confuse my low-pitched "happy" voice with "sad" or "neutral" because
their acoustic fingerprints are similar.

This is not a bug. This is the key finding: the model is 85.75% accurate,
but its real-world performance is limited by the data it was trained on.
The next step to create a commercial-grade product would be to re-train
this model on a new, massive dataset of "dirty" audio collected from
thousands of real-world microphones.
