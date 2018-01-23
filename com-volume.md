All internal containers of smarbox share a common volume called _com_. It is mounted at _/var/smartbox/com_ in all containers, and is located at the same place on the host.
This document describes the function of the _com_ volume and how it is used in smartbox.

The com directory is used for communications between all parties smartbox consists of.
Each of them has its own subdirectory, for which it is the only one with write privileges:
* Host system in _/var/smartbox/com/host_ 
* Flightcontrol container in _/var/smartbox/com/flightcontrol_ 
* Web ui container in _/var/smartbox/com/webui_


