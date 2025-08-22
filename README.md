# oddball-code-challenge-repo-1755874380379

# Coding Challenge

## Problem Description

Hello,

In this challenge, you will be required to create and document a CI/CD job. Your task is to set up a pipeline that takes a simple web application from GitHub, builds a Docker image, pushes the image to AWS ECR and then deploys the image to an AWS ECS cluster using Terraform. 

## Requirements

- Set up a Dockerfile for a simple web application
- Write a GitHub Actions workflow that will build and push the Docker image to AWS ECR
- Write a Terraform script that will provision an AWS ECS cluster and deploy the Docker image
- The application should be accessible over the internet once deployed
- The CI/CD pipeline should be triggered on every push to the main branch of the repository

## Technical Specifications

You can use a simple "Hello, World!" Node.js application for this challenge. Starter code for the Node.js application and the GitHub Actions workflow are provided. You will need to fix any bugs in the provided code.

- `app.js`: A simple Node.js application
- `.github/workflows/main.yml`: A GitHub Actions workflow file

## Evaluation Criteria

- Correctness of the Dockerfile and the GitHub Actions workflow
- Correctness and efficiency of the Terraform scripts
- The web application is accessible over the internet once deployed
- Quality of the documentation for the CI/CD job

## Submission Instructions

Please submit your Dockerfile, GitHub Actions workflow, Terraform scripts and documentation as a pull request to this repository. Make sure the pull request is against the 'main' branch. 

Good luck!