# gpmlcli Specification

This document specifies what `gpmlcli` does, and the qualities its design relies on.
It describes behaviour, not how any particular version is written.

## Purpose

`gpmlcli` uploads videos from local directories to the GoPro Media Library, and downloads videos from it to a local directory.
It matches videos by name, so repeated runs transfer only what is missing on the other side.
It can also list, rename and delete videos in the library.

## Terms

- **Library**: the GoPro Media Library of the signed-in account.
- **Video**: an item in the library, whatever its media type.
- **Video name**: a video's title, or its file name if it has no title, or its ID if it has neither.
- **Captured time**: the time the library records a video as captured, with a UTC offset.
- **Source**: a local file or directory given to `find` or `upload`.
- **Local file**: a regular file found under a source, other than `.DS_Store` and `.localized`.
- **Session**: the access token and cookies kept between runs in `~/.gpmlcli`.

## Invocation

```text
gpmlcli [-h] COMMAND [OPTIONS] [ARGUMENTS]
```

| Command | Effect |
| --- | --- |
| `login EMAIL PASSWORD` | Sign in and save the session. |
| `logout` | Remove the session. |
| `list [-t] [-r] [-c]` | List every video in the library. |
| `find [-r] [-c] SRC...` | List local files, and whether the library has a video of the same name. |
| `rename FROM TO` | Rename a video. |
| `delete NAME...` | Delete videos. |
| `upload [-v] [-r] [-P PARALLEL] SRC...` | Upload local files the library doesn't have. |
| `download [-v] [-r] [-P PARALLEL] [-C CHANGE_DIRECTORY] [NAME...]` | Download videos the directory doesn't have. |

| Option | Effect |
| --- | --- |
| `-h` | Print the usage text to standard error and exit successfully. Accepted before or after the command. |
| `-t` | Sort by captured time, then name. |
| `-r` | Reverse the order: of the lines of `list` and `find`, or in which videos are uploaded or downloaded. |
| `-c` | Align the output in columns instead of separating fields with tabs. |
| `-v` | Report each video skipped because it already exists, and each requested download that has no source file. |
| `-P PARALLEL` | Transfer up to this many videos at once. Default 1. |
| `-C CHANGE_DIRECTORY` | Download into this directory. Default the current directory. |

A `SRC` starting with `-` is treated as a relative path, not as an option.

## Usage text

The usage text is exactly this, where `<version>` is the tool's version, as `X.Y.Z`.
Wherever the tool's name follows `Usage:`, or starts an example's command, it is the name the script was run as, without its directory.

```text
gpmlcli version <version>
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

## Validation

Each failure prints a message to standard error and exits with a non-zero status, before anything is changed.

| Condition | Message |
| --- | --- |
| No command, an unknown command, an unknown option, the wrong number of arguments, or an empty argument | the usage text |
| `-P` not a positive whole number | the usage text |
| A `SRC` that does not exist | `<SRC> not found` |
| `CHANGE_DIRECTORY` missing or not a directory | `CHANGE_DIRECTORY not found` |
| Sign-in rejected, or no token returned | `Login failed` |

## Session

- `login` sends the email address and password to the GoPro authentication service, using the password grant.
- On success, the access token is saved in `~/.gpmlcli/headers.txt`, and the service's cookies in `~/.gpmlcli/cookies.tsv`.
- `~/.gpmlcli` is made readable only by its owner, and each file in it likewise, including a session left by an earlier version.
- Every other command sends the saved token and cookies with each request, and saves any cookies the service returns.
- `logout` deletes `~/.gpmlcli`.
  It does not contact the service, so the token stays valid until it expires.

## GoPro interface

GoPro doesn't publish this interface, so this section records what the tool sends and reads.
The base address is `https://api.gopro.com`.
Names in braces, such as `{id}`, are replaced by values, percent-encoded.

### Every request

- The `Authorization: Bearer <token>` header is sent, once there is a session.
- The saved cookies are sent, and those the service returns are saved, in the Netscape cookie format that `curl` uses.
- A JSON body is sent with `Content-Type: application/json`.
- The `Accept` header is `application/vnd.gopro.jk.<type>+json; version=2.0.0`, with the type below.
- An HTTP status of 400 or above is a failed request.

