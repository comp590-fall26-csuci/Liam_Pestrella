# OpenSSH development container

This guide builds and tests our OpenSSH checkout in a Debian 13 container
using Podman. Run the Build the image and Start an interactive shell commands from the repository root on the Debian VM.

## Build the image

podman build -t openssh-dev -f container/Dockerfile container



The Dockerfile installs the build tools and development libraries, including
the PAM and LibEdit libraries enabled by our CI configuration.

## Start an interactive shell

podman run --rm -it \
  --userns=keep-id:uid=1000,gid=1000 \
  --volume "$PWD:/workspace" \
  openssh-dev



This mounts the repository at /workspace inside the container. You can
edit the source on the VM and rebuild it from the container shell. Source
edits and build files persist in the checkout after you type exit.

## Configure, build, and run OpenSSH

Run these commands inside the container, from /workspace:

autoreconf --force --install --verbose &&
  ./configure --with-pam --with-libedit &&
  make -j2 &&
  ./ssh -V



autoreconf regenerates the configure script. The configuration enables
PAM and LibEdit to match CI. make -j2 compiles with up to two jobs, and
./ssh -V prints the version of the client built from this checkout.

## Run the test suite

From /workspace inside the container, run:

TEST_SSH_FAIL_FATAL=yes make tests



The full suite can take several minutes. When it finishes, run echo $?
immediately afterward. An exit status of 0 means the suite passed.
