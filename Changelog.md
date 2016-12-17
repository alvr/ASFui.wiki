* v0.1 (19/06/2016):
    * First stable version.
* [v0.2](https://github.com/alvr/ASFui/compare/0.1...0.2) (20/06/2016): 
    * Status bar.
    * Check if ASF is already running.
    * Autodetect WCF address and port.
    * Tray icon.
* [v0.2.1](https://github.com/alvr/ASFui/compare/0.2...0.2.1) (20/06/2016):
    * Unable to find config.json if ASF.exe is not in the same directory as ASFui.
* [v0.3](https://github.com/alvr/ASFui/compare/0.2.1...0.3) (25/06/2016):
    * Added support for remotes ASF. If ASF requires input a dialog will appear.
* [v0.3.1](https://github.com/alvr/ASFui/compare/0.3...0.3.1) (26/06/2016):
    * Check for new versions.
    * Auto fetch bot list after start.
    * If the connection is remote, the output will appear in the box.
* [v0.3.2](https://github.com/alvr/ASFui/compare/0.3.1...0.3.2) (16/07/2016):
    * Added `password` and `resume` commands.
    * Added logging.
    * Update packages.
* [v0.3.3](https://github.com/alvr/ASFui/compare/0.3.2...0.3.3) (02/08/2016):
    * Friendly API.
* [v0.3.4](https://github.com/alvr/ASFui/compare/0.3.3...0.3.4) (06/08/2016):
    * Compatibility with ASF v2.3.1.9
    * Emoji-text replaced with images.
* [v0.3.5](https://github.com/alvr/ASFui/compare/0.3.4...0.3.5) (23/09/2016):
    * Resizable window (suggestion by [Phyxion](https://www.steamgifts.com/discussion/eT97I/asfui-archisteamfarm-user-interface#Q1xcErU))
    * Only show password prompt when a password is required, not when showing your encrypted password.
* [v0.3.5.1](https://github.com/alvr/ASFui/compare/0.3.5...0.3.5.1) (24/09/2016):
    * Hotfix for getting assembly version.
* [v0.3.5.2](https://github.com/alvr/ASFui/compare/0.3.5.1...0.3.5.2) (25/09/2016):
    * Enabled maximize button.
* [v0.3.6](https://github.com/alvr/ASFui/compare/0.3.5.2...0.3.6) (25/09/2016):
    * Save window location and state.
    * Added `!redeem^` and `!ownsall` commands.
    * Added options to delete key(s) from the input depending of user preferences.
* [v0.3.6.1](https://github.com/alvr/ASFui/compare/0.3.6...0.3.6.1) (26/09/2016):
    * `!ownsall` doesn't require botname.
* [v0.3.7](https://github.com/alvr/ASFui/compare/0.3.6.1...0.3.7) (01/10/2016):
    * Upgrade settings when a new version is released. (You must replace the old version with the new one. The name and location must be the same or you will need to re-enter the settings).
    * When a new version of ASF is downloaded, ASFui will restart the process.
    * Changed the default values of `Location` and `Size`.
* [v0.3.8](https://github.com/alvr/ASFui/compare/0.3.7...0.3.8) (02/10/2016):
    * If the window visibility is <20% in the screen(s), the window will appear in the default location.
    * If the window size in less than the minimum size, the window size will be the default one.
    * The input popup didn't showed up.
* [v0.3.9](https://github.com/alvr/ASFui/compare/0.3.8...0.3.9) (27/10/2016):
    * Check if the remote URL is valid and running.
    * Show tooltip on buttons.
    * Custom dropdown menu for redeem.
    * Removed StatusStrip.
    * Compatible with ASF v2.1.5.5+
* [v0.4](https://github.com/alvr/ASFui/compare/0.3.9...0.4) (01/11/2016):
    * Removed duplicated output.
    * Stop ASFui when no bot is running.
    * Reload bot list when a change in a bot config is done.
    * Removed "Leave" button because is useless.
    * Removed "Redeem" dropdown menu, replaced with individual buttons.
    * Added option to autostart.
    * Added option to disable minimize-to-tray.
* [v0.5](https://github.com/alvr/ASFui/compare/0.4.1...0.5) (17/12/2016):
    * Added `pause^`.
    * Compatible with ASF v2.1.7.6+.
* [v0.5.1](https://github.com/alvr/ASFui/compare/0.5...0.5.1) (17/12/2016):
    * Search for `WCFHostName` if `WCFHost` is not found.