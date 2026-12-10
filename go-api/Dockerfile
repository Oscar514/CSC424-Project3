# Stage 1: Build the static Go binary
FROM golang:1.27 AS build
WORKDIR /src

# Copy dependency files first to cache module downloads
COPY go.mod ./
RUN go mod download

# Copy the source code and compile a statically linked binary
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -trimpath -ldflags="-s -w" -o /out/go-api .

# Stage 2: Create a tiny, secure runtime image
FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app

# Copy the compiled binary from the build stage
COPY --from=build /out/go-api /app/go-api

# Run as a non-root user for security
USER nonroot:nonroot

# Expose the port your Go server listens on
EXPOSE 9090

# Run the binary
ENTRYPOINT ["/app/go-api"]
