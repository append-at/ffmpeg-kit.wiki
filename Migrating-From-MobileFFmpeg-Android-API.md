The following table shows how `MobileFFmpeg` API methods can be migrated to `FFmpegKit`. 

Please note that `FFmpegKit` provides additional methods for the same `MobileFFmpeg` function.

<table>
<thead>
<tr>
<th align="center"></th>
<th align="center"></th>
<th align="center">FFmpegKit</th>
<th align="center">FFmpegKitConfig</th>
<th align="center">Session</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center" rowspan="4">FFmpeg</td>
<td align="center">execute</td>
<td align="center">execute</td>
<td align="center">ffmpegExecute</td>
<td align="center"></td>
</tr>
<tr>
<td align="center">executeAsync</td>
<td align="center">executeAsync</td>
<td align="center">asyncFFmpegExecute</td>
<td align="center"></td>
</tr>
<tr>
<td align="center">cancel</td>
<td align="center">cancel</td>
<td align="center"></td>
<td align="center">cancel</td>
</tr>
<tr>
<td align="center">listExecutions</td>
<td align="center">listSessions</td>
<td align="center">getSessions<br/>getSession<br/>getSessionsByState</td>
<td align="center"></td>
</tr>
</tbody>

<table>
<thead>
<tr>
<th align="center"></th>
<th align="center"></th>
<th align="center">FFprobeKit</th>
<th align="center">FFmpegKitConfig</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center" rowspan="5">FFprobe</td>
<td align="center">execute</td>
<td align="center">execute</td>
<td align="center">ffprobeExecute</td>
</tr>
<tr>
<td align="center">executeAsync</td>
<td align="center">executeAsync</td>
<td align="center">asyncFFprobeExecute</td>
</tr>
<tr>
<td align="center">getMediaInformation</td>
<td align="center">getMediaInformation<br/>getMediaInformationAsync</td>
<td align="center"><sup>getMediaInformationExecute<br/>asyncGetMediaInformationExecute</sup></td>
</tr>
<tr>
<td align="center"><sup>getMediaInformationFromCommand</sup></td>
<td align="center"><sup>getMediaInformationFromCommand<br/>getMediaInformationFromCommandAsync</sup></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">listExecutions</td>
<td align="center">listSessions</td>
<td align="center">getSessions<br/>getSession<br/>getSessionsByState</td>
</tr>
</tbody>

<table>
<thead>
<tr>
<th align="center"></th>
<th align="center"></th>
<th align="center">FFmpegKitConfig</th>
<th align="center">Session</th>
<th align="center">FFmpegSession</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center" rowspan="24">Config</td>
<td align="center">enableRedirection</td>
<td align="center">enableRedirection</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">disableRedirection</td>
<td align="center">disableRedirection</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getLogLevel</td>
<td align="center">getLogLevel</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">setLogLevel</td>
<td align="center">setLogLevel</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">enableLogCallback</td>
<td align="center">enableLogCallback</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">enableStatisticsCallback</td>
<td align="center">enableLogCallback</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getLastReceivedStatistics</td>
<td align="center"><sup>getLastSession<br/>getLastCompletedSession/<sup></td>
<td align="center"></td>
<td align="center">getLastReceivedStatistics<br/>getStatistics<br/>getAllStatistics</td>
</tr>
<tr>
<td align="center">resetStatistics</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">setFontconfigConfigurationPath</td>
<td align="center"><sup>setFontconfigConfigurationPath</sup></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">setFontDirectory</td>
<td align="center">setFontDirectory<br/>setFontDirectoryList</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getPackageName</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getExternalLibraries</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">registerNewFFmpegPipe</td>
<td align="center"><sup>registerNewFFmpegPipe</sup></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">closeFFmpegPipe</td>
<td align="center">closeFFmpegPipe</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getSupportedCameraIds</td>
<td align="center"><sup>getSupportedCameraIds</sup></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getFFmpegVersion</td>
<td align="center">getFFmpegVersion</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getVersion</td>
<td align="center">getVersion</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">isLTSBuild</td>
<td align="center">isLTSBuild</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getBuildDate</td>
<td align="center">getBuildDate</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getLastReturnCode</td>
<td align="center"><sup>getLastSession<br/>getLastCompletedSession/<sup></td>
<td align="center">getReturnCode</td>
<td align="center"></td>
</tr>
<tr>
<td align="center">getLastCommandOutput</td>
<td align="center"><sup>getLastSession<br/>getLastCompletedSession/<sup></td>
<td align="center">getOutput<br/>getLogs<br/>getAllLogsAsString</td>
<td align="center"></td>
</tr>
<tr>
<td align="center">printLastCommandOutput</td>
<td align="center"></td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">setEnvironmentVariable</td>
<td align="center">setEnvironmentVariable</td>
<td align="center"></td>
<td align="center"></td>
</tr>
<tr>
<td align="center">ignoreSignal</td>
<td align="center">ignoreSignal</td>
<td align="center"></td>
<td align="center"></td>
</tr>
</tbody>
