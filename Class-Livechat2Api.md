
This section covers the Api for text chat, file share &amp; conversation history. Related api is called **Livechat2Api**.

## Construction

| [[images/android.png]] | ``` new Livechat2Api ( String url );``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ```Livechat2Api ( url:String );```|

Construct a new Livechat instance with respective websocket URL

## Methods ( class livechat2api )  
#### 1. setUserAuth
| [[images/android.png]] |  ```void setUserAuth ( String userid, String authToken )``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ``` setUserAuth (userid:String, authToken:String )```|

 Set external user-id and authentication token using this method prior to calling start.

#### 2.  registerListener
| [[images/android.png]] | ```void registerListener ( MessageType type, String regid, IMessageListener listener ) ``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ```registerListener ( type: MessageType, regid:String, listener: @escaping ((MessageType?, String?, String?)->Void) ) ```|

Set a listener for respective message events. Application may set handlers for all related events it intends to handle.

**Note** : Handler has 2 string parameters which are named as Param1 & Param2 respectively throughout this document.

*type* – Type of the event

*regid* – ID indicating the application/activity, the pair(ID+EventType) represent a unique handler.

*listener* – Swift delegate or Java IMessageListener interface implementation

#### 3.  unregisterListener
| [[images/android.png]] | ```void unregisterListener ( String regid, MessageType type )   ``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ``` ```|

Clears out any previously set listeners for given type + regid.

*type* – Type of the event

*regid* – id set in Ref: registerListener

#### 4. start
| [[images/android.png]] | ```void start ( String userObject, boolean fetch )  ``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ```start ( userObject:String, fetch:Bool )```|

 Start a text communication session. Refer MessageType.START_STATUS handle the result.

*userObject* - Json String with optional start parameters
fetch – true if required to take over an existing session







