# Editing the settings file

The settings file for KVideoLauncher is stored in `%appdata%\KVideoLauncher\Settings.json`, you can use a text editor to edit it. After opening and closing KVideoLauncher for the first time, KVideoLauncher will set all settings to default values, which you can edit on this basis.

## The PinnedDirectories property

The `PinnedDirectories` property specifies the pinned directories that will appear in the 'Frequent' list, identified by blue pushpins. The property is a list of type DirectoryDisplayingInfo. 

You can edit this property in the following JSON format:

```json
{
    ...
    "PinnedDirectories": [
        {
            "Directory": "(string) The path of the directory",
            "DisplayName": "(string)"
        },
        {
            "Directory": "(string) The path of the directory",
            "DisplayName": "(string)"
        },
        ...
    ],
    ...
}
```

## The PlayCommand property

The `PlayCommand` property tells KVideoLauncher what command line to use to start the video player and play a playlist. Replace the specific playlist file path with `<playlist.m3u8>` so that whenever you press the Play button, KVideoLauncher generates a playlist file and replaces the `<playlist.m3u8>` in the command with its path to start the player.

You can edit this property in the following JSON format:

```json
{
    ...
    "PlayCommand": "(string)",
    ...
}
```

The command should be written like this:

```
video-player.exe <playlist.m3u8> 
```

## The SubtitleFileExtensions property

The `SubtitleFileExtensions` property specifies the extensions of the subtitles, which is a list of strings. KVideoLauncher will look for subtitle files with specified extensions to determine which videos have external subtitles (identified by a paperclip icon on the left side of the 'File' list) and which videos do not have external subtitles (identified by a video icon on the left side of the 'File' list).

You can edit this property in the following JSON format:

```json
{
    ...
    "SubtitleFileExtensions": [
        ".SRT",
        ".SUB",
        ".IDX",
        ".ASS",
        ...
    ],
    ...
}
```

Note that each extension needs to start with `.`.

## The VideoFileExtensions property

The `VideoFileExtensions` property specifies the extensions of the videos, which is a list of strings. KVideoLauncher will look for video files with specified extensions.

You can edit this property in the following JSON format:

```json
{
    ...
    "VideoFileExtensions": [
        ".AVI",
        ".FLV",
        ".MKV",
        ".MOV",
        ".MP4",
        ".RM",
        ".RMVB",
        ".TS",
        ".PS",
        ".WMV",
        ...
    ],
    ...
}
```

Note that each extension needs to start with `.`.
