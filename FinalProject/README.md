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

The summary goes to standard error (`stderr`), which keeps it separate from
the output of remote commands on standard output (`stdout`).

### Feature demonstration

### Reproduce the feature demo

### Reproduce the feature demo

The [full OpenSSH-FinalProject repository](https://github.com/comp590-fall26-csuci/OpenSSH-FinalProject)
contains the complete OpenSSH source, our `HandshakeSummary` implementation,
and the container setup needed to build and run it. This `FinalProject`
folder contains the files we changed and the evidence for grading.

Clone the full repository and follow its `container/README.md` to prepare
the development environment. Then run the demo commands below from the
root of that checkout.

```bash
git clone https://github.com/comp590-fall26-csuci/OpenSSH-FinalProject.git
cd OpenSSH-FinalProject
```

Run this demo from the root of the full `OpenSSH-FinalProject` checkout.
Follow the [container guide](container/README.md) to build the `openssh-dev`
image and configure OpenSSH before running `make`. The demo assumes an SSH
server is listening on port 22 on the Debian VM.

Start an interactive container. `--network=host` lets the client inside
the container reach the VM’s SSH server at `127.0.0.1`.

```bash
podman run --rm -it --network=host \
  --userns=keep-id:uid=1000,gid=1000 \
  --volume "$PWD:/workspace" \
  openssh-dev
```

Inside the container, build the current checkout and verify that the client starts.

```bash
make -j2 && ./ssh -V
```

Run these two checks. Replace `liam-mail` with your SSH login if needed.
`-F /dev/null` keeps personal SSH settings from affecting the comparison.

```bash
./ssh -F /dev/null liam-mail@127.0.0.1 whoami
./ssh -F /dev/null -o HandshakeSummary=yes liam-mail@127.0.0.1 whoami
```

After successful login, both commands print the remote username. The
first uses the default setting and shows no summary. The second prints
the **SSH Handshake Summary** once before user authentication.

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

