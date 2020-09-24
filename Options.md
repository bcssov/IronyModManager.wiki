![2020-06-26_18-53-00](https://user-images.githubusercontent.com/5864390/85881761-6c8ca200-b7de-11ea-95fc-faee004d594c.png)

### Language
Allows you to change the application language.
### Shortcuts
Allows you to open the:
* Irony wiki page
* Irony logs directory
* Selected game error.log
### Game
Allows you to change to the game.
### Options
Allows you to set game specific and global application options. See options screen for more info.
### Themes
Allows you to select one of the available application themes.

### Options screen
![Image3](https://user-images.githubusercontent.com/5864390/94176055-d547f100-fe97-11ea-99ac-8df5c9d643f5.jpg)
#### Game Options
* Configure all

This option raises the folder browse dialog and if you point it towards your game installation directory Irony should figure out automatically:
1. Executable path
2. Data directory path (ex. Documents\Paradox Interactive\Stellaris)
3. Executable launch arguments

NOTE: Ensure that you point towards root game install directory ex. ..\steamapps\common\Stellaris

* Game executable

Specify which executable Irony will run when launch game option is clicked

* Game args

Set any additional executable parameters you'd like Irony to send to the game executable

* Data directory

Root game data directory where the game holds its settings, mods etc. An example would be for Stellaris: Documents\Paradox Interactive\Stellaris

* Refresh descriptors before playing

Irony will delete and recreate all descriptors before launching the game

#### Update Options

* Check for updates at startup

Irony will at each app run check for available updates and notify you if there are any.

* Update to prerelease versions

This will allow you to either just download stable releases or to update to latest alpha\beta\rc\stable releases.

* Download and install

If an update is available this option will initiate download and installation process.

### How to update and how does it work

At first run you'll be greeted by this message (only once):

![update_check](https://user-images.githubusercontent.com/5864390/94176785-e7765f00-fe98-11ea-8b8a-a97a161b4616.png)

If you allow the prompt or if you do a manual update check it'll connect to this feed: https://bcssov.github.io/IronyModManager/appcast.xml.

This is a simple xml holding all the download links and info about available updates. In short a simple GET request is performed at the mentioned address.
If you selected yes at the initial prompt Irony will automatically at each app start check for updates. You can always turn it off in the options screen.

If there are updates available you should see something like this:

![updates_available](https://user-images.githubusercontent.com/5864390/94177052-44721500-fe99-11ea-9cd3-51a19cc4b1b6.png)

Toggling download and install Irony will connect to the Irony GitHub releases page and download the appropriate release package for your OS. And in case of Windows either a portable or installer version (depending on what you initially downloaded and installed). Irony will proceed and download the package to %appdata%\Mario\IronyModManager-Updates. It'll verify the downloaded archive signature to make sure it was downloaded correctly and then do one of the following:

1. Porbable installation -> Irony will unpack the zip and run a console updater app. The console updater app will wait for 5 seconds before proceeding with the update (to allow Irony process to stop). It'll then copy all the downloaded files into the install folder and re-run Irony and console app will shut itself down. For OSX\Linux users it'll hopefully successfully set proper chmod +X permissions.

2. Installer installation -> Irony will unpack the zip and run the setup installer and that's done.

The downloaded files will remain there for about 3 days before Irony will delete them.