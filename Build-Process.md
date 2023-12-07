# Components:

1. Docker Image
1. Build / (Sign) / Release Workflow
1. Pull to Enstore repo
1. Install on Enstore Machines
1. Run Test Infrastructure

# Detailed Steps

### Docker Image

Docker file for the image is in this repo [here](https://github.com/Enstore-org/enstore/blob/develop/.github/docker/cc7-build/Dockerfile).

This file basically just builds an SL7 image with the dependencies necessary to build Enstore, and some scripts to allow RPM signing during the build process.

This is typically built on a test Enstore machine when changes need to be made, and is uploaded to dockerhub [here](https://hub.docker.com/u/enstoredev).

### Build / (Sign) / Release Workflow

Enstore is built, signed, and released in the 'Build RPM and Release' workflow which is defined in this repo [here](https://github.com/Enstore-org/enstore/blob/develop/.github/workflows/build-rpm-and-release.yml).

This workflow does many things, so we will explain each step -

1. Prepare Build Files: Moves some files around to prepare for build.
1. Apply RPM Version: Invokes the [build_versioned_rpm script](https://github.com/Enstore-org/enstore/blob/develop/build_versioned_spec.sh), which updates the [RPM spec file](https://github.com/Enstore-org/enstore/blob/develop/spec/enstore_RH7_python_2.7.16_with_start_on_boot.spec) (which is symlinked to by [this file](https://github.com/Enstore-org/enstore/blob/develop/spec/enstore_auto.spec)) to replace some macros with values from [the rpm_version file](https://github.com/Enstore-org/enstore/blob/develop/rpm_version). Also, determines the RPM version and saves this value in output variables for use in future steps.
1. Work Around Dubious Ownership Permissions Issue: This is a fix from a github bug to prevent file permission issues.
1. Generate Release Notes: Runs `git log` to generate commit notes since the last release, and write them to a file under [release_notes](https://github.com/Enstore-org/enstore/tree/develop/release-notes).
1. stefanzweifel/git-auto-commit-action@v4: This just pushes those release notes to the branch this workflow is running against, resulting in commits like [this](https://github.com/Enstore-org/enstore/commit/5227add97e115a10d228d6f8332669f351bcd2ea).
