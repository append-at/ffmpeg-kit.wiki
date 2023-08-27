`FFmpegKit` releases are built and tested with the latest [Android NDK](https://developer.android.com/ndk) available at that time.

The following table shows each `FFmpegKit` release and which NDK release is used to build and test that release. See [#292](https://github.com/arthenica/ffmpeg-kit/issues/292) if you are using `r23` or later.

|  FFmpegKit | Android NDK |           Host            |
| :----: | :----: |:-------------------------:|
| [6.0](https://github.com/arthenica/ffmpeg-kit/releases/tag/v6.0) | r22b<br/>r23c<br/>r24<br/>r25b | Mac M1 |
| [6.0.LTS](https://github.com/arthenica/ffmpeg-kit/releases/tag/v6.0.LTS) | r22b<br/>r23c | Mac M1 |
| [5.1](https://github.com/arthenica/ffmpeg-kit/releases/tag/v5.1) | r22b<br/>r23c<br/>r24<br/>r25b | Linux 64-bit (x86)<br>Mac |
| [5.1.LTS](https://github.com/arthenica/ffmpeg-kit/releases/tag/v5.1.LTS) | r22b<br/>r23c | Linux 64-bit (x86)<br>Mac |
| [4.5.1](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.5.1) | r22b<br/>r23b | Linux 64-bit (x86)<br>Mac |
| [4.5.1.LTS](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.5.1.LTS) | r22b<br/>r23b | Linux 64-bit (x86)<br>Mac |
| [4.5](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.5) | r21e<br/>r22b<br/>r23 | Linux 64-bit (x86)<br>Mac |
| [4.5.LTS](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.5.LTS) | r21e<br/>r22b<br/>r23 | Linux 64-bit (x86)<br>Mac |
| [4.4](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.4) | r22 | Linux 64-bit (x86)<br>Mac |
| [4.4.LTS](https://github.com/tanersener/ffmpeg-kit/releases/tag/v4.4.LTS) | r22 | Linux 64-bit (x86)<br>Mac |

Notes:
- `Android NDK` > 23 does not support API Levels 16, 17 and 18. Thus, LTS releases are tested with `r22b` and `r23c`.
- Building `FFmpegKit` Android library on `Windows` is not officially supported. The last time we tried, some external libraries were not compatible with `Windows Subsystem for Linux`. And, the effort needed to patch & maintain them was big. Furthermore, there wasn't a standard package manager on `Windows`. Even installing [prerequisites](https://github.com/arthenica/ffmpeg-kit/wiki/Android-Prerequisites) we have for Android was  a problem. Therefore, we decided against supporting it. If you use `Windows` as host you may receive build errors.