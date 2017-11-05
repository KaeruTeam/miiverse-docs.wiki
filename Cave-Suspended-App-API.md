These methods are part of the [`cave` JavaScript  API](https://github.com/KaeruTeam/miiverse-docs/wiki/cave-API), they provide details about the currently suspended software.

### Methods

#### `sap_exists`

* **Returns:** `{Boolean}`

* **Usage:**

    Check if there is an app suspended in the background.

#### `sap_programId`

* **Returns:** `{String}`

* **Usage:**

    Get the suspended app title ID.

#### `sap_shortTitle`

* **Returns:** `{String}`

* **Usage:**

    Get the suspended app title (short ver).

#### `sap_longTitle`

* **Returns:** `{String}`

* **Usage:**

    Get the suspended app title (long ver).

#### `sap_publisher`

* **Returns:** `{String}`

* **Usage:**

    Get the suspended app publisher.

#### `sap_smallIconPng`

* **Returns:** `{String}`

* **Usage:**

    Get the suspended app icon as a base64 encoded PNG image.

#### `sap_largeIconPng`

* **Returns:** `{String}`

* **Usage:**

    Get the suspended app icon as a base64 encoded PNG image.

#### `sap_close`

* **Usage:**

    Close the suspended app. (Does not ask for user confirmation)