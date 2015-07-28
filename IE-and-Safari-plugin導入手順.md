#IE and Safari plugin導入手順

##注意事項
**現在、本機能は実験的な提供（ベータ版）となります。一切の動作保証は致しかねますので、ご容赦ください。**

##概要
ここではTemasysCommunications社 (https://www.temasys.com.sg/) が配布しているIE/Safari Pluginを使って、WebRTC非対応のInternet ExplorerやSafariでもSkyWayを利用できるようにする方法をご紹介いたします。

##1. HTMLコードにAdapterJSを組み込み、Pluginをインストールする
Adapter.jsはTemasysCommunications社が提供しているpolyfillsです。WebRTCをサポートしていないIEやSafariがgetUserMediaや RTCPeerConnectionを利用しようとした際に、Temasys社のIE/Safari pluginのインストールサポートをしてくれます。
Adapter.jsは下記サイトから直接ダウンロードするかCDN経由で取得し、自身のHTMLコードに取り込んでください。
- https://github.com/Temasys/AdapterJS
- Minified version: `//cdn.temasys.com.sg/adapterjs/0.11.x/adapter.min.js`
- Debug version `//cdn.temasys.com.sg/adapterjs/0.11.x/adapter.debug.js`

```javascript
<html>
<head>
  <title>PeerJS - Video chat example</title>
  <link rel="stylesheet" href="style.css">
  <script type="text/javascript" src="//cdn.temasys.com.sg/adapterjs/0.11.x/adapter.min.js"></script>
  <script type="text/javascript" src="//ajax.googleapis.com/ajax/libs/jquery/1.8/jquery.min.js"></script>
```

Adapter.jsを定義したHTMLファイルにIE/Safariでアクセスすると、ブラウザ上部にTemasysプラグインのインストールを促すメッセージが表示されるのでインストールします。またインストール後は一度ブラウザを再起動させてください。

![Plugin Install Bar in IE and Safari](images/plugin_install.png)

##2. JavaScriptコードを書き換える
### AdapterJS.webRTCReady関数
プラグインを読み込むのに多少時間がかかる(~100ms)ため、WebRTC APIを呼ぶ際は下記のようなコールバック関数(AdapterJS.webRTCReady)を記述します。
```javascript
AdapterJS.webRTCReady(function(isUsingPlugin) {
    // The WebRTC API is ready.
    //isUsingPlugin: true is the WebRTC plugin is being used, false otherwise
    getUserMedia(constraints, successCb, failCb);
});
```

詳細は[こちら](https://temasys.atlassian.net/wiki/display/TWPP/How+to+integrate+the+Temasys+WebRTC+Plugin+into+your+website)を参照してください

### attachMediaStream関数
attachMediaStream関数を用いて、video elementにstreamをアタッチします
`Example`
```javascript
//$('#my-video').prop('src', URL.createObjectURL(stream));
attachMediaStream( $('#my-video')[0], stream );
```
**※ attachMediaStream関数は video element が作成された後に呼び出してください。作成前に呼び出すことはできません。**

Pluginを使用したsampleアプリは[こちら](https://github.com/nttcom/peerjs/blob/master/examples/plugin-examples/index.html)を参照してください
 
### その他
その他の機能（DataChanel等）は現在対応中となります。
しばらくお待ちください。
