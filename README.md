# Youtube Link
https://youtu.be/pa1Sr6Npe_w

# Running Locally

## Prerequisites
- Python 3.10+
- Node.js
- Azure Functions Core Tools
- VS Code (recommended)

## Setup

Clone the repository and create a virtual environment:

Windows (PowerShell):
python -m venv .venv
.\.venv\Scripts\Activate.ps1

macOS/Linux:
python3 -m venv .venv
source .venv/bin/activate

Install dependencies:
pip install -r requirements.txt

## Start Local Storage (Azurite)

npx azurite

Leave this running in a separate terminal.

## Configure local.settings.json

Ensure local.settings.json contains:

{
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true",
    "FUNCTIONS_WORKER_RUNTIME": "python",
    "ImageStorageConnection": "UseDevelopmentStorage=true"
  }
}

Create a blob container named: images

## Run the Function App

func start

The app runs at:
http://localhost:7071

## Test

Upload an image to the images container.

Retrieve results at:
http://localhost:7071/api/results
