# Adding p2p links

With cron or `menu->scrappweb` can download new torrent files or add to app with cmd, but commands are launched with apache user and its better way to add to text file and app monitor that folder/txtfile (`echo "%MAGNET%" >> '/downloads/myfiletomonitormagnets.txt'`).

## Torrents

- Config `PPATH_WEBSCRAP_DOWNLOAD` folder where download all torrents files, can be monitored by torrent app to get changes
- Config `PPATH_WEBSCRAP_TORRENT_CMD` command with `%FILE%` to add to your app
  - Example: `transmissioncli "%FILE%"`

## Magnets

- Config `PPATH_WEBSCRAP_MAGNETS_CMD` command with `%MAGNET%` to add to your app
  - Example: `transmissioncli "%MAGNET%"`

## Elinks

- Config `PPATH_WEBSCRAP_EMULE_CMD` command with `%MAGNET%` to add to your app
  - Example: `ed2k "%ELINK%"`

## Example script to monitor ed2k and magnets text files

```
#!/bin/bash

AMULEFILE='/downloads/amule.txt'
MAGNETFILE='/downloads/magnets.txt'

while true; do
        date
        if [ -f "$AMULEFILE" ]; then 
                echo "Checking File $AMULEFILE";
                while read -r line
                do
                    name="$line"
                    echo "ed2k: $name"
                    ed2k "$line"
                done < "$AMULEFILE"
                truncate -s 0 "$AMULEFILE"
        fi
        if [ -f "$MAGNETFILE" ]; then
                echo "Checking File $MAGNETFILE";
                while read -r line
                do
                    name="$line"
                    echo "Magnet: $name"
                    transmission-remote "http://127.0.0.1:PORT/transmission" -a "$line"
                done < "$MAGNETFILE"
                truncate -s 0 "$MAGNETFILE"
        fi
        #wait 5 mins
        sleep 300
done
```
