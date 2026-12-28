# Upstream

Repackaging of [OpenSSH portable](https://www.openssh.com/portable.html), released on
OpenBSD's CDN, built for macOS as one relocatable package.

- Built from: openssh-10.7p1 (`.hermetic/hermetic.toml`, the tarball held to the lock and to its signature)
- The release 10.7p1 calls itself 10.7p2: `version.h` in the tarball, and at upstream's tag
  `V_10_7_P1`, kept `SSH_PORTABLE "p2"` from 10.6p2, so `ssh -V` and the banner say
  `OpenSSH_10.7p2`. The sources are built as released; the package is named after the release,
  10.7.1, and `test-binary.sh` expects what this one release says. Not reported upstream
- Reviewed through: 10.7p1, re-read 2026-12-28. 10.7p1 changes fourteen of the sixteen files
  relocate.patch touches (all but readpass.c and ssh-sk-client.c), 407 hunks in all. The three
  patches change the same lines as before, and the nearest of upstream's changes are:
  - sftp.c: `main` no longer declares `cp`, three lines above the one the patch changes; the
    patch's context line follows.
  - readconf.c: the `glob` of an `Include` takes an error callback, six lines below the line
    relocate.patch changes and 32 below include-env.patch's test, which still comes first, and
    the default identity files are a new list in a new order (the composite ML-DSA keys first,
    RSA last), ending six lines above the system known_hosts the patch relocates. The shipped `ssh_config` names its identity file, so
    the list is not read.
  - ssh-agent.c: `process_sign_request2` refuses a destination-constrained key for a user name
    past 256 bytes, by the `goto send` every other refusal takes, so agent-log.patch logs it as
    one; the patch's line stays at `send:`.
  - pathnames.h, which no patch touches, adds one compile-time path under the configuration
    directory, `ssh_host_mldsa87_p384_key`: a host key file, read like the others where the
    relocation does not reach, by design (`build.sh`, `install_prefix`).
  Elsewhere upstream's nearest change is ten lines or more from a line a patch changes. The
  programs built and the paths given at compile time (`Makefile.in`) are the same. The patches
  are written anew against 10.7p1, so each hunk applies at its own line. A bump re-reads the
  patches below against the new sources, since `patches/relocate.sha256` holds the sixteen files
  relocate.patch was written for, readconf.c and ssh-agent.c among them, and a bump that touches
  one fails the build before any patch applies

The agent, the server's launchd units, the installers and the package layout are this
repository's own additions, described in the README; they change nothing of upstream's
code. What does is below.

## Changes upstream does not have

| Change | Where | Here |
| --- | --- | --- |
| Paths resolve from the running executable, `<prefix>/etc/ssh` and `<prefix>/libexec`, instead of compile-time paths, so the package runs from wherever it is unpacked and reads its own `ssh_config` | `patches/relocate.patch`, sixteen files, twelve of them the client's | https://github.com/packcloser/openssh/pull/33 |
| `ssh` refuses to run when its package's `ssh_config` is missing (a binary copied out of its tree), where upstream reads a missing system configuration as an empty one and runs on the compiled-in defaults; `-F` names another | `patches/relocate.patch`, ssh.c | https://github.com/packcloser/openssh/pull/118 |
| An `Include` naming an unset environment variable is skipped at debug level, where upstream logs two error lines on every run; the shipped `ssh_config` reads the file `SSH_CONFIG_INCLUDE` names ahead of its defaults, when set | `patches/include-env.patch`, one file, readconf.c | https://github.com/packcloser/openssh/pull/73 |
| `ssh-agent` logs every sign request at INFO, given or refused: the time, the key, for a login the bound session's host key and the user, and the pid, cdhash and executable path of the process that last used the connection when the request was read (the audit token `LOCAL_PEERTOKEN` gives then). Upstream logs a refusal's reason and nothing of a signature it gives. macOS only | `patches/agent-log.patch`, one file, ssh-agent.c | https://github.com/packcloser/openssh/pull/125 |
| Built against LibreSSL's libcrypto and libfido2, both static, without OpenSSL; every binary signed by its name | `build.sh` | https://github.com/packcloser/openssh/pull/33, https://github.com/packcloser/openssh/pull/40 |
| The package's notices are generated from the headers of the sources it compiles, `share/licenses/NOTICES`, beside upstream's `LICENCE`, which leaves out a holder: `openbsd-compat/freezero.c` and `openbsd-compat/recallocarray.c` are Otto Moerbeek's, under ISC, whose notice is to "appear in all copies"; both are compiled on macOS, which has neither function, and `LICENCE` names four holders of its ISC-style compatibility code, not him. Not reported upstream, by decision | `notices.sh`; `test-binary.sh` fails a package whose `NOTICES` does not name him | https://github.com/packcloser/openssh/pull/120 |
| Since 10.7p1, `libcrux_internal.h` carries a part of KaRaMeL (`krml/internal/target.h`) whose comment names INRIA and Microsoft Corporation and "the Apache 2.0 and MIT Licenses". It is offered under either (KaRaMeL publishes a file for each, and libcrux marks its own files "MIT or Apache-2.0"), and the package takes it under MIT, whose terms `NOTICES` already holds | `notices.sh` takes that wording as MIT by reference; the comment is in `NOTICES` | https://github.com/packcloser/openssh/pull/187 |
