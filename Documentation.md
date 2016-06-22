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