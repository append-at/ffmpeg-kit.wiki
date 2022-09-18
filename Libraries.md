The following table shows the types of the libraries created by `FFmpegKit` build scripts and published in the `FFmpegKit` releases.

Note that on `Apple` platforms the primary bundle format is `xcframeworks`/`frameworks`. Library types listed below are used to create them. Additionally, Supplementary Libraries are libraries that are required to build External Libraries.

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center" colspan="2">FFmpegKit</th>
<th align="center" colspan="2">FFmpeg</th>
<th align="center">External Libraries</th>
<th align="center">Supplementary Libraries</th>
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

<br/>

Below you can see how they are linked.

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center" colspan="2">FFmpegKit</th>
<th align="center" colspan="2">FFmpeg</th>
<th align="center">External Libraries</th>
<th align="center">Supplementary Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center" colspan="2">Dynamically linked to FFmpeg</td>
<td align="center" colspan="2">Statically linked to External Libraries</td>
<td align="center">Statically linked to Supplementary Libraries</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center" rowspan="2">Apple<br>(iOS, macOS, tvOS)</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">Dynamically linked to FFmpeg</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">Dynamically linked to External Libraries</td>
<td align="center" rowspan="2">Statically linked to Supplementary Libraries</td>
<td align="center" rowspan="2">-</td>
</tr>
<tr>
<td align="center" style="white-space:nowrap">&lt; v4.5.1</td>
<td align="center">Statically linked to FFmpeg</td>
<td align="center" style="white-space:nowrap">&lt; v4.5.1</td>
<td align="center">Statically linked to External Libraries</td>
</tr>
<tr>
<td align="center">Linux</td>
<td align="center" colspan="2">Dynamically linked to FFmpeg</td>
<td align="center" colspan="2">Statically linked to External Libraries</td>
<td align="center">Statically linked to Supplementary Libraries</td>
<td align="center">-</td>
</tr>
</tbody>
</table>

<br>

And, the following table shows the library files included in `FFmpegKit` bundles.

Notice that when `FFmpeg` is built as shared libraries, External Libraries are not put inside the bundles since they are statically linked and their object code is already inside the `FFmpeg` libraries.

<table role="table">
<thead>
<tr>
<th align="center"></th>
<th align="center">FFmpegKit</th>
<th align="center">FFmpeg</th>
<th align="center" colspan="2">External Libraries</th>
<th align="center">Supplementary Libraries</th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Android</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center" colspan="2">-</td>
<td align="center">-</td>
</tr>
<tr>
<td align="center" rowspan="2">Apple<br>(iOS, macOS, tvOS)</td>
<td align="center" rowspan="2">X</td>
<td align="center" rowspan="2">X</td>
<td align="center">&gt;= v4.5.1</td>
<td align="center">-</td>
<td align="center" rowspan="2">-</td>
</tr>
<tr>
<td align="center">&lt; v4.5.1</td>
<td align="center">X</td>
</tr>
<tr>
<td align="center">Linux</td>
<td align="center">X</td>
<td align="center">X</td>
<td align="center" colspan="2">-</td>
<td align="center">-</td>
</tr>
</tbody>
</table>