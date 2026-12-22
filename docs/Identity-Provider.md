# Single sign-on with Authelia and LLDAP

The `identity` role adds a shared login service for one or more DHIS2 instances:

- **LLDAP** keeps the users and groups. Admins manage them in its web UI.
- **Authelia** checks passwords against LLDAP, asks for a second factor (TOTP or
  WebAuthn), and is the OpenID Connect (OIDC) provider for DHIS2.

Both run in one container (the `[identity]` host). LDAP listens on `127.0.0.1`
only and is never reachable from the network.

| Hostname | Serves | Who uses it |
|---|---|---|
| `identity_auth_fqdn`, e.g. `auth.example.org` | Authelia login portal, OIDC endpoints | Everyone who signs in |
| `identity_users_fqdn`, e.g. `users.example.org` | LLDAP web UI, behind Authelia | Members of `lldap_admin` |

## Requirements

- Two DNS records, both pointing at the proxy. Both names must be under one
  parent domain (`example.org` above): Authelia can only protect hosts under
  its session cookie domain.
- `proxy=nginx` or `proxy=openresty`.
- `TLS_TYPE=letsencrypt`, or `customssl` with a certificate that covers both
  names. Self-signed certificates do not work: DHIS2 must trust the
  certificate when it calls Authelia. If the `customssl` certificate comes
  from a private CA (an internal CA, or `mkcert` for a local test), set
  `identity_ca_cert` to the CA certificate on the controller. The playbook
  then adds it to each OIDC instance's system and Java trust stores.
- Hostnames under a public top-level domain (`.org`, `.gov`, a country code).
  DHIS2 checks each OIDC URL with a validator that rejects other endings
  such as `.test`, `.lan`, `.local` or `.internal`, and then ignores the
  provider: the login page shows no single sign-on button. For a local test,
  use names under `example.org` with entries in `/etc/hosts`.
- An SMTP account for production. Users need email to set their first
  password, reset it and register a second factor.
- Each user who signs in through Authelia needs a unique, working email
  address in LLDAP.

## Inventory

```ini
[identity]
idp  ansible_host=172.19.2.40

[instances]
dhis  ansible_host=172.19.2.11  fqdn=hmis.example.org  dhis2_version=2.42  oidc_authelia=true

[all:vars]
identity_auth_fqdn=auth.example.org
identity_users_fqdn=users.example.org
identity_smtp_address=submission://smtp.example.org:587
identity_smtp_username=authelia@example.org
```

The scheme sets the TLS mode: `submission://` for STARTTLS on 587 (or 2587),
`submissions://` for TLS from the first byte on 465 (or 2465). DHIS2's single
TLS setting does not map one to one: check the port. Amazon SES works with its
SMTP credentials; the sender must be a verified SES identity.

Write the SMTP password to `/opt/ansible/secrets/identity_smtp_password` on the
controller (mode 0600). Without `identity_smtp_address`, Authelia writes its
mails to `/var/lib/authelia/notification.txt` on the identity host. That is for
testing only.

Run `ansible-playbook dhis2.yml` or only this role with
`ansible-playbook dhis2.yml --tags identity,create-instance`.

## Standalone identity server behind an edge proxy

The identity server can run on its own host, with DHIS2 instances on other
servers (in other inventories) signing in through it. This layout fits an edge
proxy that ends TLS for every public hostname and forwards plain HTTP to the
servers behind it over a private link such as WireGuard:

```
browser ──TLS──> edge (certificate for auth and users) ──HTTP over WireGuard──> identity server proxy ──> Authelia / LLDAP
DHIS2 servers ──TLS──> edge ──> same path   (token, userinfo, JWKS)
```

Inventory of the identity server (no `[instances]`, no `[databases]`):

```ini
[web]
proxy  ansible_host=172.19.2.2

[identity]
idp  ansible_host=172.19.2.40

[all:vars]
proxy=nginx
identity_auth_fqdn=auth.example.org
identity_users_fqdn=users.example.org
identity_behind_edge=true
identity_edge_trusted_ips=10.98.0.1         # the edge, as this server sees it
identity_edge_listen_address=10.98.0.3      # this server's address on the edge link
```

And in `inventory/group_vars/all/identity.yml` (a list does not work in the
INI `[all:vars]` section), one entry per DHIS2 instance on another server:

```yaml
identity_oidc_clients:
  - name: mbdrtrain                        # client_id, and LLDAP group dhis2-mbdrtrain
    base_url: https://mbdr.example.org/train  # the instance's public URL
```

With `identity_behind_edge=true`:

- The identity vhosts listen on the HTTP port only, with no certificate and no
  redirect. They take the client address from `X-Forwarded-For`, but only from
  `identity_edge_trusted_ips`, and tell Authelia that the browser used https.
- The host publishes the proxy container's HTTP port only on
  `identity_edge_listen_address`. It makes no port forward on the host's
  default address, so the plain-HTTP vhosts are not reachable from the local
  network. Set up the link to the edge (WireGuard) before you run the
  playbook. If the host was installed before without this setting, remove the
  old forward: `lxc network forward delete lxdbr1 <default address>`.
- `TLS_TYPE` is not used on this server.

On the edge, one server block for both names (OpenResty or nginx):

```nginx
server {
  listen 443 ssl http2;   # nginx 1.25.1 and later also accept: listen 443 ssl; http2 on;
  server_name auth.example.org users.example.org;
  ssl_certificate     /path/to/certificate;   # covers both names
  ssl_certificate_key /path/to/key;

  location / {
    proxy_pass http://10.98.0.3;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto https;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
  }
}
```

