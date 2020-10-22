# Introduction

This document is prepared to help developers to integrate with Tetherfi Mobile Library to implement Chat, Audio, Video &amp; Collaboration features with Mobile.

# Download

git clone https://gitlab.com/livechatsdk/mobile.git

# Platform support

ios 11+

Android 7 ( M )+

# Languages

ios : Swift 5

Android : Java

# Configuring application

## Ios :

### Changes for Info.plist :

Privacy – Camera usage

Privacy – Microphone usage

### Capabilities:

Background Mode: Voice over IP

Bit code support: NO

Objective C++ support (add empty c++ file using xcode)

Swift bridge support (add empty swift using xcode and accept settings change)

### Add reference

Ios : Project -\> Target -> General -> Frameworks,Libraries … -> (+) , then select ios/livechat.framework

##


## Android :

### Permissions

\<uses-permission android:name=&quot;android.permission.INTERNET&quot; />

\<uses-permission android:name=&quot;android.permission.READ\_EXTERNAL\_STORAGE&quot; />

\<uses-permission android:name=&quot;android.permission.WRITE\_EXTERNAL\_STORAGE&quot; />

### Add mp3 file a raw resource

Right click on &#39;Res&#39; folder got to new and select as below.

[[images/sc.png]]

Add pasue.mp3 audio file as a raw resource.

### Change MainApplication.java

Add below line to MainApplication.getPackages()

AppConfigs.Instance.PauseMusicRsid = R.raw.pause;

### Add reference

Add android/livechat-release.aar to application gradle file

implemention files( &#39;libs/livechat-release.aar&#39; )

### Add provided maven repository

Extract the file libs/localrepo.zip

Add path to project gradle file&#39;s repository list

repositories { maven {

url &#39;file:///Volumes/MACPROJ/webrtc/livechatav/livechatandroid/localmaven&#39;

}

}

Finally add below line to dependencies section of application gradle file implementation &#39;localrepo:wrtc:1.0.26885&#39;Introduction

This document is prepared to help developers to integrate with Tetherfi Mobile Library to implement Chat, Audio, Video &amp; Collaboration features with Mobile.
[[link|NextPage]]
[NextPage]:https://github.com/ankithah10/Mobile-doc/wiki/Class-:-Livechat2Api
