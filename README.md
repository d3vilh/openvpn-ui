# OpenVPN UI – web interface for managing an OpenVPN server

**OpenVPN UI** is a self-hosted web interface for administering an OpenVPN server running in Docker. Create, renew and revoke
client certificates, download `.ovpn` profiles, turn on two-factor authentication (2FA, TOTP), e-mail profiles to users, and read
the server logs from your browser. It is written in Go and runs as a container next to
[`openvpn-server`](https://github.com/dubey-omprakash/openvpn-server). Quick to deploy and easy to use for small OpenVPN environments.

[![latest release](https://img.shields.io/github/v/release/dubey-omprakash/openvpn-ui?label=release&style=flat-square)](https://github.com/dubey-omprakash/openvpn-ui/releases/latest)
[![licence: MIT](https://img.shields.io/badge/licence-MIT-green?style=flat-square)](LICENSE)
[![container image](https://img.shields.io/badge/image-ghcr.io-blue?style=flat-square&logo=docker&logoColor=white)](https://github.com/dubey-omprakash/openvpn-ui/pkgs/container/openvpn-ui)
[![built with Go](https://img.shields.io/badge/built%20with-Go-00ADD8?style=flat-square&logo=go&logoColor=white)](go.mod)

<img src="https://raw.githubusercontent.com/dubey-omprakash/openvpn-ui/main/docs/images/OpenVPN-UI-Home.png" alt="OpenVPN UI home screen"/>

**Quick links:** [Install](#install) · [Features](#features) · [User guide with screenshots](docs/USER-GUIDE.md) ·
[Upgrading](#upgrading) · [Changelog](CHANGELOG.md) ·
[Server image and install guide](https://github.com/dubey-omprakash/openvpn-server)

Based on [d3vilh/openvpn-ui](https://github.com/d3vilh/openvpn-ui) (MIT licence).

> This is a personal hobby project, provided without any warranty. Test changes on a non-production machine first.

## Install

The UI runs next to the OpenVPN server container and shares its folders, so it is installed **together with the server** from the
[`openvpn-server`](https://github.com/dubey-omprakash/openvpn-server) repository. Its README starts with the list of values to set
(organisation details, admin password, encryption key, address ranges) and then needs only:

```bash
git clone --branch v1.0.1 https://github.com/dubey-omprakash/openvpn-server.git /opt/openvpn-server
cd /opt/openvpn-server
# edit config/easy-rsa.vars, .env and server.conf as described there
docker compose up -d
```

The UI image is `ghcr.io/dubey-omprakash/openvpn-ui:<version>`; the version is set by `UI_VERSION` in `.env`. The UI listens on port `8080`,
which should be reachable only from your admin network.

**Values this UI needs from you**

| What | Where | Notes |
|---|---|---|
| Admin user and password | `.env`: `OPENVPN_ADMIN_USERNAME`, `OPENVPN_ADMIN_PASSWORD` | required, no default |
| Key for the stored SMTP password | `.env`: `OPENVPN_UI_SECRET_KEY` | required. `openssl rand -base64 32`; keep a copy |
| Public address of your VPN server | UI: *Configuration → OpenVPN Client → Server address* | set it **before** creating profiles; the sample value `127.0.0.1` does not work for users |
| Organisation details for new certificates | UI: *Configuration → EasyRSA vars* | the organisation details of the certificate authority itself are fixed when the server first starts (see the server README) |
| E-mail alerts | UI: *Configuration → OpenVPN UI* | optional, see below |

## Features

| Area | Change |
|------|--------|
| **SMTP email alerts** | Send email when a certificate is created or revoked, or a UI user is created. New-certificate emails carry the `.ovpn` profile and, with 2FA enabled, the 2FA QR code as attachments. |
| **BCC copies** | Hidden copies of every alert mail (including `.ovpn` and QR code) to admins / tech support; several addresses separated by `,` or `;`. |
| **Expiry reminders** | Optional mail a chosen number of days before a certificate expires (for example `30,7`), listing the certificates, to admins / tech support. |
| **Renewal e-mail** | Renewing a certificate e-mails the new `.ovpn` profile and 2FA QR code to the user; subject and body are editable. |
| **Send Email button** | The certificate details window sends the `.ovpn` profile and 2FA QR code through the application's SMTP, instead of opening a mail program. |
| **E-mail checks** | Every e-mail field validates the address and suggests a fix ("Did you mean gmail.com?"), in the browser and on the server. |
| **Security fix** | Shell command injection through certificate names and other form values is closed; names are validated (letters, digits, `.`, `_`, `-`, `@`). |
| **Smaller bug fixes** | `custom.js` no longer loads before jQuery; `.ovpn` files embed `ta.key` only when tls-crypt is enabled; the certificate details window opens for names containing a period (`first.last`); Renew / Revoke / Delete work for those names and for older certificates without a name / 2FA / local-IP suffix. |
| **Expired status, About page** | Expired certificates show as **Expired**; old and renewed certificates are labelled after **Renew**; About page with credits and licence. |
| **Custom email text** | Subject and body of every email can be edited in the UI with Go-template placeholders. |
| **Smaller fixes** | Revoke email finds the certificate by name or CN; HTML email bodies escape user-supplied values; new-user emails show the new user's login. |

### Email (SMTP) alerts

Open **Configuration → OpenVPN UI → Email (SMTP) Alerts**, fill in the form and press **Save Config**.

| Field | Notes |
|-------|-------|
| Enable SMTP email alerts | Master switch. When off, nothing is sent. |
| SMTP Host / Port | `587` uses STARTTLS, `465` uses implicit TLS (SMTPS), `25` is plain text. |
| Username / Password | Authentication is used only when a username is set. Go refuses to send credentials over an unencrypted connection, so enable TLS when you use a login. |
| From Email / From Name | Sender shown to the recipient. |
| Use TLS / STARTTLS | Recommended. Required by most providers (Gmail, Microsoft 365, SES, ...). |
| Skip TLS certificate verification | Only for relays with self-signed certificates. |
| Notify on | New certificate, certificate revoked, new UI user account. Each can be switched off separately. |

The recipient is the **email address entered for the certificate or user**. If it is empty, no email is sent to the user.
BCC, expiry reminders, the **Send Email** button and the two authentication settings needed for the 2FA QR code are described step by step, with
annotated screenshots, in the **[user guide](docs/USER-GUIDE.md)**.

![E-mail (SMTP) Alerts card](docs/images/fork/email-settings.png)

**Message text.** Under *Email message text (optional)* you can set a site name and a subject and body for each of the
three events. Leave a field empty to keep the built-in message. If a template has a syntax error, the built-in message
is used instead, so an alert is never lost.

| Placeholder | Meaning |
|-------------|---------|
| `{{.SiteName}}` | Product / site name set above |
| `{{.ClientName}}` | Certificate name |
| `{{.Serial}}` | Certificate serial number |
| `{{.StaticIP}}` | Static IP assigned to the client, if any |
| `{{.ExpireDays}}` | Certificate validity in days |
| `{{.ActorLogin}}` | UI user who performed the action |
| `{{.RecipientName}}` / `{{.RecipientEmail}}` | Person who receives the email |
| `{{.Login}}` | Login of a newly created UI user |

Example body: `Hello {{.RecipientName}}, your {{.SiteName}} access "{{.ClientName}}" is attached. It is valid for {{.ExpireDays}} days.`

**Testing without a real mail server.** Run [Mailpit](https://github.com/axllent/mailpit) next to the UI. Set host `mailpit`,
port `1025`, TLS off, no username; every message appears at `http://<host>:8025`. Add to `docker-compose.override.yml`:

```yaml
  mailpit:
    image: axllent/mailpit:latest
    container_name: mailpit
    ports:
      - "8025:8025/tcp"
```

**Security notes**
- The SMTP password is stored **encrypted** (AES-256-GCM) in the UI's SQLite database (`./db`) when `OPENVPN_UI_SECRET_KEY` is set on the UI container, so a copy of `./db` alone does not reveal it. Without the variable it is stored as plain text and the UI logs a warning. The key is in your compose file, so protect that file as well, and keep a copy of the key: with a lost key the password has to be typed again on the Settings page. Use a dedicated sending account or app password.
- A new-certificate email contains the client's private key (inside the `.ovpn`) and, with 2FA, the TOTP secret (the QR code) in the same message. Send it only over TLS to a trusted mailbox, or switch the notification off and hand the profile over another way.
- Choose a long, unique admin password (`OPENVPN_ADMIN_PASSWORD`; there is no default). Inside a compose file, a `$` in the password must be written as `$$`.


## Frequently asked questions

**How do I manage OpenVPN users and certificates from a web page?**
Install this UI together with `openvpn-server` (see [Install](#install)), open `http://<server>:8080`, and use the *Certificates* page
to create, renew, revoke and download client profiles.

**Does it support two-factor authentication for OpenVPN?**
Yes. Choose the 2FA mode under *Configuration → OpenVPN Server*; users scan a QR code with an authenticator app
(Google Authenticator, Microsoft Authenticator, Aura and similar TOTP apps).

**Can it e-mail the `.ovpn` profile to a user?**
Yes, through your own SMTP server. See [Email (SMTP) alerts](#email-smtp-alerts). The SMTP password is stored encrypted.

**Which OpenVPN version does it manage?**
The server image published with it, `ghcr.io/dubey-omprakash/openvpn-server`, runs OpenVPN 2.7.

**Do I need to build anything?**
No. Both images are published on GitHub Container Registry; the install needs only `git`, Docker and Docker Compose.

**Is it safe to expose on the internet?**
No. Keep port `8080` reachable only from your admin network or over the VPN itself.

## Upgrading

Back up `./db` and `./pki` first (a disk snapshot is better still). Then set the new `UI_VERSION` in `.env`, pull and recreate only the UI container:

```bash
cd /opt/openvpn-server
nano .env                                       # UI_VERSION=<new version>
docker compose pull openvpn-ui
docker compose up -d --no-deps --force-recreate openvpn-ui
```

The VPN server container is not touched and connected users stay connected. New database columns are added automatically at start-up.
To roll back, put the previous version in `.env` and recreate the container again. Read the release notes first, and do not combine a UI
upgrade with a server image upgrade in one step.

## Known limitations

- Revoking only the **new** entry of a renewed certificate cancels the renewal and does **not** block that certificate. To block a profile, revoke the old entry first, then the remaining one. The Certificates page asks for confirmation to make this clear.
- A revoked certificate stays connected until the OpenVPN server is restarted (button on the Certificates page).
- The server certificate cannot be renewed from the UI.

### Certificate names

Names such as `first.last` or `user@example.com` work. Certificates created before the UI recorded name, local IP and 2FA name
in `pki/index.txt` appear under their CN and can be renewed, revoked and deleted like any other.


### Cryptography note

OpenVPN with OpenSSL uses classical algorithms (for example RSA/ECDSA certificates, AES-GCM data channel). This project does
**not** by itself provide post-quantum protection. Anyone describing a deployment as "quantum safe" needs to back that up
with the key-exchange and signature algorithms actually configured.


## Building from source

```bash
git clone https://github.com/dubey-omprakash/openvpn-ui.git
cd openvpn-ui/build
./build.sh                       # needs docker; produces local/openvpn-ui:latest
cd .. && git checkout build/Dockerfile*   # build.sh edits the Dockerfiles in place; restore them
```

Published images are built the same way by `.github/workflows/publish.yml` when a version tag is pushed.

## Versioning

This project uses [Semantic Versioning](https://semver.org): `MAJOR.MINOR.PATCH`. Each release updates `lib/version.go` (shown in the page footer),
adds an entry to [CHANGELOG.md](CHANGELOG.md), is tagged `vX.Y.Z` in git and is published as the image tag. Current version: **1.3.4**.

## Licence, credits and disclaimer

[MIT licence](LICENSE): free to use, copy, modify and share, without any warranty. Use it at your own risk and review the security notes above
before exposing the UI to the internet.

- The copyright notices of the original authors are kept in `LICENSE`.
- Libraries and bundled files are listed with their licences in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- OpenVPN and EasyRSA (GPL-2.0) run in the server image. "OpenVPN" is a registered trademark of OpenVPN Inc.; this project is not affiliated with or endorsed by OpenVPN Inc.
