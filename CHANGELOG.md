# Changelog

## [4.0.0] - 2026-12-15

### Changed

- Drop Python 3.12 support.
- `SentryHandler` now requires `sentry-sdk` v3.1.0+.
- The `journald` extra now requires `journald-send` v0.4.0+.
- Raise the `logbook` requirement to v1.10.1+.


## [3.2.0] - 2026-08-13

### Added

- Forward Logbook source location (file, line, function) to Sentry events.

## [3.1.0] - 2026-08-13

### Changed

- Make `WARNING` as default level for `SentryHandler`.

## [3.0.0] - 2026-08-13

### Added

- Add ``SentryHandler`` for forwarding Logbook records to Sentry for error tracking and monitoring.

## [2.0.0] - 2026-06-19

### Changed

- Consolidate Rich handler controls into a single ``console`` parameter: ``True`` (auto-detect TTY), ``False`` (plain output), or a ``rich.Console`` instance for shared output (e.g. with a Rich progress bar).
- Remove ``rich_rendering`` parameter from ``RichHandler``.

## [1.9.0] - 2026-05-07

### Added

- Add ``get_log_handler()`` function for convenient automatic handler selection.
- Add warning when ``journald_send`` is not installed.

## [1.8.0] - 2026-04-16

### Changed

-  Replace `systemd-python` dependency with `journald-send`.


## [1.6.0] - 2026-04-07

### Added

-  Add option to render traceback in rich way.

### Fixed

- Recover the feature to show traceback in `RichHandler`.


## [1.5.0] - 2026-04-03

### Fixed

- Rich rendering is not turned off as stated.


## [1.4.0] - 2026-04-03

### Changed

- Drop `RichRendering` enum, use `bool` instead.


## [1.3.0] - 2026-04-02

### Added

-  Add option to turn off Rich rendering.


## [1.2.0] - 2026-03-26

### Changed

- Do not show "date" part in Rich handler, to save screen space.
- Show the last module from "record.channel" instead of the fully-qualified one, to save screen space.

## [1.1.3] - 2026-03-25

### Fixed

- Import error for types in `legacy` module.


## [1.1.2] - 2026-03-17

### Fixed

- Reduce repepeated text in documentation.


## [1.1.1] - 2026-03-16

### Fixed

- Restructure documentation.


## [1.1.0] - 2026-03-15

### Added

- Screenshot for `RichHandler` output.

### Fixed

- Padding of log level for `RichHandler`, matching `rich.logging.RichHandler` behavior.
- Use new URL for screenshot.


## [1.0.0] - 2026-03-15

### Added

- `RichHandler` for colorful console output with syntax highlighting.
- `JournaldHandler` for structured logging to systemd journal (Linux only).
- `logbook-stubs` package.
- Test cases.

### Changed

- Major rewrite from legacy codebase.


## [0.2.0] - 2020-10-16

- Legacy release (project was rewritten for v1.0.0)


[4.0.0]: https://github.com/hongquan/chameleon-log/releases/tag/v4.0.0
[3.2.0]: https://github.com/hongquan/chameleon-log/releases/tag/v3.2.0
[3.1.0]: https://github.com/hongquan/chameleon-log/releases/tag/v3.1.0
[3.0.0]: https://github.com/hongquan/chameleon-log/releases/tag/v3.0.0
[2.0.0]: https://github.com/hongquan/chameleon-log/releases/tag/v2.0.0
[1.9.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.9.0
[1.8.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.8.0
[1.6.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.6.0
[1.5.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.5.0
[1.4.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.4.0
[1.3.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.3.0
[1.2.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.2.0
[1.1.3]: https://github.com/hongquan/chameleon-log/releases/tag/v1.1.3
[1.1.2]: https://github.com/hongquan/chameleon-log/releases/tag/v1.1.2
[1.1.1]: https://github.com/hongquan/chameleon-log/releases/tag/v1.1.1
[1.1.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.1.0
[1.0.0]: https://github.com/hongquan/chameleon-log/releases/tag/v1.0.0
[0.2.0]: https://github.com/hongquan/chameleon-log/releases/tag/v0.2.0
