The following table shows the types of the libraries created by `FFmpegKit` build scripts. Libraries published in the `FFmpegKit` releases also have the same types. 

Note that on `Apple` platforms the primary bundle format is `xcframeworks`/`frameworks`. Library types listed below are used to create them. Additionally, Supplementary Libraries are libraries that are required to build External Libraries.

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center" colspan="2">FFmpegKit</th>
<th align="center" colspan="2">FFmpeg</th>
<th align="center">External<br>Libraries</th>
<th align="center">Supplementary<br>Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center" colspan="2">shared (.so)</td>
<td align="center" colspan="2">shared (.so)</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
<tr>
<td align="center" rowspan="2">Apple<br>(iOS, macOS, tvOS)</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">shared (.dylib)</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">shared (.dylib)</td>
<td align="center" rowspan="2">static (.a)</td>
<td align="center" rowspan="2">static (.a)</td>
</tr>
<tr>
<td align="center">&lt; v4.5.1</td>
<td align="center">static (.a)</td>
<td align="center">&lt; v4.5.1</td>
<td align="center">static (.a)</td>
</tr>
<tr>
<td align="center">Linux</td>
<td align="center" colspan="2">shared (.so)</td>
<td align="center" colspan="2">shared (.so)</td>
<td align="center">static (.a)</td>
<td align="center">static (.a)</td>
</tr>
</tbody>
</table>


And, the following one shows how they are linked to each other.

| | FFmpegKit | FFmpeg | External Libraries | Supplementary Libraries<br/>(libraries required by External Libraries) |
| :----: | :----: | :----: | :----: | :----: |
| Android | Dynamically linked to FFmpeg | Statically linked to External Libraries | Statically linked to Supplementary Libraries | - |
| Apple<br/>(iOS, macOS, tvOS) | Dynamically linked to FFmpeg | Statically linked to External Libraries | Statically linked to Supplementary Libraries | - |
| Linux |  Dynamically linked to FFmpeg | Statically linked to External Libraries | Statically linked to Supplementary Libraries | - |