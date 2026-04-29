# Docker Lab: Containerizing a Three-Tier Application
**INET 4031 - Introductions to Systems**

This lab introduces Docker and Docker Compose by having you containerize a
real, multi-service application. You will package three components: Apache,
Flask, and MariaDB. These will be packaged into separate containers and wired together so they function as a complete application.

The application code and scaffolding are provided. Your job is to complete the Dockerfiles, verify the stack runs correctly, and document your work below.

> **Directions and explanations for this lab are on the repository Wiki.**
> Refer to the Wiki pages for step-by-step instructions.

---

*The sections below are for you to fill out. Replace each placeholder with your own content before submitting. Having a detailed README is the best practice for showing your work in future GitHub repositories.*

---

# Project Overview

This lab turns a ticket tracking application into a three-tier Docker setup. I connect to Apache, Apache sends the request to Flask, and Flask talks to MariaDB to get or save the ticket data. The point of the lab is to practice putting each part of an application into its own container and using Docker Compose to make them work together.

# Prerequisites

Before starting the lab, Docker and Docker Compose need to be installed on the VM. The VM also needs internet access so it can download the Docker images. I also need to create a .env file before running the project.

# Getting Started

First, clone the repository and move into the folder. Then copy .env.example to .env and fill in the database passwords. After that, run docker-compose up --build to build and start the containers. Once it finishes, go to http://<VM-IP> in a browser to see the application. If I want to stop everything, I can run docker-compose down. If I want to completely clear the database and start over, I can use docker-compose down -v.

# Configuration

The .env file stores the database settings and passwords that the project needs. It includes the database name, database user, database password, and the MariaDB root password. Since it has passwords in it, it should stay in .gitignore and not be uploaded to GitHub.

# Verification

I can check that everything is running by using docker-compose ps. The db and app containers should say healthy, and the web container should say up. I can also test the project in a browser. Going to http://<VM-IP> should open the page, /health should return a healthy message, and /api/tickets should show the ticket list. The easiest way to test everything is to run ./check-lab.sh. If everything is working correctly, it should say 9 passed, 0 failed.

# Feedback (Optional)

N/A

# Lab 13: Kubernetes with k3s

# Changes

The ticket tracking application from Lab 12 now runs in Kubernetes using k3s instead of Docker Compose. Apache, Flask, and MariaDB each run in their own pod and are managed by Deployments and Services. Kubernetes also handles things like restarting pods if one crashes, which makes it better for production use.

# Commands

kubectl apply -f k8s/

kubectl get pods -n ticket-app
kubectl get services -n ticket-app
kubectl get pvc -n ticket-app

# Access the Dashboard

http://192.168.56.2:30080

# Feedback

N/A Lab was straight forward