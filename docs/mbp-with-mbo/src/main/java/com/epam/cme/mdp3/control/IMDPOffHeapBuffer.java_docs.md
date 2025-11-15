# IMDPOffHeapBuffer.java

## File Metadata
- **Path**: `mbp-with-mbo/src/main/java/com/epam/cme/mdp3/control/IMDPOffHeapBuffer.java`
- **Type**: .java file
- **Size**: 342 bytes
- **Lines**: 13

## Package
`com.epam.cme.mdp3.control`

## Interfaces
- `IMDPOffHeapBuffer`

## Overview

This file is part of the java-cme-mdp3-handler repository. 

## Source Code

```java
package com.epam.cme.mdp3.control;

import com.epam.cme.mdp3.MdpPacket;

public interface IMDPOffHeapBuffer {
    boolean exist(final long msgSeqNum);
    MdpPacket remove(final long msgSeqNum);
    void add(final long msgSeqNum, final MdpPacket packet);
    long getLastMsgSeqNum();
    void clear();
    void clear(final long msgSeqNum);
}

```

## Methods

This file contains the following methods:

- `add()`
- `clear()`
- `exist()`
- `getLastMsgSeqNum()`
- `remove()`

