# Changelog

All notable changes to thread-sleep-compat are documented here.

## [1.4.6] - 2026-12-29

### Fixed

- Importing the ES module build from node -e, node -p or a script piped to Node no longer resolves files and dependencies from the current directory (or crashes); it now behaves as it does from a script file.
