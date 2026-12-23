FROM golang:1.27-bookworm
EXPOSE 8080
WORKDIR /bapp
COPY . .

RUN go build
RUN go test ./...




CMD ["./server"]
