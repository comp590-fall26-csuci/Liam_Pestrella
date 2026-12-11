# OpenSSH Final Project

This is our COMP 590 final project using OpenSSH Portable.

The original OpenSSH source code is kept in the root of this repository. All
course-specific infrastructure, recordings, documentation, screenshots, and
presentation files are kept inside this `FinalProject` directory.

## Project Goal

Our goal is to create a reproducible development and CI/CD environment for
OpenSSH Portable using Ansible, containers, Gitea, and Gitea Actions.

We also plan to add an OpenSSH client feature called
`HandshakeSummary`. When enabled, it will print a short, beginner-friendly
explanation of the SSH connection and handshake process.

The feature will be disabled by default and will not change the SSH protocol,
encryption, or normal SSH behavior.

## Team Responsibilities

### Dimitri

- Build and test the original OpenSSH source
- Create the Ansible environment
- Configure Gitea and Gitea Runner
- Create the Gitea Actions CI/CD pipeline
- Configure pull request checks and branch protection

### Partner

- Create the container development environment
- Install the OpenSSH build dependencies in the container
- Build and test OpenSSH with Podman or Docker
- Document the container build and development process

### Shared Work

- Implement the `HandshakeSummary` feature
- Add automated tests
- Open and review the feature pull request
- Create the final release
- Collect screenshots and recordings
- Create and present the final presentation

## Directory Layout

- `ansible/` - Ansible inventory, playbooks, and configuration files
- `container/` - Dockerfile or Containerfile and container documentation
- `docs/` - Build notes, architecture notes, and project documentation
- `recordings/` - Asciinema recordings
- `screenshots/` - CI/CD, pull request, and feature screenshots
- `presentation/` - Final presentation files

## Upstream Project

- Project: OpenSSH Portable
- Repository: https://github.com/openssh/openssh-portable
- Starting commit: `7eb0ba1cbe23449ea2c52d8117f214a571b3af0c`

## Current Status

Task 1 is in progress. We are building and testing the original, unmodified
OpenSSH source on Debian 13 before beginning feature development.
