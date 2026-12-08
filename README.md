# FreshRSS for TOS 7 (TerraMaster App Center package)

A TOS 7 **Docker application package** for
[FreshRSS](https://freshrss.org/) — an open-source RSS feed
aggregator: subscribe to feeds and read articles in the web
interface, refreshed automatically twice an hour — for TerraMaster
NAS devices running TOS 7.0+.

Single container with embedded SQLite. Packaged from the official
FreshRSS Docker image on Docker Hub, `freshrss/freshrss:1.31.0`
(package version is 1.31.0).

## License

FreshRSS is licensed under the **GNU Affero General Public License
v3.0** (see `upstream-LICENSE.txt`). Bundled libraries are
MIT/BSD/LGPL; there is no commercial carve-out.

## First run

FreshRSS has **no default password and no pre-created account**. On
first start, open the web interface and complete the installation
wizard to create your administrator account. Additional account
registration is closed by default and anonymous access is disabled
(the administrator can change this in settings). Feed fetching needs
outbound internet access from the NAS. All data is stored in the TOS
data folder — back it up with the rest of the NAS data.

Only the web interface port is published (18125 → 80). OIDC/SSO,
MySQL/PostgreSQL backends and the mobile-app APIs are upstream
options this package does not configure; the bundled web interface
with embedded SQLite is the supported surface.

## Package contents

The submitted package (`freshrss-fe2131art.tar.gz`, attached to this
repository's Releases) follows the TOS 7 Application Development
Guide: `config.ini`, `freshrss-fe2131art.lang`,
`freshrss-fe2131art.svg` and `docker-compose.yml` at the archive
root. Rebuild it deterministically with:

```bash
python3 build_packages.py
```

## Support

- FreshRSS installation documentation:
  https://freshrss.github.io/FreshRSS/en/admins/03_Installation.html
- FreshRSS website: https://freshrss.org/
