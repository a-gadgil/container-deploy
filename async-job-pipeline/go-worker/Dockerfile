FROM golang:alpine AS builder
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY main.go .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/async-job-worker .

FROM gcr.io/distroless/static-debian12:nonroot
COPY --from=builder /out/async-job-worker /async-job-worker
USER 65532:65532
ENTRYPOINT ["/async-job-worker"]
