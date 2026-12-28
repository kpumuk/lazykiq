FROM ruby:4.0.10-alpine@sha256:2683bb75460193a2a7c3bb63189929587a224bcdeeb01247361350a588969208

ARG BUNDLE_DIR=.

RUN apk add --no-cache build-base

WORKDIR /app

ENV BUNDLE_GEMFILE=/app/${BUNDLE_DIR}/Gemfile

COPY "${BUNDLE_DIR}/Gemfile" "${BUNDLE_DIR}/Gemfile.lock" /app/${BUNDLE_DIR}/
RUN bundle install

COPY . .

CMD ["ruby", "start.rb"]
