First implementation would be written on Python using twisted async IO framework.
Implementation should consist of server app, which manages local cache, synchronizes with other nodes and provides web-interface for users and notifier app, which sits in the tray.

Notifier app should receive events from server such as "node such-and such requested synchronization" or "new server found in the neighbourhood" and displays dialog window for user to react. Click on the notifier icon should bring up a browser with start page of web interface.

## Libraries to use ##

* Async IO - twisted (most elaborate, many protocols supported)
* Template engine ???
* Steganography module stepic
* uPNP implementation (available gupnp, coherence)
* DHT implementation ??? (there are a lot of them)
* Cryptography - use openssl libcrypto (via ctypes?)
* GUI for tray notifier - pygtk (almost every unix system novadays has Gtk libraries and DBUS anyway)


## UI project ##

First page allows to choose userpic from the nodes of registered users, or upload your own, or create new identity, or enter as "Nobody". 

If userpic is choosen/uploaded, than password is requested, NF file is loaded, and user is presented list of ones subscriptions. If user enters as Nobody, list of everything avilable in the local spool is presented.

UI should look much like thunderbirds news reading UI, although some filtering capabilities should be displayed above list of groups/articles.