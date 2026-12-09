# Changelog
## [v1.6.0] - 2026-12-09

### Added

- Automatic creation of the MinIO `trial-networks` S3 bucket during installation (new `utils/s3.py`, `boto3` dependency).
- MinIO endpoint scheme derived from `ONEAPP_MINIO_TLS_ENABLED` (defaults to https when the attribute is absent).
- New `.env` keys: `TOOLKIT_SERVICE_MINIO_TLS_ENABLED`, `TOOLKIT_SERVICE_MINIO_ROOT_USER`, `TOOLKIT_SERVICE_MINIO_ROOT_PASSWORD`.

### Changed

- Technitium DNS and route-manager-api are skipped instead of being fetched from the UMA marketplace.
- OpenNebula 7.0 compatibility: handle `custom_attrs` -> `user_inputs` and `vm_template` -> `template_id` renames, with a `user_inputs_values` fallback.

### Fixed

- Existing-service flow no longer runs failing chown calls or a spurious `onemarketapp_add`.
- TNLCM create request sends `validate=True` and `deployment_site_token`.
- Stale group admin entries and single-user pools no longer crash the installer.
- Duplicate `ask_select` and undefined `questionary` reference that broke ruff lint.

## [v1.5.1] - 2026-05-08

### Fixed

- Fix 6GLibrary reference version

## [v1.5.0] - 2026-02-16

### Added

- Support for OpenNebula 7.0.x.
- Smart auto-fill for template_id and image_id variables from marketplace appliances.
- VM ID-based functions to prevent naming conflicts with multiple instances.
- Unique naming for instantiated services.
- Function index and section headers to OpenNebula CLI wrapper.
- Component selection prompt readability improvements.

### Changed

- site_routemanager is now optional.
- Enhanced user input handling for list values in site YAML.

### Fixed

- Handle empty VM/service list in onemarketapp_instantiate.
- Multi-instance support with ID-based lookups in installer.
- Unpack 4 return values from onemarketapp_instantiate.

## [v1.0.0] - 2025-09-11

### Added

- Initial stable release of the toolkit installer.

## [v0.5.1] - 2025-04-10

### Fixed

- Script installer select correct toolkit installer version.
- Point to new 6G-Library release.

## [v0.5.0] - 2025-03-31

### Added

- Toolkit also works as updater as well.
- Validate if the Official OpenNebula Marketplace is installed. [#11](https://github.com/6G-SANDBOX/toolkit-installer/issues/11)
- Ask DNS. [#15](https://github.com/6G-SANDBOX/toolkit-installer/issues/15)
- Ask route-manager-api. [#17](https://github.com/6G-SANDBOX/toolkit-installer/issues/17)
- Possibility to select the host to deploy the TNLCM vm on. [#20](https://github.com/6G-SANDBOX/toolkit-installer/issues/20)
- Versioning appliances for install and upgrade.

### Changed

- Update _extract_appliance_name to handle multiple appliance url. [#18](https://github.com/6G-SANDBOX/toolkit-installer/issues/18)
- Migrate OneKE 1.29 to 1.31. [#19](https://github.com/6G-SANDBOX/toolkit-installer/issues/19)

## [v0.4.0] - 2025-02-22

### Added

- First toolkit version.

[v1.5.0]: https://github.com/6G-SANDBOX/toolkit-installer/compare/v1.0.0...v1.5.0
[v1.0.0]: https://github.com/6G-SANDBOX/toolkit-installer/compare/v0.5.1...v1.0.0
[v0.5.1]: https://github.com/6G-SANDBOX/toolkit-installer/compare/v0.5.0...v0.5.1
[v0.5.0]: https://github.com/6G-SANDBOX/toolkit-installer/compare/v0.4.0...v0.5.0
[v0.4.0]: https://github.com/6G-SANDBOX/toolkit-installer/releases/tag/v0.4.0
