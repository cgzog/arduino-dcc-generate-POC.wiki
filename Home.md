Welcome to the arduino-dcc-generate-POC wiki!

# Introduction

A POC (Proof of Concept) for an Arduino-based project to generate DCC timing signals from network or serial-based DCC packets.

This specific repository is a DCC packet generate intended to show that the DCC timings as specified in the corresponding NMRA specifications can be met (which it appears they can but only with direct port access, using the more abstract Arduino library calls for dealing with the output ports is too slow).

The intent is to enable a total software-based command station which can generate DCC packets and use an Arduino-based device to generate a properly timed DCC signal to drive a DCC booster. The hope is to enable the rapid development and enhancement of a 100% software DCC ocmmand station rather than being tied to the development and release cycles of the hardware-based DCC vendors.

Chris Herzog chris.herzog@gmail.com

# Technical Details

## Network Connectivity

The generator uses UDP in order to prevent TCP flow control from slowing down the network traffic.  In the case of sending DCC packets, each UDP packet is a separate and complete DCC packet ready to be put onto the rails with some protocol overhead.  The overhead provides information such as packet length, flags, and sequence numbering (to detect lost messages and possibly retransmit those in the future.

## Network Protocol

### Packet Layout
     0                   1                   2                   3  
     0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1  
    +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+  
    | Packet length |    Version    |     Type      |     Flags     |  
    +---------------+---------------+---------------+---------------+  
    |  Sequence #   |    Reserved   |           Payload...          |  

### Packet Contents

**Packet Length** - length of total packet (including length and all other header bytes); minimum length is the 4 bytes of the header

**Version**- protocol version starting with version 0; this will be incremented for major protocol revisions

**Type** - packet type identifier.  All currently defined packet types are in the table below:

| Type	| Value	| Description |
|:------------------|:------|:--------------------------|
| HDR_TYPE_DCC | 0x00 | DCC Command packet |
| HDR_TYPE_ACK | 0xff | Packet Acknowledgement from the receiver - payload contains sequence number being ACK'd |

**Flags** - generic (applying to all packet types) and future expansion for type-specific flags.  All currently defined flags are in the table below:

| Flag | Value	| Description |
|:------------------|:------|:--------------------------|
| HDR_FLAG_RETRANS | 0x80 | Packet retransmission from source; all other flags and types are the same as contained in the original packet |

**Sequence #** - monotonically increasing packet sequence identifier starting at 0 set by the packet sender (wraps from 0xff to 0x00 and continues)

**Reserved** - unused at this time; value always set to 0x00.

**Payload** - Type-specific data payload bytes

## DCC Processing

### DCC Packet Reception

### DCC Packet Generation

### DCC Idle

At the conclusion of each DCC packet or each time through the main loop if no packet is recevied, a DCC "Zero" packet will be generated.  The timing of the loop is setup to generate a continuous stream of "Zero" packets within the appropriate NMRA-specified parameters.

No "Zero-stretching" or other accommodation for analog locomotives is currently supported.

### DCC Hardware

Motor Shield with H-bridge