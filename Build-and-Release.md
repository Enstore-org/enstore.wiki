# Overview

Enstore currently has an automated build and release process for its development branch only. This is achieved through Github actions. Build attempts can be seen in the actions pane [here](https://github.com/Enstore-org/enstore/actions/workflows/build-rpm-and-release.yml), and successful releases can be found in the releases pane [here](https://github.com/Enstore-org/enstore/releases).

See also: A slightly newer bit of documentation is [here](https://github.com/Enstore-org/enstore/wiki/Build-Process).

## Workflow Details

Enstore is built by a github workflow when a change to the [rpm_version file](https://github.com/Enstore-org/enstore/blob/develop/rpm_version) (or when the workflow is triggered manually, but this can lead to tag collisions).

The intended developer workflow is for developers to:

1. Make changes to code, and push to develop branch
   1. Changes to src/ or modules/ directory result in an automatic run of the unit test workflow
1. Bump version number, push to develop branch with a quick description of the version change
   1. This results in an automatic run of the build and release workflow

The workflow itself:

1. Creates an RPM spec file with the new rpm version via [a short script](https://github.com/Enstore-org/enstore/blob/develop/build_versioned_spec.sh), including a suffix if the rpm is `nonprod`
1. Generates patchnotes from Git commits to src/ and modules/ directories, compiles them and commits them to the [release-notes dir](https://github.com/Enstore-org/enstore/tree/develop/release-notes)
1. Builds the RPM according to the generated spec file
1. Creates a [tag](https://github.com/Enstore-org/enstore/tags) in Github with the generated release name as the tag name
1. Uploads the new RPM as an release artifact of the tag

## Deployment and Promotion

There is currently no standard process for deploying rpms from Github to target instances, or for promoting rpms from nonprod to production. At FNAL, we plan to implement automation to pull new release versions to a local yum repository for staging and evaluation, and then submit qualified code to the production branch for the creation of a prod rpm, but these plans are still in consideration.

## Known Issues

* Because of templating in the [spec file used for this process](https://github.com/Enstore-org/enstore/blob/develop/spec/enstore_auto.spec), the manual RPM build process is now complicated by the need to run the [build_versioned_spec script](https://github.com/Enstore-org/enstore/blob/develop/build_versioned_spec.sh)
* This process is not yet implemented for the production branch
