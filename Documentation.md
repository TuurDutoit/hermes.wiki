Find the latest and greatest API docs for Hermes, right here!

> **Current version:** `undefined`. There's no code yet.

> **Note:** if you're looking for docs for older versions, check the history of this document. The whole wiki is in fact a git repo, and I tag every version I release. So, clone and find the right tag!

## Overview
Working with Hermes is really easy:  
In the parent frame, you can open a new window (using `window.open()`) or register existing `<iframe>`s with `Hermes.frame()`.  
In the child frames, you use `Hermes.parent()` to communicate with the parent frame.  
Hermes will now take care of delivering your messages, enforcing your permissions, resizing and other configuration you really don't want to take care of yourself.

Hermes offers two communication strategies:
1. Events: correspond to a single `postMessage()` and work like regular events. An event has a name and optionally some data, and is emitted on the Frame at the other side of the connection. Listeners can be attached to Frames and will be called every time an event is emitted from the other side.
2. Requests: work like HTTP requests; you send a request, the frame on the other side processes it and sends back a response. Uses two `postMessage()`s: one to send the request, one to get the response back.

These two strategies can be used at the same time, on the same or different Frames; Hermes may be a God, but Hermes does what he's asked.


## API
### Hermes : _namespace_
The main namespace used by Hermes. All classes, utils, etc. are properties of this object.  
When using the bundled version in a `<script>` tag, this object will be put in the global scope as `Hermes`. When importing the main module, this object is exported, but all the functionality is divided in smaller modules that can be imported individually.

### Frame () : _class_
**Virtual**  
A virtual class, only present in the docs, as a shortcut for "[`ChildFrame`] or [`ParentFrame`]", which are two separate things in the code.

### ChildFrame (string|iframe url, [[ChildFrameOptions] options]) ~ [Frame]
The base class [`iFrame`] and [`WindowFrame`] inherit from. It should never be used as-is, because it assumes some methods and properties are supplied by subclasses. You can use it to inherit from, but I don't really know why you would do that; [`iFrame`] and [`WindowFrame`] are probably better options.

### iFrame (iframe frame, [[ChildFrameOptions] options]) ~ [ChildFrame]

### WindowFrame (Window frame, [[ChildFrameOptions] options]) ~ [ChildFrame]

### ParentFrame ([window: parent], [[ParentFrameOptions] options]) ~ [Frame]

### ChildFrameOptions : _object_
**Virtual**  
An options object passed to [`ChildFrame`]s .

### ParentFrameOptions : _object_
**Virtual**  
An options object passed to [`ParentFrame`]s.




[Hermes]: #hermes--namespace
[`Frame`]: #frame---class
[Frame]: #frame---class
[`ChildFrame`]: #childframe-stringiframe-url-childframeoptions-options--frame
[ChildFrame]: #childframe-stringiframe-url-childframeoptions-options--frame
[`iFrame`]: #iframe-iframe-frame-childframeoptions-options--childframe
[`WindowFrame`]: #windowframe-window-frame-childframeoptions-options--childframe
[WindowFrame]: #windowframe-window-frame-childframeoptions-options--childframe
[`ParentFrame`]: #parentframe-window-parent-parentframeoptions-options--frame
[ParentFrame]: #parentframe-window-parent-parentframeoptions-options--frame
[ChildFrameOptions]: #childframeoptions--object
[ParentFrameOptions]: #parentframeoptions--object
