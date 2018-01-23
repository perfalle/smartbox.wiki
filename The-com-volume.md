All internal containers of smarbox share a common volume called _com_. It is mounted at _/var/smartbox/com_ in all containers, and is located at the same place on the host.
This document describes the function of the _com_ volume and how it is used in smartbox.

The com directory is used for communications between all parties smartbox consists of.
Each of them has its own subdirectory, for which it is the only one with write privileges:
* Host system in _/var/smartbox/com/host_ 
* Flight control container in _/var/smartbox/com/flightcontrol_ 
* Web ui container in _/var/smartbox/com/webui_

## Host system
The output of rkt commands (executed by systemd via unit files) are written to _/var/smartbox/com/host_ .
> NOTE: Since all processes, that write to _/var/smartbox/com/host_ run as root on the host, they technically have the privilege to write the other _/var/smartbox/com_-subdirectories, too.

## Flight control
Global and service specific states and errors, and maybe all kind of logs are written to _/var/smartbox/com/flightcontrol_.
## Web ui
All configuration, that a user inputs via the web interface is stored in _/var/smartbox/com/webui_.
