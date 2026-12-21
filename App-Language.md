
# Share or Downlaod

https://github.com/ikas-mc/mpv-winui-player/discussions/categories/languages

# Import Language

1. View > Language> Import Language
2. **Restart App**

# Export and Translate Language

## Export from app

1. View > Language> Select language > Export

## Translate language

Use AI to translate or Translate manually

### use ai example

```json
{
  "commonOk": "Ok",
  "commonCancel": "Cancel",
  "commonWarnning": "Warnning",
  "commonError": "Error",
  "menuListAdd": "Add",
  "menuListAddTis": "Add Menu",
  "menuListRefresh": "Refresh",
  "menuListRefreshTips": "Refresh Menus"
  ...
}
Translate the value of json into xxx (your lang)

```

```json
{
  "menuListAdd": "xxx",
  "menuListAddTis": "xxxxxx",
  "menuListRefresh": "xxx",
  "menuListRefreshTips": "xxx",
  "menuListOpenFolder": "xxx",
  "menuListOpenFolderTips": "xxx",
  ...
}

```
Save as xx-xx.json

### Language Json File Name

File name must be **Language Tag** , for example: en-US.json

https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/available-language-packs-for-windows?view=windows-11



# Menu Bar and Context Menu

1. The context menu reads mpv data directly, so you need to modify the AppData/mpv/menu.conf file.

2. For the menu bar, you need to modify AppData/mpvw-menu.conf.

