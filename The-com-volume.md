All internal containers of smarbox share a common volume called _com_. It is mounted at _/var/smartbox/com_ in all containers, and is located at the same place on the host.
This document describes the function of the _com_ volume and how it is used in smartbox.

The com directory is used for communications between all parties smartbox consists of.
Each of them has its own subdirectory, for which it is the only one with write privileges:
* Host system in _/var/smartbox/com/host_ 
* Flight control container in _/var/smartbox/com/flightcontrol_ 
* Web ui container in _/var/smartbox/com/webui_

## Host system
The output of rkt commands (executed by systemd via unit files) are written to _/var/smartbox/com/host_.
> NOTE: Since some processes, that write to _/var/smartbox/com/host_ run as root on the host, they technically have the privilege to write the other _/var/smartbox/com_-subdirectories, too.

This directory has the following subdirectories:

**_/var/smartbox/com/host/imageids_**

The files in this directory are named just like the corresponding smartbox service.
Each file contains just the rkt image id of that service.
These files are written by a rkt fetch command, cf. _flightcontrol/templates/fetching.service_ template.

**_/var/smartbox/com/host/uuids_**

The files in this directory are named just like the corresponding smartbox service.
Each file contains just the rkt container/pod id (uuid) of the container/pod started for that service.
These files are written by a rkt prepare command, cf. _flightcontrol/templates/running.service_ template

**_/var/smartbox/com/host/volumes_**

This directory contains the volumes of all smartbox services.

## Flight control
Global and service specific states and errors and maybe all kinds of logs are written to _/var/smartbox/com/flightcontrol_.

## Web ui
All configuration, that a user inputs via the web interface is stored in _/var/smartbox/com/webui_.
