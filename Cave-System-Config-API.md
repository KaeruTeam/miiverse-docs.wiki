These methods are part of the [`cave` JavaScript  API](https://github.com/KaeruTeam/miiverse-docs/wiki/cave-API), they provide access to System Settings information such as region and language.

### Methods

#### `cfg_getCountry`

* **Returns:** `{Number}`

* **Usage:**

    Get the user's [numerical country index](https://3dbrew.org/wiki/Country_Code_List).

#### `cfg_getCountryName`

* **Returns:** `{String}`

* **Usage:**

    Get the user's [country name](https://3dbrew.org/wiki/Country_Code_List).

#### `cfg_getRegionCodeA3`

* **Returns:** `{String}`

* **Usage:**

    Get the user's 3-letter [region code](https://www.3dbrew.org/wiki/Nandrw/sys/SecureInfo_A#SecureInfo_Region_Values).

#### `cfg_getCountryCodeA2`

* **Returns:** `{String}`

* **Usage:**

    Get the user's 2-letter [ISO country code](https://3dbrew.org/wiki/Country_Code_List).

#### `cfg_getLanguageCodeA2`

* **Returns:** `{String}`

* **Usage:**

    Get the user's 2-letter [ISO language code](https://en.wikipedia.org/wiki/ISO_639-1).