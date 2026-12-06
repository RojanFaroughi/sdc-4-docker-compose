# Dockerfile for Frontend Application

# Step 1: Choose an appropriate base image
FROM python:3.11-slim

# Step 2: Set the working directory
WORKDIR /app

# Step 3: Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Step 4: Copy application code
COPY . .

# Step 5: Run the Streamlit application
CMD ["streamlit", "run", "streamlit_app.py", "--server.address=0.0.0.0", "--server.port=8501"]

# Step 6: Expose the necessary port
EXPOSE 8501

