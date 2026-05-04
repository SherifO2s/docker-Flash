
FROM python:3.12-slim

# mkdir app and cd app
WORKDIR /app 

COPY app.py /app

COPY requirements.txt /app

RUN pip install -r requirements.txt

EXPOSE 5000

CMD ["python", "app.py"]