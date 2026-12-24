# AWS SDK for Java v2 S3 sample

This fork updates the original AWS Java sample to SDK v2. It demonstrates bucket creation, object upload, download, listing, and cleanup in `us-west-2`.

## Build without AWS access

Use JDK 21 with Maven 3.9 or the supplied Gradle wrapper.

```sh
mvn package
./gradlew --no-daemon build
```

Both builds were verified during the audit. No automated application tests are supplied. Compilation does not verify AWS permissions or live service behavior.

## Design

`S3Sample` uses the SDK default credential chain and a synchronous S3 client. It creates a unique bucket, writes a sample object, reads it, and removes both resources.

Bucket creation explicitly sets the location constraint to match the client region. Maven excludes local AWS configuration from application resources.

## Run intentionally

Configure an authorized AWS profile outside this repository. Use temporary credentials and permissions scoped to the sample resources.

```sh
mvn compile exec:java
# Or: ./gradlew run
```

Running the sample makes real AWS requests and can incur charges. The audit only built the project; it did not create cloud resources. If execution fails, inspect and remove any sample resources left behind.

## Security

Never commit AWS credentials or package your local `.aws` directory. The build no longer copies that directory into the JAR.

## Attribution

This remains a fork of the original AWS sample. Retain the existing Apache 2.0 license and copyright notices.
