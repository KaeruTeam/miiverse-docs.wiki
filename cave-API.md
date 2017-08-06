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

- `snd_playBgm(label)` - play (predefined) background music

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