The following table shows how `flutter_ffmpeg` API methods can be migrated to `FFmpegKit`. 

Please note that `FFmpegKit` provides multiple methods for the some of the `flutter_ffmpeg` functions.

<h3>1. FlutterFFmpeg</h3>

|        | FFmpegKit | FFmpegKitConfig | Session |
| :----: | :----: | :----: | :----: |
| execute | executeAsync | asyncFFmpegExecute |  |
| executeWithArguments | executeWithArgumentsAsync | asyncFFmpegExecute |  |
| executeAsync | executeAsync | asyncFFmpegExecute |  |
| executeAsyncWithArguments | executeWithArgumentsAsync | asyncFFmpegExecute |  |
| cancel | cancel |  |  |
| cancelExecution | cancel | | cancel |
| listExecutions | listSessions | getSessions<br/>getSession<br/>getSessionsByState |  |
| parseArguments |  | parseArguments |  |

<h3>2. FlutterFFprobe</h3>

|        | FFprobeKit | FFmpegKitConfig |
| :----: | :----: | :----: |
| execute |  executeAsync | asyncFFprobeExecute |
| executeWithArguments | executeWithArgumentsAsync | asyncFFprobeExecute |
| getMediaInformation | getMediaInformationAsync | asyncGetMediaInformationExecute |

<h3>3. FlutterFFmpegConfig</h3>

|        | FFmpegKitConfig | Session | FFmpegSession | Packages |
| :----: | :----: | :----: | :----: | :----: |
| closeFFmpegPipe | closeFFmpegPipe |  |  |  |
| enableLogCallback | enableLogCallback |  |  |  |
| enableRedirection | enableRedirection |  |  |  |
| enableStatisticsCallback | enableStatisticsCallback |  |  |  |
| disableLogs | disableLogs |  |  |  |
| disableRedirection | disableRedirection |  |  |  |
| disableStatistics | disableStatistics |  |  |  |
| getExternalLibraries |  |  |  | getExternalLibraries |
| getFFmpegVersion | getFFmpegVersion |  |  |  |
| getLastCommandOutput | getLastSession<br/>getLastCompletedSession | getOutput<br/>getLogs<br/>getAllLogsAsString |  |  |
| getLastReceivedStatistics | getLastSession<br/>getLastCompletedSession |  | getLastReceivedStatistics<br/>getStatistics<br/>getAllStatistics |  |
| getLastReturnCode | getLastSession<br/>getLastCompletedSession | getReturnCode |  |  |
| getLogLevel | getLogLevel |  |  |  |
| getPackageName |  |  |  | getPackageName |
| getPlatform | getPlatform |  |  |  |
| registerNewFFmpegPipe | registerNewFFmpegPipe |  |  |  |
| resetStatistics |  |  |  |  |
| setEnvironmentVariable | setEnvironmentVariable |  |  |  |
| setFontconfigConfigurationPath | setFontconfigConfigurationPath |  |  |  |
| setFontDirectory | setFontDirectory<br/>setFontDirectoryList |  |  |  |
| setLogLevel | setLogLevel |  |  |  |
