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

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network. Privacy policy URL: https://github.com/fe2131-art/tos-freshrss#privacy-policy

## Third-party API disclosure

Third-party API disclosure: this packaging adds no third-party API calls, analytics or telemetry of its own. Any external connections are made by the upstream application itself as part of its own features (such as integrations, notifications or update checks that the user configures or enables), sending only the data needed for those features to the destinations involved; see the upstream documentation linked above for details.
