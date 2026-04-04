# Use official lightweight Python image
FROM python:3.11-slim

# Set environment variables
ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    ENV=production

# Set work directory
# We set it to / so that "backend" directory is within the path
WORKDIR /

# Install system dependencies for PIL/Pillow
RUN apt-get update && apt-get install -y --no-install-recommends \
    gcc \
    libjpeg-dev \
    zlib1g-dev \
    && rm -rf /var/lib/apt/lists/*

# Install python dependencies
# Looking for requirements.txt in the backend/ folder since this Dockerfile is in backend/
COPY backend/requirements.txt ./requirements.txt
RUN pip install --no-cache-dir -r requirements.txt
RUN pip install slowapi uvicorn gunicorn pillow

# Copy the entire backend folder into a 'backend' directory
COPY backend/ ./backend/

# Create decks directory
RUN mkdir -p backend/decks

# Expose port
EXPOSE 8000

# Run the application
# We call it as backend.main so the package structure is preserved
CMD ["uvicorn", "backend.main:app", "--host", "0.0.0.0", "--port", "8000"]
