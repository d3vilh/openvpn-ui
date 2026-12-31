# User guide for the fork features (1.0.0 – 1.3.3)

This guide covers what this fork adds to the upstream OpenVPN UI. For installation and the original features, see the
[README](../README.md). All screenshots come from a test installation with sample data; red numbers refer to the lists below them.

| Version | What it brings |
|---------|----------------|
| 1.0.0 | SMTP e-mail alerts with `.ovpn` and 2FA QR attachments, editable e-mail text, fixes for upstream #96 and #97 |
| 1.0.1 | Expired certificates are shown as **Expired** |
| 1.1.0 | About page, labels for old and renewed certificates after **Renew** |
| 1.1.1 | Shell-injection fix, upstream #158 and #167 fixed, certificate-name rules with suggestions |
| 1.2.0 | **BCC** copies, **expiry reminders**, e-mail address checks with "Did you mean…?", settings fields that can really be cleared |
| 1.2.1 | **Send Email** button sends through the application's SMTP |
| 1.3.0 | **Renewal e-mail**: Renew sends the new `.ovpn` and 2FA QR code; editable subject and body for renewals |
| 1.3.1 | **Security**: the SMTP password and the admin password hash are no longer written to the log |
| 1.3.2 | **Certificates page**: buttons and badges aligned and kept on one line, confirmation before revoking one entry of a renewed pair, no leftover banner in the Create Certificate window |
| 1.3.3 | **Security**: the SMTP password is stored encrypted in the database when `OPENVPN_UI_SECRET_KEY` is set |

## Contents

