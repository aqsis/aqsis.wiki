# Product Release Procedure

## Major Release

1. Ensure build succeeds on all supported platforms/toolsets. Engage the support of other team members where necessary to complete this stage.
2. Ensure RTS runs without failure on all (officially) supported platforms.
3. Branch Git repository at the **master** with a comment indicating that this is a release branch. The branch name should be `version<MAJVER>.<MINVER>`, for a major release, and `version<MAJVER>.<MINVER>.<BUILD>` for an interim/bugfix release.
  * `git branch version1.2`
4. Checkout your local copy of the repository to the new branch.
  * `git checkout version1.2`
5. Update version numbers in `CMakeLists.txt`.
  * If releasing a bugfix update, update the build number only, sequentially.
  * …or
  * If releasing a stable update, increment minor number as appropriate to next sequential even revision, reset the build number.
  * …or
  * If releasing a major version update, update major number, sequentially, reset the minor and build numbers.
6. Commit the change.
  * `git commit -am “Update version for release”`
  * `git push origin version1.2`
7. Trigger build, either locally or via build server. Note that a new configuration for the branch will need to be setup on the build server before building from there.
8. Package distributions and make available to public. [1)](#fn1)
9. Generate a **summary** list for public distribution.
  * Get a Git log of all changes since the last release. If there was no previous release of the same type since a release of the parent type, use the previous parent type release. i.e. for release 1.2.1, the log should be from the point of release of 1.2, while 1.2.2 should be from 1.2.1, or 1.4, should be from 1.2.
  * Manually edit the changes list to include only changes that are relevant to an end user.
  * Reorganise the list into enhancements and bugfixes, and sort chronologically.
  * See the releasenotes in Git for an example.

## Patch Release

1. The developers must agree the exact set of changes that should be applied to the patch release, using the above details as a guide.
2. A single developer takes responsibility for merging the changes into the release branch from the trunk.
3. All developers assist in ensuring the following conditions for release are met.
  * The build succeeds on all supported platforms (use the build system where possible).
  * The RTS passes satisfactorily on all supported platforms.
  * The content suite renders properly on all supported platforms.
4. The **ChangeLog** is updated to reflect the changes.
5. A separate list of changes is produced from the **ChangeLog** in a more readable format, and included in the release notes section.
6. The version number is updated on the branch.
7. An official build of all supported platforms is triggered on the build system.
8. The release is uploaded to the appropriate location (**more information**).

-----------------------------------------------------------------------------------------
<a name="#fn1">1)</a> need more information for different distribution mechanisms here
