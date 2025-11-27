# Image Processing Azure Functions

This project contains Azure Functions for uploading and processing images. It utilizes Azure Blob Storage for storing images and Azure Queue Storage for managing processing jobs.

## Project Structure

```
.
├── .funcignore
├── .gitignore
├── AzuriteConfig
├── host.json
├── local.settings.json
├── requirements.txt
├── ResizeWorker/
│   ├── __init__.py
│   └── function.json
├── UploadImage/
│   ├── __init__.py
│   └── function.json
└── .vscode/
```

## Functionality

### UploadImage Function

- **Trigger**: HTTP Trigger
- **Endpoint**: `/upload`
- **Description**: Accepts an image file upload and queues a job for resizing the image.
- **Queue Name**: `image-jobs`

### ResizeWorker Function

- **Trigger**: Queue Trigger
- **Queue Name**: `image-jobs`
- **Description**: Processes the image resizing jobs from the queue and saves the resized images to Azure Blob Storage.

## Requirements

- Python 
- Azure Functions Core Tools
- Azure Storage 
- Pillow (for image processing)

## Setup

1. Clone the repository.
2. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```
3. Configure your Azure Storage connection strings in `local.settings.json`.

## Running the Project

To run the Azure Functions locally, use the following command:

```bash
func start
```

## Deployment

To deploy the functions to Azure, use the Azure Functions extension in Visual Studio Code or the Azure CLI.

## License

This project is licensed under the MIT License.