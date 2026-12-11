# OpenSSH Final Project

This is our COMP 590 final project using OpenSSH Portable.

The original OpenSSH source code is kept in the root of this repository. All
course-specific infrastructure, recordings, documentation, screenshots, and
presentation files are kept inside this `FinalProject` directory.

## Liam’s contributions

I built the local OpenSSH development environment and implemented
`HandshakeSummary`, an opt-in feature that explains what happened during an
SSH connection before the user logs in. I verified the feature against the SSH
server on our Debian VM and recorded the demo with asciinema.

### Reproducible development environment

I created a [Debian 13 Dockerfile](container/Dockerfile) with the tools and
libraries needed to compile OpenSSH, including GCC, Make, Autoconf, OpenSSL,
PAM, and LibEdit. The local build uses `--with-pam --with-libedit` to match the
configure flags in our [Gitea CI workflow](.gitea/workflows/openssh-ci.yml).

I used Podman to mount the OpenSSH checkout at `/workspace`. That let me edit
files on the VM and rebuild them inside the container without rebuilding the
image after each source change. For the demo, I used `--network=host` so the
client inside the container could reach the VM’s SSH server at `127.0.0.1:22`.

The [container guide](container/README.md) documents how to build the image,
start an interactive shell, and build, run, and test OpenSSH. Run those
commands from the full `OpenSSH-FinalProject` checkout.

### HandshakeSummary implementation

| File | What I changed |
| --- | --- |
| [`readconf.h`](readconf.h) | Added the `handshake_summary` field to the SSH client’s options structure. |
| [`readconf.c`](readconf.c) | Registered the keyword and reused OpenSSH’s yes/no parser. The setting defaults to `no`, can be enabled through `-o` or `ssh_config`, and appears in `ssh -G` output. |
| [`sshconnect.c`](sshconnect.c) | Added `print_handshake_summary()` and call it when the setting is enabled, after the initial key exchange and before user authentication. |
| [`ssh_config.5`](ssh_config.5) | Documents the setting and its default in the SSH client manual. |

The summary goes to standard error (`stderr`), which keeps it separate from
the output of remote commands on standard output (`stdout`).

### Feature demonstration

I built the modified client inside Podman and connected it to the Debian VM’s
SSH server with `-o HandshakeSummary=yes`. The client printed:

```text
SSH Handshake Summary:
  Connected to 127.0.0.1 on port 22.
  Completed the initial key exchange.
  Server host-key algorithm: ssh-ed25519.
  The encrypted connection is ready for user authentication.
```

- [Task 3 asciinema recording](recordings/task3.cast)
- [Screenshot of the handshake summary](screenshots/task3-handshake-summary-success.png)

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

