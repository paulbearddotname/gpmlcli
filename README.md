# GoPro Media Library CLI

`gpmlcli` is a tool for uploading, and downloading GoPro videos to, and from the GoPro Media Library.

Videos are matched by name, so a video that is already in the library is not uploaded again, and a video that is already in the directory is not downloaded again.
Downloaded videos are given the modification time of when they were captured.

![gpmlcli: upload videos to, and download them from, the GoPro Media Library, matched by name](gpmlcli.svg)

## Website

https://paulbeard.name

## Requirements

- bash 3.2 or later
- `jq`, and `curl` 8.3 or later
- Optionally, `perl` or GNU `find` (`gfind`), for faster file listing
- Optionally, GNU `parallel`, for parallel transfers (`xargs` is used otherwise)
- Optionally, `column`, for `-c`

## Install

Install the tool, and its man page:

```bash
sudo make install
```

Then `man gpmlcli` shows the manual.
To install somewhere other than `/usr/local`, set `PREFIX`: `make install PREFIX="${HOME:?}/.local"`.
To remove the tool and its man page, run `sudo make uninstall`.

## Help

```text
$ gpmlcli -h
gpmlcli version 1.5.0
Copyright (c) 2026 Paul Beard.
Website: paulbeard.name

gpmlcli is a tool for uploading, and downloading GoPro videos to, and from the GoPro Media Library.

Usage: gpmlcli [-h] COMMAND

Commands:
 login EMAIL PASSWORD
 logout
 list [-t] [-r] [-c]
 find [-r] [-c] SRC...
 rename FROM TO
 delete NAME...
 upload   [-v] [-r] [-P PARALLEL] SRC...
 download [-v] [-r] [-P PARALLEL] [-C CHANGE_DIRECTORY] [NAME...]

Options:
 -h                   show this help
 -t                   sort by captured at timestamp
 -r                   reverse the order
 -c                   align the output in columns
 -v                   report videos that already exist
 -P PARALLEL          number of transfers at once
 -C CHANGE_DIRECTORY  download into this directory
 EMAIL                account email address
 PASSWORD             account password
 SRC                  file or directory to upload or find
 FROM                 current video name
 TO                   new video name
 NAME                 video name

Examples:
  Upload all missing videos from the Downloads directory, four at a time
    gpmlcli   upload -P 4    ~/Downloads
  Upload a particular video, and show the progress meter
    gpmlcli   upload         GH011234.MP4
  Download all missing videos to the Downloads directory, four at a time
    gpmlcli download -P 4 -C ~/Downloads
  Download a particular video to the current directory
    gpmlcli download         GH011234.MP4
```

## Files

- `~/.gpmlcli/headers.txt`: the access token, written by `login`
- `~/.gpmlcli/cookies.tsv`: the session cookies

`logout` removes `~/.gpmlcli`.

## Changelog

See [CHANGELOG.md](CHANGELOG.md).

## Security

See [SECURITY.md](SECURITY.md) to report a security problem.

## Test

```bash
./gpmlclitest EMAIL PASSWORD
```

The tests run `./lint`, and then use the live GoPro Media Library with the account given.
They log out first, which removes `~/.gpmlcli`, then upload, rename, download and delete `Test Video.MP4`.
They don't re-run in a container.

## Licence

BSD 2-Clause licence. See [LICENSE](LICENSE).
