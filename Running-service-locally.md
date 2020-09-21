Clone repository in the same directory with (https://github.com/hivereview/article-hosting-importer)[article-hosting-importer] and use common docker-compose yaml file below:

```yaml
version: "3"

services:
  sqs:
    image: "roribio16/alpine-sqs"
    ports:
      - 9324:9324
      - 9325:9325
  minio:
    image: minio/minio
    command: ["server", "/data"]
    volumes:
      - ./article-hosting-importer/data:/data
    ports:
      - 9000:9000
    environment:
      MINIO_ACCESS_KEY: test
      MINIO_SECRET_KEY: password
  mongo-alpine:
    image: mvertes/alpine-mongo:3.6.5-0
    restart: always
    ports:
      - 27017:27017
  cantaloupe:
    image: mitlibraries/cantaloupe
    ports:
      - 8182:8182
    environment:
      HTTP_HTTP2_ENABLED: "true"
      HTTPS_HTTP2_ENABLED: "true"
      ENDPOINT_IIIF_CONTENT_DISPOSITION: none
      SOURCE_STATIC: S3Source
      S3SOURCE_ENDPOINT: http://minio:9000
      S3SOURCE_ACCESS_KEY_ID: test
      S3SOURCE_SECRET_KEY: password
      S3SOURCE_BASICLOOKUPSTRATEGY_BUCKET_NAME: hive-article-hosting-storage--curie
      S3SOURCE_BASICLOOKUPSTRATEGY_PATH_PREFIX: ''
      S3SOURCE_BASICLOOKUPSTRATEGY_PATH_SUFFIX: ''
      CACHE_SERVER_DERIVATIVE_ENABLED: "true"
      CACHE_SERVER_DERIVATIVE: S3Cache
      CACHE_SERVIER_DERIVATIVE_TTL_SECONDS: 0
      CACHE_SERVER_PURGE_MISSING: "true"
      CACHE_SERVER_WORKER_ENABLED: "true"
      S3CACHE_ENDPOINT: http://minio:9000
      S3CACHE_ACCESS_KEY_ID: test
      S3CACHE_SECRET_KEY: password
      S3CACHE_BUCKET_NAME: hive-article-hosting-storage--curie
      S3CACHE_OBJECT_KEY_PREFIX: cache
      LOG_APPLICATION_LEVEL: warn
      LOG_ACCESS_CONSOLEAPPENDER_ENABLED: "true"
      PROCESSOR_FALLBACK: Java2dProcessor
      OVERLAYS_STRATEGY: BasicStrategy
```

Run ```docker-compose up``` for that file, create S3 buckets for minio image, upload zip files, push sqs events to handle zip files, go to article hosting to check the result!