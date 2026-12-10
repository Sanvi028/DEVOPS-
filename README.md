# DevOps Capstone Project – Customer Account Microservice

A RESTful customer account microservice developed as part of the IBM DevOps and Software Engineering learning program.

## Overview

This project focuses on developing and deploying a customer account microservice for an e-commerce application. The service provides REST APIs to create, retrieve, update, delete, and list customer accounts.

The project demonstrates important DevOps and software engineering practices, including Agile development, Test-Driven Development (TDD), Continuous Integration (CI), application security, containerisation, Kubernetes deployment, and Continuous Delivery (CD).

**Project Type:** DevOps and Software Engineering Capstone  
**Domain:** Software Engineering / Cloud Computing / DevOps  
**Backend:** Python and Flask  
**Database:** PostgreSQL  

## Features

- Create new customer accounts.
- Retrieve an account using its ID.
- Update existing customer information.
- Delete customer accounts.
- Retrieve a list of all customer accounts.
- Validate API requests and handle errors.
- Apply security headers and CORS policies.
- Automate testing and deployment workflows.

## Technology Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Backend Framework | Flask |
| Database | PostgreSQL |
| API Architecture | REST |
| Version Control | Git and GitHub |
| Unit Testing | Nose |
| Code Linting | Flake8 |
| Test Methodology | Test-Driven Development |
| Containerisation | Docker |
| Container Orchestration | Kubernetes / OpenShift |
| Container Registry | IBM Cloud Container Registry |
| CI | GitHub Actions |
| CD | Tekton |

## Project Architecture

The application follows a modular structure based on the Model-View-Controller (MVC) pattern.

- **Models:** Handle database operations and business logic.
- **Routes:** Define REST API endpoints and process incoming requests.
- **Common:** Contains shared utilities, logging and error handling.
- **Tests:** Contains automated test cases for application functionality.

## REST API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/accounts` | Create an account |
| GET | `/accounts` | Retrieve all accounts |
| GET | `/accounts/{id}` | Retrieve a specific account |
| PUT | `/accounts/{id}` | Update an account |
| DELETE | `/accounts/{id}` | Delete an account |

### Account Data Model

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Unique account identifier |
| name | String | Customer name |
| email | String | Customer email |
| address | String | Customer address |
| phone_number | String | Customer phone number |
| date_joined | Date | Account creation date |

## DevOps Implementation

### 1. Agile Development and Scrum
- Organised project requirements into user stories.
- Used sprint planning to divide development into manageable tasks.
- Tracked progress using a Kanban board.
- Defined acceptance criteria for individual tasks.

### 2. REST API Development and TDD
- Implemented CRUD operations using Flask.
- Followed the Test-Driven Development approach.
- Created automated unit tests for API functionality.
- Improved code coverage through additional test cases.

### 3. Continuous Integration and Security
- Configured GitHub Actions for automated build and test workflows.
- Used Flake8 for Python code quality checks.
- Integrated Flask-Talisman for security headers and HTTPS enforcement.
- Configured Cross-Origin Resource Sharing (CORS).

### 4. Docker and Kubernetes Deployment
- Created a Dockerfile to package the application.
- Built and tagged Docker images.
- Used Kubernetes/OpenShift deployment configurations.
- Configured application replicas, services, routes and environment variables.

### 5. Automated Continuous Delivery
- Created a Tekton pipeline to automate deployment.
- Integrated repository cloning, linting, testing, image building and deployment tasks.
- Used Buildah for container image creation.
- Used OpenShift client tasks for deployment.

## CI/CD Workflow

The automated delivery process follows this sequence:

1. Source code is stored in GitHub.
2. GitHub Actions performs continuous integration checks.
3. Automated tests validate application functionality.
4. Flake8 checks code quality.
5. Docker images are built and stored in a container registry.
6. Tekton executes the deployment pipeline.
7. The application is deployed to Kubernetes/OpenShift.

## Repository Structure

```text
.
├── service/
│   ├── common/
│   ├── config.py
│   ├── models.py
│   └── routes.py
├── tests/
│   ├── factories.py
│   ├── test_cli_commands.py
│   ├── test_models.py
│   └── test_routes.py
├── deploy/
├── tekton/
├── .github/
│   └── workflows/
├── setup.cfg
├── Dockerfile
└── README.md
```

## Learning Outcomes

This project provides practical exposure to:

- REST API development using Python and Flask.
- Relational database integration with PostgreSQL.
- Version control and collaborative development using GitHub.
- Automated testing and code quality checks.
- Application security practices.
- Docker containerisation.
- Kubernetes and OpenShift deployment.
- CI/CD automation using GitHub Actions and Tekton.

## Acknowledgements

This project is based on the IBM DevOps and Software Engineering Capstone learning exercise.

Original project repository:  
https://github.com/christian-schw/devops-capstone-project

IBM Developer Skills Network:  
https://github.com/ibm-developer-skills-network/aolwx-devops-capstone-template

The original project and its contributors are acknowledged for the foundational material.

## Maintainer

Sanvi Ingle

