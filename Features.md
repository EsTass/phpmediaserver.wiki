# Features

## web player

- base stream to webm/aac format (checking other formats)
- html5 web player with:
  - continue from last play
  - change to specific time
  - quality selector
  - audio tracks selector
  - subs track selector (can select but incomplete, not showing)
- realtime encoding from all formats and containers supported by ffmpeg
- download files

## admin zone

- logs
- users
- cron
- config

## logs

- list actions, cron, files and media info

## identify files

- full scan download folder with exclude folders and extensions (incomplete downloads)
- cron base auto identify media with the help of www.filebot.net (others configurable)
- show not auto identified files and help with it, showing chapters, search on web for valid titles and posibles seasons/episodes (provided by: www.filebot.net, www.omdbapi.com, www.thetvdb.com)
- join media splited by diferents languajes
- complete images (poster, landscape, etc) by web search
- integrated with cron

## help with downloads

- elinks, magnets and torrents support with search over web pages
- paste links and assign to type, search over configured web searchs if needed
- web search filtered by size or exist
- integrated with cron

## cron

- clean duplicates by quality
- download new files

## ip whitelist/blacklist

- valid by whitelist
- block by blacklist
- block by country

## recover hdd space

- filter files by size, duration, rating, year
- preview and delete mode

## iptv channels

- iptv channel list and transcode
- import m3u8 and check for valids
- check and clean invalids with cron
- autoupdate list from urls m3u8 with cron or manual

## mini dlna server for lan

- bind to ip only for local lan
- list by genres
- only tested with vlc is very basic
