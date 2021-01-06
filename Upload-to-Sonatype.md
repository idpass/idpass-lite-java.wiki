# Configuration to upload to Sonatype

## Setup credentials

The first method is to have a `gradle.properties` file in your `$HOME/.gradle/` folder with the below content:

```
signing.keyId=<gpg key ID here>
signing.password=<gpg password here>
signing.secretKeyRingFile=/path/to/your/secring.gpg
ossrhUsername=<sonatype account name here>
ossrhPassword=<sonatype account credential here>
```

The second method is to define the below environment variables:

```
export SONATYPE_USERNAME=<sonatype account name here>
export SONATYPE_PASSWORD=<sonatype account credential here>
export GPG_KEYRING_FILE=/path/to/your/secring.gpg
export GPG_KEY_ID=<gpg key ID here>
export GPG_KEY_PASSPHRASE=<gpg password here>
```

## Upload to Sonatype in Gradle

From the project's root location, do: `.gradlew uploadArchives`

The jar file will be uploaded to Sonatype.

## Extra Step to prepare `secring.gpg`

