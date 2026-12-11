# Task 2 Notes

For Task 2, we set up a local Gitea repository and connected it to a Gitea Actions runner on our Debian 13 VM.

We added a CI workflow that automatically configures, builds, and tests OpenSSH whenever changes are pushed or included in a pull request. The workflow checks that the main OpenSSH programs were built and verifies that SSH key generation works.

We also created a small Ansible playbook that installs the packages needed to build OpenSSH. We ran the playbook twice, and the second run completed with no changes, showing that the setup is repeatable.

The CI workflow and Ansible setup both completed successfully.
