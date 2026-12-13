---
description: MultiArch Alpine Linux + S6 + SnapRAID
alpine_branch: v3.24
arches: [aarch64, armhf, armv7l, i386, ppc64le, riscv64, s390x, x86_64]
tags: [service]
---

{% import "macros.md" as m with context %}
{% include "shields.md" %}

This [image][155] containerizes [SnapRAID][1] to setup
a just-works-yet-configurable software-RAID between a bunch of
disks, especially useful for datasets/files that seldom change
(e.g. home media storage).

{{ m.srcimage('alpine-s6') }} with the compiled [snapraid][3] binaries
installed in it. Also includes {{ m.alpinepkg('smartmontools') }}. {{
m.ghreleasestr('amadvance/snapraid') }}

???+ info "Now includes SnapRAID-Daemon"

    Started including a compiled [snapraid-daemon][5] binary and
    relevant configuration/service files to run this image as-a-service
    by default {{ m.sincev('15.2') }}.

    To get the command line usage as before,

      * Set the environment variable `SNAPRAID_SKIP_DAEMON=1`,
      * And switch the entrypoint to `/usershell`.

{% include "pull-image.md" %}

---
Run
---

By default the container starts the `snapraid-daemon` service, or we can
call `snapraid` directly on the container, or run `bash` in the
container to get a [user-scoped][114] shell,

=== "service"
    ``` sh
    docker run --rm \
      --name docker_snapraid \
      --device /dev/disk \
      --privileged \
      -p 7627:7627 \
      -v $PWD/config:/etc/snapraid \
      -v $PWD/content:/var/snapraid \
      -v /mnt:/mnt \
    woahbase/alpine-snapraid
    ```
=== "command"
    ``` sh
    docker run --rm -it \
      --name docker_snapraid \
      --device /dev/disk \
      --entrypoint='/usershell' \
      --privileged \
      -e SNAPRAID_SKIP_DAEMON=1 \
      -v $PWD/config:/etc/snapraid \
      -v $PWD/content:/var/snapraid \
      -v /mnt:/mnt \
    woahbase/alpine-snapraid \
      snapraid status
    ```
=== "shell"
    ``` sh
    docker run --rm -it \
      --name docker_snapraid \
      --device /dev/disk \
      --entrypoint='/usershell' \
      --privileged \
      -e SNAPRAID_SKIP_DAEMON=1 \
      -v $PWD/config:/etc/snapraid \
      -v $PWD/content:/var/snapraid \
      -v /mnt:/mnt \
    woahbase/alpine-snapraid \
      /bin/bash
    ```

--8<-- "multiarch.md"

---
##### Configuration
---

We can customize the runtime behaviour of the container with the
following environment variables.

| ENV Vars                 | Default      | Description
| :---                     | :---         | :---
| SNAPRAID_SKIP_DAEMON     | unset        | If set to a **non-empty-string** value (e.g. `1`), skips starting `snapraid-daemon` service. {{ m.sincev('15.2') }}
{% include "envvars/alpine-s6.md" %}

--8<-- "check-id.md"

Also,

* Does not provide a default `snapraid.conf`, you **must** bring your own
  as per your disk are setup.

* By default, the container expects

    * Data and parity stores under `/mnt` e.g. for
      n-data + m-parity disks `/mnt/data/disk[1..n]`
      and `/mnt/parity/parity[1..m]` respectively.

    * Content-file under `/var/snapraid`. Can also be configured
      to be replicated to any data/parity disks.

    * Paths must be exactly the same as configured in
      `/etc/snapraid/snapraid.conf`.

* Check the [manual][4] for configurations, documentations and CLI
  usage.

* Requires `--privileged` flag to detect file moves, or to read
  S.M.A.R.T data from disks, optionally one can mount individual
  disks with the `--device` flag. Without this, `snapraid` gives
  the `WARNING! UUID is unsupported for disks` warning and/or
  considers moved files as copied-then-removed.

* Previously, this image was intended to be run using the `snapraid`
    command-line interface, as a Nomad Periodic Job, or with task
    runners like Buildbot (or Jenkins), so it **did not** include any
    scheduler service (like `cron`) or notifier (e.g.  `apprise`)
    components.

    But {{ m.sincev('15.2') }}, the image defaults to starting
    `snapraid-daemon` to supervise running the `snapraid` tasks,
    optionally, to get the old functionality back, set the environment
    variable `SNAPRAID_SKIP_DAEMON` to a non-empty string, and start the
    container with the entrypoint `/usershell`. You still need to bring
    your own notifier scripts as before.

[1]: http://www.snapraid.it/
[2]: https://github.com/amadvance/snapraid
[3]: https://www.snapraid.it/download
[4]: https://www.snapraid.it/manual
[5]: https://github.com/amadvance/snapraid-daemon

{% include "all-include.md" %}
