# Senior Project 2016
#### USRPTest

Ensure that TinyOS is installed as specified at http://tinyos.stanford.edu/tinyos-wiki/index.php/Automatic_installation. For the toolchain in step one, we used the squeeze repository NOT wheezy.

`    deb http://tinyprod.net/repos/debian squeeze main`

The folder contains both USRPReceiveAppC and USRPTransmitAppC applications. Replace the COMPONENT variable to install one or the other. Then, follow the usual installation method:

`$ make telosb`

`$ make telosb install,<mote unique id number>`

For micaZ, the mote doesn't appear using the motelist command. Use a telosB mote and motelist to confirm the USB port id and follow the installation method:

`$ make micaz`

`$ make micaz install mib520,<USB port id>`