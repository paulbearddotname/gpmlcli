# GoPro Media Library CLI

`gpmlcli` is a tool for uploading, and downloading GoPro videos to, and from the GoPro Media Library.

## Install

    sudo install gpmlcli /usr/local/bin/

## Help

    $ gpmlcli -h
    gpmlcli version 1.4.0
    Copyright (c) 2026 Paul Beard.
    Website: paulbeard.name

    gpmlcli is a tool for uploading, and downloading GoPro videos to, and from the GoPro Media Library.

    Usage: gpmlcli [-h] COMMAND

    Commands:
     login EMAIL PASSWORD
     logout
     list [-t] [-c]
     find [-c] SRC...
     rename FROM TO
     delete NAME...
     upload   [-v] [-P PARALLEL] SRC...
     download [-v] [-P PARALLEL] [-C CHANGE_DIRECTORY] [NAME...]

    Options:
     -h                   show this help
     -t                   sort by captured at timestamp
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
