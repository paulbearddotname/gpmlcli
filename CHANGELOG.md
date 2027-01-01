# Changelog

All notable changes to gpmlcli are listed here, newest first.

## Unreleased

## 1.5.0 - 2026-12-30

### Added

- `-r` reverses the order of `list` and `find`, and the order in which `upload` and `download` transfer videos.
- `make install` installs the tool and its man page, and `make uninstall` removes them. Set `PREFIX` to install somewhere other than `/usr/local`.

### Fixed

- `upload` accepts a `SRC` that starts with `-`. It used to print the usage text, or read the `SRC` as options.
- `login` prints `Login failed` when GoPro returns no access token. It used to succeed, and save a session that didn't work.
- `download` uses only the first source file of a video that has both a `source` and a `baked_source`. It used to pass both addresses to `curl` as one.
- `download -C ''` prints the usage text. It used to print an error from bash.

### Security

- `login` makes `~/.gpmlcli`, which holds the access token, readable only by you, including a session left by an earlier version. It used to follow your umask, which usually let other users on the machine read the token.

## 1.4.0 - 2026-12-02

### Added

- `delete` accepts several names.
- A `gpmlcli.1` man page.

### Changed

- The usage text shows the script's name, not its full path, and describes each option.
- `-P` must be a positive whole number.

### Fixed

- `find` and `upload` accept a `SRC` that starts with `-`. It used to be read by `find` as part of its expression.
- `find` and `upload` with a missing `SRC` now stop with `<SRC> not found`.
- `download -C` with a missing directory now stops with `CHANGE_DIRECTORY not found`, before anything is downloaded. It used to fail once for every video.
- `find` and `upload` no longer fail with exit status 141 when the library has more videos than fit in a pipe, and every local file sorts before them.

## 1.3.2 - 2026-11-12

### Changed

- The usage text describes each argument.

### Fixed

- A failed login is now reported with `Login failed`, and exits 1.
- Empty arguments are now rejected.
- A failure in any stage of a command is now reported.

## 1.3.1 - 2026-10-14

No user-visible changes.

## 1.3.0 - 2026-10-14

### Added

- `list -t` sorts by the time each video was captured.

### Fixed

- Logging in works again.

## 1.2.0 - 2026-07-29

### Added

- `list` shows whether each video came from a GoPro.
- `download` downloads edited videos.

### Changed

- A video without a title is named by its file name, or by its ID if it has no file name either.

## 1.1.0 - 2025-10-20

### Added

- `upload -P` and `download -P` transfer several videos at once.
- `upload -v` and `download -v` report videos that already exist.
- `download -C` downloads into another directory.
- `download` with no names downloads every video that isn't already in the directory.
- The usage text has examples.

## 1.0.0 - 2024-04-03

### Added

- First release.
