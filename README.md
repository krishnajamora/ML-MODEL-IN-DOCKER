# ML Model in Docker with Flask API

## Description
This project trains a Random Forest model on the Iris dataset and exposes it via a Flask REST API. The API is containerized using Docker.

## Features
- Train ML model using scikit-learn.
- Flask API for predictions.
- Docker container for easy deployment.
- Test predictions locally.

## Requirements
- Python 3.11
- Docker
- pip packages: flask, scikit-learn, joblib, numpy

## How to Run
1. Clone the repo.
2. Train model: `python train_model.py`
3. Build Docker image: `docker build -t ml-flask-api .`
4. Run Docker container: `docker run -p 5000:5000 ml-flask-api`
5. Test API with curl or Postman:
```bash
curl -X POST http://localhost:5000/predict -H "Content-Type: application/json" -d '{"features": [5.1,3.5,1.4,0.2]}'
