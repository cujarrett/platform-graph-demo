FROM --platform=$BUILDPLATFORM golang:1.27-alpine@sha256:8a75a689dd0c842764e6df05ff6d8a06fd2c2824f3668352f747bef28e6b39fa AS builder
ARG TARGETOS
ARG TARGETARCH
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=$TARGETOS GOARCH=$TARGETARCH go build -trimpath -ldflags="-s -w" -o backend .

FROM ghcr.io/cujarrett/base-distroless:static-debian13@sha256:c52b2c96eef4b2fd1ab5b17656094fb9302fb3f72a56ff21c8c4cb29c424f8b0
COPY --from=builder /app/backend /backend
ENV PORT=8080
EXPOSE 8080
ENTRYPOINT ["/backend"]