1. [Where to find things](#1-where-to-find-things)
2. [E-mail (SMTP) settings](#2-e-mail-smtp-settings)
3. [BCC copies for admins and support](#3-bcc-copies-for-admins-and-support)
4. [Certificate expiry reminders](#4-certificate-expiry-reminders)
5. [E-mail address checks and suggestions](#5-e-mail-address-checks-and-suggestions)
6. [What a certificate e-mail looks like](#6-what-a-certificate-e-mail-looks-like)
7. [The Send Email button](#7-the-send-email-button)
8. [Two-factor authentication (2FA) and the QR code](#8-two-factor-authentication-2fa-and-the-qr-code)
9. [Certificate names](#9-certificate-names)
10. [Expired, old and renewed certificates](#10-expired-old-and-renewed-certificates)
11. [Testing without a real mail server](#11-testing-without-a-real-mail-server)
12. [Upgrading between versions](#12-upgrading-between-versions)
13. [Troubleshooting](#13-troubleshooting)

---

## 1. Where to find things

Open the **Configuration** menu. The e-mail settings are under **OpenVPN UI**; 2FA is chosen under **OpenVPN Server** and
**OpenVPN Client**.

![Configuration menu](images/fork/menu-configuration.png)

1. **Configuration → OpenVPN UI** – SMTP, BCC, reminders and e-mail text.

The **About** page in the top menu shows the version, credits and licence text. The version is also in the page footer.

## 2. E-mail (SMTP) settings

![E-mail (SMTP) Alerts card](images/fork/email-settings.png)

1. **Enable SMTP email alerts** – master switch. When it is off, nothing is sent (including reminders and **Send Email**).
2. **BCC** – hidden copies, see [section 3](#3-bcc-copies-for-admins-and-support).
3. **Send certificate expiry reminders** and the number of days – see [section 4](#4-certificate-expiry-reminders).
4. **Send reminders to** – who receives the reminders.
5. **Send reminder check now** – runs the reminder check immediately, so you can test it.
6. **Notify on** – which events send a mail: new certificate, **certificate renewed** (added in 1.3.0, so it is not visible in this older screenshot), revoked certificate, new UI user.

| Field | Notes |
|-------|-------|
| SMTP Host / Port | `587` = STARTTLS, `465` = implicit TLS, `25` = plain text. |
| Username / Password | Used only when a username is set. Go refuses to send a login over an unencrypted connection (except to `localhost`), so tick **Use TLS** when you use one. |
| Password field | The stored password is **never written into the page**. Leave the field empty to keep it; type a new one to replace it. |
| From Email / From Name | Sender shown to the recipient. |
| Use TLS / STARTTLS | Recommended; most providers require it. |
| Skip TLS certificate verification | Only for a relay with a self-signed certificate. |

Press **Save Config** at the bottom of the page. A field that you empty is really cleared (before 1.2.0 the old value came back).

The recipient of certificate and revoke mails is the **e-mail address entered for the certificate**. If it is empty, no mail is sent
to the user (the BCC copies are still sent).

**Editable text.** Further down, **Email message text** lets you change the subject and body of each mail with placeholders such as
`{{.ClientName}}`, `{{.SiteName}}`, `{{.Serial}}`, `{{.StaticIP}}`, `{{.ExpireDays}}`, `{{.ActorLogin}}`, `{{.RecipientName}}`,
`{{.RecipientEmail}}`, `{{.Login}}`. An empty field keeps the built-in text; a template with a syntax error falls back to it.

> **Security.** With `OPENVPN_UI_SECRET_KEY` set on the UI container (see the README), the SMTP password is stored encrypted in the UI's
> SQLite database (the `db` volume); without it the password is stored as plain text and the Settings page says so. Keep a copy of the
> key, and use a dedicated sending account. A new-certificate mail contains the client's private key (in the `.ovpn`) and, with 2FA, the
> TOTP secret (the QR code). Send it only over TLS to a trusted mailbox.

## 3. BCC copies for admins and support

Addresses in the **BCC** field get a **hidden copy of every alert mail**, including the `.ovpn` profile and 2FA QR code of new
certificates. The recipient does not see them: they travel only in the SMTP envelope, there is no `Bcc:` header.

- Separate several addresses with `,` or `;` – the UI saves them as a clean comma list.
- Use only trusted mailboxes: the copy contains the user's private key.
- Reminder mails are **not** sent with BCC (they list certificates, not keys).

## 4. Certificate expiry reminders

Tick **Send certificate expiry reminders**, enter the number of days before expiry (one or several, for example `30,7,1`; the
default is `30,7`) and the **Send reminders to** addresses (if empty, the BCC addresses are used).

- The check runs every 6 hours. Each certificate is reminded **once per window**: with `30,7`, one mail at 30 days and one at 7 days.
- One mail lists all certificates that entered a window: name, expiry date, days left and serial number. It contains no keys or profiles.
- Revoked and expired certificates are skipped, and so is the old half of a renewed pair.
- **Send reminder check now** sends a mail immediately for everything inside the window and shows a green or red message. Use a
  large number of days (for example `1000`) when you only want to test.

![Reminder mails in Mailpit](images/fork/mailpit-inbox.png)

1. A reminder mail, addressed to the reminder recipients (`[+1]` means one more recipient).

After testing, set the days back to your real values.

## 5. E-mail address checks and suggestions

Every field that takes an e-mail address (BCC, reminder recipients, From Email, the certificate's client e-mail, the EasyRSA vars
e-mail, user profile) is checked while you type, and again on the server.

![Typo suggestion and invalid address](images/fork/email-hints.png)

1. Yellow hint: the address is valid but probably a typo (`gmial.com`, `.con`, …). Click the blue address to apply the fix.
2. Red hint: the address is not valid; the form cannot be saved until it is fixed.

Lists also suggest commas when addresses are separated by spaces.

## 6. What a certificate e-mail looks like

![Certificate e-mail](images/fork/email-sent.png)

1. **To** – only the certificate's owner.
2. **Bcc** – the hidden copies (a mail viewer that shows the envelope, such as Mailpit, lists them; the recipient never does).
3. Validity and static IP of the new certificate.
4. Attachments: the `.ovpn` profile and, when 2FA is on, the QR code `<name>-2fa-qr.png`.

### Renewed certificates

When you click **Renew** on a certificate, the application creates the new certificate and, if SMTP is enabled and **Certificate renewed**
is ticked under *Notify on*, e-mails the new `.ovpn` profile and (with 2FA) the QR code to the address registered on the certificate,
with the BCC copies. The subject and body can be changed under *Email message text → Certificate renewed*; placeholders:
`{{.ClientName}}`, `{{.ExpireDate}}` (new expiry date), `{{.ExpireDays}}` (days left), `{{.StaticIP}}`, `{{.ActorLogin}}`, `{{.SiteName}}`, `{{.Serial}}`.
Notes:
- The old certificate stays valid until you **Revoke** it (see [section 10](#10-expired-old-and-renewed-certificates)), so the user can switch profiles without an outage.
- The 2FA secret does not change on renewal. The QR code is attached again for convenience.
- If the certificate has no registered e-mail address, nothing is sent (a note is written to the log).

## 7. The Send Email button

In the **Certificates** list, click a certificate name to open its details window.

![Certificate details](images/fork/cert-details-send-email.png)

1. **Registered e-mail** – where the profile will be sent.
2. **Send Email** – sends the `.ovpn` profile (and the QR code, if any) through the SMTP settings of the application, plus the BCC copies.
3. Only a **valid** (not revoked, not expired) certificate with a registered address can be sent.

If SMTP is switched off, the button offers to open your local mail program with a text-only message instead (no attachments).

## 8. Two-factor authentication (2FA) and the QR code

There are **two** separate "Authentication Mode" settings, and both must say *Two Factor Authentication (2FA)*:

| Where | Menu |
|-------|------|
| The server asks for a one-time code | Configuration → **OpenVPN Server** |
| Client profiles carry `auth-user-pass`, the certificate form shows **2FA Name**, and a QR code is generated | Configuration → **OpenVPN Client** |

If only the server is set to 2FA, the form has no 2FA Name field, no QR code is created, and profiles lack the login prompt. A QR
code exists only for certificates created **after** 2FA was switched on in the client settings; older certificates must be revoked,
deleted and created again.

## 9. Certificate names

New certificate names may use letters, digits, `.`, `_`, `-` and `@`, up to 64 characters, and must start with a letter or digit.
While you type, the form shows the rule and, for a name that breaks it, a red hint with a clickable suggestion. The server checks
the same rule. Existing certificates are not affected. This also closes a shell-injection hole (1.1.1).

## 10. Expired, old and renewed certificates

- A certificate past its expiry date shows a red **Expired** status (before 1.0.1 it stayed "Valid").
- After **Renew**, the old certificate is labelled *Old certificate – renewed, still active* and the new one *Renewed (new)*. The old one
  remains valid until you **Revoke** it, so users can switch profiles without an outage.

## 11. Testing without a real mail server

Run [Mailpit](https://github.com/axllent/mailpit) next to the UI and set SMTP Host `mailpit`, Port `1025`, no username, TLS off. Every
mail then appears at `http://<host>:8025`. Example for `docker-compose.override.yml`:

```yaml
services:
  mailpit:
    image: axllent/mailpit:latest
    ports:
      - "8025:8025/tcp"
```

## 12. Upgrading between versions

Database columns for new settings are added automatically at start-up. For a production server:

1. Back up `./db` and `./pki` (and take a disk snapshot if you can).
2. In the folder with `docker-compose.yml`, set the new `UI_VERSION` in `.env`.
3. `docker compose pull openvpn-ui`, then `docker compose up -d --no-deps --force-recreate openvpn-ui`. The VPN server
   container is not touched and connected clients stay connected.
4. Check the footer version, the certificate list and **Configuration → OpenVPN UI**.
5. To roll back, put the previous version in `.env` and recreate the UI container again.

Do not combine a UI upgrade with an OpenVPN server image upgrade; do them in separate steps.

## 13. Troubleshooting

| Symptom | Likely cause and fix |
|---------|----------------------|
| Nothing is sent | **Enable SMTP email alerts** is off, or the event is not ticked under *Notify on*. |
| Red message mentioning TLS / authentication | A username is set but TLS is off. Tick **Use TLS**, or clear the username for a local relay. |
| `Send Email` says "not enabled" | Enable SMTP first (see 2). |
| No e-mail after **Renew** | SMTP is off, **Certificate renewed** is not ticked under *Notify on*, or the certificate has no registered e-mail address. The reason is written to the UI log (`docker compose logs openvpn-ui \| grep -i renewal`). |
| `Send Email` says "No valid certificate found" | The certificate is revoked, expired or deleted. |
| No QR code in the mail | 2FA is not enabled in **OpenVPN Client** settings, or the certificate was created before it was (see 8). |
| A table in the reminder mail looks broken (stray `< td>`, shifted cells) | Fixed in 1.3.0: long HTML lines were wrapped by the mail server. Upgrade. |
| Settings saved but the old value is back | Fixed in 1.2.0; upgrade. |
| The page changes do not appear after an upgrade | Hard-refresh the browser (Ctrl+F5). |
| Reminder says nothing to send | No certificate is inside the reminder window, or it was already reminded. Use a larger number of days to test. |
