FROM --platform=$BUILDPLATFORM golang:1.27-alpine AS build
ARG TARGETOS
ARG TARGETARCH

WORKDIR /go/src/app

COPY . /go/src/app
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -trimpath -ldflags="-s -w" -o /go/bin/app .

# This app is so simple it can happily run in an empty filesystem.
FROM scratch
LABEL org.opencontainers.image.source="https://github.com/Katharine/pebble-wordle"
COPY --from=build /go/bin/app /
ENTRYPOINT ["/app"]
