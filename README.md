# mpv-scripts
A repo of mpv scripts I've made, or edited.

## framedropwarning.lua
A simple and straightforward script that displays an obnoxious warning on your screen if you start dropping frames. Remains on screeen for 1 second and will continuously update if you keep dropping frames.

![test](assets/framedropwarning.png)

## jellyfin.lua
A modified version of [this script](https://github.com/EmperorPenguin18/mpv-jellyfin) that plays your jellyfin server content directly in mpv. It's been edited to remove verious annoyances regarding file recognition, and displaying non-downloaded content where jellyfin assumes you have it in the folder.

![test](assets/jellyfin2.png)
![test](assets/jellyfin1.png)

## mpv-discordRPCX
A modified version of [this script](https://github.com/ujjwal-dev23/mpv-discordRPCX) that displays your mpv watching status on discord. My version corrects errors relating to file names crashing the script, along with pulling the proper season image, and displaying the title, rather than the filename. This script works best with [this](https://github.com/zenwarr/mpv-config/blob/master/scripts/guess-media-title.lua), as it uses the guessit library to change the title metadata in mpv to correctly formatted text. (Do note that I only edited the [main.lua](https://github.com/ujjwal-dev23/mpv-discordRPCX/blob/main/mpv-discordRPC/main.lua)) Go ahead and install the script as shown on the pages GitHub, and then drop my file into ``~~/scripts/mpv-discordRPC``.

![test](assets/mpv-discordRPCX.png)