| Request | Accept type | Used by |
| --- | --- | --- |
| `POST /v1/oauth2/token` | `oauth-identity` | `login` |
| `GET /media/search` | `media` | Reading and searching the library |
| `PUT /media/{id}` | `media` | `rename`, and the last step of `upload` |
| `DELETE /media?ids={id}` | `media` | `delete` |
| `POST /media` | `media` | `upload` |
| `POST /derivatives` | `derivatives` | `upload` |
| `PUT /derivatives/{derivative id}` | `derivatives` | `upload` |
| `POST /user-uploads` | `user-uploads` | `upload` |
| `GET /user-uploads/{derivative id}` | `user-uploads` | `upload` |
| `PUT /user-uploads/{derivative id}` | `user-uploads` | `upload` |
| `GET /media/{id}/download` | `media` | `download` |

Times are sent as `YYYY-MM-DDTHH:MM:SS` followed by the current local UTC offset, such as `2026-01-31T00:00:00+13:00`.

### Signing in

The body of `POST /v1/oauth2/token` is this, with the user's email address and password:

```json
{
  "client_id": "CLIENT_ID",
  "client_secret": "CLIENT_SECRET",
  "grant_type": "password",
  "scope": "public me upload live winter_alpha media_library_beta oauth2:merge",
  "username": "EMAIL",
  "password": "PASSWORD"
}
```

`CLIENT_ID` and `CLIENT_SECRET` identify the app to GoPro, not the user, and are the same for everyone.
They are the values in `gpmlcli-login`, in the `gpmlcli` script, and are not repeated here, so that they are kept in one place.

The token is `access_token` in the response, and is saved as the whole header line, `Authorization: Bearer <token>`.

### Reading and searching

`GET /media/search` has these query parameters:

| Parameter | Value |
| --- | --- |
| `fields` | `camera_model,captured_at,content_title,content_type,created_at,gopro_user_id,gopro_media,filename,file_extension,file_size,height,fov,id,item_count,moments_count,on_public_profile,orientation,play_as,ready_to_edit,ready_to_view,resolution,source_duration,token,type,width,submitted_at,captured_at_timezone` |
| `order_by` | `id`, when reading the whole library, and left out when searching for a name |
| `per_page` | `200` |
| `page` | The page, from 1 |

In the response, `_pages.total_pages` is the number of pages, and `_embedded.media` is the list of videos, with these fields:

| Record field | Response field |
| --- | --- |
| `ID` | `id` |
| `CAPTURED_AT` | `captured_at` |
| `SIZE` | `file_size` |
| `NAME` | The first of `content_title`, `filename` and `id` that isn't empty |
| `TYPE` | `GoPro` if `gopro_media` is true, otherwise `Other` |
| `READY` | `ready_to_view`, as it is |

A page count that is missing means that there are no more pages.
Searching for a name reads the same pages and compares each video's name with it: the service isn't given the name.

### Renaming

The body of `PUT /media/{id}` is `{"filename": TO, "content_title": TO}`, with `"captured_at"` too when `TO` starts with a date.

### Uploading

The requests are made in this order.
`SIZE` is the file's size in bytes, and `EXTENSION` what follows the last `.` in its name, or the whole name when it has no `.`.

1. `POST /media`, whose response's `id` is the video's id:

   ```json
   {"type": "Video", "on_public_profile": false, "content_source": "web_media_library", "file_extension": "EXTENSION", "filename": "NAME", "content_title": "NAME"}
   ```

2. `POST /derivatives`, whose response's `id` is the derivative id, for the source file:

   ```json
   {"type": "Source", "label": "Source", "available": false, "item_count": 1, "camera_positions": "default", "on_public_profile": false, "medium_id": "VIDEO_ID", "file_extension": "EXTENSION"}
   ```

3. `POST /user-uploads`, whose response's `id` is the upload id:

   ```json
   {"item_number": 1, "camera_position": "default", "derivative_id": "DERIVATIVE_ID"}
   ```

