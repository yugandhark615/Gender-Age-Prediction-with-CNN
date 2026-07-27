# Age and Gender Prediction Using CNN

## 📌 Project Overview

The **Age and Gender Prediction Using CNN** project is a desktop application that predicts a person's **age group** and **gender** from an input image using **Convolutional Neural Networks (CNNs)**. The application provides a simple and interactive graphical interface built with **Tkinter**, allowing users to upload images and instantly receive predictions.

This project demonstrates the practical application of **Deep Learning**, **Computer Vision**, and **Python GUI development** by integrating trained CNN models into a user-friendly desktop application.

---

## 🚀 Features

- Predicts **Gender** (Male/Female)
- Predicts **Age Group**
- User-friendly graphical interface using Tkinter
- Upload images from the local system
- Real-time prediction results
- Fast and accurate image processing
- Easy to use for beginners

---

## 🛠️ Technologies Used

- Python
- Convolutional Neural Network (CNN)
- OpenCV
- Tkinter
- NumPy
- Pillow (PIL)

---

## 📂 Project Structure

```
Age-Gender-Prediction/
│
├── models/
│   ├── age_model.h5
│   └── gender_model.h5
│
├── images/
│
├── gui.py
├── predict.py
├── train.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

## ⚙️ How It Works

1. The user launches the application.
2. An image is selected using the Tkinter interface.
3. The image is preprocessed (resize, normalization, etc.).
4. The CNN model extracts facial features.
5. The trained models predict:
   - Gender
   - Age Group
6. The prediction is displayed on the screen.

---

## 🧠 CNN Workflow

```
Input Image
      │
      ▼
Image Preprocessing
      │
      ▼
Face Detection
      │
      ▼
CNN Feature Extraction
      │
      ▼
Age Prediction Model
      │
      ▼
Gender Prediction Model
      │
      ▼
Display Results in Tkinter GUI
```

---

## 💻 Installation

### Clone the Repository

```bash
git clone https://github.com/yourusername/Age-Gender-Prediction.git
```

### Navigate to the Project

```bash
cd Age-Gender-Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Application

```bash
python gui.py
```

---

## 📊 Model Details

### Gender Classification

- CNN-based Binary Classification
- Output:
  - Male
  - Female

### Age Prediction

The CNN predicts one of the predefined age groups:

- 0–2
- 4–6
- 8–12
- 15–20
- 25–32
- 38–43
- 48–53
- 60–100

---

## 📸 GUI

The application allows users to:

- Upload an image
- Display the selected image
- Predict Age
- Predict Gender
- View prediction results instantly

---

## 📦 Requirements

```
Python 3.9+
opencv-python
numpy
Pillow
tkinter
tensorflow
keras
```

Install manually:

```bash
pip install opencv-python numpy Pillow tensorflow keras
```

---

## 🎯 Applications

- Smart Surveillance Systems
- Human-Computer Interaction
- Demographic Analysis
- Retail Analytics
- Attendance Systems
- AI-based Monitoring Systems

---

## 📈 Future Enhancements

- Webcam Live Detection
- Multiple Face Detection
- Improved CNN Accuracy
- Support for More Age Categories
- Mobile Application Integration
- Cloud-Based Prediction API

---

## 🤝 Contributing

Contributions are welcome!

1. Fork the repository
2. Create a new feature branch
3. Commit your changes
4. Push the branch
5. Create a Pull Request

---

## 📄 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**K Yugandhar**

B.Tech - Computer Science and Engineering (AI & ML)

Passionate about Artificial Intelligence, Machine Learning, Computer Vision, and Python Development.

---

## ⭐ Support

If you found this project useful, consider giving it a **⭐ Star** on GitHub.