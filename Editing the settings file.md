# Editing the settings file

The settings file for KVideoLauncher is stored in the same directory as the software, you can use a text editor to edit it. After opening and closing KVideoLauncher for the first time, KVideoLauncher will set all settings to default values, which you can edit on this basis.

## The ExitCommand property

The `ExitCommand` property is a string, which tells KVideoLauncher what command to execute when exiting.

You can edit this property in the following JSON format:

```json
{
    ...
    "ExitCommand": "(string)",
    ...
}
```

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

## The PlayCommands property

The `PlayCommands` property is a list of strings which tells KVideoLauncher what command lines to execute after you press the 'Play' button. Please use `<playlist.m3u8>` to replace the specific playlist file path. In this way, after pressing the 'Play' button, KVideoLauncher will generate a playlist file and replace `<playlist.m3u8>` in the commands with its path to execute the command lines.

You can edit this property in the following JSON format:

```json
{
    ...
    "PlayCommands": [
        "(string)",
        "(string)",
        ...
    ],
    ...
}
```

The command should be written like this:

```
video-player.exe <playlist.m3u8> 
```

## The StartupCommand property

The `StartupCommand` property is a string, which tells KVideoLauncher what command to execute when starting up.

You can edit this property in the following JSON format:

```json
{
    ...
    "StartupCommand": "(string)",
    ...
}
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
