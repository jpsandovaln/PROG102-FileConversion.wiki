Power Shell
WIP
```
wget https://ffmpeg.zeranoe.com/builds/win64/static/ffmpeg-20200831-4a11a6f-win64-static.zip
Expand-Archive ffmpeg-20200831-4a11a6f-win64-static.zip -DestinationPath thirdParty/
Move-Item -Path "thirdParty/ffmpeg-20200831-4a11a6f-win64-static" -Destination "thirdParty/ffmpeg"

wget https://exiftool.org/exiftool-12.05.zip
Expand-Archive exiftool-12.05.zip -DestinationPath thirdParty/exiftool
Move-Item -Path "thirdParty/exiftool/exiftool(-k).exe" -Destination "thirdParty/exiftool/exiftool.exe"

```