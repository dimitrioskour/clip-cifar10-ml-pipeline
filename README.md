# clip-cifar10-ml-pipeline
This project implements a complete, reproducible ML engineering pipeline for CIFAR-10 image classification using CLIP ViT-B/32 embeddings. 
The goal is to demonstrate modern ML engineering practices by separating feature extraction, model training, experiment tracking, data versioning, and deployment into clean, modular components.

Embeddings are generated on Google Colab using CLIP, then processed locally to train lightweight classifiers (Logistic Regression, SVM, etc.). 
The pipeline is orchestrated with DVC for reproducibility, MLflow for experiment tracking, and FastAPI for serving the final model as an inference API.

This repository showcases:
- Reproducible ML pipelines
- Embedding-based computer vision workflows
- Clean project structure and modular code
- Real-world ML engineering tools (DVC, MLflow, FastAPI)
- Practical deployment of a vision model without GPU requirements
