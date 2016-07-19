- イメージの幅と高さ
  - ImageWidth / ImageHeight 画像のピクセル数
  - X Resolution / Y Resolution 解像度。ppi
  - Resolution Unit inchesやmillisなどを設定
  - Exif Image Width, Height これも画像サイズ
- 今回は、ImageWidth/ImageHeightと、ExifImageWidth/ExifImageHeightを書き換える

# piexifでの定義
```
    var TAGS = {
        'Image': {
            256: {
                'name': 'ImageWidth',
                'type': 'Long'
            },
            257: {
                'name': 'ImageLength',
                'type': 'Long'
            },
            274: {
                'name': 'Orientation',
                'type': 'Short'
            },
        },
        'Exif': {
            40962: {
                'name': 'PixelXDimension',
                'type': 'Long'
            },
            40963: {
                'name': 'PixelYDimension',
                'type': 'Long'
            },
```
```
    that.ImageIFD = {
        ImageWidth:256,
        ImageLength:257,
        Orientation:274,

    that.ExifIFD = {
        PixelXDimension:40962,
        PixelYDimension:40963,

```
