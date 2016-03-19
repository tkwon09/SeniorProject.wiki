# Senior Project 2016

## Prerequisites

#### TinyOS

Ensure that TinyOS is installed as specified at http://tinyos.stanford.edu/tinyos-wiki/index.php/Automatic_installation. For the toolchain in step one, we used the squeeze repository NOT wheezy.

`    deb http://tinyprod.net/repos/debian squeeze main`

It is important that the TinyOS environment is set up correctly before attempting to make TinyOS programs. The tos-check-env command is essential for troubleshooting.

#### GNU Radio
To install GNU Radio, use the build-gnuradio script found at: https://gnuradio.org/redmine/projects/gnuradio/wiki/InstallingGRFromSource

Note: this method takes several hours but is the most reliable.

#### IEEE802.15.4 O-QPSK transceiver
To install the GNU Radio blocks, follow the instructions at: https://github.com/bastibl/gr-ieee802-15-4

## Project Components

#### USRPTest

The folder contains both USRPReceiveAppC and USRPTransmitAppC applications. Redefine the COMPONENT variable to install one or the other. Open a terminal and navigate to the USRPTest folder. Then, follow the usual installation method:

`$ make telosb`

`$ make telosb install,<mote unique id number>`

For micaZ, the mote doesn't appear using the motelist command. Use a telosB mote and the motelist command to confirm the USB port id and follow the installation method:

`$ motelist`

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

This should make the block available in GNU Radio Companion. tos_add_header_dec takes a vector of bytes and outputs bytes for further processing. tos_add_header_dec requires several arguments:

Destination Address: Active Message destination. Use 0xFFFF to broadcast to all.

Source Address: Mote ID of the transmitter. Use 0x0001 by default.

Message Length: Length of the payload in bytes.

Group ID: Network information we do not make use of. Use 0x0022 by default.

AM Handler Type: Radio information we do not modify. Use 0x001A by default.

filetranfer-simulation is a flow graph using this block.

#### usrp-mote

This is a sample flow graph using the IEEE802.15.4 O-QPSK transceiver blocks. Simply double-click the .grc file to open in GNU Radio Companion.

#### usrp-rx

This is the receiving flow graph we intended to use. It did not work during our tests.

#### usrp-tx

This is the transmitting flow graph we intended to use. We were able to produce a signal at the correct AM frequency.

#### filetransfer-simulation

This is a test flow graph to append file data with TinyOS header information, modulate the packet, and transmit at the correct AM frequency. It makes use of our custom block tos_add_header_dec.