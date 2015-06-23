Welcome to the arduino-dcc-generate-POC wiki!

# Introduction

A POC (Proof of Concept) for an Arduino-based project to generate DCC timing signals from network or serial-based DCC packets.

This specific repository is a DCC packet generate intended to show that the DCC timings as specified in the corresponding NMRA specifications can be met (which it appears they can but only with direct port access, using the more abstract Arduino library calls for dealing with the output ports is too slow).

The intent is to enable a total software-based command station which can generate DCC packets and use an Arduino-based device to generate a properly timed DCC signal to drive a DCC booster. The hope is to enable the rapid development and enhancement of a 100% software DCC ocmmand station rather than being tied to the development and release cycles of the hardware-based DCC vendors.

Chris Herzog chris.herzog@gmail.com

# Technical Details

## Network Connectivity

The generator uses UDP in order to prevent TCP flow control from slowing down the network traffic.  Each UDP packet is a separate and complete DCC packet ready to be put onto the rails with some protocol overhead.  The overhead provides information such as packet length, flags, and sequence numbering (to detect lost messages and possibly retransmit those in the future.

## Network Protocol

### Packet Layout
     0                   1                   2                   3  
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1  
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+  
    | Packet length |    Version    |     Type      |     Flags     |  
    +---------------+---------------+---------------+---------------+  
    |                        Data Payload...                        |  

### Packet Contents

**Packet Length** - length of total packet (including length and all other header bytes); minimum length is the 4 bytes of the header

**Version**- protocol version starting with version 0; this will be incremented for major protocol revisions

**Type** - packet type identifier.  All currently defined packet types are in the table below:

Type	Value	Description
HDR_TYPE_PAD	0x0000	Padding: Padding Frame.
HDR_TYPE_DATA	0x0001	Data: Data Fragment.
HDR_TYPE_NAK	0x0002	NAK: Request retransmission.
HDR_TYPE_SM	0x0003	Status Messages: Feedback from subscription on window and buffer status.
HDR_TYPE_ERR	0x0004	Error: Error.
HDR_TYPE_SETUP	0x0005	Setup: Setup.
HDR_TYPE_EXT	0xFFFF	Extension Header: Used to extend more options as well as extensions (TBD).

**Flags** - generic (applying to all packet types) and future expansion for tye-specific flags.  All currently defined flags are in the table below:

