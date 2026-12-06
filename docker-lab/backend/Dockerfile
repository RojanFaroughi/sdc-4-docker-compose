# Step 1: Choose an appropriate base image
FROM python:3.11-slim

# Step 2: Set the working directory
WORKDIR /app

# Step 3: Install dependencies
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Step 4: Copy application code
COPY . .

# Step 5: Run the application
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]

# Step 6: Expose the necessary port
EXPOSE 8000

