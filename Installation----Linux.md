System specifications:
* Debian-based x86_64.  Thus far only tested under Ubuntu 14.04.
* A fast, preferably multi-core, CPU.
* A fast disk.

# From source
Requires wget, unzip, and dmd 2.066 to all be on the PATH.

1. Clone repository (or download source archive)
2. Install requirements: (If you skip this step the build script will tell you how to continue.)
  * libcurl
  * libjpeg
3. Set the build script executable:
    ```bash
    chmod u+x build.sh
    ```
4. Execute the build script:
    ```bash
    ./build.sh
    ```
5. Wait a while...
6. Test the resulting shell script to run the program:
    ```bash
    ./anaximander.sh
    ```

# From binary package
Understand that the binary packages are produced by a home computer and are provided in good faith, but still - like all binary packages - carry some risk of malware.  If you want to be certain no malware is accidentally installed, compile from source. (This is one of those `you accept liability for damages from downloading and running this software, including but not limited to the software causing your CPU to explode, the hard drive to dance, the cat to be electrocuted, yada, yada,` standard EULA-type things...)

Binary packages may be downloaded from the [releases page][releases].

[releases]: https://github.com/kf6kjg/Anaximander/releases

1. Download a binary package from the [releases page][releases].
2. Once downloaded extract from the tar.xz file to a testing location:
  ```bash
tar -xJf anaximander-VERSION.tar.xz # replace VERSION with the actual verions of what was downloaded.
```
3. Edit the `database_connection` value in `etc/anaximander.json` to match your test MySQL database.
4. Test the resulting `anaximander.sh`.
5. After a successful test, follow the deployment procedure below.

# Deployment
Deployment can take many routes, depending on your server setup and needs.  Just a few of the options are:
* Leaving Anaximander fully self-contained, and use another program to copy the map tiles to a remote fileserver,
* Leaving Anaximander self-contained and just point the `map_tile_path` configuration value to your local web server's map tile folder,
* Distribute the parts of Anaximander throughout the system like a package manager might.

Each route has pros and cons, especially in regards to security and ease of updates, that you should consider.

Any route you choose, you will need to edit the `etc\anaximander.json` file:

* Modify the `database_connection` value to match your live MySQL grid database.
* Add path keys to provide the paths to where you want the files located.
* Adjust other parameters as needed.

And then do some permissions cleanup:

* Adjust file permissions on `etc\anaximander.json` to the minimum needed: the anaximander process only needs read permission, and the world should have no access - after all, your database password is in there in plain text!


For how to set up the map server and the grid to use it, check out the [examples][]!

[examples]: https://github.com/kf6kjg/Anaximander/tree/master/examples