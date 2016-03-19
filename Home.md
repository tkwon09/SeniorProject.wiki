# Senior Project 2016
#### USRPTest

Ensure that TinyOS is installed as specified at http://tinyos.stanford.edu/tinyos-wiki/index.php/Automatic_installation. For the toolchain in step one, we used the squeeze repository NOT wheezy.

`    deb http://tinyprod.net/repos/debian squeeze main`

It is important that the TinyOS environment is set up correctly before attempting to make TinyOS programs. The tos-check-env command is essential for troubleshooting.

The folder contains both USRPReceiveAppC and USRPTransmitAppC applications. Replace the COMPONENT variable to install one or the other. Open a terminal and navigate to the USRPTest folder. Then, follow the usual installation method:

`$ make telosb`

`$ make telosb install,<mote unique id number>`

For micaZ, the mote doesn't appear using the motelist command. Use a telosB mote and motelist to confirm the USB port id and follow the installation method:

`$ make micaz`

`$ make micaz install mib520,<serial port id>`

A more comprehensive guide can be found at: http://tinyos.stanford.edu/tinyos-wiki/index.php/Getting_Started_with_TinyOS

#### BaseStation

BaseStation is a TinyOS application included in the TinyOS installation package. Its function is to relay Active Messages from radio over the serial port. To take advantage of this, install the application onto a mote and use one of the following commands to run Listen:

`$ java net.tinyos.tools.Listen -comm serial@<serial port id>:telos`

`$ java net.tinyos.tools.Listen -comm serial@<serial port id>:micaz`

The result should be a stream of packets in byte representation. The first 8 bytes are header information.

A more comprehensive guide can be found at: http://tinyos.stanford.edu/tinyos-wiki/index.php/Mote-PC_serial_communication_and_SerialForwarder_(TOS_2.1.1_and_later)

#### gr-seniorproj

Our custom module gr-seniorproj contains the blocks tos_add_header_dec and tos_header_prefixer. tos_header_prefixer is an older attempt at implementing the header appending block and should not be used.

To install the gr-seniorproj module, open a terminal in the build folder and run the command sequence:

`$ cmake ..`

`$ make`

`$ sudo make install`


`$ sudo ldconfig`