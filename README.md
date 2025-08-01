# 🚨 Accident Detection System using CNN

![Python](https://img.shields.io/badge/python-3.10-blue.svg)
![TensorFlow](https://img.shields.io/badge/TensorFlow-2.x-orange.svg)
![Flask](https://img.shields.io/badge/Flask-web--app-green.svg)
![License](https://img.shields.io/badge/license-MIT-lightgrey.svg)

This is a deep learning-based web application that detects whether an uploaded image shows an **accident** or **non-accident** scene using a Convolutional Neural Network (CNN) with **MobileNetV2** and Flask.

---

## 📁 Project Structure

project/ ├── app.py                 # Flask web application ├── train_model.py         # CNN model training script ├── model/ │   └── accident_model.h5  # Trained model ├── dataset/ │   ├── train/ │   └── validation/ ├── static/ │   ├── style.css          # CSS styles │   └── photohtml.jpg      # Background image ├── templates/ │   └── index.html         # Frontend HTML

---

## 🔧 Technologies Used

- Python
- TensorFlow / Keras
- Flask
- MobileNetV2
- HTML + CSS

---

## 💻 How to Run

### 1. Clone the repository
```bash
git clone https://github.com/Ramyanakka10/Accident-detection-System-using-CNN.git
cd Accident-detection-System-using-CNN

2. Install dependencies

pip install tensorflow flask numpy pillow

3. Run the Flask app

python app.py

4. Open in browser

http://127.0.0.1:5000/


---

🧠 Model Training

To retrain the model (optional):

python train_model.py


---

👩‍💻 Author

Ramya Nakka
GitHub: @Ramyanakka10


---

📜 License

This project is for educational use. You can use and modify it with credit.
