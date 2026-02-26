Welcome to the snyk-container-security-scan wiki!

🔐 Snyk Container Security Scanning Guide
📌 Overview

This repository documents the process of performing container vulnerability scanning using Snyk CLI. The objective is to identify and remediate known security vulnerabilities in Docker images before deployment.

The scanning was performed on:
Docker Image: trivy-python-app:v1
Base OS: Debian GNU/Linux 13 (trixie)
Platform: linux/amd64

🛠 Prerequisites

Before running Snyk scans, ensure the following tools are installed:

Docker

Node.js (required for Snyk CLI)

Snyk CLI

🔑 Installation & Authentication
1️⃣ Install Snyk CLI
npm install -g snyk

Verify installation:

snyk --version

2️⃣ Authenticate Snyk
snyk auth

This opens a browser window for authentication.

🐳 Container Security Scan
Basic Scan
snyk container test trivy-python-app:v1 --file=Dockerfile

This scans:

OS packages

Base image vulnerabilities

Dependency risks

📊 Report Generation

We generated reports in three formats:

JSON Report (Automation)
snyk container test trivy-python-app:v1 \
--file=Dockerfile \
--json > snyk-container-report.json

SARIF Report (GitHub Security Integration)
snyk container test trivy-python-app:v1 \
--file=Dockerfile \
--sarif > snyk-container-report.sarif

Text Report (Readable Format)
snyk container test trivy-python-app:v1 \
--file=Dockerfile > snyk-container-report.txt

📈 Scan Summary

Dependencies Tested: 87

Total Vulnerabilities Found: 39

Vulnerabilities categorized by severity (Critical, High, Medium, Low)

Detailed findings are available in the generated report files.


