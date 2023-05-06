
Codec | Pros | Cons
-- | -- | --
H.264 | - High video quality at lower bitrates <br> - Widely supported by hardware and software <br> - Good for streaming and video conferencing | - Can be complex to encode and decode <br> - Not as efficient as newer codecs
H.265 (HEVC) | - Higher compression efficiency than H.264 <br> - Good for high-resolution video <br> - Becoming more widely supported by hardware and software | - Can be more complex to encode and decode <br> - May require more processing power than H.264
VP9 | - Higher compression efficiency than H.264 <br> - Good for high-resolution video <br> - Royalty-free <br> - Good for streaming | - Not as widely supported by hardware and software as H.264 <br> - Can be more complex to encode and decode
AV1 | - Higher compression efficiency than H.264 <br> - Royalty-free <br> - Good for high-resolution video <br> - Good for streaming | - Not as widely supported by hardware and software as H.264 <br> - Can be more complex to encode and decode <br> - May require more processing power than other codecs
MPEG-2 | - Widely supported by hardware and software <br> - Good for broadcast and DVD video | - Lower compression efficiency than newer codecs <br> - Larger file sizes than newer codecs
MPEG-4 | - Widely supported by hardware and software <br> - Good for streaming video and mobile devices | - Lower compression efficiency than newer codecs <br> - Larger file sizes than newer codecs

To H.265
```
ffmpeg -i input.mp4 -c:v libx265 -crf 28 -preset medium -c:a copy output.mp4
```

https://blog.wirelessmoves.com/2020/10/ffmpeg-and-those-16-cpu-cores-for-video-encoding.html

https://mediaarea.net/en/MediaInfo/Download