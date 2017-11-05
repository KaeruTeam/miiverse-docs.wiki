These methods are part of the [`cave` JavaScript  API](https://github.com/KaeruTeam/miiverse-docs/wiki/cave-API), and they allow you to play predefined sound effects and background music.

Towards the bottom of this page there is a list of *possible* sound effect and bgm keys. Please do note that these were found by scanning through the Miiverse app's code, and as such some may not be exposed to the sound API because they're only used internally.

Sound effects and BGMs appear to be interchangable, so it is possible to play a sound effect using `snd_playBgm` for example. However, only one sound at a time can be played using `snd_playBgm` - the currently playing sound is cut off when a new sound is played. `snd_playSe` does not exhibit this behaviour.

### Methods

#### `snd_playSe`

* **Arguments:**

    * `{String}` soundLabel

* **Usage:**

    Play a sound effect.

#### `snd_playBgm`

* **Arguments:**

    * `{String}` bgmLabel

* **Usage:**

    Play a background music track.

#### `snd_stopBgm`

* **Usage:**

    Stop playing background music.

#### `snd_changeScene`

* **Usage:**

     (unknown)

### bgmLabel values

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

### soundLabel values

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