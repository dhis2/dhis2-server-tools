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

Write the SMTP password to `/opt/ansible/secrets/identity_smtp_password` on the
controller (mode 0600). Without `identity_smtp_address`, Authelia writes its
mails to `/var/lib/authelia/notification.txt` on the identity host. That is for
testing only.

Run `ansible-playbook dhis2.yml` or only this role with
`ansible-playbook dhis2.yml --tags identity,create-instance`.

## What `oidc_authelia=true` does on an instance

- Registers an OIDC client in Authelia, named after the instance. Its redirect
  URL is `<instance base URL>/oauth2/code/authelia`.
- Creates the LLDAP group `dhis2-<instance>`. Only its members may sign in to
  that instance through Authelia.
- Writes the `oidc.provider.authelia.*` settings to `dhis.conf`, with
  `mapping_claim = preferred_username` (the LLDAP username). DHIS2 then shows a
  **Sign in with single sign-on** button on its login page.
- Adds the Authelia hostname to `/etc/hosts` in the instance container,
  pointing at the proxy (LXD only). DHIS2 calls Authelia server to server, and
  the public name often does not route back into the host from a container.

DHIS2 does not create users at first login. Each person needs a DHIS2 user
with **External authentication only (OpenID or LDAP)** turned on and the
**OIDC mapping value** set to their LLDAP username.

## First login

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
