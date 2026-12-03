FROM golang:1.22-alpine AS builder
WORKDIR /src
COPY go.mod go.sum* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-s -w" -o /ingestion-api ./cmd/api

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /ingestion-api /ingestion-api
EXPOSE 8080
USER 65532:65532
ENTRYPOINT ["/ingestion-api"]
