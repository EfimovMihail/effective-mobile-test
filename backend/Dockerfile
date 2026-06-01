FROM python:3.12-slim

WORKDIR /backend

COPY app.py ./

RUN useradd -m appuser
USER appuser

EXPOSE 8080

CMD ["python", "app.py"]
