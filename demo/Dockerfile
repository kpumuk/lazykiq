FROM ruby:4.0.10-alpine@sha256:9d3416708d4f434a62bf265a865deab75d376cc1d260c71651c9fb8708dbb2e7

ARG BUNDLE_DIR=.

RUN apk add --no-cache build-base

WORKDIR /app

ENV BUNDLE_GEMFILE=/app/${BUNDLE_DIR}/Gemfile

COPY "${BUNDLE_DIR}/Gemfile" "${BUNDLE_DIR}/Gemfile.lock" /app/${BUNDLE_DIR}/
RUN bundle install

COPY . .

CMD ["ruby", "start.rb"]
