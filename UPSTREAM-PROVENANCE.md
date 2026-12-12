# OpenXPKI Configuration Provenance

This inventory documents upstream OpenXPKI configuration material already used by the module. It is not a license grant or a statement of endorsement.

## Baseline

- Project: [openxpki/openxpki-config](https://github.com/openxpki/openxpki-config)
- Branch checked out locally: `community`
- Baseline revision: `3db43cc5fa20052ffc15fd88b2283528ffd37538` (`Listen on IPv6 with nginx`, 2026-11-11)
- Package index checked: `https://packages.openxpki.org/v3/bookworm/dists/bookworm/release/binary-amd64/Packages`, Release metadata dated 2026-11-16; candidate entries included `libopenxpki-perl` and `openxpki-i18n` version `3.34.4-0`.

The local configuration checkout is development-time source material only. Target nodes must not require that Git checkout.

## Module files and source paths

| Module file | Upstream source | Revision and adaptation |
|---|---|---|
| `templates/config.d/system/database.yaml.epp` | `config.d/system/database.yaml` | Baseline revision above; reduced to the module's PostgreSQL connection inputs and EPP secret parameter. |
| `templates/config.d/system/crypto.yaml.epp` | `config.d/system/crypto.yaml` | Baseline revision above; adapted for SoftHSM and EPP-managed secrets. The upstream copyright notice is retained in the template. |
| `templates/config.d/system/realms.yaml.epp` | `config.d/system/realms.yaml` | Baseline revision above; realm fields are parameterized. The embedded default WebP value matches the upstream realm image data. |
| `files/realm_default_webp.base64` | The default realm `image` data URI in `config.d/system/realms.yaml` | Extracted from the baseline revision above; byte-for-byte image payload comparison passed. |
| `templates/client.d/service/webui/default.yaml.epp` | `client.d/service/webui/default.yaml` | Adapted from historical revision `b8a2f5523f3fe805a0e2cccb3be5fbefd0fb1bdf` (`Replace client config with Mojolicious setup`, 2025-05-20). Its session settings predate the current baseline and must be reconciled before using the current package candidate. The template's former comment incorrectly named the EST file; this has been corrected. |
| `files/schema-psql.sql` | Historical `contrib/sql/schema-psql.sql` | The module file identifies this source path and contains the v3 schema dated 2023-07-19. The source path existed at revision `13bc4c676a13a69f9abf644e15d1914f779f1569`; current upstream has since split PostgreSQL backend and frontend schema files. Reconcile this old schema with the current release before relying on it. The module copy retains attribution lines. |

No additional upstream config files should be copied until the exact source revision, modifications, and redistribution terms are recorded here or adjacent to the file.

## Compatibility and licensing notes

- The current package index does not contain `openxpki-cgi-session-driver`. The current upstream WebUI configuration describes the session driver as included in the package, and uses the newer `session.database` structure. The module's legacy EPP instead uses `session.driver`/`session.params`; this requires a later compatibility update.
- `libopenxpki-perl` `3.34.4-0` depends on `apache2` and recommends `libdbd-pg-perl`. Installing the package does not configure Apache's WebUI reverse proxy or the required site/TLS behavior.
- The pinned `QUICKSTART.md` starts `openxpki-serverd` and identifies `/run/openxpkid/openxpkid.sock` as its backend socket. For the WebUI it starts `openxpki-clientd`; the sample Apache site proxies WebUI paths to `/run/openxpki-clientd/openxpki-clientd.sock` and expects operator-managed TLS files under `/etc/openxpki/tls/`.
- The sample Apache site also exposes RPC, healthcheck, EST, CMC, and ACME routes. Those are outside the first-release scope; do not install the sample site wholesale when implementing the WebUI-only frontend.
- The checked-out configuration repository has no tracked top-level `LICENSE`, `LICENCE`, or `COPYING` file. Existing file-level copyright notices are retained, but upstream redistribution terms still require confirmation before further vendoring or release.
