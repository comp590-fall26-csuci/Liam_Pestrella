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

### Liam

- Create the container development environment
- Install the OpenSSH build dependencies in the container
- Build and test OpenSSH with Podman or Docker
- Document the container build and development process
- Implement the `HandshakeSummary` feature

### Shared Work

- Add automated tests
- Open and review the feature pull request
- Create the final release
- Collect screenshots and recordings
- Create and present the final presentation

## Directory layout

```text
FinalProject/
├── .gitea/
│   └── workflows/
│       └── openssh-ci.yml                  # Gitea CI workflow
├── ansible/
│   ├── inventory.ini                       # Ansible target hosts
│   └── setup.yml                          # CI infrastructure setup
├── container/
│   ├── Dockerfile                         # Debian 13 development image
│   └── README.md                          # Podman build and test instructions
├── docs/
│   ├── build-notes.md
│   └── task2-notes.md
├── recordings/
│   ├── task1.cast                         # OpenSSH build and run
│   └── task3.cast                         # HandshakeSummary feature demo
├── screenshots/
│   ├── task2-ansible-success.png
│   ├── task2-gitea-pr-ci-success.png
│   └── task3-handshake-summary-success.png
├── README.md                              # Final project overview
├── readconf.c                             # Parses HandshakeSummary and sets its default
├── readconf.h                             # Declares the client option field
├── ssh_config.5                           # Documents the option in the SSH client manual
└── sshconnect.c                           # Prints the summary during connection setup
```

## Upstream Project

- Project: OpenSSH Portable
- Repository: https://github.com/openssh/openssh-portable
- Starting commit: `7eb0ba1cbe23449ea2c52d8117f214a571b3af0c`

