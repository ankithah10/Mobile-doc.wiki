
This section covers the Api for text chat, file share &amp; conversation history. Related api is called **Livechat2Api**.

## Construction

| [[images/android.png]] | ``` new Livechat2Api ( String url );``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ```swift Livechat2Api ( url:String );```|

Construct a new Livechat instance with respective websocket URL

## Methods ( class livechat2api )  
#### 1. setUserAuth
| [[images/android.png]] | ``` void setUserAuth ( String userid, String authToken )  ``` |
| -----------------------| -------------------------------------|
|[[images/ios.png]]| ```setUserAuth (userid:String, authToken:String )```|

 Set external user-id and authentication token using this method prior to calling start.


