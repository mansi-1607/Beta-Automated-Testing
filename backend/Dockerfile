FROM mcr.microsoft.com/playwright/python:v1.59.0-jammy

ENV HEADLESS=true

WORKDIR /app

COPY requirements.txt /app/

RUN pip install --upgrade pip \
 && pip install -r requirements.txt

COPY . /app

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]