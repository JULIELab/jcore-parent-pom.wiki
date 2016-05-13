This page is about everything concerning general building information for JCoRe, from configuration to best practices and conventions.

# Preparing a release

Releases are simply done via GitHub's release functionality. It creates a tag for the repository in the respective release state.

## Preparing the next release cycle

Complete JCoRe releases which span all JCoRe-related repositories, typically only happen for major and minor version bumps. Each major and minor JCoRe version has its own branch in each JCoRe repository. After a release, the repositories have to be prepared for the next release cycle. This is done by

1. creating a new branch for the next intended release version and
2. setting all POMs of all JCoRe projects to this version.

Since JCoRe has quite a number of modules, we employ scripts to help with quick and easy setting of new version numbers. There exists a python script in the  project to [JCoRe Misc](https://github.com/JULIELab/jcore-misc) repository to do this.

