The following table shows library types created by `FFmpegKit` build scripts, which are also published in the `FFmpegKit` releases. 

| | FFmpegKit | FFmpeg | External Libraries | Supplementary Libraries<br/>(libraries required by External Libraries) |
| :----: | :----: | :----: | :----: | :----: |
| Android | shared (.so) | shared (.so) | static (.a) | static (.a) |
| Apple<br/>(iOS, macOS, tvOS) | shared (.dylib) >= v4.5.1<br/>static (.a) < v4.5.1 | shared (.dylib) >= v4.5.1<br/>static (.a) < v4.5.1 | static (.a) | static (.a) |
| Linux | shared (.so) | shared (.so) | static (.a) | static (.a) |

And, the following one shows how they are linked to each other.

| | FFmpegKit | FFmpeg | External Libraries | Supplementary Libraries<br/>(libraries required by External Libraries) |
| :----: | :----: | :----: | :----: | :----: |
| Android | Dynamically linked to FFmpeg | Statically linked to External Libraries | Statically linked to Supplementary Libraries | - |
| Apple<br/>(iOS, macOS, tvOS) | Dynamically linked to FFmpeg | Statically linked to External Libraries | Statically linked to Supplementary Libraries | - |
| Linux |  Dynamically linked to FFmpeg | Statically linked to External Libraries | Statically linked to Supplementary Libraries | - |