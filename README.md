# Day 22 – EtherChannel Fundamentals

## Overview

This lab demonstrates how to configure and verify EtherChannel using LACP (Link Aggregation Control Protocol) in Cisco Packet Tracer.

EtherChannel combines multiple physical Ethernet links into one logical connection, providing increased aggregate bandwidth and link redundancy.

## Objectives

- Understand EtherChannel and its purpose.
- Configure EtherChannel using LACP.
- Verify successful link bundling.
- Test EtherChannel redundancy by disconnecting a member link.
- Understand how STP interacts with EtherChannel.
- Verify end-to-end network connectivity.

## Network Topology

**Devices:**
- 2 × Cisco 2960 switches (SW1 and SW2)
- 2 × PCs (PC1 and PC2)

**Connections:**

| Device | Interface | Connected To |
|---|---|---|
| PC1 | FastEthernet0 | SW1 Fa0/1 |
| PC2 | FastEthernet0 | SW2 Fa0/1 |
| SW1 | Fa0/23 | SW2 Fa0/23 |
| SW1 | Fa0/24 | SW2 Fa0/24 |

Two physical FastEthernet links connect SW1 and SW2 and are bundled into Port-channel1.

## IP Addressing

| Device | IP Address | Subnet Mask |
|---|---|---|
| PC1 | 192.168.22.1 | 255.255.255.0 |
| PC2 | 192.168.22.2 | 255.255.255.0 |

Both PCs belong to the same subnet. No default gateway is required for this connectivity test.

## EtherChannel Configuration

LACP is an open-standard protocol used to negotiate EtherChannel links.

LACP modes:
- **Active:** Actively sends LACP packets to negotiate a channel.
- **Passive:** Waits for LACP packets from the other device.

Both switches were configured using active mode.

### SW1 Configuration

```cisco
enable
configure terminal
interface range fastEthernet 0/23 - 24
channel-group 1 mode active
end
```

### SW2 Configuration

```cisco
enable
configure terminal
interface range fastEthernet 0/23 - 24
channel-group 1 mode active
end
```

Both switches successfully negotiated the EtherChannel.

## Verification

### 1. Verify EtherChannel Summary

Command:

```cisco
show etherchannel summary
```

Expected result:

```text
Group  Port-channel  Protocol    Ports
1      Po1(SU)       LACP        Fa0/23(P) Fa0/24(P)
```

**Important status indicators:**

- `S` – Layer 2 EtherChannel.
- `U` – Port-channel is in use.
- `P` – Physical interface is successfully bundled.

Both physical interfaces were successfully bundled into Port-channel1.

### 2. Verify Port-channel Bandwidth

Command:

```cisco
show interfaces port-channel 1
```

Observed output:

```text
Port-channel1 is up, line protocol is up (connected)
Hardware is EtherChannel
MTU 1500 bytes, BW 200000 Kbit
Full-duplex, 100Mb/s
Members in this channel: Fa0/24 Fa0/23
```

The Port-channel reports an aggregate bandwidth of 200 Mbps from the two 100 Mbps member links.

**Note:** EtherChannel does not necessarily make one individual traffic flow operate at 200 Mbps. Traffic is distributed across member links using a load-balancing method.

### 3. Test Member Link Failure

To simulate a physical link failure, Fa0/23 was shut down on SW1.

```cisco
enable
configure terminal
interface fastEthernet 0/23
shutdown
end
```

Verification:

```cisco
show etherchannel summary
```

Observed result:

```text
1  Po1(SU)  LACP  Fa0/23(D) Fa0/24(P)
```

Fa0/23 became unavailable, but Fa0/24 remained bundled and Port-channel1 stayed operational.

### 4. Restore the Failed Link

```cisco
enable
configure terminal
interface fastEthernet 0/23
no shutdown
end
```

Verification:

```cisco
show etherchannel summary
```

Observed result:

```text
1  Po1(SU)  LACP  Fa0/23(P) Fa0/24(P)
```

Both physical interfaces successfully rejoined the EtherChannel.

### 5. Verify Spanning Tree

Command:

```cisco
show spanning-tree vlan 1
```

Observed relevant interfaces on SW1:

```text
Interface  Role  Sts  Cost  Prio.Nbr  Type
Fa0/1      Desg  FWD  19    128.1     P2p
Po1        Desg  FWD  12    128.27    P2p
```

STP recognizes Port-channel1 as one logical connection instead of treating Fa0/23 and Fa0/24 as separate paths.

This allows both physical links to participate in the EtherChannel without STP blocking one of them as an independent redundant path.

## End-to-End Connectivity Test

From PC1, the following command was executed:

```text
ping 192.168.22.2
```

Result:

```text
Reply from 192.168.22.2: bytes=32 time=1ms TTL=128
Reply from 192.168.22.2: bytes=32 time<1ms TTL=128
Reply from 192.168.22.2: bytes=32 time<1ms TTL=128
Reply from 192.168.22.2: bytes=32 time<1ms TTL=128

Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
```

**Result: SUCCESS**

PC1 successfully communicated with PC2.

## Key Learnings

1. EtherChannel combines multiple physical links into one logical link.
2. LACP is an open-standard protocol for negotiating EtherChannel.
3. LACP active mode actively initiates channel negotiation.
4. Multiple physical links increase aggregate bandwidth and provide redundancy.
5. A single member link failure does not necessarily bring down the entire EtherChannel.
6. STP treats the EtherChannel as one logical interface.
7. Traffic distribution across member links depends on the configured load-balancing method.

## Lab Results

| Test | Result |
|---|---|
| LACP configuration on SW1 | PASS |
| LACP configuration on SW2 | PASS |
| EtherChannel bundling | PASS |
| Aggregate bandwidth verification | PASS |
| Member link failure test | PASS |
| Member link recovery test | PASS |
| STP Port-channel verification | PASS |
| PC1-to-PC2 connectivity | PASS |

## Files

- `Day-22-EtherChannel-Fundamentals.pkt` – Cisco Packet Tracer lab file.
- `README.md` – Lab documentation.

## Conclusion

Successfully configured and tested a Layer 2 EtherChannel using LACP between two Cisco 2960 switches.

Verified that both physical links operate as a single logical Port-channel, that connectivity remains available during a member link failure, and that both links can successfully recover and rejoin the channel.

This lab demonstrates how EtherChannel improves link redundancy and aggregate bandwidth in switched networks.
