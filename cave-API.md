`cave` is a global JavaScript object that exposes an API for interacting with custom features of the Miiverse applet.

## Methods

### Toolbar

- `toolbar_enableBackBtnFunc(enable)`

- `toolbar_setCallback(buttonType, callback)`

- `toolbar_setVisible(visibility)`

- `toolbar_setButtonType(buttonType)`

- `toolbar_setActiveButton(buttonType)`

- `toolbar_setNotificationCount(count)`

- `toolbar_setMode(mode)`

- `toolbar_setWideButtonMessage(message)`

`buttonType` values:

```
EXIT: 0,
BACK: 1,
ACTIVITY: 2,
COMMUNITY: 3,
NOTIFICATION: 4,
MYMENU: 5,
GUIDE: 7,
BACK_KEY: 99
```

### Drawing tool

- `memo_open()`

- `memo_clear()`

- `memo_hasValidImage()`

- `memo_getImageBmp()` - returns drawing as base64 encoded BMP image

- `memo_getImageRawTga()` - presumably the same but TGA

### Error Screen

- `error_callErrorViewer(errorCode)` - shows a scary-looking error screen in the system error applet
-- Example: `cave.error_callErrorViewer(20102)` - shows the error code 002-0102 (it is zero-padded to seven digits) and the accompanying system message for that code
- `error_callFreeErrorViewer(errorCode, errorMessage)` - shows a scary-looking error screen with a custom message
-- Example: `cave.error_callFreeErrorViewer(20102, "You have been banned")` - shows the error code 002-0102 with the message "You have been banned"

### Transitions

use generally not known

- `transition_begin()`

- `transition_end()`

- `transition_beginWithoutEffect()`

- `transition_endWithoutEffect()`

### sessionStorage

- `ls_setItem(key, value)`

- `ls_getItem(key)`

- `ls_removeItem(key)`

- `ls_setGuestModeLaunched(bool)` - unsure what this does?

- `ls_canUseCachedServiceToken()` - returns item key `custk`?

- `ls_setCanUseCachedServiceToken(bool)` - sets item key `custk`

### localStorage

- `lls_setItem(key, value)`

- `lls_getItem(key)`

- `lls_getKeyAt(index)` - get key at index

- `lls_removeItem(key)`

- `lls_clear()`

- `lls_getCount()` - get number of items in localStorage

- `lls_setCaptureImage(key, value)`

- `lls_getPath(key)` - seems to return .jpeg image paths for something

### Dialog

- `dialog_oneButton(title, message, buttonText)` - shows a dialog box with one button

- `dialog_twoButton(title, message, button1Text, button2Text)` - shows a dialog box with two buttons

### Mii

- `mii_getIconBase64(expression)` - return mii image as a base64 encoded PNG; unsure what `expression` does

- `mii_getName()` - returns mii name

### Sound

- `snd_playSe(label)` - play (predefined) sound effect

`label` values:

```
SE_OLV_CANCEL
SE_OLV_OK
SE_OLV_OK_SUB
SE_OLV_CHECKBOX_CHECK
SE_OLV_CHECKBOX_UNCHECK
SE_OLV_MII_ADD
SE_OLV_RELOAD
SE_OLV_BALLOON_OPEN
SE_OLV_BALLOON_CLOSE
SE_WAVE_SCROLL_PAGE
SE_WAVE_SCROLL_PAGE_LR
SE_WAVE_SCROLL_LIMIT_LR
SE_CTR_COMMON_TOUCH
SE_CTR_COMMON_TOUCHOUT
SE_CTR_COMMON_TOUCHOUT_S
SE_CTR_COMMON_TOUCHIN
SE_CTR_COMMON_TOGGLE
SE_CTR_COMMON_SILENT
SE_CTR_COMMON_BUTTON
SE_CTR_COMMON_OK
SE_CTR_COMMON_RETURN
SE_CTR_COMMON_CANCEL
SE_CTR_COMMON_WAIT
SE_CTR_COMMON_WAIT_END
SE_CTR_COMMON_CONNECT
SE_CTR_COMMON_ERROR
SE_CTR_COMMON_NOTICE
SE_CTR_COMMON_NOMOVE
SE_CTR_COMMON_SCROLL
SE_CTR_COMMON_SCROLL_LIST
SE_CTR_COMMON_SCROLL_TEXT
SE_CTR_COMMON_SCROLL_END
SE_CTR_COMMON_DIALOG
SE_CTR_COMMON_SYSAPPLET_END
SE_CTR_SPIDER_HG_Prev
SE_CTR_SPIDER_HG_Next
SE_CTR_SPIDER_MV_START
SE_CTR_SPIDER_LINK
SE_CTR_SPIDER_YOMIKOMI
SE_CTR_SPIDER_YOMIEND
SE_CTR_SPIDER_YomiCancel
SE_CTR_SPIDER_MV_KAKTEI
SE_CTR_SPIDER_MV_LINE
SE_CTR_SPIDER_MV_CURSOR
SE_CTR_SPIDER_FavCursor
SE_CTR_SPIDER_Navi
SE_CTR_SPIDER_Navi_On
SE_CTR_SPIDER_Navi_Off
SE_CTR_SPIDER_ZOOM2BIG
SE_CTR_SPIDER_ZOOM2SMALL
SE_CTR_SPIDER_LINK_CLICK
SE_CTR_SPIDER_BTN_CLICK
SE_CTR_SPIDER_Ticker
SE_CTR_SPIDER_SEL_START
SE_CTR_SPIDER_SEL_CURSOR
SE_CTR_SPIDER_InfoOn
SE_CTR_SPIDER_SEL_END
```

- `snd_playBgm(label)` - play (predefined) background music

`label` values:

```
BGM_ACCOUNT_OP
BGM_CAVE_MAIN
BGM_CAVE_MAIN_LOOP
BGM_CAVE_MAIN_LOOP_NOWAIT
BGM_CAVE_WORLD_MAP_MINT
BGM_CAVE_WORLD_MAP
BGM_CAVE_MAIN_OFFLINE
BGM_CAVE_SETTING
BGM_CAVE_SYOKAI
BGM_CAVE_SYOKAI2
```

### Software Keyboard

Both functions return the text entered into the keyboard after the user is done

- `swkbd_callFullKeyboard(text, maxLength, minLength, isMonospace, isMultiline, isConvertible)`

- `swkbd_callFullKeyboardWithGuide(text, maxLength, minLength, isMonospace, isMultiline, isConvertible, guide)`

### Image capture

- `capture_getLowerImage()`

- `capture_getUpperImageLeft()`

- `capture_getUpperImageRight()`

- `capture_getUpperImage3D()`

- `capture_getLowerImageDetail(width, height, quality, format)`

- `capture_getUpperImageLeftDetail(width, height, quality, format)`

- `capture_getUpperImageRightDetail(width, height, quality, format)`

- `capture_getUpperImage3DDetail(width, height, quality, format)`

- `capture_notifyUpdatedLocalList()`

- `capture_isEnabled()`

- `capture_isEnabledEx(screen)`

there's more to do