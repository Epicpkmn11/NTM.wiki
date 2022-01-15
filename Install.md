The install menu gives you a file browser of your SD card from which you can install titles.

NTM allows installing titles with the `.nds`, `.dsi`, `.app`, `.ids`, `.srl`, and `.cia` extensions. CIA files must be DSiWare, no 3DS applications. Along with your app file you can also have a TMD or save file, these must have the same name as the app file but with the extensions changed as follows:
   - `public.sav` => `[rom name].pub`
   - `private.sav` => `[rom name].prv`
   - `banner.sav` => `[rom name].bnr`
   - `title.tmd` => `[rom name].tmd`

Using a legitimate TMD file is required for the title to work without Unlaunch's launcher patches if installing to SysNAND. You can get a TMD from NUS using [this Python script](https://gist.github.com/Epicpkmn11/7cd4923f95fd684f448114b927081b72) or from the ZIP found in the [TMD file preservation](https://gbatemp.net/threads/tmd-files-preservation.471610/) thread on GBAtemp.

If you get an error the the title is not a DSi rom when installing then you will need to use a [forwarder](https://wiki.ds-homebrew.com/ds-index/forwarders) to create a shortcut to the actual file on the SD card.

Once you select a title you will have the following options:
- **Install**: Installs the title to the DSi Menu
- **Install as System Title**: Patches the title to be a system title and installs to the DSi Menu
   - Only available on SDNAND
   - This will make the title not count toward the 1,024 block limit on DSiWare and cause the title to not show up in Data Management
- **Delete**: Deletes the file from your SD card
- **Back**: Returns to the file browser 