4. `GET /user-uploads/{derivative id}`, for each page up to `_pages.total_pages`, with the query parameters `id`, the upload id, `page`, from 1, `per_page=1`, `item_number=1`, `camera_position=default`, `file_size=SIZE` and `part_size=SIZE`.
   Each item in `_embedded.authorizations` of the response has a `method` and a `url`.
5. The whole file is sent as the body of a request with each `method` to each `url`.
   It goes to the storage service, so it carries no token or cookies.
6. `PUT /user-uploads/{derivative id}`, where the sizes are sent as strings:

   ```json
   {"item_number": 1, "camera_position": "default", "complete": true, "id": "UPLOAD_ID", "derivative_id": "DERIVATIVE_ID", "file_size": "SIZE", "part_size": "SIZE"}
   ```

7. `PUT /derivatives/{derivative id}`, with the body `{"available": true}`.
8. `PUT /media/{id}`, where `COMPLETED` is the time the content finished sending:

   ```json
   {"revision_number": 0, "upload_completed_at": "COMPLETED", "client_updated_at": "COMPLETED", "captured_at": "CAPTURED"}
   ```

### Downloading

`_embedded.variations` in the response of `GET /media/{id}/download` is the list of download options, each with a `label` and a `url`.
The content is fetched from the `url` with no token or cookies.

## Library records

The library is read in pages of 200 videos, until the last page.
Each video becomes one record:

| Field | Meaning |
| --- | --- |
| `ID` | The library's identifier. |
| `CAPTURED_AT` | The captured time, as the library gives it. |
| `SIZE` | The file size in bytes. |
| `NAME` | The video name. |
| `TYPE` | `GoPro` if the video came from a GoPro camera, `Other` otherwise. |
| `READY` | Whether the library can play the video yet. |

An empty or absent field is shown as `-`.

## Commands

### list

- Prints one line per video to standard output: `CAPTURED_AT`, `SIZE`, `NAME`, `TYPE`, `READY`.
- Ordered by name, or with `-t` by captured time and then name, in the order of the user's locale, as `sort` uses it.
- With `-r`, the order is reversed.

### find

1. The library is read and its records sorted by name.
2. At the same time, every source is searched recursively for local files.
   Symbolic links are not followed.
3. When two local files have the same file name, only one is kept, and which one isn't specified.
4. Local files are sorted by file name and joined with the library records on name, keeping every local file whether or not it matches.
5. One line per local file is printed to standard output, in name order, or with `-r` in reverse name order:

| Field | Meaning |
| --- | --- |
| `REMOTE_SIZE` | The size of the library's video of that name, or `-` if there is none. |
| `LOCAL_SIZE` | The local file's size in bytes. |
| `MTIME` | The local file's modification time, in seconds since the epoch. |
| `NAME` | The local file's name. |
| `PATH` | The local file's path. |

Only names are matched.
Sizes are shown but not compared.

### rename

1. The library is searched, a page at a time, for videos whose name is `FROM`.
   The search stops at the first page that has any.
2. Each such video is given the title and file name `TO`.
3. If `TO` starts with `YYYY-MM-DD` and a space, the captured time is also set to midnight on that date, at the current local UTC offset.
4. `Renaming FROM to TO.` and then `Renamed  FROM to TO.` are reported to standard error.

If no video is named `FROM`, nothing happens and the command succeeds.

### delete

For each `NAME`, in order:

1. The library is searched for videos with that name, as for `rename`.
2. Each one found is deleted from the library.
3. `Deleting NAME.` and then `Deleted  NAME.` are reported to standard error.

A name that matches no video is ignored.

### upload

1. The comparison of `find` is made for the sources.
2. Each local file whose name the library doesn't have is queued.
   With `-v`, each local file whose name it does have is reported as `NAME already exists.`
3. Queued files are uploaded, up to `PARALLEL` at once, in name order, or with `-r` in reverse name order.

Each upload:

1. Reports `Uploading NAME.`
2. Creates a private video in the library, with the local file name as its title and file name, and its extension as the file type.
3. Creates a source file for that video, not yet available.
4. Requests upload authorisation for the whole file as a single part.
5. Sends the file's content to each authorised location.
6. Marks the upload complete, and the source file available.
7. Sets the video's captured time:
   - If the file name starts with `YYYY-MM-DD` and a space, midnight on that date.
   - Otherwise, the file's modification time.
   Either way, in local time at the current local UTC offset.
