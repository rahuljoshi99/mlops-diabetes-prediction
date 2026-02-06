🩺 Diabetes Prediction Model – MLOps Implementation (FastAPI + Docker + Kubernetes)
Author: Rahul Joshi
GitHub: @rahuljoshi99
Date: February 2024

📋 Project Overview
This project demonstrates a complete MLOps pipeline for deploying a machine learning model to predict diabetes risk. The implementation covers the entire lifecycle from model training to production deployment using modern DevOps practices.

🎯 Objectives
Implement an end-to-end MLOps workflow

Containerize ML model for consistent deployment

Create scalable API infrastructure with FastAPI

Orchestrate deployment using Kubernetes

Document the complete production pipeline

📊 Model Details
Algorithm: Random Forest Classifier
Dataset: Pima Indians Diabetes Dataset
Features: Pregnancies, Glucose, BloodPressure, BMI, Age
Target: Diabetes diagnosis (0 = No, 1 = Yes)
Accuracy: ~78% (varies based on train/test split)

🛠️ Technology Stack
Component	Technology	Purpose
ML Framework	Scikit-learn	Model training and evaluation
API Framework	FastAPI	REST API development
Containerization	Docker	Environment consistency
Orchestration	Kubernetes	Scalable deployment
Language	Python 3.9+	Implementation
Package Manager	pip	Dependency management
🚀 Getting Started
Prerequisites
bash
# Verify installations
```
python --version  # Python 3.9+
docker --version  # Docker 20.10+
kubectl version   # Kubernetes CLI
```
1. Clone and Setup
bash
# Clone repository
```
git clone https://github.com/rahuljoshi99/mlops-diabetes-prediction.git
cd mlops-diabetes-prediction
```
# Create virtual environment
```
python -m venv venv
```
# Activate environment
# Linux/Mac:
```
source venv/bin/activate
```
# Windows:
```
venv\Scripts\activate
```
# Install dependencies
```
pip install -r requirements.txt
```
2. Model Training
bash
# Train the model
```
python train.py
```

# Expected output
```
# Model Accuracy: 0.78
# Model saved to models/diabetes_model.pkl
```
3. Local API Development
bash
# Start FastAPI server
```
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

# API will be available at: http://localhost:8000
# Interactive docs: http://localhost:8000/docs

4. Test the API
bash
# Using curl
```
curl -X POST "http://localhost:8000/predict" \
  -H "Content-Type: application/json" \
  -d '{
    "Pregnancies": 2,
    "Glucose": 130,
    "BloodPressure": 70,
    "BMI": 28.5,
    "Age": 45
  }'
```
# Expected response
```
{
  "prediction": 0,
  "probability": 0.23,
  "interpretation": "Not Diabetic",
  "confidence": "High"
}
```
🐳 Docker Deployment
Build Docker Image
bash
# Build the image
```
docker build -t diabetes-prediction:latest .
```
# Verify image creation
```
docker images | grep diabetes-prediction
```
Run Container
bash
# Run the container
```
docker run -d -p 8000:8000 --name diabetes-api diabetes-prediction:latest
```
# Check container status
```
docker ps
```
# View logs
```
docker logs diabetes-api
```
# Test the containerized API
```
curl http://localhost:8000/health
```
Push to Container Registry (Optional)
bash
# Tag for Docker Hub
```
docker tag diabetes-prediction:latest rahuljoshi99/diabetes-prediction:latest
```
# Login to Docker Hub
```
docker login
```
# Push image
```
docker push rahuljoshi99/diabetes-prediction:latest
```
☸️ Kubernetes Deployment
1. Create Kubernetes Resources
bash
# Apply deployment
```
kubectl apply -f k8s/deployment.yaml
```
# Apply service
```
kubectl apply -f k8s/service.yaml
```
# Verify deployment
```
kubectl get pods
kubectl get services
```
2. Access the Application
bash
# Get service URL
```
kubectl get svc diabetes-prediction-service
```
# For LoadBalancer type, get external IP
# For NodePort type, use: http://<node-ip>:<node-port>

# Port forward for local testing
```
kubectl port-forward svc/diabetes-prediction-service 8080:80
```
📁 Project Structure
text
mlops-diabetes-prediction/
├── app/
│   ├── main.py              # FastAPI application
│   └── model.py             # Model loading and inference
├── k8s/
│   ├── deployment.yaml      # Kubernetes deployment config
│   └── service.yaml         # Kubernetes service config
├── models/
│   └── diabetes_model.pkl   # Trained model (generated)
├── data/
│   └── diabetes.csv         # Dataset
├── train.py                 # Model training script
├── requirements.txt         # Python dependencies
├── Dockerfile              # Docker configuration
├── .gitignore              # Git ignore rules
├── LICENSE                 # MIT License
└── README.md               # This file
🔧 API Endpoints
Method	Endpoint	Description
GET	/	API welcome and documentation
GET	/health	Health check endpoint
POST	/predict	Make diabetes prediction
GET	/docs	Interactive API documentation (Swagger UI)
GET	/redoc	Alternative API documentation
📈 Model Performance Metrics
python
# Sample performance from training
{
    "accuracy": 0.78,
    "precision": 0.76,
    "recall": 0.68,
    "f1_score": 0.72,
    "roc_auc": 0.85
}
🧪 Testing
bash
# Run unit tests
pytest tests/

# Test API endpoints
python test_api.py

# Load testing (optional)
locust -f locustfile.py
🔒 Security Considerations
Input validation on API endpoints

Environment variables for sensitive data

Docker image scanning

Kubernetes security contexts

Rate limiting implementation (recommended)

📊 Monitoring (Future Enhancements)
Logging: Structured logging with JSON format

Metrics: Prometheus integration for API metrics

Tracing: OpenTelemetry for request tracing

Alerting: Alerts for model drift or API errors

🤝 Contributing
Fork the repository

Create a feature branch (git checkout -b feature/improvement)

Commit changes (git commit -m 'Add some improvement')

Push to branch (git push origin feature/improvement)

Open a Pull Request

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

🙏 Acknowledgments
Dataset: Pima Indians Diabetes Dataset from UCI Machine Learning Repository

Inspiration: Based on concepts from Abhishek Veeramalla's MLOps tutorial

Tools: FastAPI, Docker, Kubernetes, and Scikit-learn communities

Learning Resources: Various MLOps articles, documentation, and tutorials

🔗 References
FastAPI Documentation

Docker Documentation

Kubernetes Documentation

Scikit-learn Documentation

MLOps Principles and Best Practices
