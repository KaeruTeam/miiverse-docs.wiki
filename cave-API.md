`cave` is a global JavaScript object that exposes an API for interacting with custom features of the Miiverse applet.

## Methods

### Toolbar

- `toolbar_enableBackBtnFunc(enable)`

- `toolbar_setCallback(buttonType, callback)`

- `toolbar_setVisible(visibility)`

- `toolbar_setButtonType(type)`

- `toolbar_setActiveButton(buttonType)`

- `toolbar_setNotificationCount(count)`

- `toolbar_setMode(mode)`

- `toolbar_setWideButtonMessage(message)`

TODO: document buttonType values

### Drawing tool

- `memo_open()`

- `memo_clear()`

- `memo_hasValidImage()`

- `memo_getImageBmp()` - returns drawing as base64 encoded BMP image

- `memo_getImageRawTga()` - presumably the same but TGA

### Error Screen

- `error_callFreeErrorViewer(errorCode, errorMessage)` - shows a scary-looking error screen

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

- `dialog_oneButton(title, message, buttonText)`

- `dialog_twoButton(title, message, button1Text, button2Text)`

### Mii

- `mii_getIconBase64(expression)` - return mii image as a base64 encoded PNG; unsure what `expression` does

- `mii_getName()` - returns mii name

### Sound

- `snd_playSe(label)` - play (predefined) sound effect

- `snd_playBgm(label)` - play (predefined) background music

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