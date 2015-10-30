## Modules
<dl>
<dt><a href="#GrapeTweet.module_Audio">Audio</a></dt>
<dd></dd>
<dt><a href="#GrapeTweet.module_Bindings">Bindings</a></dt>
<dd></dd>
<dt><a href="#GrapeTweet.module_Cache">Cache</a></dt>
<dd></dd>
<dt><a href="#GrapeTweet.module_Gestures">Gestures</a></dt>
<dd></dd>
<dt><a href="#GrapeTweet.module_Initializer">Initializer</a></dt>
<dd></dd>
<dt><a href="#GrapeTweet.module_Misc">Misc</a></dt>
<dd></dd>
<dt><a href="#GrapeTweet.module_Net">Net</a></dt>
<dd></dd>
<dt><a href="#GrapeTweet.module_Storage">Storage</a></dt>
<dd></dd>
<dt><a href="#GrapeTweet.module_UI">UI</a></dt>
<dd></dd>
</dl>
## Classes
<dl>
<dt><a href="#Conversation">Conversation</a></dt>
<dd></dd>
<dt><a href="#Timeline">Timeline</a></dt>
<dd></dd>
<dt><a href="#Promise">Promise</a></dt>
<dd></dd>
</dl>
## Objects
<dl>
<dt><a href="#GrapeTweet">GrapeTweet</a> : <code>object</code></dt>
<dd></dd>
</dl>
## Typedefs
<dl>
<dt><a href="#URL">URL</a> : <code>string</code></dt>
<dd></dd>
</dl>
<a name="GrapeTweet.module_Audio"></a>
## Audio
**Author:** Jovan Gerodetti  
**Copyright**: TitnaNano  

