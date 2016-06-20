## 1.0
* [x] remember options/params configuration on recording/new
* [ ] after each xhr run it through the respective serviceid xhr validator with aActionFinalizer and resumeCallback, if its a bad error code then it will do what it takes to get to resumeCallback, if all fails it aActionFinalizer with error
* [ ] upload
  * [ ] gfycat anonymous alert body updates
  * [ ] gfycat
  * [x] twitter
  * [x] facebook
  * [x] youtube
    * resumable part written to but untested
* [x] twitter and facebook need gui to enter post text
* [ ] MAYBE, if gfycat ticket for anon delete url is ready, then implement this
* [ ] fix up webm to mp4 conversion when it has sound

## 1.1
* [ ] select porition of screen for recording
* [ ] see if can get that webrtc thing for "window" working more reliabliy, in 1.0 at least on my computer lots of windows just immeidately return `ondataavailable`

## 1.2
* webcam support

## 1.3
* ...

## 1.4
* [ ] remember oauth
* [ ] write up the handler for resumable on interrupted upload for twitter and facebook
* [ ] intterrupt upload to test resuming for twitter, facebook, youtube

## 1.5
* [ ] system sound support