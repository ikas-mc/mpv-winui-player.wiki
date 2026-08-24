# Mpv Conf Editor
MPV configuration visual editor (alpha)

## Quick Start

You can use the default AppData configuration files provided by this app and download it directly from actions

https://github.com/ikas-mc/mpv-winui-player/actions **mpvw-app-data-sample** 
 
## Conf File
Defaults to the file `AppData`/mpv/mpvw.conf, mpvw.conf must be included in mpv.conf

### mpv.conf sample
```
### mpvw
include=~~/mpvw.conf
```
### mpvw.conf sample
```
### Video
hwdec=auto
vo=gpu-next
```
### sample files   
https://github.com/ikas-mc/mpv-winui-player/tree/main/data/mpv

## Schema
Schema is used to describe the format of mpv configuration   
The schema uses JSON format and needs to be saved in the `AppData`/mpv-conf-editor/ directory.

_The current structure isn’t stable and may change later_   

### 01-track-selection.json sample
```json
[
  {
    "name": "vlang",
    "group": "Track Selection",
    "desc": "Analogous to --alang and --slang, for video tracks. This is a string list option. See List Options for details.",
    "link": "https://mpv.io/manual/master/#options-vlang",
    "values": [
      {
        "type": "array"
      }
    ]
  },
  {
    "name": "track-auto-selection",
    "group": "Track Selection",
    "desc": "Enable the default track auto-selection (default: yes).",
    "link": "https://mpv.io/manual/master/#options-track-auto-selection",
    "values": [
      {
        "type": "bool"
      }
    ]
  },
  {
    "name": "subs-fallback",
    "group": "Track Selection",
    "desc": "When autoselecting a subtitle track, if no tracks match your preferred languages, select a full track even if it doesn't match your preferred subtitle language (default: default). Setting this to default means that only streams flagged as default will be selected.",
    "link": "https://mpv.io/manual/master/#options-subs-fallback",
    "values": [
      {
        "type": "string",
        "enum": [
          {
            "value": "no",
            "desc": "Don't select any fallback subtitle track"
          },
          {
            "value": "default",
            "desc": "Select only streams flagged as default (default)"
          },
          {
            "value": "yes",
            "desc": "Select any subtitle track as fallback"
          }
        ]
      }
    ]
  }
]
```

### sample files   
https://github.com/ikas-mc/mpv-winui-player/tree/main/data/mpv-conf-editor