# Configuration to upload to Sonatype

The below `gradle.properties` should be in your `~/.gradle/` folder to be accessible:

```
signing.keyId=<gpg key ID here>
signing.password=<password here>
signing.secretKeyRingFile=/home/<username here>/.gradle/secring.gpg
ossrhUsername=<sonatype account name here>
ossrhPassword=<sonatype account credential here>
```

From the project's root location, do: `.gradlew uploadArchives`

TODO: Add steps regarding `gpg` and `secring.gpg` ...