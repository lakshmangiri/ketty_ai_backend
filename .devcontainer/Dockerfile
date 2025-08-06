FROM python:3.12

# Set working directory
WORKDIR /usr/src/app

# Install Python dependencies
COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt

COPY ./src ./src

CMD ["python", "./src/main.py"]