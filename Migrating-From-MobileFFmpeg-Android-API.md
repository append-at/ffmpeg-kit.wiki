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