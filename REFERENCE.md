# OpenXPKI module reference

This reference describes the module as it exists today. The first-release contract is documented in [DESIGN-DECISIONS.md](DESIGN-DECISIONS.md); current compatibility gaps are tracked in [UPSTREAM-PROVENANCE.md](UPSTREAM-PROVENANCE.md).

## Class `openxpki`

Main entry point. Includes installation, SoftHSM, and configuration. It includes local PostgreSQL provisioning by default.

### Parameters

- `hsm` (`Enum['softhsm']`): HSM backend. Default: Hiera `openxpki::hsm`, falling back to `softhsm`.
- `manage_database` (`Boolean`): include `openxpki::database`. Default: Hiera `openxpki::manage_database`, falling back to `true`.

When using an external database, set `manage_database` to `false` and supply the matching OpenXPKI and WebUI connection values. Do not separately declare the database class while the main class manages it.

## Class `openxpki::install`

Adds the OpenXPKI Bookworm APT source and installs:

- `libopenxpki-perl`
- `openxpki-i18n`
- `libdbd-pg-perl`

`libdbd-pg-perl` is provided by Debian's configured APT sources. The current OpenXPKI package index does not contain `openxpki-cgi-session-driver`; the module no longer requests that package. `libopenxpki-perl` depends on Apache, but this class does not configure Apache's WebUI site.

## Class `openxpki::config`

Renders database, crypto, realm-list, and WebUI service configuration. Secret parameters use Puppet `Sensitive` types; Hiera string values are wrapped by the class defaults and are required unless noted.

### Important inputs

- Database: `db_type` (`PostgreSQL` by default), `db_host`, `db_port`, `db_name`, `db_user`, `db_password`, `db_session_user`, `db_session_password`, and optional `wait_on_init_retry_count`.
- Crypto: `ssl_bin_path`, `hsm_module_path`, `hsm_slot`, `hsm_token_label`, `hsm_ca_label`, `hsm_ocsp_label`, `hsm_pin`, `svault_key`, `crypto_default_secret`, and `crypto_ratoken_secret`.
- WebUI: `webui_cookie_key`.
- Realms: `realms`, a `Hash[String, Hash[String, String]]`; each realm currently requires `label`, `baseurl`, `description`, and `color`.
- `log_level` currently has a default but is not rendered into the managed files.

The parameter defaults and corresponding Hiera keys are defined in `manifests/config.pp`. The WebUI EPP currently uses a legacy session configuration; see [UPSTREAM-PROVENANCE.md](UPSTREAM-PROVENANCE.md) before relying on it with the current package candidate.

### Files written

- `/etc/openxpki/config.d/system/database.yaml`
- `/etc/openxpki/config.d/system/crypto.yaml`
- `/etc/openxpki/config.d/system/realms.yaml`
- `/etc/openxpki/client.d/service/webui/default.yaml`

## Class `openxpki::database`

Configures PostgreSQL, creates the backend and session roles/database, applies the bundled schema, and grants the session role access to `frontend_session`.

### Parameters

- `db_name`: default `openxpki`
- `db_user`: Hiera `openxpki::database::db_user`, default `openxpki`
- `db_session_user`: Hiera `openxpki::database::db_session_user`, default `openxpki_session`
- `db_password`, `db_session_password`: required `Sensitive[String[1]]`, looked up from `openxpki::database::password` and `openxpki::database::session_password` respectively, then wrapped as `Sensitive`
- `listen_address`: Hiera `openxpki::database::db_host`, default `127.0.0.1`
- `db_port`: Hiera `openxpki::database::db_port`, default `5432`
- `cluster_version`, `pg_version`: default `15`

The current schema file is historical and its initialization guard only checks for a table. Repeatability and recovery after partial initialization are not yet established.

## Class `openxpki::softhsm`

Installs `softhsm2` and `opensc`, initializes a token, and creates CA and OCSP key pairs when not detected.

### Parameters

- `slot`: Hiera `openxpki::hsm::slot`, default `0`
- `token_label`: Hiera `openxpki::hsm::token_label`, default `OpenXPKI-CA`
- `ca_key_label`, `ocsp_key_label`: corresponding Hiera key labels
- `pkcs11_module_path`: Hiera `openxpki::hsm::module_path`, default `/usr/lib/softhsm/libsofthsm2.so`
- `so_pin`, `user_pin`: required `Sensitive[String[1]]`

Token identity checks, secret exposure in command arguments, and consistency with the crypto configuration remain work items.

## Dependencies and platform

- Debian 12 (Bookworm)
- Puppet 7 or 8
- `puppetlabs/apt` `>= 9.0.0 < 12.0.0`
- `puppetlabs/postgresql` `>= 10.0.0 < 13.0.0`

`puppetlabs-apt` 11.2.0 requires Puppet 8 and stdlib 9.x.
