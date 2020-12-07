## Initial Setup

* https://central.sonatype.org/pages/ossrh-guide.html
* https://central.sonatype.org/pages/working-with-pgp-signatures.html

On your ~/.gradle/gradle.properties file add the following lines

    GITHUB_WRITE_TOKEN={GITHUB OAUTH WRITE TOKEN}
    GITHUB_READ_TOKEN={GITHUB OAUTH READ OKEN}
    GITHUB_USER_EMAIL={YOUR GITHUB ACCOUNT EMAIL}
    GITHUB_USER_NAME={YOUR GIT NAME}

Install the Github Changelog Generator

    sudo gem install github_changelog_generator -v 1.13.2

## Release

Merge the _master_ branch to the _production_ branch

On the production branch, execute the following command:

    ./gradlew closeGitHubMilestone createGitHubRelease generateChangelog publish --no-parallel --stacktrace -PSNAPSHOT=false -PLOCAL_UPLOAD=false -PRELEASE_BUILD_TYPE_ENABLED=true -PRELEASE_FAKE_ENABLED=true -PACCEPT_SNAPSHOT_DEPENDENCIES=false -Dorg.gradle.internal.publish.checksums.insecure=true

For Gradle plugins, also execute the following command:

    ./gradlew publishPlugins --no-parallel --stacktrace -PSNAPSHOT=false -PLOCAL_UPLOAD=false -PRELEASE_BUILD_TYPE_ENABLED=true -PRELEASE_FAKE_ENABLED=true -PACCEPT_SNAPSHOT_DEPENDENCIES=false -Dorg.gradle.internal.publish.checksums.insecure=true

Merge the _production_ branch to the _master_ branch

On the master branch, increment the version executing one of the following commands:

    ./gradlew :incrementMajorVersion -PVERSION_INCREMENT_BRANCH=master
    ./gradlew :incrementMinorVersion -PVERSION_INCREMENT_BRANCH=master


Release to Maven Central
* Go to https://oss.sonatype.org
* Log in
* "Build Promotion" -> "Staging Repositories"
* Verify the dependencies
* Check the repository, click on "Close" and then on "Release"

Merge the _production_ branch to the _master_ branch

Verify the dependencies on Maven Central
* Wait 10 minutes
  * https://repo.maven.apache.org/maven2/com/dipien
* Or wait a couple of hours
  * http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.dipien%22
