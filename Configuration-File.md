The configuration file, otherwise known by its default name [`anaximander.json`](https://github.com/kf6kjg/Anaximander/blob/master/etc/anaximander.json), is a simple key-value store in the simple [JSON](http://www.json.org/) format.

By default the configuration file is stored in the ```etc``` folder of the installation folder:
  
  ```
  anaximander/etc/anaximander.json
  ```

# Configuration keys
| Key | Default Value | Optional/Required | Purpose | Example |
| ------------- | ------------- | ------------- | ------------- | ------------- |
| database_connection | "" | REQUIRED | The MySQL database connection string.  The user only needs to read the tables. | `host=SERVER;port=3306;user=USERNAME;pwd=PASSWORD;db=DATABASE` |
| highest_zoom_level | 8 | optional | Maximum zoom level that will be generated, with the first (1) being the region tiles. |
| map_tile_path | "../maptiles" | optional | Path to the folder where the tiles are stored for delivery to the clients. | "/srv/worldmap/wwwroot" |
| new_tile_path | "../newtiles" | optional | Path to the folder where the fresh tiles are stored. | "D:\IncomingRegionUpdates" |
| ocean_color | [ 1, 11, 252 ] | optional | The color of the ocean, expressed as an array of red, green, and blue in a range from 0 to 255. | [ 235, 213, 179 ] |
| ocean_tile_name | "" | REQUIRED | The base name of the ocean image tile, served up by the servers when an empty section of the map is asked for. | "ocean" |
| temp_tile_path | "../maptile.temp" | optional | Path to the folder where the tiles are stored temporarily during a rebuild of the world tiles if `--gettiles` is specified on the commandline. | "/srv/worldmap/newroot" |
| tile_name_format | "%d-%d-%d" | optional | A string representing the printf-formatting codes for a filename, without extension, that will be used for all tiles.  Three integers are passed to the formatter: region x, region y, zoom level in that order. | "map-%d-%d-%d-objects" |
| tile_file_type | "JPG" | optional | The file type of the saved image tiles.  Available options: PNG, JPG, JPEG, TIFF, JP2, GIF, and just about any other format supported by ImageMagick. Note that the viewer might not be happy with other formats than JPG. | "PNG" |

# Some good values
* The best match for the InWorldz ocean color is `[0, 0, 254]`.
