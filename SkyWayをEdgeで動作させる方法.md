## SkyWayをWindows10のEdgeブラウザで動作させる方法

【注意】Edgeブラウザや利用するライブラリのアップデートに伴い、利用できなくなる可能性があります。予めご了承下さい。

### はじめに

ここでは、[adapter.js](https://github.com/fippo/adapter/tree/shim-ortc)（Philipp Hancke氏が開発中のshim-ortcブランチ版）を用いて、SkyWayが提供するPeerJSライブラリを、マイクロソフトの[Edgeブラウザ](https://dev.windows.com/en-us/microsoft-edge/platform/changelog/)（Insider Preview）上で動作させる方法について解説します。

### 動作条件

#### 準備するのも

|ソフトウェア|動作確認バージョン|入手方法|
|:---:|:---:|:---|
|peerjs|support_ortc branchの最新コミット|[NTTComのGithub](https://github.com/nttcom/peerjs/tree/support_ortc)<BR>[SkyWayのホスティング](https://skyway.io/dist/dev/0.3/peer.js)|
|Microsoft Edge|25.10576.0.0|Windows 10 Pro Insider Preview Build 10576に同梱|
|adapter.js|コミットID：795da688e6d136d5ec515c6eb5921fd6f4c96258|[Philipp Hancke氏のGithub](https://github.com/fippo/adapter/tree/795da688e6d136d5ec515c6eb5921fd6f4c96258)<BR>[SkyWayのホスティング](https://skyway.io/dist/dev/webrtc-shim/adapter.js)|

* 動作確認を行った時点のバージョンを記載していますが、新しいバージョンでも動く可能性があります。

#### 利用可能機能
|  |Edge-to-Edge|Edge-to-Chrome|Chrome-to-Edge|Edge-to-Firefox|Firefox-to-Edge|
|:---:|:---:|:---:|:---:|:---:|:---:|
|MediaChannel（Audio）|○|○|○|○|○|
|MediaChannel（Video）|○|x|x|x|x|
|DataChannel|x|x|x|x|x|

※ getUserMediaはEdgeのStable版で対応済み
※ MediaChannel（Video）については、現在EdgeはH.264UCコーデックのみ対応のため、他ブラウザとの接続ができない