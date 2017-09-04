# Docker

The Alpine-based image is available on Hub and Store.

* [Docker Hub](https://hub.docker.com/r/braindoctor/clustercode/)
* [Docker Store](https://store.docker.com/community/images/braindoctor/clustercode)

# Windows

1. Download the windows-zip from the Releases page.
2. Extract the contents to a folder of your choice, but leave the structure intact.
3. Edit `config/clustercode.properties` to your needs. Be aware that new releases ship the default config, so you need to migrate the changes in the files manually.
4. Install Handbrake 1.0.x from https://handbrake.fr/
5. Download and install the HandbrakeCLI from https://handbrake.fr/downloads2.php and paste it in the install directory of Handbrake (e.g. `C:\Program Files\HandBrake\HandBrakeCLI.exe`
6. Place your video library in a [Priority directory](Storage-Settings#media-input-directory) in your root input directory.
7. Download nginx for Windows from http://nginx.org/en/download.html (mainline version) and extract the contents in the root folder of `clustercode`.
8. Rename the `nginx-1.x.x` folder to `nginx` (remove the version number)
9. Overwrite `nginx/conf/nginx.conf` with the one that comes in the zip file.
10. Start clustercode by double-clicking `clustercode.cmd`
11. Start clustercode-admin by double-clicking `start-clustercode-admin.cmd`

Note: To terminate, click on X of the terminal window. But also make sure that `HandBrakeCLI.exe` is not running in the Task Manager, it might not get terminated properly.

You should end up with a structure like this (not all files shown):
```
clustercode
│   clustercode.cmd
│   clustercode.jar
│   log4j2.xml
│   start-clustercode-admin.cmd
│   stop-clustercode-admin.cmd
├───clustercode-admin
│   │   index.html
│   └───static
│       │   favicon.png
│       │   swagger.html
│       │   swagger.json
│       ├───css
│       ├───fonts
│       ├───img
│       └───js
├───config
│       clustercode.properties
│       log4j2-debug.xml
│       tcp.xml
│       udp.xml
├───nginx
│   │   nginx.exe
│   ├───conf
│   │       nginx.conf
│   ├───contrib
│   ├───docs
│   ├───html
│   ├───logs
│   └───temp
├───profiles
│       default.ffmpeg
│       default.handbrake
│       x265.ffmpeg
│       x265.handbrake
└───tmp
        README.md
```