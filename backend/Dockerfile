FROM python:3.12-alpine

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# Fixed IDs, created before apk upgrade: settings volumes are owned by 100:101, and
# upgraded packages may add system users (busybox adds klogd) that would take them.
RUN addgroup --system --gid 101 app && adduser --system --uid 100 --ingroup app app

# Patch OS packages (openssl/libcrypto3) shipped in the base image; Trivy gates
# the build on HIGH/CRITICAL CVEs in os,library.
RUN apk upgrade --no-cache

COPY requirements.txt .
# setuptools is bumped alongside pip to clear CVE-2025-47273 (path traversal).
# pip is removed afterwards: the runtime never installs packages, and pip's
# vendored bundle ships old msgpack/setuptools copies that Trivy flags.
RUN pip install --no-cache-dir --upgrade pip setuptools && \
    pip install --no-cache-dir -r requirements.txt && \
    pip uninstall -y pip

COPY app ./app
COPY alembic ./alembic
COPY alembic.ini .
COPY docker-entrypoint.sh .

RUN chmod +x /app/docker-entrypoint.sh && chown -R app:app /app

# SETTINGS_OVERRIDES_FILE lives here and is backed by a named volume. Docker
# seeds an empty volume with the ownership of this directory, so creating it
# as app:app is what lets the unprivileged runtime user write settings. Without
# it the mount point is created root-owned and saving settings fails with
# EACCES.
RUN mkdir -p /data && chown app:app /data

USER app

EXPOSE 8619

ENTRYPOINT ["/app/docker-entrypoint.sh"]
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8619"]
