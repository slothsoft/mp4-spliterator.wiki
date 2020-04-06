_This guide was created for issue [#6 Release 1.0.0](https://github.com/slothsoft/mp4-spliterator/issues/6)._

Changes to a regular Maven release are:

- addition of `tycho-versions-plugin` to handle manifest, feature and product versions
- removal of `maven-deploy-plugin`, since we don't need this application in Maven Central

More information on how to release with Tycho can be found [here](https://wiki.eclipse.org/Tycho/Release_Workflow).



# Pre-Release Steps

1. Check XXX - if the application has any of those, it's not releasable yet.
1. Check TODOs and FIXMEs: Create issues for the next milestone(s) or fix them
1. Check documentations for any obvious spelling mistakes (README.md and all user manuals)



# Release

    mvn clean release:prepare -DreleaseVersion=1.0.0 -DdevelopmentVersion=1.1.0-SNAPSHOT -DscmCommentPrefix="[#6] " -B
    mvn release:perform



# Post-Release Steps

1. Find the ZIP file in *target/checkout/de.slothsoft.mp4spliterator.assembly/target/mp4spliterator-&lt;version>.zip*
1. Check the release ZIP contains the following files:
    - EXE file and Eclipse application (*plugins/* folder, *.ini* file etc.)
    - *README.html* and *docs/* folder
    - *LICENSE* file
    - *Developer Manual.html* with contents of *README.md*
2. Create a GitHub release from the freshly created tag; the description should be taken from the README.md
    - **Title:** v&lt;version>
    - **Description:** &lt;version description>: &#91;Issues](https://github.com/slothsoft/mp4-spliterator/milestone/x?closed=1)


# New Milestone

1. Create issues and add them to a new milestone
1. Each milestone should have a release issue like [this](https://github.com/slothsoft/mp4-spliterator/issues/43)
1. Each milestone should have a test issue like [this](https://github.com/slothsoft/mp4-spliterator/issues/26)
1. Add new version to table in README.md


