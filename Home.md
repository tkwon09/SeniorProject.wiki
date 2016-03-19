# Senior Project 2016
## USRPTest

Ensure that TinyOS is installed as specified at http://tinyprod.net/repos/debian/.
Our project used the squeeze source:

`    deb http://tinyprod.net/repos/debian squeeze main`

The folder contains both USRPReceiveAppC and USRPTransmitAppC applications. Replace the COMPONENT variable to install one or the other. Then, follow the usual installation method:

`$ make telosb

$ make telosb install,<mote unique id number>`

For micaZ, use the motelist command to find the correct

`$ motelist`