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

And, below you can see how they are linked.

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

`FFmpegKit` bundles published on [Github](https://github.com/tanersener/ffmpeg-kit/releases),
 [Maven Central](https://search.maven.org), [CocoaPods](https://cocoapods.org), [pub](https://pub.dev) and [npm](https://www.npmjs.com) include the files of the libraries shown below.

As it can be seen from the table, External Libraries are not packaged where FFmpeg is built as shared library.
