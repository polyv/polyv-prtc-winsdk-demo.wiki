Welcome to the polyv-prtc-winsdk-demo wiki!
# 快速集成SDK

<!-- tabs:start -->
通过集成SDK，可以快速实现实时音视频通话。

## 1. 下载资源

  - 可以下载Demo、SDK、API文档  
  
    [现在下载](https://github.com/polyv/polyv-prtc-winsdk-demo.git)  

## 2. 开发语言以及系统要求

  - 开发语言：C++  
  - 系统要求：Windows 7 及以上版本的 Windows 系统  

## 3. 开发环境

  - Visual Studio 2015 及其它c++ 开发环境  
  - Win32 Platform  

## 4. 搭建开发环境

  - 导入 SDK    
  
1） 将 sdk/include 目录添加到项目的 INCLUDE 目录下。    
2） 将 sdk/lib 目录放入项目的 LIB 目录下。  
3） 将 sdk/dll 下的 dll 文件复制到你的可执行文件所在的目录下。  


## 5. 实现音视频通话

### 5.1 初始化

```cpp
Class PRTCEventListenerImpl ： public PRTCEventListener {
……
};
PRTCEventListener* eventhandler = new PRTCEventListenerImpl

m_rtcengine = IPRTCEngine::sharedInstance(eventhandler);
m_rtcengine->setChannelTye(PRTC_CHANNEL_TYPE_COMMUNICATION);
//设置房间类型:实时通话、互动直播
m_rtcengine->setSdkMode(PRTC_SDK_MODE_TRIVAL);
//设置测试模式、正式模式
m_rtcengine->setStreamRole(PRTC_USER_STREAM_ROLE_BOTH);
//互动直播模式下，设置用户权限
m_rtcengine->setTokenSecKey(TEST_SECKEY);
//测试模式下设置自己的秘钥
m_rtcengine->setAudioOnlyMode(false);
//设置仅音频模式
m_rtcengine->setAutoPublishSubscribe(false, true);
//设置是否自动订阅
m_rtcengine->configLocalAudioPublish(false)；
//设置是否自动发布
m_rtcengine->configLocalCameraPublish(true);
//设置摄像头是否可以发布
m_rtcengine->configLocalScreenPublish(false);
//设置屏幕是否可以发布
tPRTCVideoConfig& videoconfig
m_rtcengine->setVideoProfile(PRTC_VIDEO_PROFILE_640_360，videoconfig); 
// 设置视频编码参数，PRTC_VIDEO_PROFILE_NONE 时 后面填入自定义编码参数  最大1080p(1920*1080)
```
初始化时，需注意 `setChannelTye`、 `setStreamRole`、参数的设置：   
 - `setChannelTye`用于设置房间类型。一对一或多人通话中，建议设为 `PRTC_CHANNEL_TYPE_COMMUNICATION` ，使用通信场景；互动直播中，建议设为 `PRTC_CHANNEL_TYPE_BROADCAST`，使用直播场景。
 - `setStreamRole`用于设置用户权限。在互动直播中，需要设置主播和连麦方的权限为`PRTC_USER_STREAM_ROLE_BOTH` ，不需要连麦时设置主播为 `PRTC_USER_STREAM_ROLE_PUB` ；观众设置为 `PRTC_USER_STREAM_ROLE_SUB` 。


### 5.2 加入房间

```cpp
tPRTCAuth auth;
auth.mAppId = appid;
auth.mRoomId = roomid;
auth.mUserId = userid;
auth.mUserToken = your generate token;
m_rtcengine->joinChannel(auth);
```

### 5.3 发布流

```cpp
tPRTCMediaConfig config;
config.mAudioEnable = true;
config.mVideoEnable = true;
m_rtcengine->publish(PRTC_MEDIATYPE_VIDEO, config.mVideoEnable,config.mAudioEnable);
```

### 5.4 取消发布

```cpp
tPRTCVideoCanvas view;
view.mVideoView = (int)m_localWnd->GetVideoHwnd();
view.mStreamMtype = PRTC_MEDIATYPE_VIDEO;		
m_rtcengine->stopPreview(view);
m_rtcengine->unPublish(PRTC_MEDIATYPE_VIDEO);
``` 

### 5.5 订阅流
```cpp
m_rtcengine->subscribe(tPRTCStreamInfo & info)
```

### 5.6 取消订阅

```cpp
m_rtcengine->unSubscribe(tPRTCStreamInfo& info)
```


### 5.7 离开房间

```cpp
m_rtcengine->leaveChannel()
```

### 5.8 编译、运行，开始体验吧！


<!-- tabs:end -->