* [Audio](#GrapeTweet.module_Audio)
  * _static_
    * [.play(sound)](#GrapeTweet.module_Audio.play)
  * _inner_
    * [~sounds](#GrapeTweet.module_Audio..sounds)

<a name="GrapeTweet.module_Audio.play"></a>
### Audio.play(sound)
plays the given sound

**Kind**: static method of <code>[Audio](#GrapeTweet.module_Audio)</code>  

| Param | Type |
| --- | --- |
| sound | <code>string</code> | 

<a name="GrapeTweet.module_Audio..sounds"></a>
### Audio~sounds
**Kind**: inner property of <code>[Audio](#GrapeTweet.module_Audio)</code>  
**Properties**

| Name | Type |
| --- | --- |
| recived | <code>Audio</code> | 
| sent | <code>Audio</code> | 
| snap | <code>Audio</code> | 

<a name="GrapeTweet.module_Bindings"></a>
## Bindings
**Author:** Jovan Gerodetti <jovan@titannano.de>  
**Copyright**: TitanNano.de 2015  

* [Bindings](#GrapeTweet.module_Bindings)
  * [.keyboard](#GrapeTweet.module_Bindings.keyboard) : <code>boolean</code>
  * [.keepKeyboardOpen(e)](#GrapeTweet.module_Bindings.keepKeyboardOpen)
  * [.ui()](#GrapeTweet.module_Bindings.ui)
  * [.navigation()](#GrapeTweet.module_Bindings.navigation)
  * [.messages()](#GrapeTweet.module_Bindings.messages)

<a name="GrapeTweet.module_Bindings.keyboard"></a>
### Bindings.keyboard : <code>boolean</code>
**Kind**: static property of <code>[Bindings](#GrapeTweet.module_Bindings)</code>  
<a name="GrapeTweet.module_Bindings.keepKeyboardOpen"></a>
### Bindings.keepKeyboardOpen(e)
Eventlistener to keep the keyboard open.

**Kind**: static method of <code>[Bindings](#GrapeTweet.module_Bindings)</code>  

| Param | Type |
| --- | --- |
| e | <code>Event</code> | 

<a name="GrapeTweet.module_Bindings.ui"></a>
### Bindings.ui()
binds all the UI events

**Kind**: static method of <code>[Bindings](#GrapeTweet.module_Bindings)</code>  
<a name="GrapeTweet.module_Bindings.navigation"></a>
### Bindings.navigation()
Binds the application routing

**Kind**: static method of <code>[Bindings](#GrapeTweet.module_Bindings)</code>  
<a name="GrapeTweet.module_Bindings.messages"></a>
### Bindings.messages()
Binds event listeners to all important system messages

**Kind**: static method of <code>[Bindings](#GrapeTweet.module_Bindings)</code>  
<a name="GrapeTweet.module_Cache"></a>
## Cache
**Author:** Jovan Gerodetti <jovan@titannano.de>  
**Copyright**: TitanNano.de 2015  

* [Cache](#GrapeTweet.module_Cache)
  * [.save(url, blob, [disc])](#GrapeTweet.module_Cache.save) ⇒ <code>[Promise](#Promise)</code>
  * [.recover(url)](#GrapeTweet.module_Cache.recover) ⇒ <code>[Promise](#Promise)</code>
  * [.fetchPicture(url)](#GrapeTweet.module_Cache.fetchPicture) ⇒ <code>[Promise](#Promise)</code>

<a name="GrapeTweet.module_Cache.save"></a>
### Cache.save(url, blob, [disc]) ⇒ <code>[Promise](#Promise)</code>
saves a file to the indexedDB or the SD card

**Kind**: static method of <code>[Cache](#GrapeTweet.module_Cache)</code>  

| Param | Type |
| --- | --- |
| url | <code>string</code> | 
| blob | <code>Blob</code> | 
| [disc] | <code>boolean</code> | 

<a name="GrapeTweet.module_Cache.recover"></a>
### Cache.recover(url) ⇒ <code>[Promise](#Promise)</code>
Recovers a file from the indexedDB or SD card

**Kind**: static method of <code>[Cache](#GrapeTweet.module_Cache)</code>  

| Param | Type |
| --- | --- |
| url | <code>string</code> | 

<a name="GrapeTweet.module_Cache.fetchPicture"></a>
### Cache.fetchPicture(url) ⇒ <code>[Promise](#Promise)</code>
Recovers a file from the indexedDB or downloads it

**Kind**: static method of <code>[Cache](#GrapeTweet.module_Cache)</code>  

| Param | Type |
| --- | --- |
| url | <code>string</code> | 

<a name="GrapeTweet.module_Gestures"></a>
## Gestures
**Author:** Jovan Gerodetti <jovan@titannano.de>  
**Copyright**: TitnaNano.de 2015  

* [Gestures](#GrapeTweet.module_Gestures)
  * [~PullDownToRefresh](#GrapeTweet.module_Gestures..PullDownToRefresh) : <code>object</code>
  * [~PullDownToRefresh/release(e)](#GrapeTweet.module_Gestures..PullDownToRefresh/release)
  * [~PullDownToRefresh/bind(element, timeline, UI)](#GrapeTweet.module_Gestures..PullDownToRefresh/bind) ⇒ <code>null</code>
  * [~PullDownToRefresh/listener(e)](#GrapeTweet.module_Gestures..PullDownToRefresh/listener)

<a name="GrapeTweet.module_Gestures..PullDownToRefresh"></a>
### Gestures~PullDownToRefresh : <code>object</code>
**Kind**: inner property of <code>[Gestures](#GrapeTweet.module_Gestures)</code>  
**Properties**

| Name | Type |
| --- | --- |
| metaData | <code>object</code> | 
| metaData.rget | <code>Node</code> | 
| metaData.element | <code>Node</code> | 
| metaData.timeline | <code>timeline</code> | 
| metaData.enabled | <code>enabled</code> | 
| metaData.start | <code>number</code> | 
| metaData.touch | <code>Touch</code> | 
| metaData.open | <code>boolean</code> | 
|  | <code>[PullDownToRefresh/release](#GrapeTweet.module_Gestures..PullDownToRefresh/release)</code> | 
|  | <code>[PullDownToRefresh/bind](#GrapeTweet.module_Gestures..PullDownToRefresh/bind)</code> | 
|  | <code>[PullDownToRefresh/listener](#GrapeTweet.module_Gestures..PullDownToRefresh/listener)</code> | 

<a name="GrapeTweet.module_Gestures..PullDownToRefresh/release"></a>
### Gestures~PullDownToRefresh/release(e)
**Kind**: inner method of <code>[Gestures](#GrapeTweet.module_Gestures)</code>  

| Param | Type |
| --- | --- |
| e | <code>Event</code> | 

<a name="GrapeTweet.module_Gestures..PullDownToRefresh/bind"></a>
### Gestures~PullDownToRefresh/bind(element, timeline, UI) ⇒ <code>null</code>
Binds this gesture to the given element

**Kind**: inner method of <code>[Gestures](#GrapeTweet.module_Gestures)</code>  

| Param | Type |
| --- | --- |
| element | <code>Node</code> | 
| timeline | <code>[Timeline](#Timeline)</code> | 
| UI | <code>[UI](#GrapeTweet.module_UI)</code> | 

<a name="GrapeTweet.module_Gestures..PullDownToRefresh/listener"></a>
### Gestures~PullDownToRefresh/listener(e)
Main listener for the move event

**Kind**: inner method of <code>[Gestures](#GrapeTweet.module_Gestures)</code>  

| Param | Type |
| --- | --- |
| e | <code>Event</code> | 

<a name="GrapeTweet.module_Initializer"></a>
## Initializer
**Author:** Jovan Gerodetti <jovan@titannano.de>  
**Copyright**: TitanNano.de 2015  

* [Initializer](#GrapeTweet.module_Initializer)
  * _static_
    * [.job(name, job)](#GrapeTweet.module_Initializer.job) ⇒ <code>[TailTip](#GrapeTweet.module_Initializer..TailTip)</code>
    * [.init()](#GrapeTweet.module_Initializer.init) ⇒ <code>[Promise](#Promise)</code>
  * _inner_
    * [~Catalog](#GrapeTweet.module_Initializer..Catalog)
      * [.Catalog.checkListeners()](#GrapeTweet.module_Initializer..Catalog.Catalog.checkListeners)
    * [~TailTip](#GrapeTweet.module_Initializer..TailTip)
      * [.depends(...job)](#GrapeTweet.module_Initializer..TailTip.depends) ⇒ <code>[Initializer](#GrapeTweet.module_Initializer)</code>
      * [.job()](#GrapeTweet.module_Initializer..TailTip.job)
      * [.init()](#GrapeTweet.module_Initializer..TailTip.init)
    * [~jobs](#GrapeTweet.module_Initializer..jobs)
    * [~finishedJobs](#GrapeTweet.module_Initializer..finishedJobs)
    * [~LOG](#GrapeTweet.module_Initializer..LOG)

<a name="GrapeTweet.module_Initializer.job"></a>
### Initializer.job(name, job) ⇒ <code>[TailTip](#GrapeTweet.module_Initializer..TailTip)</code>
Adds a new job to the bootstrapping process

**Kind**: static method of <code>[Initializer](#GrapeTweet.module_Initializer)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| job | <code>function</code> | 

<a name="GrapeTweet.module_Initializer.init"></a>
### Initializer.init() ⇒ <code>[Promise](#Promise)</code>
Starts the bootstrapping process

**Kind**: static method of <code>[Initializer](#GrapeTweet.module_Initializer)</code>  
<a name="GrapeTweet.module_Initializer..Catalog"></a>
### Initializer~Catalog
**Kind**: inner class of <code>[Initializer](#GrapeTweet.module_Initializer)</code>  
<a name="GrapeTweet.module_Initializer..Catalog.Catalog.checkListeners"></a>
#### Catalog.Catalog.checkListeners()
**Kind**: static method of <code>[Catalog](#GrapeTweet.module_Initializer..Catalog)</code>  
<a name="GrapeTweet.module_Initializer..TailTip"></a>
### Initializer~TailTip
**Kind**: inner class of <code>[Initializer](#GrapeTweet.module_Initializer)</code>  

  * [~TailTip](#GrapeTweet.module_Initializer..TailTip)
    * [.depends(...job)](#GrapeTweet.module_Initializer..TailTip.depends) ⇒ <code>[Initializer](#GrapeTweet.module_Initializer)</code>
    * [.job()](#GrapeTweet.module_Initializer..TailTip.job)
    * [.init()](#GrapeTweet.module_Initializer..TailTip.init)

<a name="GrapeTweet.module_Initializer..TailTip.depends"></a>
#### TailTip.depends(...job) ⇒ <code>[Initializer](#GrapeTweet.module_Initializer)</code>
Defines the dependencies for the last job.

**Kind**: static method of <code>[TailTip](#GrapeTweet.module_Initializer..TailTip)</code>  

| Param | Type |
| --- | --- |
| ...job | <code>string</code> | 

<a name="GrapeTweet.module_Initializer..TailTip.job"></a>
#### TailTip.job()
**Kind**: static method of <code>[TailTip](#GrapeTweet.module_Initializer..TailTip)</code>  
**See**: GrapeTweet.module:Initializer.job  
<a name="GrapeTweet.module_Initializer..TailTip.init"></a>
#### TailTip.init()
**Kind**: static method of <code>[TailTip](#GrapeTweet.module_Initializer..TailTip)</code>  
**See**: GrapeTweet.module:Initializer  
<a name="GrapeTweet.module_Initializer..jobs"></a>
### Initializer~jobs
**Kind**: inner property of <code>[Initializer](#GrapeTweet.module_Initializer)</code>  
<a name="GrapeTweet.module_Initializer..finishedJobs"></a>
### Initializer~finishedJobs
**Kind**: inner property of <code>[Initializer](#GrapeTweet.module_Initializer)</code>  
<a name="GrapeTweet.module_Initializer..LOG"></a>
### Initializer~LOG
**Kind**: inner constant of <code>[Initializer](#GrapeTweet.module_Initializer)</code>  
<a name="GrapeTweet.module_Misc"></a>
## Misc
**Author:** Jovan Gerodetti <jovan@titannano.de>  
**Copyright**: TitanNano.de 2015  

* [Misc](#GrapeTweet.module_Misc)
  * [.sortByDate(a, b)](#GrapeTweet.module_Misc.sortByDate) ⇒ <code>Tweet</code> &#124; <code>DirectMessage</code>
  * [.cutdown(string, length)](#GrapeTweet.module_Misc.cutdown) ⇒ <code>string</code>
  * [.split(string, partLength)](#GrapeTweet.module_Misc.split) ⇒ <code>Array.&lt;string&gt;</code>
  * [.getAvatar(type, type)](#GrapeTweet.module_Misc.getAvatar) ⇒ <code>[URL](#URL)</code>
  * [.objectApply(self, update, noDeepCopy)](#GrapeTweet.module_Misc.objectApply) ⇒ <code>object</code>
  * [.throttle(func, timeout)](#GrapeTweet.module_Misc.throttle) ⇒ <code>function</code>

<a name="GrapeTweet.module_Misc.sortByDate"></a>
### Misc.sortByDate(a, b) ⇒ <code>Tweet</code> &#124; <code>DirectMessage</code>
sorts a list of {Tweet} or {DirectMessage} by date

**Kind**: static method of <code>[Misc](#GrapeTweet.module_Misc)</code>  

| Param | Type |
| --- | --- |
| a | <code>Tweet</code> &#124; <code>DirectMessage</code> | 
| b | <code>Tweet</code> &#124; <code>DirectMessage</code> | 

<a name="GrapeTweet.module_Misc.cutdown"></a>
### Misc.cutdown(string, length) ⇒ <code>string</code>
Cuts off a string after the given amount of characters.

**Kind**: static method of <code>[Misc](#GrapeTweet.module_Misc)</code>  

| Param | Type |
| --- | --- |
| string | <code>string</code> | 
| length | <code>number</code> | 

<a name="GrapeTweet.module_Misc.split"></a>
### Misc.split(string, partLength) ⇒ <code>Array.&lt;string&gt;</code>
Splits a string into parts of the given length

**Kind**: static method of <code>[Misc](#GrapeTweet.module_Misc)</code>  

| Param | Type |
| --- | --- |
| string | <code>string</code> | 
| partLength | <code>number</code> | 

<a name="GrapeTweet.module_Misc.getAvatar"></a>
### Misc.getAvatar(type, type) ⇒ <code>[URL](#URL)</code>
Returns the avatar for the given url with the given type

**Kind**: static method of <code>[Misc](#GrapeTweet.module_Misc)</code>  

| Param | Type |
| --- | --- |
| type | <code>string</code> | 
| type | <code>[URL](#URL)</code> | 

<a name="GrapeTweet.module_Misc.objectApply"></a>
### Misc.objectApply(self, update, noDeepCopy) ⇒ <code>object</code>
Applies the given update object on to the given target

**Kind**: static method of <code>[Misc](#GrapeTweet.module_Misc)</code>  

| Param | Type |
| --- | --- |
| self | <code>object</code> | 
| update | <code>object</code> | 
| noDeepCopy | <code>boolean</code> | 

<a name="GrapeTweet.module_Misc.throttle"></a>
### Misc.throttle(func, timeout) ⇒ <code>function</code>
Wrapps an event listener and limits the amount of executions to once per timeout

**Kind**: static method of <code>[Misc](#GrapeTweet.module_Misc)</code>  

| Param | Type |
| --- | --- |
| func | <code>function</code> | 
| timeout | <code>number</code> | 

<a name="GrapeTweet.module_Net"></a>
## Net
**Author:** Jovan Gerodetti <jovan@titannano.de>  
**Copyright**: TitanNano.de 2015  

* [Net](#GrapeTweet.module_Net)
  * [.downloadDirectMessages()](#GrapeTweet.module_Net.downloadDirectMessages) ⇒ <code>[Promise](#Promise)</code>
  * [.fetchNewMessages()](#GrapeTweet.module_Net.fetchNewMessages) ⇒ <code>[Promise](#Promise)</code>
  * [.syncContacts()](#GrapeTweet.module_Net.syncContacts) ⇒ <code>[Promise](#Promise)</code>
  * [.downloadImage(url)](#GrapeTweet.module_Net.downloadImage) ⇒ <code>[Promise](#Promise)</code>
  * [.sendDirectMessage(text)](#GrapeTweet.module_Net.sendDirectMessage) ⇒ <code>[Promise](#Promise)</code>
  * [.uploadMedia(blob, direct_message, onprogress)](#GrapeTweet.module_Net.uploadMedia) ⇒ <code>[Promise](#Promise)</code>
  * [.fetchNewHomeTweets(Timeline)](#GrapeTweet.module_Net.fetchNewHomeTweets) ⇒ <code>[Promise](#Promise)</code>
  * [.pullPushMessages()](#GrapeTweet.module_Net.pullPushMessages) ⇒ <code>[Promise](#Promise)</code>

<a name="GrapeTweet.module_Net.downloadDirectMessages"></a>
### Net.downloadDirectMessages() ⇒ <code>[Promise](#Promise)</code>
Download existing direct messages.

**Kind**: static method of <code>[Net](#GrapeTweet.module_Net)</code>  
<a name="GrapeTweet.module_Net.fetchNewMessages"></a>
### Net.fetchNewMessages() ⇒ <code>[Promise](#Promise)</code>
Fetches the new direct messages.

**Kind**: static method of <code>[Net](#GrapeTweet.module_Net)</code>  
<a name="GrapeTweet.module_Net.syncContacts"></a>
### Net.syncContacts() ⇒ <code>[Promise](#Promise)</code>
Synchonizes contacts

**Kind**: static method of <code>[Net](#GrapeTweet.module_Net)</code>  
<a name="GrapeTweet.module_Net.downloadImage"></a>
### Net.downloadImage(url) ⇒ <code>[Promise](#Promise)</code>
downloades an image from Twitter

**Kind**: static method of <code>[Net](#GrapeTweet.module_Net)</code>  

| Param | Type |
| --- | --- |
| url | <code>[URL](#URL)</code> | 

<a name="GrapeTweet.module_Net.sendDirectMessage"></a>
### Net.sendDirectMessage(text) ⇒ <code>[Promise](#Promise)</code>
sends a text message to Twitter

**Kind**: static method of <code>[Net](#GrapeTweet.module_Net)</code>  

| Param | Type |
| --- | --- |
| text | <code>string</code> | 

<a name="GrapeTweet.module_Net.uploadMedia"></a>
### Net.uploadMedia(blob, direct_message, onprogress) ⇒ <code>[Promise](#Promise)</code>
Uploads a media file to Twitter.

**Kind**: static method of <code>[Net](#GrapeTweet.module_Net)</code>  

| Param | Type |
| --- | --- |
| blob | <code>Blob</code> | 
| direct_message | <code>boolean</code> | 
| onprogress | <code>function</code> | 

<a name="GrapeTweet.module_Net.fetchNewHomeTweets"></a>
### Net.fetchNewHomeTweets(Timeline) ⇒ <code>[Promise](#Promise)</code>
Fetches new tweets for the given timeline

**Kind**: static method of <code>[Net](#GrapeTweet.module_Net)</code>  

| Param | Type |
| --- | --- |
| Timeline | <code>[Timeline](#Timeline)</code> | 

<a name="GrapeTweet.module_Net.pullPushMessages"></a>
### Net.pullPushMessages() ⇒ <code>[Promise](#Promise)</code>
Fetches all messages from the push server.

**Kind**: static method of <code>[Net](#GrapeTweet.module_Net)</code>  
<a name="GrapeTweet.module_Storage"></a>
## Storage
**Author:** Jovan Gerodetti <jovan@titannano.de>  
**Copyright**: TitnaNano.de 2015  

* [Storage](#GrapeTweet.module_Storage)
  * [~db](#GrapeTweet.module_Storage..db) : <code>IndexedDB</code>
  * [~caches](#GrapeTweet.module_Storage..caches) : <code>object</code>
  * [~listeners](#GrapeTweet.module_Storage..listeners) : <code>object</code>
  * [~listeners/add(id, type, callback)](#GrapeTweet.module_Storage..listeners/add)
  * [~listeners/collect(type, id)](#GrapeTweet.module_Storage..listeners/collect) ⇒ <code>Array.&lt;function()&gt;</code>

<a name="GrapeTweet.module_Storage..db"></a>
### Storage~db : <code>IndexedDB</code>
**Kind**: inner property of <code>[Storage](#GrapeTweet.module_Storage)</code>  
<a name="GrapeTweet.module_Storage..caches"></a>
### Storage~caches : <code>object</code>
**Kind**: inner property of <code>[Storage](#GrapeTweet.module_Storage)</code>  
**Properties**

| Name | Type |
| --- | --- |
| conversations | <code>object</code> | 
| contacts | <code>object</code> | 

<a name="GrapeTweet.module_Storage..listeners"></a>
### Storage~listeners : <code>object</code>
**Kind**: inner property of <code>[Storage](#GrapeTweet.module_Storage)</code>  
**Properties**

| Name | Type |
| --- | --- |
| messages | <code>object</code> | 
| add | <code>[listeners/add](#GrapeTweet.module_Storage..listeners/add)</code> | 
| collect | <code>[listeners/collect](#GrapeTweet.module_Storage..listeners/collect)</code> | 

<a name="GrapeTweet.module_Storage..listeners/add"></a>
### Storage~listeners/add(id, type, callback)
Adds an event listner

**Kind**: inner method of <code>[Storage](#GrapeTweet.module_Storage)</code>  

| Param | Type |
| --- | --- |
| id | <code>string</code> | 
| type | <code>string</code> | 
| callback | <code>function</code> | 

<a name="GrapeTweet.module_Storage..listeners/collect"></a>
### Storage~listeners/collect(type, id) ⇒ <code>Array.&lt;function()&gt;</code>
Collects all event listeners for the given event type.

**Kind**: inner method of <code>[Storage](#GrapeTweet.module_Storage)</code>  

| Param | Type |
| --- | --- |
| type | <code>string</code> | 
| id | <code>string</code> | 

<a name="GrapeTweet.module_UI"></a>
## UI
**Author:** Jovan Gerodetti  
**Copyright**: TitnaNano.de 2015  

* [UI](#GrapeTweet.module_UI)
  * _static_
    * [.switchSheet(selector)](#GrapeTweet.module_UI.switchSheet) ⇒ <code>null</code>
    * [.pagesToLeft(sheet, from, to)](#GrapeTweet.module_UI.pagesToLeft) ⇒ <code>[Promise](#Promise)</code>
    * [.pagesFromLeft(sheet, from, to)](#GrapeTweet.module_UI.pagesFromLeft) ⇒ <code>[Promise](#Promise)</code>
    * [.renderContacts()](#GrapeTweet.module_UI.renderContacts)
    * [.renderChats()](#GrapeTweet.module_UI.renderChats)
    * [.renderChats(chatId)](#GrapeTweet.module_UI.renderChats)
    * [.renderChat(userId)](#GrapeTweet.module_UI.renderChat)
    * [.renderAdditionalChunk()](#GrapeTweet.module_UI.renderAdditionalChunk) ⇒ <code>[Promise](#Promise)</code>
    * [.renderFooterStatus()](#GrapeTweet.module_UI.renderFooterStatus)
    * [.renderTweets()](#GrapeTweet.module_UI.renderTweets) ⇒ <code>Proimse</code>
    * [.renderTimeline()](#GrapeTweet.module_UI.renderTimeline)
    * [.findElement(element, selector)](#GrapeTweet.module_UI.findElement) ⇒ <code>Node</code>
  * _inner_
    * [~renderMessage(item, contact, insertBefore, avatarize)](#GrapeTweet.module_UI..renderMessage) ⇒ <code>Node</code>
    * [~renderEntities(text, entities, target, tweet)](#GrapeTweet.module_UI..renderEntities)
    * [~getTimeSince(timeString)](#GrapeTweet.module_UI..getTimeSince) ⇒ <code>string</code>

<a name="GrapeTweet.module_UI.switchSheet"></a>
### UI.switchSheet(selector) ⇒ <code>null</code>
switches to a given sheet

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param | Type |
| --- | --- |
| selector | <code>string</code> | 

<a name="GrapeTweet.module_UI.pagesToLeft"></a>
### UI.pagesToLeft(sheet, from, to) ⇒ <code>[Promise](#Promise)</code>
moves two pages from right to left

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param | Type |
| --- | --- |
| sheet | <code>string</code> | 
| from | <code>string</code> | 
| to | <code>string</code> | 

<a name="GrapeTweet.module_UI.pagesFromLeft"></a>
### UI.pagesFromLeft(sheet, from, to) ⇒ <code>[Promise](#Promise)</code>
moves two pages from left to right

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param | Type |
| --- | --- |
| sheet | <code>string</code> | 
| from | <code>string</code> | 
| to | <code>string</code> | 

<a name="GrapeTweet.module_UI.renderContacts"></a>
### UI.renderContacts()
creates the DOM representation for the contact list

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  
<a name="GrapeTweet.module_UI.renderChats"></a>
### UI.renderChats()
creates the DOM representation for the chats list

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  
<a name="GrapeTweet.module_UI.renderChats"></a>
### UI.renderChats(chatId)
creates the DOM representation for a single chat in the chats list

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param |
| --- |
| chatId | 

<a name="GrapeTweet.module_UI.renderChat"></a>
### UI.renderChat(userId)
creates the DOM representation for a chat

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param | Type |
| --- | --- |
| userId | <code>string</code> | 

<a name="GrapeTweet.module_UI.renderAdditionalChunk"></a>
### UI.renderAdditionalChunk() ⇒ <code>[Promise](#Promise)</code>
creates the DOM representation for the previous chunk of messages

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  
<a name="GrapeTweet.module_UI.renderFooterStatus"></a>
### UI.renderFooterStatus()
updates the status of the footer

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Type |
| --- |
| <code>Account</code> | 

<a name="GrapeTweet.module_UI.renderTweets"></a>
### UI.renderTweets() ⇒ <code>Proimse</code>
creates the DOM representation for tweets of the given timeline

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Type |
| --- |
| <code>[Timeline](#Timeline)</code> | 

<a name="GrapeTweet.module_UI.renderTimeline"></a>
### UI.renderTimeline()
creates the DOM representation for the given timeline

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Type |
| --- |
| <code>[Timeline](#Timeline)</code> | 

<a name="GrapeTweet.module_UI.findElement"></a>
### UI.findElement(element, selector) ⇒ <code>Node</code>
travels up the dome tree relative to the given element, searching for an element matching the given selector

**Kind**: static method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param | Type |
| --- | --- |
| element | <code>Node</code> | 
| selector | <code>string</code> | 

<a name="GrapeTweet.module_UI..renderMessage"></a>
### UI~renderMessage(item, contact, insertBefore, avatarize) ⇒ <code>Node</code>
creates a DOM representation of a direct messae

**Kind**: inner method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param | Type |
| --- | --- |
| item | <code>object</code> | 
| contact | <code>Contact</code> | 
| insertBefore | <code>boolean</code> | 
| avatarize | <code>boolean</code> | 

<a name="GrapeTweet.module_UI..renderEntities"></a>
### UI~renderEntities(text, entities, target, tweet)
Adds all entities of a tweet or direct message to it's DOM representation

**Kind**: inner method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param | Type |
| --- | --- |
| text | <code>string</code> | 
| entities | <code>Array</code> | 
| target | <code>Node</code> | 
| tweet | <code>Tweet</code> | 

<a name="GrapeTweet.module_UI..getTimeSince"></a>
### UI~getTimeSince(timeString) ⇒ <code>string</code>
Generates a string representating the time difference between now and the given timestamp

**Kind**: inner method of <code>[UI](#GrapeTweet.module_UI)</code>  

| Param | Type |
| --- | --- |
| timeString | <code>string</code> | 

<a name="Conversation"></a>
## Conversation
**Kind**: global class  
**Properties**

| Name | Type |
| --- | --- |
| id | <code>string</code> | 
| lastMessage | <code>DirectMessage</code> | 
| lastReadMessage | <code>DirectMessage</code> | 
| unread | <code>boolean</code> | 

<a name="Timeline"></a>
## Timeline
**Kind**: global class  
**Properties**

| Name | Type |
| --- | --- |
| namespace | <code>string</code> | 
| id | <code>string</code> | 
| last | <code>Tweet</code> | 

<a name="Promise"></a>
## Promise
**Kind**: global class  

* [Promise](#Promise)
  * [new Promise(func)](#new_Promise_new)
  * _instance_
    * [.then(func, func)](#Promise+then) ⇒ <code>[Promise](#Promise)</code>
    * [.catch(func)](#Promise+catch) ⇒ <code>[Promise](#Promise)</code>
  * _inner_
    * [~OnSuccess](#Promise..OnSuccess) ⇒ <code>object</code>
    * [~OnError](#Promise..OnError) ⇒ <code>object</code>
    * [~Worker](#Promise..Worker) : <code>function</code>

<a name="new_Promise_new"></a>
### new Promise(func)

| Param | Type |
| --- | --- |
| func | <code>[Worker](#Promise..Worker)</code> | 

<a name="Promise+then"></a>
### promise.then(func, func) ⇒ <code>[Promise](#Promise)</code>
**Kind**: instance method of <code>[Promise](#Promise)</code>  

| Param | Type |
| --- | --- |
| func | <code>[OnSuccess](#Promise..OnSuccess)</code> | 
| func | <code>[OnError](#Promise..OnError)</code> | 

<a name="Promise+catch"></a>
### promise.catch(func) ⇒ <code>[Promise](#Promise)</code>
**Kind**: instance method of <code>[Promise](#Promise)</code>  

| Param | Type |
| --- | --- |
| func | <code>[OnError](#Promise..OnError)</code> | 

<a name="Promise..OnSuccess"></a>
### Promise~OnSuccess ⇒ <code>object</code>
**Kind**: inner typedef of <code>[Promise](#Promise)</code>  

| Param | Type |
| --- | --- |
| value | <code>object</code> | 

<a name="Promise..OnError"></a>
### Promise~OnError ⇒ <code>object</code>
**Kind**: inner typedef of <code>[Promise](#Promise)</code>  

| Param | Type |
| --- | --- |
| error | <code>object</code> | 

<a name="Promise..Worker"></a>
### Promise~Worker : <code>function</code>
**Kind**: inner typedef of <code>[Promise](#Promise)</code>  

| Param | Type |
| --- | --- |
| resolve | <code>function</code> | 
| reject | <code>function</code> | 

<a name="GrapeTweet"></a>
## GrapeTweet : <code>object</code>
**Kind**: global namespace  
**Author:** Jovan Gerodetti  

* [GrapeTweet](#GrapeTweet) : <code>object</code>
  * _static_
    * [.twitterSocket](#GrapeTweet.twitterSocket) : <code>[OAuthClient](#external_af.connections.OAuthClient)</code>
    * [.pushServer](#GrapeTweet.pushServer) : <code>[Socket](#external_af.connections.Socket)</code>
    * [.loadingChunk](#GrapeTweet.loadingChunk) : <code>boolean</code>
    * [.cache](#GrapeTweet.cache) : <code>object</code>
    * [.objectReplace()](#GrapeTweet.objectReplace)
    * [.fixKeyboard(element)](#GrapeTweet.fixKeyboard)
    * [.releaseKeyboard(element)](#GrapeTweet.releaseKeyboard)
    * [.updatePushServer(force)](#GrapeTweet.updatePushServer)
    * [.pullPushMessages()](#GrapeTweet.pullPushMessages)
    * [.openChat(e)](#GrapeTweet.openChat)
    * [.openChat(e)](#GrapeTweet.openChat)
    * [.notify(conversationId)](#GrapeTweet.notify)
    * [.show()](#GrapeTweet.show)
    * [.createConversation(id, lastmessage, unread)](#GrapeTweet.createConversation) ⇒ <code>[Conversation](#Conversation)</code>
    * [.integrateIntoMessagesChain(message, conversation)](#GrapeTweet.integrateIntoMessagesChain)
    * [.integrateIntoTimeline(tweet, timeline)](#GrapeTweet.integrateIntoTimeline)
    * [.createTimeline(name, id)](#GrapeTweet.createTimeline) ⇒ <code>[Timeline](#Timeline)</code>
  * _inner_
    * [~Defaults](#GrapeTweet..Defaults) : <code>object</code>

<a name="GrapeTweet.twitterSocket"></a>
### GrapeTweet.twitterSocket : <code>[OAuthClient](#external_af.connections.OAuthClient)</code>
**Kind**: static property of <code>[GrapeTweet](#GrapeTweet)</code>  
<a name="GrapeTweet.pushServer"></a>
### GrapeTweet.pushServer : <code>[Socket](#external_af.connections.Socket)</code>
**Kind**: static property of <code>[GrapeTweet](#GrapeTweet)</code>  
<a name="GrapeTweet.loadingChunk"></a>
### GrapeTweet.loadingChunk : <code>boolean</code>
**Kind**: static property of <code>[GrapeTweet](#GrapeTweet)</code>  
<a name="GrapeTweet.cache"></a>
### GrapeTweet.cache : <code>object</code>
**Kind**: static property of <code>[GrapeTweet](#GrapeTweet)</code>  
**Properties**

| Name | Type |
| --- | --- |
| images | <code>object</code> | 

<a name="GrapeTweet.objectReplace"></a>
### GrapeTweet.objectReplace()
**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  
**See**: GrapeTweet.module:Misc.objectApply  
<a name="GrapeTweet.fixKeyboard"></a>
### GrapeTweet.fixKeyboard(element)
keeps the keyboard open for a given DOM element

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| element | <code>Node</code> | 

<a name="GrapeTweet.releaseKeyboard"></a>
### GrapeTweet.releaseKeyboard(element)
releases the keyborad lock for a given element

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| element | <code>Node</code> | 

<a name="GrapeTweet.updatePushServer"></a>
### GrapeTweet.updatePushServer(force)
updates the push server registration

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| force | <code>boolean</code> | 

<a name="GrapeTweet.pullPushMessages"></a>
### GrapeTweet.pullPushMessages()
Pulls all new messages from the push server

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  
<a name="GrapeTweet.openChat"></a>
### GrapeTweet.openChat(e)
opens the chat page

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| e | <code>string</code> | 

<a name="GrapeTweet.openChat"></a>
### GrapeTweet.openChat(e)
opens the chat page

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| e | <code>Event</code> | 

<a name="GrapeTweet.notify"></a>
### GrapeTweet.notify(conversationId)
notifies the OS about the new messages in a given conversation

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| conversationId | <code>string</code> | 

<a name="GrapeTweet.show"></a>
### GrapeTweet.show()
Brings the application to the forground

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  
<a name="GrapeTweet.createConversation"></a>
### GrapeTweet.createConversation(id, lastmessage, unread) ⇒ <code>[Conversation](#Conversation)</code>
Creates a new {Conversation}

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| id | <code>string</code> | 
| lastmessage | <code>DirectMessage</code> | 
| unread | <code>boolean</code> | 

<a name="GrapeTweet.integrateIntoMessagesChain"></a>
### GrapeTweet.integrateIntoMessagesChain(message, conversation)
Integrates a message into the message list of the given conversation

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| message | <code>DirectMessage</code> | 
| conversation | <code>[Conversation](#Conversation)</code> | 

<a name="GrapeTweet.integrateIntoTimeline"></a>
### GrapeTweet.integrateIntoTimeline(tweet, timeline)
Integrates a tweet into the tweet list of the fiven timeline

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| tweet | <code>Tweet</code> | 
| timeline | <code>[Timeline](#Timeline)</code> | 

<a name="GrapeTweet.createTimeline"></a>
### GrapeTweet.createTimeline(name, id) ⇒ <code>[Timeline](#Timeline)</code>
Creates a new {Timeline}

**Kind**: static method of <code>[GrapeTweet](#GrapeTweet)</code>  

| Param | Type |
| --- | --- |
| name | <code>string</code> | 
| id | <code>string</code> | 

<a name="GrapeTweet..Defaults"></a>
### GrapeTweet~Defaults : <code>object</code>
**Kind**: inner property of <code>[GrapeTweet](#GrapeTweet)</code>  
**Properties**

| Name | Type |
| --- | --- |
| Account | <code>object</code> | 
| Account.name | <code>string</code> | 
| Account.unreadMessages | <code>number</code> | 
| Account.userId | <code>number</code> | 

<a name="URL"></a>
## URL : <code>string</code>
**Kind**: global typedef  
