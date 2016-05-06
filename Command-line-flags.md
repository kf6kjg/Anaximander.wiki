Anaximander is designed to be run without user interaction, hence there are some flags and parameters that can be set when the command is called to help accomplish what you want it to do.

NOTE: Windows users, whenever I say "command line" I mean that you should do whatever is described in the Command Prompt.  You want to do this because Anaximander is not a graphical program and does not know how to show any form of screen - it does its job as fast and as lean as it can be.

# Listing the available options
To get the list of available options, simply run the executable from the command line with the ```--help``` flag like so:
```
anaximander --help
```

# Flag list
This list is not likely to be comprehensive, but should cover the basics.  Use the ```--help``` flag to list all the available options.

* ```--config=FILE``` Specify a [configuration file path](config_file).  See note about paths.
  Allows setting a custom path to the configuration file, such as:
  
  Linux:
  
  ```
anaximander.sh --config=/etc/anaximander/anaximander.json
```
  
  Windows:
  
  ```
anaximander.bat --config=C:\some\path\anaximander.json
```
* ```--gettiles```  Request the system to download tiles from the region servers.
  This causes Anaximander to download the region map images from the region servers as the first step in its process.  These are downloaded in parallel, so multiple region's are downloaded at the same time, resulting in drastic speedups vs a sequential download.  The location they are downloaded to is the ```new_tile_path``` - specified in the configuration file.

# Logging to a file
You will note that there's no parameter for setting a log file.  This is partly laziness, partly because all operating systems provide a simple mechanism for redirecting output to disk:

Linux:

```
anaximander.sh >> /path/to/log/file 2>&1
```

Windows:

```
anaximander.bat 1>> C:\path\to\log\file 2>&1
```
