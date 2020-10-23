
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
|[[images/ios.png]]| ```unregisterListener ( regid: String, type: MessageType ) ```|

Clears out any previously set listeners for given type + regid.

*type* – Type of the event

*regid* – id set in Ref: registerListener

#### 4. start
| [[images/android.png]] | ```void start ( String userObject, boolean fetch )  ``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ```start ( userObject:String, fetch:Bool )```|

 Start a text communication session. Refer MessageType. START_STATUS handle the result.

*userObject* - Json String with optional start parameters
fetch – true if required to take over an existing session

#### 5.sendLv2Message 
| [[images/android.png]] | ```void sendLv2Message ( MessageType type, String content, SysAddr to, ISendCallback onSent )``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ```sendLv2Message ( type: MessageType, content: String, onSent:ISentCallback )```|

Sends out a message of a given type. 

_Type_ -Type of the message , described at the section Messages
content – Specific to message type , please refer section Messages.

_to_ – SysAddress value indicating destination  

#### 5.end
| [[images/android.png]] | ```void end ( String reason )``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ```end ( reason: String ) ```|

End on going text-chat session, any audio/video sessions ( Ref :  CallSession  ) are expected be ended before this or right along with this call. SDK will not do it for application, reduce to coupling between layers. 

_reason_ -reason code or a user readable string indicating cause lead to end session ( e.g. “USER_TRIGGERED” ). Application can define values to send out.

## Messages

Messages are sent out using sendLv2Message method, and received by the respective handler set at registerListener.

Majority of messages exposed in this API are about end to end communication, hence message sent using sendLv2Message is received by the handler set using registerListener. There are few messages which are exceptional to this ( e.g. FIND_USER, USER_FOUND ). 

Below is the list of message types.  Items marked as *Cloud* are not available with enterprise deployment.

As message handler received 2 string parameters ( named here as Param1 & Param2 respectively ) in addition to MessageType , default mapping of them is as below.

Param1 : Content sent

Param2  : SysAddress of the sender / originator

 
#### 1.USER_MESSAGE

Text message from an end user

Content, Message content as a string

#### 2.TYPING_STATE 

Typing state end or start from 

Content -  Specific to the application

#### 3.DEL_RECIPT

Delivery – receipt  ( Cloud )

Content - specific to the application

#### 4. PRESENCE  

Message indicating user’s presence changes ( Cloud )  

#### 5. USER_FOUND 

Response event for FIND_USER message. This is a receive only type message. Application should not send message out.

Param1 – Information of the selected agent
 	
#### 6. REQUEST_QUEUED

Response event for FIND_USER message. This is a receive only type message. Application should not send message out.

Param1 – Information of the selected agent

#### 7. START_STATUS

Response event for the method call start . This is a receive only message

Param1 – true / false indicating the success or failure of the start 


[Move to Next Page](https://github.com/ankithah10/Mobile-doc/wiki/Class---Callsession)


                                                






