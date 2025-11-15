# SnapshotCycleHandler.java

## File Metadata
- **Path**: `mbp-with-mbo/src/main/java/com/epam/cme/mdp3/control/SnapshotCycleHandler.java`
- **Type**: .java file
- **Size**: 1,551 bytes
- **Lines**: 33

## Package
`com.epam.cme.mdp3.control`

## Interfaces
- `SnapshotCycleHandler`

## Overview

This file is part of the java-cme-mdp3-handler repository. 

## Source Code

```java
/*
 * Copyright 2004-2016 EPAM Systems
 * This file is part of Java Market Data Handler for CME Market Data (MDP 3.0).
 * Java Market Data Handler for CME Market Data (MDP 3.0) is free software: you can redistribute it and/or modify it under the terms of the
 * GNU General Public License as published by the Free Software Foundation, either version 3 of the License, or (at your option) any later version.
 * Java Market Data Handler for CME Market Data (MDP 3.0) is distributed in the hope that it will be useful, but WITHOUT ANY WARRANTY;
 * without even the implied warranty of MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.
 * See the GNU General Public License for more details.
 * You should have received a copy of the GNU General Public License along with Java Market Data Handler for CME Market Data (MDP 3.0).
 * If not, see <http://www.gnu.org/licenses/>.
 */

package com.epam.cme.mdp3.control;

public interface SnapshotCycleHandler {
    long SNAPSHOT_SEQUENCE_UNDEFINED = -1;
    long MAX_NO_CHUNK_VALUE = 400;
    void reset();
    void update(long totNumReports, long lastMsgSeqNumProcessed, int securityId, long noChunks, long currentChunk);
    long getSnapshotSequence(int securityId);

    /**
     *
     * @return the smallest snapshot sequence or value of SNAPSHOT_SEQUENCE_UNDEFINED if there are gaps.
     */
    long getSmallestSnapshotSequence();
    /**
     *
     * @return the smallest snapshot sequence or value of SNAPSHOT_SEQUENCE_UNDEFINED if there are gaps.
     */
    long getHighestSnapshotSequence();
}

```

## Methods

This file contains the following methods:

- `Data()`
- `getHighestSnapshotSequence()`
- `getSmallestSnapshotSequence()`
- `getSnapshotSequence()`
- `reset()`
- `update()`

## Fields

- `MAX_NO_CHUNK_VALUE`
- `SNAPSHOT_SEQUENCE_UNDEFINED`
- `WARRANTY`

