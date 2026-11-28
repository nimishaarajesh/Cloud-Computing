# Scalable Cloud-Based API for Financial Risk Analysis and Trading Strategy Optimisation

## Project Overview

This project develops a scalable, cloud-based API for financial risk assessment and trading strategy optimisation using Monte Carlo simulations.

The solution combines Google Cloud Platform (GCP) and Amazon Web Services (AWS) to process financial analysis requests, calculate risk metrics and provide trading-related profit and loss insights.

Google App Engine hosts the application interface and API endpoints, while AWS services handle computational workloads, serverless execution and data storage.

## Project Objectives

- Develop a cloud-based API for financial risk assessment.
- Apply Monte Carlo simulations to analyse potential trading outcomes.
- Calculate Value at Risk (VaR) at 95% and 99% confidence levels.
- Analyse trading signals and profit/loss results.
- Integrate cloud services to support scalable computation and data management.
- Evaluate infrastructure costs under different usage assumptions.

## Cloud Architecture

The project uses a hybrid cloud architecture involving Google Cloud Platform and AWS.

### Google Cloud Platform

**Google App Engine (GAE)**
- Hosts the application interface and API endpoints.
- Provides an accessible web-based interface.
- Supports automatic scaling based on user demand.

### Amazon Web Services

**AWS API Gateway**
- Routes HTTP requests from the GCP application to the appropriate AWS services.

**AWS Lambda**
- Handles serverless execution and computational tasks.
- Coordinates EC2 warm-up operations.
- Manages interactions with AWS S3.

**Amazon EC2**
- Provides scalable compute resources for parallel risk analysis.
- Supports computationally intensive workloads.
- Uses Lambda-managed warm-up operations to initialise instances.

**Amazon S3**
- Stores input data and analysis results.
- Supports data retrieval and audit requirements.

## Analytical Approach

### Monte Carlo Simulation and Financial Risk Analysis

The API processes trading-related inputs and performs financial risk analysis using Monte Carlo simulations.

The analysis includes:
- 95% Value at Risk (VaR)
- 99% Value at Risk (VaR)
- Average VaR measures
- Trading signals (Buy/Sell)
- Significant variables
- Average and total profit/loss
- Processing time and resource cost

The results include VaR trends over time, allowing users to examine changes in potential financial risk and market volatility.

## API Endpoints

The application exposes endpoints for managing cloud resources, executing analysis and retrieving results.

| Endpoint | Purpose |
|---|---|
| `/warmup` | Initiates the warm-up process |
| `/resources_ready` | Checks resource readiness |
| `/get_warmup_cost` | Retrieves warm-up cost |
| `/get_endpoints` | Retrieves available endpoints |
| `/analyse` | Executes financial analysis |
| `/get_sig_vars9599` | Retrieves significant variables for 95% and 99% VaR |
| `/get_avg_vars9599` | Retrieves average VaR values |
| `/get_sig_profit_loss` | Retrieves significant profit/loss results |
| `/get_tot_profit_loss` | Retrieves total profit/loss |
| `/get_chart_url` | Retrieves the chart URL |
| `/get_time_cost` | Retrieves processing time and cost |
| `/get_audit` | Retrieves audit information |
| `/reset` | Resets the application |
| `/terminate` | Initiates resource termination |
| `/resources_terminated` | Checks resource termination status |

## Cloud Cost Estimation

The report estimates infrastructure costs using the following assumptions:

- 1,000 active users
- 30-minute average session length
- 60% of usage directed towards AWS Lambda and 40% towards EC2
- 1 GB of S3 storage per user
- 50 API calls per user per day

The estimated monthly costs are:

| AWS Service | Estimated Monthly Cost |
|---|---:|
| AWS Lambda | $810 |
| Amazon EC2 | $334 |
| Amazon S3 | $23 |
| Network / API calls | $5.25 |
| **Reported total** | **Approximately $1,172** |

These are estimates based on the usage assumptions documented in the coursework, rather than measured production expenditure.

## Technologies and Services

- Python
- Google Cloud Platform
- Google App Engine
- Amazon Web Services
- AWS Lambda
- Amazon EC2
- Amazon S3
- AWS API Gateway
- Monte Carlo Simulation
- Financial Risk Analysis
- REST API Development

## Live Deployment

The project report includes the following application deployment:

[Access the Cloud-Based Financial Risk Analysis API](https://clouddeployment-423818.ue.r.appspot.com/)

## Repository Contents

- `index.py` – Application entry point
- `app.yaml` – Google App Engine deployment configuration
- `ccdata.json` – Project data
- EC2 and Lambda implementation files – Cloud computation and resource management
- `requirements.txt` – Python dependencies
- `CloudComputingReport_nr00747.pdf` – Project architecture, methodology and evaluation report

## Project Scope

This academic project demonstrates the integration of cloud computing services with financial analytics. It explores hybrid cloud architecture, serverless computing, resource management, Monte Carlo simulation and infrastructure cost estimation.
