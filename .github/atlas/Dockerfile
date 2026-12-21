FROM python:3.12-slim
WORKDIR /app
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 PORT=8000
COPY . .
RUN pip install --no-cache-dir -r requirements.txt
USER 10001
CMD ["sh","-c","exec uvicorn main:app --host 0.0.0.0 --port \"$PORT\""]
EXPOSE 8000
