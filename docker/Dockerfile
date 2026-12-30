# Installs this checkout, so each release image holds its own version.
# container/Dockerfile stays the separately qualified GHCR image.
FROM python:3.13-slim-bookworm
ENV PYTHONDONTWRITEBYTECODE=1 PYTHONUNBUFFERED=1 HOME=/tmp
WORKDIR /opt/ing
COPY pyproject.toml README.md LICENSE MANIFEST.in ./
COPY src src
RUN pip install --no-cache-dir --no-compile . \
    && groupadd --gid 10001 ing \
    && useradd --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin ing \
    && mkdir /work && chown 10001:10001 /work
USER 10001:10001
WORKDIR /work
ENTRYPOINT ["ing"]
CMD ["--help"]
