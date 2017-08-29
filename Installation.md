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
6. Place your video library in your in a [Priority directory](Storage-Settings#media-input-directory) in your root input directory.
7. Start clustercode by double-clicking `clustercode.cmd`

Note: To terminate, click on X of the terminal window. But also make sure that `HandBrakeCLI.exe` is not running in the Task Manager, it might not get terminated properly.
