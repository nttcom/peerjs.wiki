#How to integrate the IE and Safari Plugin into your SkyWay Application

##NOTE
**This function is test version(β version) now, so it is not guaranteed to work.**

##Abstract
This page explains how to integrate the IE and Safari Plugin supported by Temasys Communications Pte. Ltd. (https://www.temasys.com.sg/)  into your SkyWay App, making it compatible with Safari and Internet Explorer.

##1. Import the AdapterJS in your HTML code and Install the Plugin
Temasys provides a polyfill named AdapterJS. AdapterJS provides polyfills and cross-browser helpers for WebRTC. It wraps around the native APIs in Chrome, Opera and Firefox and provides support for WebRTC in Internet Explorer and Safari on Mac and Windows through the available Temasys IE and Safari Plugins.
Please get it from below(github or cdn) and import in your HTML code.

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

In versions of IE and Safari that don't support WebRTC natively, AdapterJS will suggest to the user to install the Temasys WebRTC plugin for Mac or Windows when you try to access getUserMedia or RTCPeerConnection. After installing plugin, please restart your browser.

![Plugin Install Bar in IE and Safari](images/plugin_install.png)

##2. Changes your JavaScript code
### AdapterJS.webRTCReady function
Your browser might take a bit of time to load up the plugin (~100ms).
So We strongly recommend only executing any WebRTC related code in the callback of the AdapterJS.webRTCReady function. It is triggered whenever the browser or the IE and Safari plugin is ready to be used.

```javascript
AdapterJS.webRTCReady(function(isUsingPlugin) {
    // The WebRTC API is ready.
    //isUsingPlugin: true is the WebRTC plugin is being used, false otherwise
    getUserMedia(constraints, successCb, failCb);
});
```
[Click here for details](https://temasys.atlassian.net/wiki/display/TWPP/How+to+integrate+the+Temasys+WebRTC+Plugin+into+your+website)

### attachMediaStream(element, stream) function
You can attach MediaStream objects to video and audio tags using the attachMediaStream function.

`Example`
```javascript
//$('#my-video').prop('src', URL.createObjectURL(stream));
attachMediaStream( $('#my-video')[0], stream );
```

**※ AttachMediaStream MUST be called AFTER the <video> element was injected into the DOM. You CANNOT call attachMediaStream on a <video> element you are creating in your JS code but haven't injected yet.**

[Sample app](https://github.com/nttcom/peerjs/blob/master/examples/plugin-examples/index.html)
 
### Other functions
Other functions(for example DataChanel) are work in progress.
Please wait momentarily.