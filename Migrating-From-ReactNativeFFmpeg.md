The following table shows how `react-native-ffmpeg` API methods can be migrated to `FFmpegKit`. 

Please note that `FFmpegKit` provides multiple methods for the some of the `react-native-ffmpeg` functions.

<h3>1. RNFFmpeg</h3>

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

<h3>2. RNFFprobe</h3>

|        | FFprobeKit | FFmpegKitConfig |
| :----: | :----: | :----: |
| execute |  executeAsync | asyncFFprobeExecute |
| executeWithArguments | executeWithArgumentsAsync | asyncFFprobeExecute |
| getMediaInformation | getMediaInformationAsync | asyncGetMediaInformationExecute |

<h3>3. RNFFmpegConfig</h3>

|        | FFmpegKitConfig | Session | FFmpegSession |
| :----: | :----: | :----: | :----: |
| enableRedirection | enableRedirection |  |  |
| disableRedirection | disableRedirection |  |  |
| getLogLevel | getLogLevel |  |  |
| setLogLevel | setLogLevel |  |  |
| enableLogCallback | enableLogCallback |  |  |
| enableStatisticsCallback | enableStatisticsCallback |  |  |
| getLastReceivedStatistics | getLastSession<br/>getLastCompletedSession |  | getLastReceivedStatistics<br/>getStatistics<br/>getAllStatistics |
| resetStatistics |  |  |  |
| setFontconfigConfigurationPath | setFontconfigConfigurationPath |  |  |
| setFontDirectory | setFontDirectory<br/>setFontDirectoryList |  |  |
| getPackageName |  |  |  |
| getExternalLibraries |  |  |  |
| registerNewFFmpegPipe | registerNewFFmpegPipe |  |  |
| closeFFmpegPipe | closeFFmpegPipe |  |  |
| getSupportedCameraIds | getSupportedCameraIds |  |  |
| getFFmpegVersion | getFFmpegVersion |  |  |
| getVersion | getVersion |  |  |
| isLTSBuild | isLTSBuild |  |  |
| getBuildDate | getBuildDate |  |  |
| getLastReturnCode | getLastSession<br/>getLastCompletedSession | getReturnCode |  |
| getLastCommandOutput | getLastSession<br/>getLastCompletedSession | getOutput<br/>getLogs<br/>getAllLogsAsString |  |
| printLastCommandOutput |  |  |  |
| setEnvironmentVariable | setEnvironmentVariable |  |  |
| ignoreSignal | ignoreSignal |  |  |