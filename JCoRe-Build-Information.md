This page is about everything concerning general building information for JCoRe, from configuration to best practices and conventions.

# Preparing a release

Releases are simply done via GitHub's release functionality. It creates a tag for the repository in the respective release state.

## Preparing the next release cycle

After a release has been done or for preparing a new branch for a minor version bump, the repository has to be prepared for the next release cycle. This is done by first setting the versions of all parent POMs and modules to the SNAPSHOT version of the intended next release number. That will be the next bugfix version when a release has been done or the next minor version increment in case a minor version branch has been created.

Since JCoRe has quite a number of modules, we employ scripts to help with quick and easy settings of new version numbers. There exists a python script in the  project to [JCoRe Misc](https://github.com/JULIELab/jcore-misc) repository do this.

Just as a side note, we should be aware of the [Maven Versions Plugin](http://www.mojohaus.org/versions-maven-plugin/). The plugin may also be used to update parent POM versions. It also has useful goals to display, for example, available updates for dependencies of a project and its modules. The main reason we don't use it as a default to set up the next release cycle is the fact that in JCoRe, we allow different bugfix versions of components. That is, if a single component needs a bug fix, it might have its bugfix version incremented and be deployed to Maven Central without the requirement that all other components also have to be redeployed with the new version. This is supposed to minimize redundancy. The contract is, that bugfixes must always be compatible to all other components with the same minor version.