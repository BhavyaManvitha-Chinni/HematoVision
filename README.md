🩸 HematoVision – Advanced Blood Cell Classification with Deep Learning

HematoVision is an AI-driven web application designed to classify blood cell images using deep learning. Powered by the MobileNetV2 transfer learning model, the system can accurately identify different categories of white blood cells and provide instant predictions through an easy-to-use interface. This tool can support early detection and analysis of blood-related disorders.

🔍 Key Features

Detects and classifies 4 major types of white blood cells:

Eosinophils

Lymphocytes

Monocytes

Neutrophils

Developed using MobileNetV2 for efficient and accurate classification

Backend implemented with Flask for seamless prediction serving

User-friendly web interface for uploading blood smear images

Includes performance evaluation through:

Confusion Matrix

Accuracy and other classification metrics

📁 Project Directory Overview

Backend Code/
Contains the Flask server, API logic, and prediction handling.

Frontend Pages/
Includes HTML templates such as the homepage and results display page.

Model Training/
Consists of training notebooks, model architecture, and the saved .h5 trained model.

Documentation/
Contains project report, demo video, and additional supporting materials.

⚙️ System Requirements

To run this project, ensure you have:

Python 3.8 or higher

TensorFlow

Flask

OpenCV

NumPy

Matplotlib

🚀 How to Run the Application

Execute the following commands:

cd Backend\ Code
python app.py


Once started, open your browser and upload a blood cell image to view predictions instantly.