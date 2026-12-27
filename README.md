# Insurance Premium Prediction System

A machine learning application that predicts insurance premiums from user-provided information. The project focuses not only on training an ML model but also on making it accessible through an API and deploying it using Docker and AWS.

## Overview

The goal of this project was to take a machine learning model beyond a local Python environment and make it available as a deployable application.

I trained a model to estimate insurance premiums, developed REST APIs with FastAPI, containerized the application using Docker, and deployed the backend on AWS.

## Live Project

- **Live Application:** http://3.27.25.40:8000/
- **Swagger API Documentation:** https://lnkd.in/dusXn9ux
- **GitHub Repository:** https://lnkd.in/dEeu6f76
- **Docker Hub Image:** https://lnkd.in/d7RWwR8w

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Pandas & NumPy | Data handling and numerical operations |
| Scikit-learn | Model training and prediction |
| FastAPI | REST API development |
| Pydantic | Request and response validation |
| Docker | Application containerization |
| AWS Cloud | Application deployment |
| Swagger UI | API testing and documentation |

## Key Features

- Predicts insurance premiums using a trained machine learning model.
- Provides REST API endpoints through FastAPI.
- Uses structured request and response schemas.
- Packages the application into a Docker container.
- Publishes the Docker image on Docker Hub.
- Hosts the backend application on AWS.
- Provides interactive API documentation through Swagger UI.

## How It Works

The application follows a straightforward ML deployment workflow:

1. User provides the required information.
2. The API receives and validates the input.
3. The trained ML model processes the input.
4. The model generates a predicted insurance premium.
5. The API returns the prediction as a response.

## Application Architecture

```text
User Input
    |
    v
FastAPI Application
    |
    v
Input Validation
    |
    v
Trained ML Model
    |
    v
Premium Prediction
    |
    v
API Response
```

## Running the Project Locally

### 1. Clone the repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

### 2. Create a virtual environment

```bash
python -m venv venv
```

Activate it on Windows:

```bash
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Start the FastAPI server

```bash
uvicorn main:app --reload
```

If your FastAPI file has a different name, replace `main` with the appropriate filename.

### 5. Open Swagger UI

Visit:

```text
http://127.0.0.1:8000/docs
```

You can explore and test the available API endpoints there.

## Docker

The application was containerized using Docker to make it easier to package and run consistently across environments.

The Docker image is available on Docker Hub:

https://lnkd.in/d7RWwR8w

## What I Learned

Working on this project gave me practical experience with the complete ML deployment process.

Some important takeaways:

- Connecting a trained ML model with a backend API.
- Designing and testing REST API endpoints.
- Validating incoming data using structured schemas.
- Creating and publishing Docker images.
- Deploying a backend application on AWS.
- Debugging deployment and frontend integration issues.

## Future Improvements

- Improve model performance through further experimentation.
- Add a user-friendly frontend.
- Implement better input validation and error handling.
- Monitor application performance after deployment.

## Author

**Yash Geed**

B.Tech – Artificial Intelligence & Data Science

- GitHub: https://github.com/yashgeed-AI-DS
- LinkedIn: https://www.linkedin.com/in/yash-geed-64a263408/

---

*This project was developed as a practical exploration of machine learning model development, API integration, containerization, and cloud deployment.*
