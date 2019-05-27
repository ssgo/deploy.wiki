```yams

build:
  from: golang:1.12
  script:
    - go mod tidy
    - go test .
    - go build -ldflags '-w' -o dist/server *.go
    - cp *.yml dist/

deploy:
  from: docker:18
  docker:
    - FROM alpine:latest
    - ADD dist/ /opt/
    - ENTRYPOINT /opt/server
    - HEALTHCHECK --interval=10s --timeout=3s CMD /opt/server check
  script:
    - docker build $REGISTRY$PROJECT:$TAG
    - docker push $REGISTRY$PROJECT:$TAG

```


```yams

build:
  - from: node:12
    cache: node_modules
    script:
      - npm install
      - npm run test
      - npm run build

  - from: golang:1.12
    script:
      - go mod tidy
      - go test .
      - go build -ldflags '-w' -o dist/server *.go
      - cp *.yml dist/

deploy:
  from: docker:18
  docker:
    - FROM alpine:latest
    - ADD dist/ /opt/
    - ENTRYPOINT /opt/server
    - HEALTHCHECK --interval=10s --timeout=3s CMD /opt/server check
  script:
    - docker build $REGISTRY$PROJECT:$TAG
    - docker push $REGISTRY$PROJECT:$TAG

```