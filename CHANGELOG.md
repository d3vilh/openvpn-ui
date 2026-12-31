# Changelog

Changes in this fork relative to upstream [d3vilh/openvpn-ui](https://github.com/d3vilh/openvpn-ui).
A task-oriented walkthrough with screenshots is in [docs/USER-GUIDE.md](docs/USER-GUIDE.md).

## [1.3.4] - 2026-12-31

### Changed
- **Images are published** to GitHub Container Registry as `ghcr.io/dubey-omprakash/openvpn-ui:<version>`. The workflow
  `.github/workflows/publish.yml` builds the image with `build/build.sh` when a version tag is pushed and refuses to publish if the tag does
  not match `AppVersion` in `lib/version.go`. A fresh install no longer needs a local build (see the install steps in the
  [openvpn-server](https://github.com/dubey-omprakash/openvpn-server) README).
- **README rewritten** for this project: install, the values this UI needs, features, e-mail alerts, upgrading, known limitations, building from source.
  The long upstream text, its Docker Hub links and links to other projects were removed. The user guide's upgrade chapter now uses the published images.
- Neutral example values in the EasyRSA forms and in the defaults of a new database (India: `IN`, `KA`, `Bengaluru`, `Your Company`, `IT`,
  `vpn-admin@example.com`) instead of sample values from another country. A database that already exists is not changed.
- The image label `version` now follows the release (it still said 0.9.5.6). The About page lists only the credits the licence requires.

### Removed
- `docs/docker-compose.yml` (the maintained compose files are in the server repository) and `docs/UPSTREAM-ISSUES.md`.
  The one open item of that page, that revoking only the new entry of a renewed certificate does not block it, is now under *Known limitations* in the README.

## [1.3.3] - 2026-12-03

### Security
- **The SMTP password can now be stored encrypted.** With the environment variable `OPENVPN_UI_SECRET_KEY` set on the UI container, the password
  is written to the SQLite database as AES-256-GCM ciphertext, so a copy of `./db` (for example in a backup) no longer contains it in clear
  text. A password that an earlier version stored as plain text is encrypted at the next start. The password is decrypted only when a mail is sent.
- Without the variable nothing changes: the password stays plain text, the UI logs a warning at start-up, and the Settings page says so.
- Create the key once with `openssl rand -base64 32` and keep a copy. If the key is lost or changed, the stored password cannot be read; type it
  again on the Settings page.

## [1.3.2] - 2026-12-03

### Fixed
- **Certificates page alignment.** The greyed-out Renew, Revoke and Delete buttons now have the same size as the active ones,
  and the date badges, e-mail badges and action buttons no longer wrap onto a second line in a narrow window.
- The Create Certificate window no longer shows the success or error banner of the previous action.

### Changed
- **Revoke asks for confirmation on a renewed pair.** Revoking the old entry warns that the old profile stops working.
  Revoking the new entry warns that this only cancels the renewal and does not block a profile the user already has;
  to block it, revoke the old entry first and then the remaining certificate.

## [1.3.1] - 2026-12-01

### Security
- **The SMTP password and the admin password hash are no longer written to the application log.** At every start-up the
  debug log printed the full settings record (including the SMTP password in clear text) and the admin user record. Anyone who
  could read `docker logs` could see them. The log now only says that the settings and the admin account were loaded.
  If SMTP was enabled with a real password on an earlier version, change that password.

## [1.3.0] - 2026-12-01

### Fixed
- **Renewing a certificate now e-mails the new profile.** Before, **Renew** created the new certificate but sent nothing; the
  user never received the renewed `.ovpn` file or the 2FA QR code. The renewal mail goes to the e-mail address registered on the
  certificate (with the BCC copies) and carries the new `.ovpn` and, with 2FA, the QR code.
- The **Send Email** button and the renewal mail use the newest valid certificate of the client (the renewed one), and take the
  e-mail address from whichever certificate of the client has one.
- **Broken table rows in long e-mails** (for example the expiry reminder with many certificates showed a stray `< td>` and
  shifted cells for one user). The body was sent as one very long line, and mail servers wrap lines over 998 characters in the
  middle of a tag. All mail bodies are now sent as quoted-printable, and the reminder table has one row per line.

### Added
- **E-mail text for renewals**: its own subject and body under *Configuration → OpenVPN UI → Email message text*, with the
  placeholders `{{.ClientName}}`, `{{.ExpireDate}}` (new expiry date), `{{.ExpireDays}}` (days left), `{{.StaticIP}}`,
  `{{.ActorLogin}}`, `{{.SiteName}}`, `{{.Serial}}`. Empty fields keep the built-in text.
- A **Certificate renewed** switch under *Notify on* (on by default).

## [1.2.1] - 2026-12-01

### Fixed
- The **Send Email** button in the certificate details window now sends the `.ovpn` profile (and the 2FA QR code,
  if any) through the SMTP settings of the application, to the e-mail registered on the certificate, instead of
  only opening the local mail program. If SMTP is not enabled it offers the old text-only mail-client fallback.
  Only valid (not revoked) certificates can be sent. The e-mail shows the static IP and the days left until expiry.

## [1.2.0] - 2026-11-30

### Added
- **Certificate expiry reminders**: an optional e-mail to admins / tech support a chosen number of days before a
  certificate expires (for example `30,7,1`), sent once per certificate and window. It lists certificates, expiry dates and
  serial numbers (no keys). Checked every 6 hours; a "Send reminder check now" button on the settings page tests it.
- **E-mail address checks with "Did you mean ...?" suggestions** on the BCC, reminder recipients, From Email, certificate
  client e-mail, EasyRSA vars and user profile fields: live hints in the browser (wrong syntax, `gmial.com`, `.con`, missing `@`,
  addresses separated by spaces) and the same checks on the server, so a wrong address is rejected with a suggested fix.
- **BCC field** in the email settings: optional comma- or semicolon-separated addresses (admins or support) that receive a
  hidden copy of every alert email, including the .ovpn profile and 2FA QR code of new certificates.

### Fixed
- Clearing a text field on the settings page (SMTP username, From email, custom email text) now really clears it;
  before, the old value silently came back.
- The stored SMTP password is no longer written into the settings page HTML; leave the field blank to keep it.

## [1.1.1] - 2026-11-12

### Security
- Fixed shell command injection: certificate names, static IP, expiry days and all other values passed to the
  helper scripts are now validated and shell-quoted. The certificate passphrase is no longer written to the logs.

### Fixed
- Upstream #158: `custom.js` is no longer loaded in the page header before jQuery (it stays in the footer).
- Upstream #167: the `<tls-crypt>` block is added to generated `.ovpn` files only when the server config enables
  tls-crypt; `ta.key` is no longer required otherwise.

### Changed
- New certificate names may contain only letters, digits, `.`, `_`, `-` and `@`, and must start with a letter or digit.
  The form shows the rule and suggests a cleaned-up name; the server enforces it too. Existing certificates are unaffected.

## [1.1.0] - 2026-11-11

### Added
- **About page** (top menu) with version, credits, licence text and links to the repositories and third-party notices.
- After **Renew**, the old and the renewed certificate are labelled ("Old certificate - renewed, still active" /
  "Renewed (new)") and the Revoke button explains what it does for each. The old certificate stays valid until it is revoked.

### Changed
- The footer is shorter (credits moved to the About page).
- Removed the upstream author's "Buy me a coffee" donation buttons and the donation link in the upgrade table from the README
  and docs; the credit to the original authors stays. Added `.gitattributes` so GitHub counts Go, not the bundled front-end libraries, as the main language.

## [1.0.1] - 2026-11-11

### Fixed
- Expired certificates were shown as "Valid" (green) in the details popup, with only a "will soon expire" note. `index.txt` keeps
  the `V` flag after expiry, so the UI now compares the expiry time with the current time: expired certificates show a red
  "Expired" status, a red expiry date and a "This Certificate has expired!" message. Renew stays available for them.

## [1.0.0] - 2026-11-06

First release of the fork. Based on upstream `0.9.5.6`.

### Added
- **SMTP email alerts** (Configuration > OpenVPN UI > Email (SMTP) Alerts):
  - SMTP host, port, username/password, from address and name.
  - Implicit TLS (port 465) and STARTTLS (587), with an option to skip
    certificate verification; authentication only when a username is set.
  - Per-event switches: certificate created, certificate revoked, user created.
  - New-certificate emails attach the `.ovpn` profile and, when 2FA is enabled,
    the 2FA QR code (`.png`).
- **Customisable email text**: subject and body for each event can be edited
  under "Email message text", using Go template placeholders such as
  `{{.ClientName}}`. Empty fields keep the built-in message.

### Fixed
- Certificate details popup did not open for names containing a period
  ([d3vilh/openvpn-ui#96](https://github.com/d3vilh/openvpn-ui/issues/96)).
  Modal ids are now sanitised with a new `safeid` template function.
- Renew, Revoke and Delete returned a 404 for certificates with a period in
  the name, or whose `index.txt` entry has no `/name=`, `/LocalIP=` or
  `/2FAName=` suffix
  ([d3vilh/openvpn-ui#97](https://github.com/d3vilh/openvpn-ui/issues/97)).
  Links now fall back to the CN, `none` and `dynamic.pool`, so a URL never
  contains an empty segment.
- Certificate list shows the CN when the name is empty.
- Revoke email lookup matches the certificate by name or CN.
- Default HTML email bodies escape user-supplied values.
- New-user emails show the new user's login instead of the admin's.

### Changed
- Version is now defined in `lib/version.go` and shown in the page footer.
- Repository links in the footer, login page, docs and README point to this fork; the upstream project is credited in the
  footer and README.
- Go module path renamed from `github.com/d3vilh/openvpn-ui` to `github.com/dubey-omprakash/openvpn-ui` (go.mod, imports,
  generated router file, `build/build.sh`). The dependency `d3vilh/openvpn-server-config` is unchanged.
- Added `THIRD-PARTY-NOTICES.md`, the fork's copyright line in `LICENSE`, and a hobby-project/no-warranty notice in the README.
- Neutral placeholder texts in the SMTP settings form.
- Removed the upstream `FUNDING.yml`; the sample `docs/docker-compose.yml` uses locally built images.

### Notes
- The SMTP password is stored as plain text in the UI's SQLite database.
  Restrict access to the `db` volume.
