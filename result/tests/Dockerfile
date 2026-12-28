FROM node:18-bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    bzip2 \
    curl \
    libfontconfig1 \
    && rm -rf /var/lib/apt/lists/*

RUN npm install -g phantomjs-prebuilt

ADD . /app
WORKDIR /app
CMD ["/app/tests.sh"]
