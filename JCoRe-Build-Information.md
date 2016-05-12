This page is about everything concerning general building information for JCoRe, from configuration to best practices and conventions.

# Preparing a release

Releases are simply done via GitHub's release functionality. It creates a tag for the repository in the respective release state.

## Preparing the next release cycle

After a release has been done or for preparing a new branch for a minor version bump, the repository has to be prepared for the next release cycle. This is done by first setting the versions of all parent POMs and modules to the SNAPSHOT version of the intended next version number. That will be the next bugfix version when a release has been done or the next minor version increment in case a minor version bump branch has been created.

Since JCoRe has quite a number of modules, we employ scripts to help with quick and easy settings of new version numbers. There exists a python script in the `jcore-misc` project to do this.

Another approach is to use the [Maven versions plugin](http://www.mojohaus.org/versions-maven-plugin/).

### Using the Maven Versions Plugin

Advancing the version of JCoRe begins with giving the `jcore-parent-pom` project the new intended version and to installing it into your local Maven repository. Then, open a terminal and navigate to the root of the JCoRe repository you want to advance the version numbers for. We here assume this repository to be `jcore-base`.

Issue the command

`mvn -N versions:update-parent "-DallowSnapshots=true"`

It will update the `jcore-base` parent POM to now use the new and installed (!) version of `jcore-parent`. The -N switch avoids running the command for the modules of `jcore-base`: The modules have as parent the `jcore-base` parent POM itself. Since this is not installed in the local repository obviously, running the command also for the child modules wouldn't have any effect.

We still don't have to install the `jcore-base` parent POM. We can use the command

`mvn -N versions:update-child-modules`

to update the modules of a Maven project, in this case `jcore-base`. 