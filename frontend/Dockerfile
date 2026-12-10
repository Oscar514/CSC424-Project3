# Use an official lightweight Python runtime
FROM python:3.13-slim

# Prevent Python from writing .pyc files and enable unbuffered logging
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Create a non-root user for security
RUN groupadd -r appuser && useradd -r -g appuser appuser

# Copy and install Python dependencies first (optimizes layer caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy the rest of the frontend application code
COPY --chown=appuser:appuser . .

# Switch to the non-root user
USER appuser

# Expose port 5000
EXPOSE 5000

# Run Flask bound to all interfaces on port 5000
CMD ["flask", "run", "--host=0.0.0.0", "--port=5000"]

