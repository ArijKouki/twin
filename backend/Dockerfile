# Use the AWS Lambda Python base image
FROM public.ecr.aws/lambda/python:3.11

# Set working directory
WORKDIR ${LAMBDA_TASK_ROOT}

# Copy requirements file
COPY requirements.txt ${LAMBDA_TASK_ROOT}

# Install Python dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY server.py ${LAMBDA_TASK_ROOT}
COPY lambda_handler.py ${LAMBDA_TASK_ROOT}
COPY context.py ${LAMBDA_TASK_ROOT}
COPY resources.py ${LAMBDA_TASK_ROOT}

# Copy data directory (needed for resources.py)
COPY data/ ${LAMBDA_TASK_ROOT}/data/

# Set the CMD to your handler
CMD [ "lambda_handler.handler" ]