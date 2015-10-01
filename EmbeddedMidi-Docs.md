# Details

EmbeddedMidi is a device independed midi musical device firmware and library for rapid development of midi musical devices. The Goals are to support

USB-MIDI directly via V-USB
BLE-MIDI tested on a nrf51822
RTP-MIDI (WIFI) tested on a ESP8266

# Setup.

Currently we we will be using a forked version espruino for js based development

To build for the device follow the instructions here:

https://github.com/espruino/Espruino/blob/master/README_Building.md

Note: the following for setup
1. Download Vagrant (www.vagrantup.com)
2. Install
3. In terminal run "vagrant plugin install vagrant-auto_network"
4. Then run "vagrant up"