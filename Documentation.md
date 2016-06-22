Find the latest and greatest API docs for Hermes, right here!

> **Current version:** `undefined`. There's no code yet.

> **Note:** if you're looking for docs for older versions, check the history of this document. The whole wiki is in fact a git repo, and I tag every version I release. So, clone and find the right tag!

## Contents
* [Overview](#overview)
* [Hermes (the main namespace)](#hermes)
  - [Hermes]
  - [Hermes.frame]
  - [Frame]
* [Child frames](#child-frames)
  - [ChildFrame]
  - [ChildFrame#frame]
  - [ChildFrame#send] and [ChildFrame#request]
  - [iFrame]
  - [WindowFrame]
* [Parent frames](#parent-frames)
  - [ParentFrame]
* [Events](#events)
  - [EventEmitter]
  - [Event]
* [Options](#options)
  - [ChildFrameOptions]
  - [ParentFrameOptions]

## Overview
Working with Hermes is really easy:  
In the parent frame, you can open a new window (using `window.open()`) or register existing `<iframe>`s with `Hermes.frame()`.  
In the child frames, you use `Hermes.parent()` to communicate with the parent frame.  
Hermes will now take care of delivering your messages, enforcing your permissions, resizing and other configuration you really don't want to take care of yourself.




## Hermes


### Hermes : _namespace_
The main namespace used by Hermes. All classes, utils, etc. are properties of this object.  
When using the bundled version in a `<script>` tag, this object will be put in the global scope as `Hermes`. When importing the main module, this object is exported, but all the functionality is divided in smaller modules that can be imported individually.


### Hermes.frame (string|Window|\<iframe\> frame, [[ChildFrameOptions] options]) - [ChildFrame]
**Alias**: `Hermes.open`

**frame**: _string|Window|\<iframe\>_. The frame, or URL of the frame to open.  
**options**: _[ChildFrameOptions]_. Option for this frame.  
**_return_**: _[ChildFrame]_. The generated frame.

Makes a new [`ChildFrame`] object. If `frame` is a string (URL), by default a new `Window` is created, but an `<iframe>` can be made instead by setting `type: "iframe"` in `options`. If `frame` is a `Window`, a [`WindowFrame`] is returned, if `frame` is a `<iframe>`, a [`iFrame`] is returned.  
`options` is passed to the class constructor.


### Frame () : _class_
**Virtual**

A virtual class, only present in the docs, as a shortcut for "[`ChildFrame`] or [`ParentFrame`]", which are two separate things in the code.

A Frame must have the following methods and properties, but implementations vary depending on the subclass:
* `#frame`
* `#send()`
* `#request()`, an alias for `send()`
* `#on()`




## Child frames

### ChildFrame ([[ChildFrameOptions] options]) ~ [Frame]
**options**: _[ChildFrameOptions], optional_. Options to be applied to this frame.  
**_return_**: _this_. For chaining.

The base class [`iFrame`] and [`WindowFrame`] inherit from. It should never be used as-is, because it assumes some methods and properties are supplied by subclasses. You can use it to inherit from, but I don't really know why you would do that; [`iFrame`] and [`WindowFrame`] are probably better options.

The actual frame is not supplied by this constructor, but has to be set by subclasses.


### ChildFrame#frame : _Window|iframe_
The actual `Window` or `<iframe>` the events are sent to.


### ChildFrame#send (string: event, [any: data], function: callback) - .
**Alias**: `ChildFrame#request`.

**event**: _string_. The event to emit.  
**data**: _any, optional_. Data to pass to the event listeners.  
**callback**: _function_. The callback to call when all the event listeners have run.  
**_return_**: _this_. For chaining.

**_callback ([any: response]) - undefined_**  
**response**: _any, optional_. The response sent by the request handler, if any.  
**_this_**: _ChildFrame_. The callback is run with this Frame as context.  
**_return_**: _undefined_.

Emits the `event` event in the child frame, with some optional data. All listeners bound to this event in the child frame will be called and passed `data`. When all the event listeners have run, the response (if any) is sent back and passed to `callback`.  
Uses `postMessage()` to deliver the message.  
See [`Event`] for more info about event handling.


### ChildFrame#request (string: event, [any: data], function: callback) - .
Alias for [`ChildFrame#send`].



### iFrame (string|iframe frame, [[ChildFrameOptions] options]) ~ [ChildFrame]


### WindowFrame (string|Window frame, [[ChildFrameOptions] options]) ~ [ChildFrame]




## Parent frames

### ParentFrame ([window: parent], [[ParentFrameOptions] options]) ~ [Frame]






## Events

### EventEmitter () : _interface_


### Event (string name, [any: data]) : _class_





## Options

### ChildFrameOptions : _object_
**Virtual**

An options object passed to [`ChildFrame`]s.


### ParentFrameOptions : _object_
**Virtual**

An options object passed to [`ParentFrame`]s.




[`Hermes`]: #hermes--namespace
[Hermes]: #hermes--namespace
[`Hermes.frame`]: #hermesframe-stringwindowiframe-frame-childframeoptions-options---childframe
[Hermes.frame]: #hermesframe-stringwindowiframe-frame-childframeoptions-options---childframe
[`Frame`]: #frame---class
[Frame]: #frame---class

[`ChildFrame`]: #childframe-childframeoptions-options--frame
[ChildFrame]: #childframe-childframeoptions-options--frame
[`ChildFrame#frame`]: #childframeframe--windowiframe
[ChildFrame#frame]: #childframeframe--windowiframe
[`ChildFrame#send`]: #childframesend-string-event-any-data-function-callback---
[ChildFrame#send]: #childframesend-string-event-any-data-function-callback---
[`ChildFrame#request`]: #childframerequest-string-event-any-data-function-callback---
[ChildFrame#request]: #childframerequest-string-event-any-data-function-callback---

[`iFrame`]: #iframe-stringiframe-frame-childframeoptions-options--childframe
[iFrame]: #iframe-stringiframe-frame-childframeoptions-options--childframe

[`WindowFrame`]: #windowframe-stringwindow-frame-childframeoptions-options--childframe
[WindowFrame]: #windowframe-stringwindow-frame-childframeoptions-options--childframe

[`ParentFrame`]: #parentframe-window-parent-parentframeoptions-options--frame
[ParentFrame]: #parentframe-window-parent-parentframeoptions-options--frame

[`EventEmitter`]: #eventemitter---interface
[EventEmitter]: #eventemitter---interface

[`Event`]: #event-string-name-any-data--class
[Event]: #event-string-name-any-data--class

[ChildFrameOptions]: #childframeoptions--object
[ParentFrameOptions]: #parentframeoptions--object
