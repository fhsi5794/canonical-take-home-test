# Overview
This the Debian package for take home test from Canonical for testing basic ability of the Debian software packaging, git operations, and learning skill.

# Project Components
1. Custom Script: testing.sh
   * A shell script located at /usr/bin/testing.sh after installation.
   * Output: `this is a test from Yenting Chia`
   * Stream: Redirected to STDERR (Standard Error).

2. Debian Packaging Modifications
   * debian/install: Configured to install testing.sh into usr/bin.
   * debian/postinst: Added a post-installation trigger to print the required string to the console during the configure stage.
   * debian/changelog: Updated with version 2.10-3ubuntu1 and maintainer details.
   * debian/patches/: Local changes managed via the quilt patch system.

# Installation & Verification
## From PPA (Recommended)
You can install and verify the package directly from my Launchpad PPA:

```Bash
sudo add-apt-repository ppa:fhsi5794/canonical-test
sudo apt update
sudo apt install hello
```
## Verification Steps
1. Installation Output: During `apt install`, you should see:
`this is a test from Yenting Chia`

2. File Ownership:
```Bash
dpkg -S testing.sh
# Expected: hello: /usr/bin/testing.sh
```

3. Execution & STDERR Check:
```Bash
testing.sh > /dev/null
# Expected: String still appears (since it's on STDERR)
```

# Links
GitHub Repository: https://github.com/fhsi5794/canonical-take-home-test   
Launchpad PPA: https://launchpad.net/~fhsi5794/+archive/ubuntu/canonical-test   
