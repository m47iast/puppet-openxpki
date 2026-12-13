# OpenXPKI Puppet module

This module is being developed for a focused Debian 12 OpenXPKI deployment using the upstream Debian repository, PostgreSQL, SoftHSM, Apache, and the WebUI. It is not yet a complete or production-ready deployment: Apache site configuration, the current upstream WebUI session format, and the full realm/user/workflow configuration still need implementation and Debian acceptance.

The first-release target and boundaries are recorded in [DESIGN-DECISIONS.md](DESIGN-DECISIONS.md). Upstream configuration sources and known compatibility gaps are tracked in [UPSTREAM-PROVENANCE.md](UPSTREAM-PROVENANCE.md).

## Current module behavior

- Configures `https://packages.openxpki.org/v3/bookworm/`.
- Installs `libopenxpki-perl`, `openxpki-i18n`, and `libdbd-pg-perl`. The current `libopenxpki-perl` package depends on Apache and recommends the PostgreSQL DBI driver; the module does not yet configure Apache's WebUI site.
- Installs and initializes SoftHSM2/OpenSC.
- Optionally manages local PostgreSQL 15, the OpenXPKI database, schema, and session role.
- Renders the database, crypto, realms, and WebUI configuration files under `/etc/openxpki`.

The retired `openxpki-cgi-session-driver` package is not in the current OpenXPKI Bookworm package index and is no longer requested by this module.

## Requirements

- Debian 12 (Bookworm)
- Puppet 7 or 8
- `puppetlabs/apt` 9.x, 10.x, or 11.x, and `puppetlabs/postgresql` 10.x
- `puppetlabs-apt` 11.2.0 requires Puppet 8 and `puppetlabs-stdlib` 9.x

`metadata.json` declares supported dependency ranges. Validate the selected module combination in the consuming Puppet environment.

## Usage

The main class manages the database by default:

```puppet
include openxpki
```

For an externally managed database, set `openxpki::manage_database: false` in Hiera and provide compatible connection settings and credentials. Do not separately declare `openxpki::database` when the main class is already managing it.

## Non-secret Hiera settings

Example site-specific settings:

```yaml
openxpki::hsm: 'softhsm'
openxpki::manage_database: true

openxpki::database::db_name: 'openxpki'
openxpki::database::db_user: 'openxpki'
openxpki::database::db_session_user: 'openxpki_session'
openxpki::database::db_host: '127.0.0.1'
openxpki::database::db_port: 5432

openxpki::realms:
  example:
    label: 'Example CA'
    baseurl: 'https://pki.example.invalid/webui/example/'
    description: 'Example realm'
    color: '#EFD'
```

Keep all secret values in encrypted Hiera (for example, hiera-eyaml), not in manifests, plaintext YAML, or documentation examples. Hiera supplies decrypted strings; the module wraps these values as Puppet `Sensitive` data. The current implementation requires these keys:

- `openxpki::database::password`
- `openxpki::database::session_password`
- `openxpki::hsm::so_pin`
- `openxpki::hsm::user_pin`
- `openxpki::hsm::svault_key`
- `openxpki::crypto::default_secret`
- `openxpki::crypto::ratoken_secret`
- `openxpki::webui::cookie_key`

The module accepts the secret keys listed above; any site-specific Hiera aliases are managed by the consuming Puppet environment.

## Files currently managed

- `/etc/openxpki/config.d/system/database.yaml`
- `/etc/openxpki/config.d/system/crypto.yaml`
- `/etc/openxpki/config.d/system/realms.yaml`
- `/etc/openxpki/client.d/service/webui/default.yaml`

## Validation and support boundary

Puppet PDK is not used. Catalog compilation and application have succeeded in a Debian test environment, and a second agent run converged without changes. This does not yet verify OpenXPKI service health, the Apache route, authentication, or certificate workflows; the rendered core YAML structure also remains to be checked independently.

Local PostgreSQL provisioning is scoped to PostgreSQL 15 on Debian 12. External PostgreSQL must be compatible with the selected OpenXPKI release. OpenXPKI package versions default to the repository candidate unless pinned by the site.

The module is licensed under Apache-2.0. Upstream-derived file licensing and provenance must also be verified before redistributing additional OpenXPKI configuration.
