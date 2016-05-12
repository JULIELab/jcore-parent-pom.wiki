This page is about everything concerning general building information for JCoRe, from configuration to best practices and conventions.

# Preparing a release

Releases are simply done via GitHub's release functionality. It creates a tag for the repository in the respective release state.

## Preparing the next release cycle

After a release has been done or for preparing a new branch for a minor version bump, the repository has to be prepared for the next release cycle. This is done by first setting the versions of all parent POMs and modules to the SNAPSHOT version of the intended next version number. That will be the next bugfix version when a release has been done or the next minor version increment in case a minor version bump branch has been created.

