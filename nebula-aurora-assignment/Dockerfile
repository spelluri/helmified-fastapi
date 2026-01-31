FROM python:3.13-slim

WORKDIR /app

# Install system dependencies for SQLite + async drivers
RUN apt-get update && apt-get install -y \
    build-essential \
    libsqlite3-dev \
    && rm -rf /var/lib/apt/lists/*

# Copy project files
COPY pyproject.toml uv.lock ./
COPY app ./app

# Install uv (fast Python package installer)
RUN pip install uv

# Install dependencies
RUN uv sync --frozen

# Expose API port
EXPOSE 8000

# Run the FastAPI app
CMD ["uv", "run", "uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

