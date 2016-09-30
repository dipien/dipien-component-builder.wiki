## Initial Setup

On your ~/.gradle/gradle.properties file add the following lines

    JDROID_BUILD_DIR={THE DIRECTORY WHERE THE BUILD WILL BE GENERATED}
    JDROID_GITHUB_WRITE_TOKEN={GITHUB OAUTH WRITE TOKEN}
    JDROID_GITHUB_READ_TOKEN={GITHUB OAUTH READ OKEN}
    JDROID_GITHUB_EMAIL={YOUR GITHUB ACCOUNT EMAIL}

    alias jdroidReleaseComponent='./gradlew :releaseJdroidComponent --refresh-dependencies --stacktrace'
    alias jdroidGenerateChangelog='github_changelog_generator --no-pull-requests --no-pr-wo-labels --exclude-labels task -t $GIT_HUB_READ_ONLY_TOKEN'

Install the Github Changelog Generator

    sudo gem install github_changelog_generator

## Prepare to release

Merge the _master_ branch to the _staging_ branch

On the master branch, increment the version executing one of the following commands:

    ./gradlew :incrementMajorVersion
    ./gradlew :incrementMinorVersion
    ./gradlew :incrementPatchVersion

Push the changes to master

* gitPushToMaster

## Release

Merge the _staging_ branch to the _production_ branch

On command line, execute the this command under the jdroid root directory, and follow the instructions on the console

    jdroidReleaseComponent

Release to Maven Central
* Go to https://oss.sonatype.org
* Log in
* "Build Promotion" -> "Staging Repositories"
* Verify the dependencies
* Check the repository, click on "Close" and then on "Release"

Merge the _production_ branch to the _staging_ branch

Merge the _staging_ branch to the _master_ branch

Verify the dependencies on Maven Central
* Wait a couple of hours
* http://search.maven.org/#search%7Cga%7C1%7Cg%3A%22com.jdroidframework%22


