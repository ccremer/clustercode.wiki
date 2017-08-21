## Variables

KEY                   | Type   | Default                | Description
:---                  | ---    | :---                   | :---
CC_MEDIA_EXTENSIONS    | Array[String] | `mkv,mp4,avi` | The list of extensions that will be recognised as video files.
CC_MEDIA_SKIP_NAME | String | `.done` | The extension for dummy files to mark the source files as complete.
CC_PROFILE_FILE_NAME   | String | `profile`           | The name of the profile to look for.
CC_PROFILE_FILE_EXTENSION | String | `.ffmpeg`        | The file extensions of the profile file.
CC_PROFILE_FILE_DEFAULT  | String | `default` | File name of the last-resort profile if no other could be matched.
CC_PROFILE_STRATEGY | Ordered Enum | `COMPANION DIRECTORY_STRUCTURE DEFAULT` | The profile scan strategies.
CC_MEDIA_SCAN_INTERVAL | Integer | The amount of minutes to scan after encoding of no next video found.

## Media Extensions

When scanning, clustercode will look for files that end with these extensions. Only the file name matters, not what is in the files. If the files are not video files, `ffmpeg` will likely fail. Do not provide a leading dot `.` before the extensions in the setting. Only the last part after the last dot in the file will count as extension.

## Skip Media

When a clustercode node has converted a video, all other nodes (including itself) need to know which media have already been processed. One way to ensure that the same media will not get picked again is to create an empty file that matches exactly the original file name and add a special extension. If clustercode detects a video file, but there is another file with the same name but with this skip extension, it won't get in the list of possible processing candidates. This is why clustercode needs write permissions on the input directories. No other files will be touched, deleted or otherwise modified.

## Profiles

`ffmpeg` needs some parameters to know how to convert the input files. These parameters are stored in profiles. If you want to create custom ones, copy from the included profiles and start modifying from them. 

## Media Scan Interval

This is the interval in minutes if no suitable media could be found before and after encoding. If a new video has been added in the meantime, it will be picked up at the next scan.

## Profile Strategies

