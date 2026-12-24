# doris

Provisions a single-node Apache Doris FE+BE (analytics database backend for
DHIS2) inside an LXD container, and wires it up to the paired PostgreSQL
instance and DHIS2 instance.

## Requirements

LXD only — hosts in `[apache_doris]` with `ansible_connection=ssh` cause this
role to fail with a clear error. Requires `community.general`,
`community.mysql`, `community.postgresql`, `ansible.posix`, and
`ansible.utils` collections (installed by `deploy/deploy.sh`).

## Role Variables

See `defaults/main.yml` for `doris_version`, `doris_user`, `doris_home`,
`java_home`, `doris_download_url`. Per-host inventory variables (set in
`deploy/inventory/hosts`, documented in `hosts.template`):

- `apache_doris_db` (on an `[instances]` host) — name of the `[apache_doris]`
  host this instance's analytics queries should use. Required to opt in.
- `apache_doris_db_user` / `apache_doris_db_password` — optional, default to
  `doris_user` and an auto-generated password stored under
  `/opt/ansible/secrets/apache_doris_db_password`.
- `lxd_memory_limit`, `doris_fe_heap_size`, `doris_be_mem_limit` — optional
  memory tuning, unset = no limit.
- `doris_be_java_heap_size` — optional, for example `3072m`. Size of the Java
  heap inside BE, which reads PostgreSQL over JDBC. It is separate from
  `doris_be_mem_limit`. Unset = the Doris default (2048m).
- `doris_auto_upgrade` — default `false`. See below.

## Upgrading Doris

A change of `doris_version` (or of the AVX2 / noavx2 build) on a host that
already runs Doris is an upgrade. Doris stops for a few minutes, so the role
fails until you allow it:

1. Make sure no analytics job is running, and that none starts during the
   upgrade.
2. Take a snapshot, for example `lxc snapshot doris before-upgrade`. Doris cannot
   be downgraded in place. The snapshot is the way back.
3. Run the playbook with `-e doris_auto_upgrade=true`.

The role stops Doris, moves the old program files and a copy of the FE metadata
to `{{ doris_home }}/backup-<old version>-<time>`, and installs the new build.
The analytics tables stay in place. An upgrade needs about 15 GB of free disk
space for the new tarball, the new build and the backup. Settings that you added to `fe.conf` or
`be.conf` by hand are kept. `mem_limit` and the FE heap size are not: they always
come from the inventory (`doris_be_mem_limit`, `doris_fe_heap_size`), or from
the memory of the host. Delete the backup directory and the snapshot when the
new version works.

## How it's invoked

Not run directly — included from `deploy/dhis2.yml` as `- role: doris`,
gated on `groups['apache_doris'] | length > 0`, after `postgres` and before
`create-instance`.
