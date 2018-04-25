This document describes the build process in detail and explains what happens, if you run the _build.sh_ script in the _build/_ directory.
Smartbox consists of several containers, one of which runs in privileged mode.
The first thing to do is creating the images for those internal containers.
At the moment, internal containers are:
* flightcontrol
* webui

## Requirements
The build process requires the following software to be installed on your system:
* virtualbox
* vagrant
* ansible

## Virtual build server
To make the build as reproducible as possible, a virtual machine is created with vagrant and an ansible playbook.
This approach also keeps the additional packages a developer has to install to work with smartbox at a minimum.
Let's take a look into the _Vagrantfile_:

We disable ssh security, as this machine is only local and will only be accessible by the developer.
The first part of provisioning prepares the VBS, so that we can apply an ansible playbook on it.

## Ansible playbook for buildng smartbox
The playbook we want to apply to the VBS is _build/resources/smartboxbuild.yml_.
It is the place where all dependencies for the build are installed.
Finally we invole the actual build of the containers.
This is currently done with acbuild and the _build/resources/build_flightcontrol_aci.sh_ and _build/resources/build_webui_aci.sh_ scripts.

## Fetch the container images from the VBS
After the _build.sh_ script created the VBS and invoked the build inside it, we fetch the images via the vagrant scp command, that was installed before.

Note, that these containers do not contain any python code.
The code will be added in the install process, as the container images probably do not need to be rebuilt when the code changes.

The last step is to copy additional resources, necessary for installing smartbox into _build/ansible_ directory.
From that directory you can now [[install|Installing smartbox]] smartbox.
