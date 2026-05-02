#🧠 NeuroRest AI: Intelligent Sleep Apnea & Stress Risk Analyzer

NeuroRest AI is an end-to-end deep learning system designed to analyze sleep health and predict stress levels using physiological and lifestyle data. The project leverages a PyTorch-based Multi-Task Neural Network to simultaneously perform:

🛌 Sleep Disorder Classification (None, Insomnia, Sleep Apnea)
📈 Stress Level Prediction (Regression)

Unlike traditional single-task models, NeuroRest AI uses a shared representation learning approach, improving efficiency and capturing deeper relationships between health indicators.

🚀 Key Features
Multi-Task Learning Architecture
Shared backbone with dual heads for classification and regression
Robust Data Pipeline
Feature engineering (e.g., Blood Pressure split into systolic/diastolic)
Label encoding for categorical variables
StandardScaler normalization for stable training
Improved Model Reliability
❌ Eliminated data leakage (no target leakage in inputs)
✅ Batch Normalization for convergence stability
✅ Dropout (25%) to reduce overfitting
Modern Training Strategy
Optimizer: AdamW
Scheduler: Cosine Annealing
Balanced multi-task loss (Classification + Regression)
Interactive Web Interface
Built with Gradio for real-time predictions and health insights
Cloud Deployment
Hosted on Hugging Face Spaces

👉 Live Demo:
https://huggingface.co/spaces/ZohaSarwar/NeuroRest-AI

🧱 System Architecture
Data Layer → Preprocessing → Multi-Task Neural Network → Gradio Interface
Input: 11 health & lifestyle features
Backbone: Fully Connected Layers (128 → 64 → 32)
Outputs:
Classification Head (Sleep Disorder)
Regression Head (Stress Level)
📊 Model Performance
Sleep Disorder Classification Accuracy: 66.67%
Stress Prediction R² Score: 0.8286
RMSE: 0.7331
⚠️ Challenges & Improvements
Prevented data leakage by removing target variables from input
Stabilized training using feature scaling + BatchNorm
Balanced multi-task learning using weighted loss functions
🛠️ Tech Stack
Python, PyTorch – Model development
Scikit-learn, Pandas, NumPy – Data processing
Gradio – Web interface
Hugging Face Spaces – Deployment
👥 Contributors
Aneeq Kamran
Eliza Nadeem
Rahmeen Nabeel
Zoha Sarwar
