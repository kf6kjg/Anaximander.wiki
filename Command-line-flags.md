Anaximander is designed to be run without user interaction, hence there are some flags and parameters that can be set when the command is called to help accomplish what you want it to do.

NOTE: Windows users, whenever I say "command line" I mean that you should do whatever is described in the Command Prompt.  You want to do this because Anaximander is not a graphical program and does not know how to show any form of screen - it does its job as fast and as lean as it can be.

# Listing the available options
To get the list of available options, simply run the executable from the command line with the ```--help``` flag like so:
```
anaximander --help
```

# Flag list
This list is not likely to be comprehensive, but should cover the basic.

* ```--config=FILE``` Specify a [configuration file path](config_file).  See note about paths.
  Allows setting a custom path to the configuration file, such as:
  
  Linux:
  
  ```
anaximander.sh --config=/etc/anaximander/anaximander.json
```
  
  Windows:
  
  ```
anaximander.bat --config=/etc/anaximander/anaximander.json
```
* ```--gettiles```  Request the system to download tiles from the region servers.