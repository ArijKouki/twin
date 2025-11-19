# Backend - Lambda Container Testing Guide

This guide explains how to build and test the Lambda container locally before deploying to AWS.

## Prerequisites

- Docker installed and running
- AWS credentials with Bedrock access
- Test event JSON files in the `test/` directory

## Testing Locally (Without Docker)

You can test the FastAPI application directly without Docker. This runs the server as a regular HTTP server, making it easier to develop and debug.

### Setup

1. **Install dependencies:**
   ```bash
   uv add -r requirements.txt
   ```

2. **Set environment variables:**
   ```powershell
   $env:AWS_ACCESS_KEY_ID="your_access_key"
   $env:AWS_SECRET_ACCESS_KEY="your_secret_key"
   $env:AWS_DEFAULT_REGION="eu-west-3"
   $env:BEDROCK_MODEL_ID="eu.amazon.nova-lite-v1:0"
   $env:CORS_ORIGINS="http://localhost:3000"
   ```

3. **Run the FastAPI server:**
   ```bash
   uv run python server.py
   ```
   
   Or with auto-reload for development:
   ```bash
   uv run uvicorn server:app --host 0.0.0.0 --port 8000 --reload
   ```

### Testing Endpoints

When running locally, you can test with **normal HTTP requests** (no Lambda event format needed):

#### Using Postman

1. **Health Check:**
   - Method: `GET`
   - URL: `http://localhost:8000/health`

2. **Chat Endpoint:**
   - Method: `POST`
   - URL: `http://localhost:8000/chat`
   - Headers: `Content-Type: application/json`
   - Body (raw JSON):
     ```json
     {
       "message": "Hello",
       "session_id": null
     }
     ```

#### Using cURL

**Health Check:**
```bash
curl.exe http://localhost:8000/health
```

**Chat Endpoint:**
```bash
curl.exe -XPOST http://localhost:8000/chat -H "Content-Type: application/json" -d "{\"message\":\"Hello\",\"session_id\":null}"
```

Or create a JSON file `test-chat.json`:
```json
{
  "message": "Hello",
  "session_id": null
}
```

Then use:
```bash
curl.exe -XPOST http://localhost:8000/chat -H "Content-Type: application/json" -d '@test-chat.json'
```

**Note:** When testing locally, the app runs as a standard FastAPI server on port 8000. You make direct HTTP requests to the endpoints. This is different from Docker/Lambda testing where you need to use the Lambda event format.

## Building the Docker Image

Build the Docker image from the backend directory:

```bash
docker build -t twin-api-lambda:v1 .
```

## Running the Container Locally

Run the container with AWS credentials and required environment variables:

```bash
docker run -p 9000:8080 \
  -e AWS_ACCESS_KEY_ID=your_access_key \
  -e AWS_SECRET_ACCESS_KEY=your_secret_key \
  -e AWS_DEFAULT_REGION=eu-west-3 \
  -e BEDROCK_MODEL_ID=eu.amazon.nova-lite-v1:0 \
  twin-api-lambda:v1
```

**Note:** Replace `your_access_key` and `your_secret_key` with your actual AWS credentials.

### Environment Variables

- `AWS_ACCESS_KEY_ID` - Your AWS access key ID (required)
- `AWS_SECRET_ACCESS_KEY` - Your AWS secret access key (required)
- `AWS_DEFAULT_REGION` - AWS region (defaults to `eu-west-3` if not set)
- `BEDROCK_MODEL_ID` - Bedrock model ID (defaults to `amazon.nova-lite-v1:0` if not set)
- `CORS_ORIGINS` - Comma-separated list of allowed CORS origins (optional)
- `USE_S3` - Set to `"true"` to use S3 for memory storage (optional)
- `S3_BUCKET` - S3 bucket name for memory storage (required if `USE_S3=true`)

## Testing with Docker Container (Lambda Format)

When running the Docker container, the Lambda Runtime Interface Emulator (RIE) runs on port 9000. You must use the **Lambda event format** to test endpoints:

### Health Check

```bash
curl.exe -XPOST "http://localhost:9000/2015-03-31/functions/function/invocations" -d '@test/health-test-event.json'
```

### Chat Endpoint

```bash
curl.exe -XPOST "http://localhost:9000/2015-03-31/functions/function/invocations" -d '@test/chat-test-event.json'
```

## Testing with Postman

1. **Method:** POST
2. **URL:** `http://localhost:9000/2015-03-31/functions/function/invocations`
3. **Headers:**
   - `Content-Type: application/json`
4. **Body:** 
   - Select "raw" and "JSON"
   - Copy the content from one of the test event files:
     - `test/health-test-event.json` for health check
     - `test/chat-test-event.json` for chat endpoint

## Test Event Files

Test events are located in the `test/` directory:

- `health-test-event.json` - Tests the `/health` endpoint
- `chat-test-event.json` - Tests the `/chat` POST endpoint

These files contain API Gateway Lambda proxy integration event format required by Mangum.

## Deployment

There are two deployment options for this Lambda function:

### Option 1: Deploy as ZIP Package

1. Install dependencies using `uv`:
```bash
   uv add -r requirements.txt
```
   2. Run the deployment script:
```bash
   uv run deploy.py
``` 
    This will create a ZIP package that you can upload directly to Lambda.

### Option 2: Deploy as Docker Container Image

1. **Authenticate Docker with ECR:**
```bash
   aws ecr get-login-password --region eu-west-3 | docker login --username AWS --password-stdin 415635492111.dkr.ecr.eu-west-3.amazonaws.com
```
   2. **Build the Docker image:**
```bash  
   docker build -t twin-api-lambda:v1 .
```
   3. **Tag the image for ECR:**
```bash
   docker tag twin-api-lambda:v1 415635492111.dkr.ecr.eu-west-3.amazonaws.com/twin:v1
```
   4. **Push the image to ECR:**
```bash
   docker push 415635492111.dkr.ecr.eu-west-3.amazonaws.com/twin:v1
```
   5. **Configure Lambda function:**
   - Create/update Lambda function to use the container image from ECR
   - Set environment variables in Lambda console:
     - `AWS_DEFAULT_REGION` (if different from default)
     - `BEDROCK_MODEL_ID` (if different from default)
     - `CORS_ORIGINS` (if needed)
     - `USE_S3` and `S3_BUCKET` (if using S3 for memory storage)
   - Configure IAM role with Bedrock permissions:
     - `bedrock:Converse` permission for the model
     - S3 permissions (if `USE_S3=true`)

**Note:** The Docker container approach is recommended for larger deployments as it avoids the 50MB ZIP package limit.

