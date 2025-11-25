# RDMA xv6 Design Documentation

## Architecture Overview

This project implements an RDMA subsystem for xv6 with two operating modes: **Software Loopback** (for local testing) and **Network RDMA** (for communication between virtual machines).

### System Layers
```

\+------------------+
|  User Programs   |  (user/rdmatest.c, user/rdmanet\_test.c)
\+------------------+
|   RDMA Library   |  (user/rdma.h)
\+------------------+
|  System Calls    |  (kernel/sysrdma.c)
\+------------------+
|   RDMA Core      |  (kernel/rdma.c) - Manages MRs, QPs, State
\+------------------+
|
[Mode Switch]
/  
/  
[Loopback]     [Network]
|               |
(Memcpy)       (RDMA Network Layer - kernel/rdma\_net.c)
|
(Network Stack - kernel/net.c)
|
(E1000 Driver - kernel/e1000.c)
|
[DMA]
|
\+-------------+
|  QEMU NIC   |
\+-------------+

````

## Operation Modes

### 1. Software Loopback Mode
**Purpose:** Development, debugging, and single-node testing.
- **Mechanism:** Operations are executed synchronously via `memmove()`.
- **Bypass:** Skips the network stack and hardware drivers entirely.
- **Use Case:** Validated by `rdmatest` (User Test 3).

### 2. Network RDMA Mode
**Purpose:** True remote memory access between distinct VMs.
- **Mechanism:** Packets are encapsulated in Ethernet frames and sent via the E1000 NIC.
- **Protocol:** Custom Ethernet Protocol (EtherType `0x8915`).
- **Zero-Copy:** Achieved on the receiver side. The NIC places data directly into the registered User Memory Region via DMA, bypassing kernel buffers.
- **Use Case:** Validated by `rdmanet_test` between Host A and Host B.

## Memory Registration & DMA

### Design Goals
- Pin user memory pages to prevent swapping.
- Translate Virtual Addresses (VA) to Physical Addresses (PA) for DMA.
- **Challenge:** RISC-V QEMU RAM starts at `0x80000000`. We implemented **Identity Mapping** for descriptor rings to ensure the E1000 hardware reads valid physical addresses.

### Data Structures
```c
struct rdma_mr {
  struct rdma_mr_hw hw;  // Hardware-visible part (DMA accessible)
  struct proc *owner;    // Kernel metadata
  int refcount;
};
````

## Queue Pairs (QP)

QPs manage the state of communication endpoints.

  - **States:** `RESET` -\> `INIT` -\> `RTR` -\> `RTS` (Ready to Send).
  - **Connection:** `rdma_connect()` stores the remote MAC address and QP number, transitioning the QP to network mode.

## Network Protocol

We define a custom RDMA-over-Ethernet protocol:

**EtherType:** `0x8915`

**Packet Format:**

1.  **Ethernet Header** (14 bytes) - Src MAC, Dst MAC, EtherType
2.  **RDMA Header** (40 bytes)
      - Sequence Number
      - Source/Dest QP
      - Opcode (WRITE, READ, SEND)
      - Remote Key (rkey)
      - Target Address
3.  **Payload** (Variable length)

## Implementation Challenges & Solutions

1.  **Physical Address Translation:**

      - *Issue:* E1000 driver originally assumed x86-style physical memory starting at 0x0.
      - *Fix:* Removed `VA - KERNBASE` subtraction for descriptor rings; used Identity Mapping.

2.  **Interrupt Context Safety:**

      - *Issue:* Standard ownership checks (`mr->owner == myproc()`) fail inside interrupt handlers because `myproc()` is invalid or unrelated.
      - *Fix:* Implemented `rdma_mr_lookup_internal()` which validates access using `rkey` (capability-based security) instead of process ownership.

3.  **PCI Discovery:**

      - *Issue:* Hardcoded MMIO addresses failed on RISC-V QEMU.
      - *Fix:* Implemented dynamic PCI scanning to locate Vendor ID `0x8086` and assign BAR0.

## Implementation Status

  - [x] Memory Registration (Pinning & Translation)
  - [x] Queue Pairs (Creation, Destruction, State Machine)
  - [x] Software Loopback RDMA WRITE
  - [x] Network RDMA (Ethernet Encapsulation)
  - [x] E1000 Driver Integration (DMA & Interrupts)
  - [ ] RDMA READ (Future Work)
  - [ ] RDMA SEND/RECV (Future Work)

<!-- end list -->