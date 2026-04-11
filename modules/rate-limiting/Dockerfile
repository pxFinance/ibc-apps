# make local-image
# docker run --rm -it rate-limiting:local q

FROM golang:1.26.2-alpine3.22 AS builder

RUN set -eux; apk add --no-cache git libusb-dev linux-headers gcc musl-dev make go;

ENV GOPATH=""

COPY go.mod .
COPY go.sum .

RUN go mod download

COPY . .

RUN make build

FROM alpine:3.22

COPY --from=builder /go/build/* /bin/simd

ENTRYPOINT ["/bin/simd"]
