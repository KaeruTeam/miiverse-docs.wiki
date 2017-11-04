These methods are part of the [`cave` JavaScript  API](https://github.com/KaeruTeam/miiverse-docs/wiki/cave-API), and provide a way to get screenshots of the currently suspended software.

#### `capture_isEnabled`

* **Returns:** `{Boolean}`

* **Usage:** 

     Check if the suspended software allows screenshots.

#### `capture_isEnabledEx`

* **Arguments:**

     * `{Number}` screenIndex

* **Returns:** `{Boolean}`

* **Usage:** 

     Same as `capture_isEnabled`, but instead checks the capture status of a single screen. Set `screenIndex` to `0` to check the top screen, or `1` to check the lower screen.

#### `capture_getLowerImage`

* **Returns:** `{String}`

* **Usage:** 

     Captures the lower screen of the suspended app. Returns as a base64 encoded image (todo: clarify format).

#### `capture_getLowerImageDetail`

* **Arguments:** 

     * `{Number}` width
     * `{Number}` height
     * `{Number}` quality
     * `{String}` format

* **Returns:** `{String}`

* **Usage:** 

     More advanced version of `capture_getLowerImage` that allows for customisation.

#### `capture_getUpperImageLeft`

* **Returns:** `{String}`

* **Usage:** 

     Captures the left-eye image from the upper screen of the suspended app. Returns as a base64 encoded image (todo: clarify format).


#### `capture_getUpperImageLeftDetail`

* **Arguments:** 

     * `{Number}` width
     * `{Number}` height
     * `{Number}` quality
     * `{String}` format

* **Returns:** `{String}`

* **Usage:** 

     More advanced version of `capture_getUpperImageLeft` that allows for customisation.

#### `capture_getUpperImageRight`

* **Returns:** `{String}`

* **Usage:** 

     Captures the right-eye image from the upper screen of the suspended app. Returns as a base64 encoded image (todo: clarify format)

#### `capture_getUpperImageRightDetail`

* **Arguments:** 

     * `{Number}` width
     * `{Number}` height
     * `{Number}` quality
     * `{String}` format

* **Returns:** `{String}`

* **Usage:** 

     More advanced version of `capture_getUpperImageRight` that allows for customisation.

#### `capture_getUpperImage3D`

* **Returns:** ?

* **Usage:** 

     (untested) Presumably captures both left and right images from the top screen.

#### `capture_getUpperImage3DDetail`

* **Arguments:** 

     * `{Number}` width
     * `{Number}` height
     * `{Number}` quality
     * `{String}` format

* **Returns:** ?

* **Usage:** 

     More advanced version of `capture_getUpperImage3D` that allows for customisation.

#### `capture_notifyUpdatedLocalList`

* **Usage:** (unknown)