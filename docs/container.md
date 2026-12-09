# Container Documentation

## Why do we use a container?

We use a Docker container to make sure the application runs in the same environment on every computer. This means everyone on the team can run the app without having to install Python and all the required packages separately. It also makes sharing and testing the application easier.

## Base Image

Our Dockerfile uses `python:3.12-slim` as its base image. We chose this image because it includes Python 3.12 but is smaller than the standard Python image. This helps keep the Docker image lightweight while providing the Python environment our application needs.

## Dockerfile Instructions

- `FROM python:3.12-slim`: Selects the Python 3.12 slim image as the starting point for our container.
- `WORKDIR /srv`: Sets `/srv` as the working directory inside the container.
- `COPY requirements.txt .`: Copies the requirements file into the container so the required Python packages can be installed.
- `RUN pip install --no-cache-dir -r requirements.txt`: Installs all the packages listed in requirements.txt without keeping the pip download cache, helping reduce image size.
- `COPY app/ app/`: Copies our application's source code into the container.
- `EXPOSE 8000`: Documents that the application uses port 8000 inside the container.
- `CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]`: Starts the application using Uvicorn and makes it listen on port 8000 so it can receive connections from outside the container.
