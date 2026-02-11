FROM grafana/grafana:11.3.0

USER root

# Install Chrome dependencies
RUN apk update && \
    apk add --no-cache \
      chromium \
      nss \
      freetype \
      harfbuzz \
      ttf-freefont \
      ca-certificates

USER grafana