8. Reports `Uploaded  NAME.`

A progress meter is shown while content is sent, unless `PARALLEL` is more than 1.

### download

1. The library is read.
2. Every video is considered, or with `NAME`s only those whose video name equals one of them.
3. Videos are downloaded into `CHANGE_DIRECTORY`, up to `PARALLEL` at once, in name order, or with `-r` in reverse name order.

Each download:

1. The local name is the last path component of the video name.
2. If a file of that name exists in the directory, the video is skipped.
   With `-v`, it is reported as `NAME already exists.`
3. The video's download options are fetched, and the first whose label is `source` or `baked_source` is chosen.
   If there is none, the video is skipped.
   With `-v`, it is reported as `NAME not found`.
4. `Downloading NAME.` is reported.
5. The content is saved to `NAME.download`, replacing any left by an earlier attempt.
6. Its modification time is set to the video's captured time.
7. It is renamed to `NAME`, unless a file of that name appeared meanwhile.
8. `Downloaded  NAME.` is reported.

A progress meter is shown while content is received, unless `PARALLEL` is more than 1.
A requested `NAME` that matches no video is ignored.

## Output

- Records from `list` and `find` go to standard output, one per line, with tab-separated fields, or aligned with `-c`, as `column -t` does with tabs as the separator.
- Progress messages, progress meters and errors go to standard error.
- With `PARALLEL` more than 1, messages from different transfers are interleaved a line at a time.

## Exit status

- Zero when the command completed without errors.
- Non-zero when validation failed, a request failed, or any transfer failed.
  A failed transfer does not stop the others.

## Non-functional requirements

### Streaming

- Library pages are fetched one after another and emitted as records as each page arrives.
- In `find` and `upload`, the library is read and the sources are searched concurrently.
- Records flow through a chain of stages: fetch, convert, sort, join, filter, dispatch.
  Sorting is the only stage that must see all of its input before producing output.
- Transfers start as soon as the dispatcher receives their records, without waiting for the whole queue.
- Library records the join no longer needs are still read to the end, so the reader is never cut off.

### Joining instead of lookups

- Local files are matched to library videos with a single merge of two name-sorted streams, not a search per file.
  The cost is dominated by the sorts, `O(n log n)`, followed by one linear pass.
- Both sides must be sorted in the same order, or matching names are missed and files are uploaded again.
- `rename` and `delete` search the library page by page, and stop at the first page with a match.

### Concurrency

- Transfers run as independent workers, up to `PARALLEL` at once.
- Each worker handles one video from start to finish, so a failure affects only that video.

### Resumability

- Because both directions match by name, an interrupted `upload` or `download` can be run again to transfer what is still missing.
- A download is written under a temporary name and only given its real name once complete, so a partial download is never taken for a finished one.

### Network

- Each library request times out after 60 seconds.
- Content transfers time out after 60 seconds if they cannot connect, have no overall time limit, and are retried twice after a temporary failure or a refused connection.
- A failed library request is an error, and its response body is reported.

### Security

- The access token is stored only in the session directory, readable only by its owner.
- The password is not stored.
- Downloads and uploads go directly to and from the locations the library authorises.

### Portability

- Runs on Linux and macOS, and other Unix-like systems with equivalent tools.
- Faster file listing, and a faster parallel dispatcher, are used when the system offers them, with portable fallbacks.

## Limitations

- Videos are matched by name only.
  A local file and a library video with the same name but different content are treated as the same.
- If an upload fails after its video was created in the library, the incomplete video stays there, and later uploads skip that name.
- Every local file found is uploaded, whatever its type, apart from `.DS_Store` and `.localized`.
- When two local files share a name, only one is considered.
- Captured times are set with the current UTC offset, which differs from the offset on the captured date across a daylight saving change.
- The password is given on the command line, so it may be visible to other users of the machine and kept in shell history.
- Local paths and video names that contain a tab or a newline are not supported.
- The tool relies on an unpublished GoPro service interface, which may change without notice.
