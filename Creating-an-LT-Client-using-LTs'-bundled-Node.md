# WORK IN PROGRESS !!!

# Background
Typically when you create a Language plugin for Light Table you will find examples on how to do that for a TCP/IP client.
This allows you to code the client in whatever language you prefer (perhaps in the language that your plugin is to support). 
However sometimes it might be more convenient to code the client using Node as the container for the external process. As it happens Light Table ships with Node (through Electron) so why not make use of it ? The [elm-light] plugin (https://github.com/rundis/elm-light) uses this approach to provide language support for [Elm](http://elm-lang.org/)


# Conventions
First of we'll establish some conventions on how you might structure your plugin

## Directory layout
* $plugindir - The root directory of your plugin
 * node - In this directory you place the node js code for your plugin
 * node_modules - If your plugin makes use of node modules currently provided as part of the LT distribution, you can place them here
 * src - This is where you place the ClojureScript code for your plugin

You might decide there are other directories (css, codemirror addon etc) that you wish to add as well, but for the purposes of this tutorial we'll just assume the above directory structure.

## Other conventions used
We'll refer to our target language as *mylang* from here on. So when you see mylang, just replace with whatever language you would be targeting. 

# The Node client
We'll start of with creating a file `$plugindir/node/mylang-client.js`

```javascript
// Add any required node modules you might need
var fs = require("fs"); 
var cp = require("child_process");
var custom = require("some_custom_node_plugin"); // some node module you might need that you bundle with your plugin


var myLangGlobals = {}; // maybe you need some global state for your plugin


/**
 * Bootstrap the client
**/
startRepl(
  function(err) {
    console.error("Failed to start repl for mylang: " + err);
    handleClose();
  },
  function(out) {
    console.out("Repl started ok");
    startMessageListener();
  },
  {execPath: process.execPath, cwd: process.cwd()}
); 


/**
 * Send acc to LT and start listening for messages
**/
function startMessageListener() {
  send([1, "mylang.client.connected", []]); // notify lt we`re ready to receive messages

  process.on("message", function (msg) {
    var cb   = msg.cb;        // id for object that should receive response message
    var cmd  = msg.command;   // command to be executed
    var data = msg.data;      // The payload for the command

    try {
      switch (cmd) {
        case "client.close":
          handleClose();
          break;        
        case "editor.eval.elm":
          handleEval(cb, data);
          break;
      }
    } catch (ex) {
      console.error("Error in mylang client message listener for command: " + cmd);
      console.error(ex);
      handleClose();
    }
  });
}


/**
 * Example function to start a long running process that your client holds on to
**/
function startRepl(err, success, params) {
  myLangGlobals.repl = cp.spawn("mylang-repl", [params.execPath], {cwd: params.cwd});
  myLangGlobals.repl.stdout.on("data", function (out) {
    // whatever, some logic to check if the process started ok
    success(someOkMsg);
  });
  myLangGlobals.repl.stdout.on("data", function (err) {
    // whatever, some logic to check if the process failed somehow 
    err(someErr);
  });
}

/**
 * Close/shutdown the client process (and cleanup any forked processes etc
**/
function handleClose() {
  console.log("Exiting...");
  process.exit(0);
}


/**
 * Handle eval function
**/
function handleEval(cbId, data) {
   // ... do whatever needed to eval
   
   send([cbId, "editor.mylang.eval.res", someEvalRes]);
}

// Emit message back to LT
function send(msg) { process.send(msg); }

```

This might not be idiomatic JavaScript code, but hopefully it's clear enough to get you started on creating a client.

# Communicating with the client from LT
Let's create a separate ClojureScript namespace for handling communication with the Node client:
`$plugindir/src/lt/plugins/mylang/clients.cljs`
 

## Basic setup
```Clojure
(ns lt.plugins.mylang.clients
  (:require [lt.objs.files :as files]
            [lt.object :as object]
            [lt.objs.console :as console]
            [lt.objs.notifos :as notifos]
            [lt.objs.clients :as cs]
            [lt.objs.proc :as proc]
            [lt.objs.plugins :as plugins])
  (:require-macros [lt.macros :refer [behavior]]))

(def cp (js/require "child_process"))
(def os (js/require "os"))
(def mylang-client-path (files/join (plugins/find-plugin "mylang") "node/mylang-client.js"))
(def mylang-node-path (files/join u/mylang-plugin-dir "node_modules"))
```
 