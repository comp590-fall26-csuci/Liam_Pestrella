# Task 1 Build Notes

This is what we did to get Task 1 working on our Debian 13 VM.

We cloned OpenSSH Portable from GitHub and built it locally.

Commands used:

- autoreconf
- ./configure --with-pam --with-libedit
- make -j"$(nproc)"

The build completed successfully. The locally built client was OpenSSH 10.6p2
using OpenSSL 3.5.9.

Since we cloned the project directly from GitHub, we had to run autoreconf to
create the configure script. We also installed the required Debian development
packages using APT.

We tested the locally built SSH client without replacing the version already
installed by Debian.
