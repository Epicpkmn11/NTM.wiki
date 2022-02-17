> ![warning](https://user-images.githubusercontent.com/41608708/154382908-7da7a137-a5af-4f8b-8141-4b80eb1ed612.png) There is always a risk of **bricking** your DSi when modifying NAND, if you wish to be safe it is strongly recommended to use [TWiLight Menu++](https://wiki.ds-homebrew.com/twilightmenu/installing-dsi) or [hiyaCFW](https://wiki.ds-homebrew.com/hiyacfw/installing).
>
> NTM able to install DSiWare to both SysNAND and hiyaCFW's SDNAND, when using SDNAND there is no danger of bricking.

> ![warning](https://user-images.githubusercontent.com/41608708/154382831-486d14c0-2b7a-45b8-9cf7-999f209276ef.png) If you do not have Unlaunch installed with launcher patches enabled (no sound or splash screen) you will not be able to install homebrew or DSiWare from other regions.

## Preparation
1. Download the [latest release of NTM](https://github.com/Epicpkmn11/NTM/releases/latest/download/NTM.dsi) and copy `NTM.dsi` to your SD card
1. Download the TMD file for your DSiWare using [this Python script](https://gist.githubusercontent.com/Epicpkmn11/7cd4923f95fd684f448114b927081b72/raw/b9ce5d457386bf620ac59f5041e1115247d27c17/gettmd.py) (right click -> download file) or from the [TMD files preparation](https://gbatemp.net/threads/tmd-files-preservation.471610/) thread on GBAtemp
   - To use the Python script, install [Python 3](https://www.python.org/downloads/) and run `python3 gettmd.py [your DSiWare ROM]`, you may also be able to drag drop the DSiWare ROM onto the Python file
   - If getting from the GBAtemp zip, rename to the TMD to `[ROM name].tmd` (not `.nds.tmd`, the ROM file name but with `.nds` replaced by `.tmd`)
   - This is not required if you have Unlaunch installed with launcher patches enabled or are using hiyaCFW
1. Copy your DSiWare ROM and TMD file to your SD card
   - If you have save files you want to use, put them with the ROM as described on the [install page](https://github.com/Epicpkmn11/NTM/wiki/Install)

## Installing
1. Load NTM from TWiLight Menu++, Unlaunch, or however else you run homebrew
1. If not using hiyaCFW, press <kbd>A</kbd> on the `Mode` option of the main menu to switch to `SysNAND` mode
1. Select the `Install` option and find your DSiWare ROM
1. Select the DSiWare ROM and choose `Install`
1. If not using hiyaCFW, read what it says and enter the randomized button sequence

If you have any issues, please check the other pages of this wiki.
