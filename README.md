# Keycloak eGov Plugins Setup

This repository builds a setup sidecar for `ghcr.io/aivot-digital/keycloak-egov-plugins`.
The sidecar renders the realm templates in `realms/` and applies the desired Keycloak
configuration with `keycloak-config-cli`.

## What It Configures

- `master` realm for administration and deployment automation
- `staff` realm for employee authentication
- `customer` realm for customer identity provider integration
- clients, roles, users, authentication flows, SMTP settings and realm policies

The client scopes and protocol mappers a template sets on a client are applied
as a complete list: entries added to that client directly in Keycloak are removed
on the next setup run. Make such changes in the templates.

## Local Development

Requirements:

- Docker
- Docker Compose

Start the local test setup:

```bash
docker compose -f docker-compose.test.yml up -d --build
```

The local test setup Keycloak is then available
at [http://localhost:8080/](http://localhost:8080/).

Default test credentials:

- Bootstrap admin: `admin` / `admin`
- Configured admin: `superuser` / `My-Super-Secret-Password-No.1`

The configured admin password is temporary. Keycloak will ask for an email
verification and a password change after login. It is only set when the admin
user is created; later setup runs do not reset it (the credential is marked
with `userLabel: "initial"`). Later runs also leave the admin's OTP and pending
required actions (for example the forced password change) untouched.

The Mailpit inbox for test emails is at [http://localhost:9025/](http://localhost:9025/).

## Updating A Running Setup

After changing realm templates or the entrypoint, rebuild and rerun the setup
sidecar:

```bash
docker compose -f docker-compose.test.yml up -d --build --force-recreate keycloak-setup
```

To inspect logs:

```bash
docker compose -f docker-compose.test.yml logs -f keycloak-setup
```

### Upgrading To Keycloak 26.8.2

Since 26.8.2 the Admin REST API only accepts tokens with the `kc-admin-api`
client scope. New installations get it through the bootstrap import. Systems set
up before 26.8.2 skip the bootstrap import, so their deployment client lacks the
scope and the setup fails with `401 Unauthorized`. Add it once by hand before
the first setup run on 26.8.2:

1. Log in to the admin console of the `master` realm.
2. Open Clients → the deployment client → Client scopes → Add client scope.
3. Select `kc-admin-api` and add it as `Default`.

The setup then adds the scope to the staff realm `backend` client itself.

## Bootstrap Flow

The initial setup needs the temporary Keycloak bootstrap admin to create the
deployment client and configure its service account.

On later runs, the bootstrap admin is disabled by the managed `master` realm
configuration. The entrypoint therefore checks the credentials before importing:

1. Try authenticating with the deployment client.
2. If that works, skip the bootstrap import and apply all realm updates directly.
3. If the deployment client does not exist yet, try the bootstrap admin.
4. If the bootstrap admin works, apply `master/bootstrap-master.yml` first.
5. If both credentials are rejected, fail fast with a credential-focused log message.

This avoids waiting through the default `120s` `keycloak-config-cli` availability
timeout when the system is already configured.

## Selecting Realms

`KEYCLOAK_REALMS` selects the realms a run applies, in the given order (default:
`master,staff,customer`). The staff and customer realm names are set with
`KEYCLOAK_STAFF_REALM_NAME` (default: `staff`) and `KEYCLOAK_CUSTOMER_REALM_NAME`
(default: `customer`). Names may only contain lowercase letters, digits, `_` and
`-`, must not be `master`, and the staff and customer names must differ. Staff
realm names must also differ from the customer realm name used in other runs;
the setup cannot detect that across runs.

To deploy several staff realms, run the container once for `master,customer` and
then once per staff realm with `KEYCLOAK_REALMS=staff`, each with its own
`KEYCLOAK_STAFF_REALM_NAME`, `HOSTNAME` and `BACKEND_CLIENT_SECRET`. A staff-only
run does not need the `KEYCLOAK_ADMIN_*` variables. On a fresh Keycloak, let the
first run finish before starting the others, so only one run performs the
bootstrap import. `docker-compose.test.yml` shows this with a second staff realm.

Notes:

- Realms that are no longer selected are not deleted from Keycloak.
- The customer realm name is part of its SAML entity ID
  (`$HOSTNAME/idp/realms/<name>`). Renaming it requires registering the new entity
  ID with the identity providers.

## Login Flow

In production, the staff and master realms use the flow `username und otp`
(`realms/*/authentication-flows/password-otp.yml`): username and password, then
an OTP or a recovery code. Users without OTP must set it up during login.
Development uses the Keycloak default `browser` flow.

With `KEYCLOAK_PASSKEYS_ENABLED=true`, the login form also offers sign-in with a
passkey. A passkey login skips the OTP step, because the passkey policy requires
user verification (PIN or biometrics). Users register passkeys in the account
console. Password and OTP keep working for everyone.

## Identity Provider Certificates

Identity providers with a `metadata_descriptor_url` in their `meta.json` get
certificate changes automatically. Providers without one (currently Mein
Unternehmenskonto) list their signing certificates in `signing_certificates`,
which Keycloak receives as a comma-separated list. When a provider announces a new
certificate, add it to the list before the switch so both are accepted, and
remove the old one after the switch.

## Configuration Layout

- `master/bootstrap-master.yml`: minimal first-run setup for the deployment client
- `realms/master/realm.yml.j2`: managed master realm configuration
- `realms/staff/realm.yml.j2`: staff realm configuration
- `realms/customer/realm.yml.j2`: customer realm configuration
- `realms/*/authentication-flows/`: reusable authentication flow definitions
- `realms/customer/idps/`: identity provider metadata and attribute mappings
- `build.py`: renders Jinja templates into `.generated/dev` and `.generated/prod`
- `entrypoint.sh`: applies generated configs in the container

The Docker build runs `build.py` and copies the generated files into `/configs`.
At runtime, `ENVIRONMENT=development` uses `/configs/dev`; `ENVIRONMENT=production`
uses `/configs/prod`.

In production, all realms require HTTPS for every request (`sslRequired: all`).
Keycloak must run with `KC_HOSTNAME` set to its public `https://` URL. Keycloak
checks the scheme of that URL, so internal plain-HTTP calls (setup sidecar,
backend) keep working. With an `http://` hostname, Keycloak rejects logins and
token requests in every realm, including the master realm admin console.

In production, users in the staff and master realms must create recovery codes
right after setting up OTP ("Add Recovery Codes" option of the OTP setup). As the
login flow forces OTP setup, this covers every new user, including the initial
admin. Users that already have OTP need the "Recovery Authentication Codes"
required action assigned once in the admin console.

When removing a user's OTP (for example after a lost device), also assign the
"Configure OTP" required action. Otherwise the user can keep logging in with
password and recovery codes without setting up OTP again.

## Building The Setup Image

```bash
docker build -t keycloak-egov-plugins-setup .
```

## Important Environment Variables

- `ENVIRONMENT`: `development`, `dev`, `production` or `prod`
- `KEYCLOAK_REALMS`, `KEYCLOAK_STAFF_REALM_NAME`, `KEYCLOAK_CUSTOMER_REALM_NAME`:
  see [Selecting Realms](#selecting-realms)
- `KEYCLOAK_PASSKEYS_ENABLED`: `true` or `false` (default), see [Login Flow](#login-flow)
- `KEYCLOAK_URL`: internal Keycloak URL, for example `http://keycloak:8080`
- `HOSTNAME`: external application hostname used in realm/client configuration
- `KEYCLOAK_BOOTSTRAP_ADMIN_USERNAME`
- `KEYCLOAK_BOOTSTRAP_ADMIN_PASSWORD`
- `KEYCLOAK_DEPLOYMENT_CLIENT_NAME`
- `KEYCLOAK_DEPLOYMENT_CLIENT_SECRET`
- `KEYCLOAK_ADMIN_USERNAME`
- `KEYCLOAK_ADMIN_PASSWORD`
- `SMTP_HOST`, `SMTP_PORT`, `SMTP_USERNAME`, `SMTP_PASSWORD`
- `SMTP_FROM`, `SMTP_FROM_DISPLAY`
- `SMTP_STARTTLS`: `true` (default) or `false`, only disable for local test mail servers without TLS
- `BACKEND_CLIENT_SECRET`

The deployment client secret must stay stable between runs. If it changes in an
already configured system, the setup sidecar cannot authenticate with the existing
deployment client until the secret is updated in Keycloak.

## Validation

Check the Compose rendering:

```bash
docker compose -f docker-compose.test.yml config
```

Check the entrypoint syntax:

```bash
bash -n entrypoint.sh
```

Run the template rendering locally:

```bash
python3 -m pip install -r requirements.txt
python3 build.py
```
