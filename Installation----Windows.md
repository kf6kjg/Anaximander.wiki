System specifications:
* Microsoft Windows 7 or newer.
* A fast, preferably multi-core, CPU.
* A fast disk.

# From source
Requires Windows 7 or newer due to dependency on Microsoft PowerShell 2 or newer. Requires [dmd 2.066][] to be on the PATH, and Visual Studio 2013.

1. Clone repository (or download source archive)
2. Execute `build.bat` (preferably with the Visual Studio Developer Command Prompt)
3. If a Windows Explorer window opens and a message pops up, follow the instructions then repeat step 2.
4. Edit the `database_connection` value in `etc/anaximander.json` to match your test MySQL database.
5. Test the resulting `anaximander.bat` with the Windows Command Prompt.
6. After a successful test, follow the deployment procedure below.

When the ImageMagick library is downloaded it takes several steps.  Be sure to follow the displayed instructions carefully.

[dmd 2.066]: http://downloads.dlang.org/releases/2.x/2.066.1/

# From binary package
Understand that the binary packages are produced by a home computer and are provided in good faith, but still - like all binary packages - carry some risk of malware.  If you want to be certain no malware is accidentally installed, compile from source. (This is one of those `you accept liability for damages from downloading and running this software, including but not limited to the software causing your CPU to explode, the hard drive to dance, the cat to be electrocuted, yada, yada,` standard EULA-type things...)

Binary packages may be downloaded from the [releases page][releases].

[releases]: https://github.com/kf6kjg/Anaximander/releases

1. Download a binary package from the [releases page][releases].
2. Once downloaded extract from the zip file to a testing location.
3. Edit the `database_connection` value in `etc/anaximander.json` to match your test MySQL database.
4. Test the resulting `anaximander.bat` with the Windows Command Prompt.
5. After a successful test, follow the deployment procedure below.

# Deployment
Deployment can take many routes, depending on your server setup and needs.  Just a few of the options are:
* Leaving Anaximander fully self-contained, and use another program to copy the map tiles to a remote fileserver,
* Leaving Anaximander self-contained and just point the `map_tile_path` configuration value to your local web server's map tile folder,
* Distribute the parts of Anaximander throughout the system like a software installer might.

Each route has pros and cons, especially in regards to security and ease of updates, that you should consider.

Any route you choose, you will need to edit the `etc\anaximander.json` file:

* Modify the `database_connection` value to match your live MySQL grid database.
* Add path keys to provide the paths to where you want the files located.
* Adjust other parameters as needed.


And then do some permissions cleanup:

* Adjust file permissions on `etc\anaximander.json` to the minimum needed: the anaximander process only needs read permission, and the world should have no access - after all, your database password is in there in plain text!


For how to set up the map server and the grid to use it, check out the [examples][]!

[examples]: https://github.com/kf6kjg/Anaximander/tree/master/examples