The LiteX Build Environment [provides a bootstrap script](https://github.com/timvideos/litex-buildenv/blob/master/scripts/bootstrap.sh) to download and set up the environment automatically.

Set the platform you are building for, which boards are supported can be found at https://github.com/timvideos/litex-buildenv/wiki/Boards
```
export PLATFORM=opsis
```

Then run the bootstrap script to download an environment required for building the firmware:
```
curl -fsS https://raw.githubusercontent.com/timvideos/litex-buildenv/master/scripts/bootstrap.sh | bash
```

If you are not building from timvideos or the master branch set GITHUB_USER and GIT_BRANCH before running a bootstrap command like below;
```
export GIT_BRANCH=my-cool-branch
export GITHUB_USER=mithro
curl -fsS https://raw.githubusercontent.com/$GITHUB_USER/litex-buildenv/$GIT_BRANCH/scripts/bootstrap.sh | bash
```

Check that the final line of output is:
```
Bootstrap: Set up complete, you're good to go!
```

The bootstrap script;
 * clones the [litex-buildenv repository](https://github.com/timvideos/litex-buildenv),
 * creates a self contained Python environment,
 * installs packages required, then
 * downloads litex and its dependencies.

Depending on your connection speed this could take a while to download.

This script will object if you already have cloned the litex-buildenv repo into the same directory before, remove or rename the existing repo if you want to run the script again.

**NOTE: This script requires sudo access (and will ask for your sudo password) to install required software and dependencies. See [scripts/download-env-root.sh](https://github.com/timvideos/litex-buildenv/blob/master/scripts/debian-setup.sh) to see what is installed.**