# Soft Tissue Studio

カメラに映した手の開閉に合わせて、3Dの胸部模型が変形するWebアプリです。左右の手を個別に認識し、両手で同時に操作できます。

## 使い方

1. Chromeで `index.html` を開き、ブラウザの確認が表示されたらカメラを許可します。
2. 手をカメラに映し、指を開いたり握ったりします。握ると対応する側の模型が変形し、開くと元の形に戻ります。
3. 画面下の「柔らかさ」を右に動かすほど、同じ握りでも深くへこみます。

ページを開くとカメラが起動し、認識した手がシアンの半透明で表示されます。 [アプリのHTML](index.html)

スマホを上下に振ると、端末の動きに合わせて胸部模型が揺れます。「端末の動きを有効にする」が表示されたら、タップしてモーションセンサーの利用を許可してください。

HTMLは3Dモデルを内蔵しています。ビルドは不要です。手の認識用ライブラリとモデルをインターネットから読み込み、カメラ映像はブラウザ内で処理します。 [MediaPipe Hand Landmarker](https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker?tab=Web)

ローカルでカメラを使う場合は、ChromeでHTMLを直接開くか、このフォルダ内で次のコマンドを実行してブラウザで `http://localhost:8000/` を開きます。 [ブラウザのカメラ利用条件](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getUserMedia)

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

## 参照

胸部と手の形状は、Meshyで生成した参照STLから加工したメッシュを使用しています。 [着想元のデモ動画](https://x.com/Ubaste_the_cat/status/2133129936957481287)
