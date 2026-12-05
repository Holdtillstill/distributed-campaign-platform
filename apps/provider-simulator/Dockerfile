FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app/apps/shared:/app/apps/provider-simulator/app

WORKDIR /app

# Pull in Debian security fixes that land before the next python:3.12-slim rebuild.
RUN apt-get update \
    && apt-get upgrade -y --no-install-recommends \
    && rm -rf /var/lib/apt/lists/*

COPY pyproject.toml README.md ./
COPY apps/shared ./apps/shared
COPY apps/provider-simulator ./apps/provider-simulator

RUN pip install --default-timeout=100 --no-cache-dir \
    fastapi \
    opentelemetry-api \
    opentelemetry-sdk \
    opentelemetry-exporter-otlp \
    opentelemetry-instrumentation-fastapi \
    opentelemetry-instrumentation-httpx \
    prometheus-client \
    pydantic \
    structlog \
    uvicorn[standard] \
    && pip uninstall -y pip

RUN useradd --system --uid 10001 --no-create-home campaign
USER 10001

EXPOSE 8080

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8080"]