Keep the `Host` header: the identity server picks the vhost by name.

### Connecting a DHIS2 instance on another server

1. Add the instance to `identity_oidc_clients` on the identity server and run
   `ansible-playbook dhis2.yml --tags identity`. The run names the secret file
   for each client: `/opt/ansible/secrets/identity_oidc_client_<name>`.
2. In the instance's own inventory, set (secret encrypted with ansible-vault,
   see [Ansible-Vault.md](Ansible-Vault.md)):

   ```ini
   mbdrtrain  ansible_host=172.19.2.11  fqdn=mbdr.example.org  dhis2_base_path=train  oidc_authelia=true  oidc_authelia_client_id=mbdrtrain
   ```

   and in `host_vars/mbdrtrain/vault.yml`:

   ```yaml
   oidc_authelia_client_secret: "<contents of identity_oidc_client_mbdrtrain>"
   identity_auth_fqdn: auth.example.org
   # Only if the public name does not route from inside the instance:
   # identity_auth_ip: 172.16.60.3   # the edge's internal address
   ```

3. Run `ansible-playbook dhis2.yml --tags create-instance` on that server. The
   instance must reach `https://auth.example.org` and trust its certificate.
   Test from inside the instance:
   `curl -sS https://auth.example.org/.well-known/openid-configuration`.

The `base_url` in `identity_oidc_clients` must match the instance's public
URL exactly, including the path: DHIS2 sends `<base_url>/oauth2/code/authelia`
as the redirect URL, and Authelia refuses any other.

## What `oidc_authelia=true` does on an instance

- Registers an OIDC client in Authelia, named after the instance. Its redirect
  URL is `<instance base URL>/oauth2/code/authelia`.
- Creates the LLDAP group `dhis2-<instance>`. Only its members may sign in to
  that instance through Authelia.
- Writes the `oidc.provider.authelia.*` settings to `dhis.conf`, with
  `mapping_claim = preferred_username` (the LLDAP username). DHIS2 then shows a
  **Sign in with single sign-on** button on its login page. To change the
  button, set `oidc_authelia_display_alias`, `oidc_authelia_login_image` (a
  URL or a path relative to the login page) and
  `oidc_authelia_login_image_padding` (for example `0px 4px`). Without a
  login image, DHIS2 may show a broken image on the button.
- Adds the Authelia hostname to `/etc/hosts` in the instance container,
  pointing at the proxy (LXD, identity host in the same inventory). DHIS2
  calls Authelia server to server, and the public name often does not route
  back into the host from a container. With `identity_auth_ip` set, the entry
  points at that address instead (for example an edge proxy).

DHIS2 does not create users at first login. Each person needs a DHIS2 user
with **External authentication only (OpenID or LDAP)** turned on and the
**OIDC mapping value** set to their LLDAP username.

To match on email instead, set `oidc_authelia_mapping_claim=email` on the
instance and put the person's LLDAP email in the OIDC mapping value. Email is
easier when the same person has different usernames on different DHIS2
instances. Before you use it, make sure that users cannot change their own
email in LLDAP: a user who sets their email to an address that is mapped in
DHIS2 can sign in as that DHIS2 user. By default only members of
`identity_users_ui_group` can open the LLDAP UI, and LLDAP itself listens on
127.0.0.1 only, so ordinary users cannot change any of their details. Keep it
that way if you match on email.

## First login

Before the first run, set `identity_lldap_admin_email` to an address that no
person will use for their own account, such as a team mailbox. LLDAP needs a
unique email on every user, and the default (`email` from `[all:vars]`) is
usually the admin's personal address, which then cannot be used for their
own account. LLDAP sets this email only when it creates `admin`. If you
missed it, change the email of `admin` in the LLDAP UI. Ansible does not
reset it.

1. Read the admin password on the controller:
   `/opt/ansible/secrets/identity_lldap_admin_password`.
2. Open `https://<identity_users_fqdn>`. Authelia asks for the username
   `admin` and that password, then asks you to register a second factor. The
   one-time code for that goes to the admin email address
   (`identity_lldap_admin_email`, default `email`).
3. LLDAP then shows its own login page. Sign in as `admin` again.
4. Create an account for yourself, add it to `lldap_admin`, and use that from
   now on.

The built-in `admin` account belongs to Ansible: LLDAP resets its password to
the controller secret at every start. Do not use it day to day.

## Secrets

All secrets are files under `/opt/ansible/secrets/` on the controller, created
on the first run:

| File | Use |
|---|---|
| `identity_lldap_admin_password` | LLDAP `admin` account |
| `identity_authelia_bind_password` | `authelia` service account in LLDAP |
| `identity_lldap_jwt_secret`, `identity_lldap_key_seed` | LLDAP internals |
| `identity_authelia_session_secret`, `identity_authelia_storage_key`, `identity_authelia_reset_jwt_secret`, `identity_authelia_oidc_hmac_secret` | Authelia internals |
| `identity_oidc_jwks.key` | Key that signs Authelia's OIDC tokens |
| `identity_oidc_client_<instance>` and `.digest` | OIDC client secret (plaintext for `dhis.conf`, hash for Authelia) |

To rotate an OIDC client secret, delete both `identity_oidc_client_<instance>`
files and run the playbook again.

## Limits of this version

- Subdomains only. A sub-path layout (for sites without DNS control) is not
  supported yet. LLDAP supports sub-paths since 0.6.0.
- No apache2 support.
- One Authelia instance with in-memory sessions: restarting Authelia signs
  everyone out of the portal (DHIS2 sessions are not affected).
- Single sign-out from DHIS2 to Authelia is not set up.
