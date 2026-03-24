# Changelog

All notable changes to OVTune are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial release of OVTune
- OS detection (RHEL/Debian family)
- Hardware detection (CPU count, RAM)
- Role detection (CA server, all-in-one, DB-only)
- Tuning suggestions for OpenVox Server and OpenVoxDB
- Java tuning best practices (heap sizing, JRuby instances)
- Backup creation on --apply
- Comprehensive README in voxdocs style

## [0.1.0] - 2026-03-24

### Added
- Initial version
- `--suggest` mode for read-only recommendations
- `--apply` mode with automatic backups
- `--role` flag to override role detection
- Python 3.8+ compatibility
