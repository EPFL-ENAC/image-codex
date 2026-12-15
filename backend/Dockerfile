FROM python:3.10-alpine AS export-stage
WORKDIR /app
RUN pip install --no-cache-dir poetry==2.4.1 poetry-plugin-export
COPY ./pyproject.toml ./poetry.lock* /app/
RUN poetry export --output requirements.txt

# Build the virtual environment on the same base as the last stage (Wolfi, glibc).
# The digest pins the content of the tag.
FROM cgr.dev/chainguard/wolfi-base@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063 AS venv-stage
RUN apk add --no-cache python-3.10 py3.10-pip
COPY --from=export-stage /app/requirements.txt /app/requirements.txt
RUN python3.10 -m venv /app/.venv \
    && /app/.venv/bin/pip install --no-cache-dir -r /app/requirements.txt \
    && /app/.venv/bin/pip uninstall -y pip

# Only this stage is scanned: Python and the venv, no pip and no compilers.
FROM cgr.dev/chainguard/wolfi-base@sha256:cfff18f50a493b2187d38f35387a4ba2c906ecbc9fc80c3434fdb526837ed063 AS production-stage
RUN apk upgrade --no-cache \
    && apk add --no-cache python-3.10
WORKDIR /app

COPY --from=venv-stage /app/.venv /app/.venv
COPY ./image_codex /app/image_codex

ENV PATH=/app/.venv/bin:$PATH

# uid 65532 is the nonroot user of the Chainguard images. It cannot open
# a port below 1024, so uvicorn listens on 8000.
USER 65532
EXPOSE 8000

CMD [ "uvicorn", "image_codex.main:app", "--host", "0.0.0.0", "--port", "8000" ]
